# Part 6 — Automation

Version 1.2 adds a control node and manages the Linux servers with Ansible instead of by hand. Version 1.3 completes their common baseline: time from the domain controller and a host firewall. Version 1.4 removes unneeded listening services, adds CI on GitHub and brings every Wazuh agent to the manager's version.

# 20. AUTO01 — Ansible control node

AUTO01 is a small Ubuntu server on the ADMINISTRATION network. From it, one command updates every Linux server, upgrades the Wazuh agents and enforces the SSH, time and host-firewall policies. The project itself is in [`ansible/`](../../ansible/README.md) at the root of the repository.

## 20.1 Design

| Choice | Reason |
|---|---|
| A dedicated VM | one server, one role — the tool that holds the admin keys is not a production server |
| On the ADMINISTRATION network (10.2.0.103) | SSH to the servers is only allowed from ADMINISTRATION: existing rules apply unchanged |
| Not on LNX01 | Ansible and its Python packages must not be able to break GLPI |
| Not on Kali | an attacker machine must never hold keys that open every server |
| Ubuntu Server LTS, no GUI | stable base (Kali is rolling) and what control nodes run in companies |
| Linux targets first | Windows (WinRM) is a later step ([chapter 19](19-improvement-ideas.md)) |

## 20.2 VM and Ubuntu installation

| Field | Value |
|---|---|
| VM | 10 - AUTO01 · Ubuntu 64-bit · 2 vCPU · 2 GB · 25 GB (single file) · VMnet1 (admin network) · folder `D:\VMs\AUTO01` · library 05-Administration |
| Creation | "J'installerai le système d'exploitation plus tard"; remove the sound card and the USB controller |
| ISO | Ubuntu Server 26.04 (live-server) |
| Network | ens32 → Edit IPv4 → Manual: subnet 10.2.0.96/28 · address 10.2.0.103 · gateway 10.2.0.97 · name servers 10.2.0.70 · search lab.local |
| Storage | entire disk, **without** LVM (the whole disk is used at once) |
| Profile / extras | server name auto01 · user lnxadmin · skip Ubuntu Pro · ✓ Install OpenSSH server · no snaps |

> ⚠️ **Watch out** — "autoconfiguration failed" on the network screen is normal: there is no DHCP on ADMINISTRATION. Do not click "Continue without network". The mirror test also needs OPNsense and SRV-AD running (gateway and DNS).

1. On SRV-AD: A record `auto01` → 10.2.0.103 with PTR.
2. Work over SSH from the host PC (copy-paste works, the VMware console of a server without GUI does not): `ssh lnxadmin@10.2.0.103`.
3. `sudo apt update && sudo apt full-upgrade -y`, reboot.

> ✅ **Check** — `ip -br a` shows 10.2.0.103/28 on ens32; `ping -c 3 srv-ad.lab.local` answers. A ping to the Internet may stay unanswered (many sites drop ICMP): `apt update` is the real test.

## 20.3 Ansible, Git and the sudo-rs trap

```bash
sudo apt install -y ansible git ansible-lint
ansible --version                      # ansible [core 2.20.x]
sudo update-alternatives --config sudo # choose /usr/bin/sudo.ws
```

Do the same `update-alternatives` on **SIEM01** (the other Ubuntu 26.04 host). The Debian servers already use the classic sudo.

> 💡 **Why** — Ubuntu 26.04 ships **sudo-rs**, a rewrite of sudo whose password prompt is `[sudo: authenticate] Password:`. Ansible waits for the classic prompt and stops with *Timeout (12s) waiting for privilege escalation prompt*. Both sudo implementations are installed; `update-alternatives` selects the classic one.

## 20.4 SSH keys

```bash
ssh-keygen -t ed25519 -C "ansible@auto01"     # empty passphrase: Ansible runs unattended
ssh-copy-id nicolas@siem01.lab.local
ssh-copy-id nicolas@proxy01.lab.local
```

LNX01 refuses passwords (chapter 8), so `ssh-copy-id` cannot log in. Add AUTO01's key through the access that already works — the host PC's key:

