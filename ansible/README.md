# Ansible — lab.local automation (v1.2 · v1.3 · v1.4)

Ansible project that manages the Linux servers of the `lab.local` lab from a dedicated control node, **AUTO01** (Ubuntu Server 26.04, ADMINISTRATION network, 10.2.0.103). Step-by-step build: [chapter 20 of the guide](../docs/guide/20-auto01-ansible.md).

[![ansible-lint](https://github.com/nicolas-brunel/homelab-lab-local/actions/workflows/ansible-lint.yml/badge.svg)](https://github.com/nicolas-brunel/homelab-lab-local/actions/workflows/ansible-lint.yml)

## Inventory

| Group | Hosts | Connection |
|---|---|---|
| `servers` | siem01 (Ubuntu 26.04), proxy01 (Debian 13, DMZ), lnx01 (Debian 13) | SSH with AUTO01's key |
| `admin` | auto01 (Ubuntu 26.04, the control node itself) | local |
| `linux` | `servers` + `admin` | |

## Playbooks

| Playbook | Targets | What it does |
|---|---|---|
| [`update.yml`](update.yml) | `linux` | Holds the Wazuh packages, upgrades everything else, reports servers that need a reboot |
| [`wazuh-agents.yml`](wazuh-agents.yml) | `linux` | Upgrades the Wazuh agent only where it is installed and older than the target version |
| [`wazuh-agent-install.yml`](wazuh-agent-install.yml) | `admin` | Installs the agent, points it to the manager, holds the package, starts it |
| [`ssh-hardening.yml`](ssh-hardening.yml) | `servers` | Deploys the admin keys first, then a validated sshd drop-in: keys only, no root login |
| [`chrony.yml`](chrony.yml) (v1.3) | `linux` | chrony everywhere, time zone Europe/Paris, SRV-AD (10.2.0.70) as the time source |
| [`reduce-surface.yml`](reduce-surface.yml) (v1.4) | lnx01, siem01 | Masks avahi and cups on LNX01 (sockets first), binds the Wazuh API to 127.0.0.1 on SIEM01 |
| [`ufw.yml`](ufw.yml) (v1.3) | `linux` | Host firewall: per-host allow rules from [`host_vars/`](host_vars/), deny incoming by default |

### Host firewall rules (`host_vars/`)

| Host | Allowed in | From |
|---|---|---|
| all | 22/tcp (SSH) | ADMINISTRATION 10.2.0.96/28 |
| proxy01 | 443/tcp, 80/tcp (redirect) | any (published by NAT) |
| lnx01 | 80/tcp (GLPI) | the lab 10.2.0.0/24 — the old "80 from anywhere" rule is deleted |
| siem01 | 443/tcp (dashboard) · 1514–1515/tcp (agents) · 514/udp (syslog) | ADMIN · 10.2.0.0/24 · OPNsense 10.2.0.97 only |

The Wazuh API (55000) is not opened: only the dashboard uses it, locally — and since v1.4 it only listens on 127.0.0.1.

## Continuous integration

[`.github/workflows/ansible-lint.yml`](../.github/workflows/ansible-lint.yml) runs `ansible-lint` (production profile) on GitHub at every push that changes `ansible/`: Python, `ansible-core` + `ansible-lint`, the collections from [`requirements.yml`](requirements.yml), and a dummy `~/.vault_pass` (the real key and the vault files are never in Git). The badge above shows the result.

## Usage (on AUTO01)

```bash
cd ~/ansible-lab
ansible linux -m ping                                  # connectivity (4 × pong)
ansible-playbook ssh-hardening.yml --check --diff      # dry run: what would change
ansible-playbook update.yml                            # sudo passwords come from Vault
ansible-playbook ufw.yml -l proxy01.lab.local --check --diff   # one host at a time for firewall changes
ansible linux -b -m ansible.builtin.reboot -l lnx01.lab.local   # reboot one server and wait for it
ansible-lint                                           # quality gate
```

## Design choices

- **Dedicated control node on the admin network.** SSH to the servers is only allowed from ADMINISTRATION, so the tool lives there. Not on LNX01 (production GLPI server) and not on Kali (an attacker machine must not hold admin keys).
- **Secrets in Ansible Vault** (AES-256): one become password per group in `group_vars/<group>/vault.yml`, mapped in `vars.yml` (`ansible_become_password: "{{ vault_become_password }}"`). The vault files and the vault key (`~/.vault_pass`, mode 600, outside the project) are **not in this repository** (`.gitignore`); the key is stored in the password manager.
- **Wazuh packages are held** (`dpkg` hold). Routine updates never upgrade the SIEM by accident: central components are upgraded by hand in the documented order, agents with `wazuh-agents.yml`.
- **Download once, then copy.** The agent package is fetched by AUTO01 (`delegate_to: localhost` + `run_once`) and pushed over SSH: one download for every server, and the servers never need to reach the vendor's repository. This also suits restricted hosts such as the DMZ, which only has outbound web access.
- **Safe SSH changes.** The admin PC and AUTO01 keys are authorised before passwords are disabled; `validate: sshd -t` refuses a broken file before it is written; sshd is *reloaded*, so open sessions survive. `--check --diff` is run first.
- **One time source.** Every Linux server follows SRV-AD, like the Windows members of the domain. On Ubuntu 26.04 the NTS pools are removed: with chrony's default `authselectmode mix`, the unauthenticated DC was never selected.
- **Least privilege per host.** Firewall rules are data (`host_vars/`), the playbook is the same for every server; SSH is allowed before ufw is enabled, and firewall changes are applied one host at a time with a test after each.
- **Idempotent.** A second run reports `changed=0`.
- **Quality gate.** `ansible-lint` passes with the `production` profile, on AUTO01 and in CI. `run_once` is used in linear plays only (`strategy: linear` + documented `noqa`).

## Rebuilding the Vault (not in the repository)

```bash
openssl rand -base64 32 > ~/.vault_pass && chmod 600 ~/.vault_pass      # then store it in the password manager
EDITOR=nano ansible-vault create group_vars/servers/vault.yml   # vault_become_password: "<sudo password of nicolas / tech1>"
EDITOR=nano ansible-vault create group_vars/admin/vault.yml     # vault_become_password: "<sudo password of lnxadmin>"
```

## Problems met

| Symptom | Cause | Fix |
|---|---|---|
| `Timeout (12s) waiting for privilege escalation prompt` | Ubuntu 26.04 uses **sudo-rs**; its prompt (`[sudo: authenticate] Password:`) is not recognised | `sudo update-alternatives --config sudo` → `/usr/bin/sudo.ws` on the Ubuntu hosts |
| `Incorrect sudo password` on every host | `-K` sends a single password; AUTO01 and the servers use different accounts | per-group become passwords in Ansible Vault — no more `-K` |
| `chronyc sources`: `^? 10.2.0.70` on the Ubuntu hosts although it answers (Reach 377) | NTS pools shipped by Ubuntu + `authselectmode mix`: the unauthenticated DC is in state **T** (`chronyc selectdata`) | remove `sources.d/ubuntu-ntp-pools.sources` (in `chrony.yml`) |
| PROXY01 `NTPSynchronized=no` | the DMZ could not reach any time server | OPNsense rule "DMZ vers NTP" (UDP 123 → SRV-AD) |
| `run-once[task]` reported by ansible-lint | `run_once` behaves differently under the `free` strategy | `strategy: linear` in the play + `# noqa: run-once[task]` |

More problems met during v1.2 (Wazuh upgrade, indexer heap) are in [`troubleshooting.md`](../troubleshooting.md).

## Screenshots

[Automation — v1.2](../docs/screenshots/README.md#automation--v12) in the screenshot gallery.
