# Ansible — lab.local automation (v1.2)

Ansible project that manages the Linux servers of the `lab.local` lab from a dedicated control node, **AUTO01** (Ubuntu Server 26.04, ADMINISTRATION network, 10.2.0.103). Step-by-step build: [chapter 20 of the guide](../docs/guide/20-auto01-ansible.md).

![ansible-lint](https://img.shields.io/badge/ansible--lint-production-brightgreen)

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

## Usage (on AUTO01)

```bash
cd ~/ansible-lab
ansible linux -m ping                                  # connectivity (4 × pong)
ansible-playbook ssh-hardening.yml --check --diff      # dry run: what would change
ansible-playbook update.yml                            # sudo passwords come from Vault
ansible linux -b -m ansible.builtin.reboot -l lnx01.lab.local   # reboot one server and wait for it
ansible-lint                                           # quality gate
```

## Design choices

- **Dedicated control node on the admin network.** SSH to the servers is only allowed from ADMINISTRATION, so the tool lives there. Not on LNX01 (production GLPI server) and not on Kali (an attacker machine must not hold admin keys).
- **Secrets in Ansible Vault** (AES-256): one become password per group in `group_vars/<group>/vault.yml`, mapped in `vars.yml` (`ansible_become_password: "{{ vault_become_password }}"`). The vault files and the vault key (`~/.vault_pass`, mode 600, outside the project) are **not in this repository** (`.gitignore`); the key is stored in the password manager.
- **Wazuh packages are held** (`dpkg` hold). Routine updates never upgrade the SIEM by accident: central components are upgraded by hand in the documented order, agents with `wazuh-agents.yml`.
- **Download once, then copy.** The agent package is fetched by AUTO01 (`delegate_to: localhost` + `run_once`) and pushed over SSH: one download for every server, and the servers never need to reach the vendor's repository. This also suits restricted hosts such as the DMZ, which only has outbound web access.
- **Safe SSH changes.** The admin PC and AUTO01 keys are authorised before passwords are disabled; `validate: sshd -t` refuses a broken file before it is written; sshd is *reloaded*, so open sessions survive. `--check --diff` is run first.
- **Idempotent.** A second run reports `changed=0`.
- **Quality gate.** `ansible-lint` passes with the `production` profile. `run_once` is used in linear plays only (`strategy: linear` + documented `noqa`).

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
| `run-once[task]` reported by ansible-lint | `run_once` behaves differently under the `free` strategy | `strategy: linear` in the play + `# noqa: run-once[task]` |

More problems met during v1.2 (Wazuh upgrade, indexer heap) are in [`troubleshooting.md`](../troubleshooting.md).

## Screenshots

[Automation — v1.2](../docs/screenshots/README.md#automation--v12) in the screenshot gallery.
