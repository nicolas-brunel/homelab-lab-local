# Part 6 — Automation

Version 1.2 adds a control node and manages the Linux servers with Ansible instead of by hand.

# 20. AUTO01 — Ansible control node

AUTO01 is a small Ubuntu server on the ADMINISTRATION network. From it, one command updates every Linux server, upgrades the Wazuh agents and enforces the SSH policy. The project itself is in [`ansible/`](../../ansible/README.md) at the root of the repository.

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

---

← [19. Improvement ideas](19-improvement-ideas.md) · [Contents](README.md) · [Appendix A — Complete Cisco configurations](appendix-a-cisco-configs.md) →