```bash
cat ~/.ssh/id_ed25519.pub                     # on AUTO01: copy the line
ssh tech1@10.2.0.72                           # from the host PC
echo "ssh-ed25519 AAAA… ansible@auto01" >> ~/.ssh/authorized_keys
```

> ⚠️ **Watch out** — Two `>` (append). A single `>` replaces the file and removes the host PC's access.

> ✅ **Check** — From AUTO01, `ssh nicolas@siem01.lab.local`, `ssh nicolas@proxy01.lab.local` and `ssh tech1@lnx01.lab.local` open without a password.

## 20.5 Project, inventory and configuration

```text
~/ansible-lab/
 ├─ ansible.cfg            inventory, interpreter, vault key
 ├─ inventory.ini          groups servers / admin / linux
 ├─ group_vars/<group>/    vars.yml (in Git) · vault.yml (encrypted, never in Git)
 ├─ files/                 public keys, sshd drop-in
 ├─ *.yml                  playbooks
 ├─ .ansible-lint          profile production
 └─ .gitignore             *.retry · vault*.yml · .vault_pass*
```

`inventory.ini`:

```ini
[servers]
siem01.lab.local ansible_user=nicolas
proxy01.lab.local ansible_user=nicolas
lnx01.lab.local ansible_user=tech1

[admin]
auto01.lab.local ansible_connection=local

[linux:children]
servers
admin
```

`ansible.cfg`:

```ini
[defaults]
inventory = inventory.ini
interpreter_python = auto_silent
vault_password_file = ~/.vault_pass
```

Put the project under Git from the first file (`git init`, one commit per feature). Identity: `git config --global user.email "<user>@users.noreply.github.com"` keeps the personal address out of the history.

> ✅ **Check** — `ansible linux -m ping` → four `"ping": "pong"` (siem01 and auto01 with Python 3.14, the Debian servers with Python 3.13).

![Ansible ping](../screenshots/ansible-ping.png)

## 20.6 Secrets: Ansible Vault

```bash
openssl rand -base64 32 > ~/.vault_pass && chmod 600 ~/.vault_pass   # store it in the password manager too
mkdir -p group_vars/servers group_vars/admin
EDITOR=nano ansible-vault create group_vars/servers/vault.yml        # vault_become_password: "<sudo password of nicolas/tech1>"
EDITOR=nano ansible-vault create group_vars/admin/vault.yml          # vault_become_password: "<sudo password of lnxadmin>"
echo 'ansible_become_password: "{{ vault_become_password }}"' > group_vars/servers/vars.yml
echo 'ansible_become_password: "{{ vault_become_password }}"' > group_vars/admin/vars.yml
```

Both are **Linux** sudo passwords — none of them is the Wazuh web password.

> 💡 **Why** — `-K` asks for one password and sends it to every host; AUTO01 (lnxadmin) and the servers (nicolas, tech1) do not share it. With one encrypted vault per group, Ansible picks the right password on its own. `vars.yml` stays readable and says where the value comes from; only `vault.yml` holds the secret.

> ✅ **Check** — `cat group_vars/servers/vault.yml` starts with `$ANSIBLE_VAULT;1.1;AES256`. `ansible linux -b -m command -a whoami` → four `root`, no password asked. `git status` never lists a `vault.yml`.

![Encrypted vault](../screenshots/ansible-vault-aes256.png)

## 20.7 Playbooks

| Playbook | Targets | Key points |
|---|---|---|
| [`update.yml`](../../ansible/update.yml) | `linux` | `package_facts` + `dpkg_selections: hold` on the Wazuh packages present on each host (`when: item in ansible_facts.packages`), `apt: upgrade=dist`, reports `/var/run/reboot-required` |
| [`wazuh-agents.yml`](../../ansible/wazuh-agents.yml) | `linux` | version in `vars`; download once on AUTO01 (`delegate_to: localhost`, `run_once`); `block` runs only where the agent exists and is older (`version(…, '<')`): copy → unhold → install → hold; handler restarts the agent |
| [`wazuh-agent-install.yml`](../../ansible/wazuh-agent-install.yml) | `admin` | `environment: WAZUH_MANAGER=10.2.0.102`, `WAZUH_AGENT_NAME` from `inventory_hostname_short \| upper`; hold; `systemd: enabled, started` |
| [`ssh-hardening.yml`](../../ansible/ssh-hardening.yml) | `servers` | `authorized_key` for the admin PC and AUTO01 **first**, then `copy` of [`sshd-hardening.conf`](../../ansible/files/sshd-hardening.conf) with `validate: /usr/sbin/sshd -t -f %s`; handler *reloads* ssh |
| [`chrony.yml`](../../ansible/chrony.yml) (v1.3) | `linux` | time zone, SRV-AD as time source, Ubuntu NTS pools removed — [20.10](#2010-linux-baseline-time-and-host-firewall-v13) |
| [`reduce-surface.yml`](../../ansible/reduce-surface.yml) (v1.4) | lnx01, siem01 | avahi and cups masked on LNX01, Wazuh API bound to 127.0.0.1 — [20.11](#2011-attack-surface-ci-and-agent-versions-v14) |
| [`ufw.yml`](../../ansible/ufw.yml) (v1.3) | `linux` | rules read from `host_vars/<host>.yml`, too-broad rules deleted, deny incoming by default — [20.10](#2010-linux-baseline-time-and-host-firewall-v13) |

Run each new playbook with `--check --diff` first, then for real:

```bash
ansible-playbook ssh-hardening.yml --check --diff
ansible-playbook ssh-hardening.yml
```

> ⚠️ **Watch out** — SSH hardening can lock you out. Keep the key of the machine you connect from in the list **before** disabling passwords, and keep the VMware console as the last resort (console logins still accept the password).

> 💡 **Why** — Idempotence: a playbook describes a state, not a series of actions. The second run of `update.yml` reports `changed=0` because there is nothing left to do.

![Second run, nothing to change](../screenshots/ansible-update-recap.png)

![Agents already at the target version](../screenshots/ansible-wazuh-agents-idempotent.png)

> ✅ **Check** — From the host PC: `ssh nicolas@10.2.0.114` opens with the key; `ssh -o PubkeyAuthentication=no nicolas@10.2.0.114` → `Permission denied (publickey)`. Same on 10.2.0.102. Run the test from the host PC, not from inside the server.

![Passwords refused](../screenshots/ansible-ssh-hardening-proof.png)

## 20.8 Quality and publication

1. `ansible-lint` → *Passed … Profile 'production' was required, and it passed.* The `DeprecationWarning` lines printed above it come from the tool's own libraries.
2. Commit after each feature; `git log --oneline` tells the story of the project.
3. Copy the project out of AUTO01 with `git archive --format=zip -o ~/ansible-lab.zip HEAD`: only tracked files are packed, so no vault file and no private key can leave by mistake.

![ansible-lint production profile](../screenshots/ansible-lint-passed.png)

![Git history](../screenshots/ansible-git-log.png)

## 20.9 Checks

Tests 33–38 of the [acceptance tests](15-acceptance-tests.md): ping of the four hosts, second run with `changed=0`, sudo through Vault, passwords refused on SIEM01 and PROXY01, Wazuh agents at the manager's version, `ansible-lint` passing.

![Wazuh agents after v1.2](../screenshots/wazuh-agents-v1.2.png)

## 20.10 Linux baseline: time and host firewall (v1.3)

Two more playbooks finish the common baseline of the Linux servers: the same time source everywhere, and a host firewall on every server.

### Time from the domain controller (`chrony.yml`)

State found before the playbook (`timedatectl`, `systemctl is-active chrony systemd-timesyncd`):

| Host | Time zone | Service | Synchronised |
|---|---|---|---|
| auto01 | **Etc/UTC** | chrony | yes (internet) |
| lnx01 | Europe/Paris | systemd-timesyncd | yes (internet) |
| proxy01 | Europe/Paris | systemd-timesyncd | **no** — the DMZ could not reach any time server |
| siem01 | Europe/Paris | chrony | yes — but not on SRV-AD (see below) |

1. OPNsense, **Firewall → Rules → DMZ**: Pass · UDP · DMZ network → SRV_AD · port NTP · log · `DMZ vers NTP`, placed **above** "Bloque DMZ vers le lab" ([2A.5](02-track-a-vmware-opnsense.md#2a5-firewall-rules)). Track B: `permit udp host 10.2.0.114 host 10.2.0.70 eq ntp` in ACL-DMZ ([8B.2](02-track-b-cisco.md#8b2-dmz-vlan-40)).
2. Playbook [`chrony.yml`](../../ansible/chrony.yml): installs chrony (apt removes systemd-timesyncd), sets Europe/Paris, writes `server 10.2.0.70 iburst prefer` in `/etc/chrony/sources.d/lab.sources`, removes `ubuntu-ntp-pools.sources`, handler restarts chrony.

![DMZ rule for NTP](../screenshots/opnsense-dmz-ntp.png)

> ⚠️ **Watch out** — On Ubuntu 26.04, `chronyc sources` showed `^? 10.2.0.70` although SRV-AD answered (Reach 377). `chronyc -n selectdata` gave the reason: Ubuntu ships NTS-authenticated pools (Auth **Y**), chrony's default `authselectmode mix` gives them *trust* and *require*, and the unauthenticated DC (Auth **N**) stays in state **T**, never selected. Windows has no NTS, so the pools file is removed on domain members: SRV-AD syncs to pool.ntp.org, every member syncs to SRV-AD — the standard AD time hierarchy. SIEM01 had been in this state since chapter 11 without anyone noticing.

![Why SRV-AD was not selected](../screenshots/chrony-selectdata-nts.png)

> ✅ **Check** — `ansible linux -m command -a "chronyc -n sources"` → `^* 10.2.0.70` on the four hosts (offset below 1 ms). On PROXY01 the internet pools stay `^?` with Reach 0: the DMZ only allows NTP to the DC. A second run of `chrony.yml` → `changed=0`.

![Every server on SRV-AD](../screenshots/chrony-sources.png)

### Host firewall (`ufw.yml` + `host_vars/`)

1. Inventory the listening ports first, rules second: `ansible linux -b -m command -a "ss -tulnH"`. Findings: the Wazuh API (55000) listened on every interface of SIEM01; LNX01 runs avahi and cups (left from a desktop-style install) and allowed port 80 from anywhere.
2. One rules file per host in [`host_vars/`](../../ansible/host_vars/), one playbook for all ([`ufw.yml`](../../ansible/ufw.yml)): allow rules (SSH first), deletion of rules that are too broad, default deny incoming / allow outgoing, then enable.

| Host | Allowed in | From |
|---|---|---|
| all | 22/tcp | ADMINISTRATION 10.2.0.96/28 (AUTO01 is inside it, so Ansible keeps access) |
| proxy01 | 443/tcp, 80/tcp | any (published by NAT; 80 only redirects) |
| lnx01 | 80/tcp | 10.2.0.0/24 (PROXY01 and users) |
| siem01 | 443/tcp · 1514–1515/tcp · 514/udp | ADMIN · 10.2.0.0/24 (agents of every zone) · 10.2.0.97 (OPNsense) |

3. `ansible-playbook ufw.yml --check --diff` on all hosts, then for real **one host at a time** with `-l`, testing after each: PROXY01 (GLPI over HTTPS from the host) → LNX01 (GLPI again) → SIEM01 (dashboard, agents active, no `UFW BLOCK` in `journalctl -k`) → AUTO01.

> ⚠️ **Watch out** — Allow SSH from the network you work from **before** enabling ufw, keep the VMware console of the server at hand, and never apply a firewall change to every host at once.

> ✅ **Check** — From the host PC: `Test-NetConnection 10.2.0.102 -Port 55000` → `TcpTestSucceeded : False` (with `PingSucceeded : True`: the server is up, ufw refuses the port); `-Port 443` → `True`. GLPI still loads at https://192.168.10.136. A second run of `ufw.yml` → `changed=0` on the four hosts.

![SIEM01 rules](../screenshots/ufw-siem01.png)

![Blocked and allowed](../screenshots/ufw-proof-55000.png)

![Second run](../screenshots/ufw-idempotent.png)

Tests 39–43 of the [acceptance tests](15-acceptance-tests.md) cover this section.

## 20.11 Attack surface, CI and agent versions (v1.4)

### Fewer listening services (`reduce-surface.yml`)

The port inventory of 20.10 showed two services that ufw blocks but that should not listen at all:

| Host | Found | Fix in [`reduce-surface.yml`](../../ansible/reduce-surface.yml) |
|---|---|---|
| LNX01 | avahi (mDNS, 5353/udp + random UDP ports) and cups (printing, 631) — left from a desktop-style install | `systemd_service`: stopped, disabled and **masked** — sockets first, otherwise socket activation restarts the service. Masking rather than `apt remove`: on Debian, removing cups can pull desktop packages with it; masking is clean and reversible |
| SIEM01 | Wazuh API on `0.0.0.0:55000` and `[::]:55000` | `lineinfile` on `/var/ossec/api/configuration/api.yaml`: the commented default `# host: ['0.0.0.0', '::']` becomes `host: ['127.0.0.1']` (`backup: true`), handler restarts wazuh-manager. The dashboard already uses `https://127.0.0.1:55000` |

> ✅ **Check** — `ansible lnx01.lab.local,siem01.lab.local -b -m command -a "ss -tulnH"`: LNX01 exposes only 22 and 80 (MariaDB 3306 and chrony 323 stay on 127.0.0.1); SIEM01 shows `127.0.0.1:55000`. Dashboard → **Dashboard management → Server APIs**: *Online*. Second run → `changed=0`.

![After reduce-surface.yml](../screenshots/reduce-surface-ss.png)

> 💡 **Why** — Defence in depth: ufw already blocked these ports; now nothing listens behind them, so a firewall mistake later exposes nothing.

### ansible-lint on GitHub (CI)

[`.github/workflows/ansible-lint.yml`](../../.github/workflows/ansible-lint.yml) runs `ansible-lint` (production profile, from `ansible/.ansible-lint`) on GitHub's servers at every push that touches `ansible/`:

1. `actions/checkout@v5`, `actions/setup-python@v6` (Node 24 — the v4/v5 versions raise a Node 20 deprecation warning);
2. `pip install ansible-core ansible-lint`, then `ansible-galaxy collection install -r ansible/requirements.yml` (community.general, ansible.posix);
3. a **dummy** `~/.vault_pass`: `ansible.cfg` points to it and Ansible stops if it is missing; it decrypts nothing, since no vault file is in the repository;
4. `ansible-lint` in `ansible/`.

The badge at the top of [`ansible/README.md`](../../ansible/README.md) shows the live result.

![CI runs](../screenshots/ci-ansible-lint-green.png)

### Every agent on the manager's version (`agent_upgrade`)

The Linux agents were upgraded with Ansible (20.7). The Windows agents and NAS01 (not in the Ansible inventory) are upgraded **from the manager**: it downloads the signed package (WPK) and pushes it to each agent over its existing connection.

```bash
sudo /var/ossec/bin/agent_upgrade -l              # outdated agents (read-only)
sudo /var/ossec/bin/agent_upgrade -a 001 005 007  # IDs separated by spaces
sudo /var/ossec/bin/agent_upgrade -l              # → "All agents are updated."
```

> ⚠️ **Watch out** — The agents must be **active** (error 1707 otherwise), and the IDs are separated by **spaces**: `-a 001,005,007` is read as one agent that does not exist (error 1701). On a 32 GB laptop, upgrade in rounds (SRV-AD + CA01 + NAS01, then FS01 + CLT01) instead of starting every VM at once — see [chapter 18](18-snapshot-backup-policy.md).

> ✅ **Check** — Endpoints: the 8 agents on **v4.14.11**, no red version dot; *Upgrade tasks: 5 Done*.

![All agents on 4.14.11](../screenshots/wazuh-agents-4.14.11-all.png)

Tests 44–46 of the [acceptance tests](15-acceptance-tests.md) cover this section.

---

← [19. Improvement ideas](19-improvement-ideas.md) · [Contents](README.md) · [Appendix A — Complete Cisco configurations](appendix-a-cisco-configs.md) →
