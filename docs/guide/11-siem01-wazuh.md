# 11. SIEM01 — Wazuh

## 11.1 VM and Ubuntu installation

| Field | Value |
|---|---|
| VM | 03 - SIEM01 · Ubuntu 64-bit · 4 vCPU · 4–8 GB · 60 GB · VMnet1 (admin network) |
| Creation | "J'installerai le système d'exploitation plus tard" (avoids VMware Easy Install) |
| ISO | Ubuntu Server 26.04 (live-server) |
| Network | ens33 → Edit IPv4 → Manual: subnet 10.2.0.96/28 · address 10.2.0.102 · gateway 10.2.0.97 · name servers 10.2.0.70 · search lab.local |
| Storage | entire disk, LVM — then ubuntu-lv → Edit → Size = max (by default only half is used) |
| Profile / extras | server name siem01 · user nicolas · skip Ubuntu Pro · ✓ Install OpenSSH server · no snaps |

> 📝 **Note** — Wazuh's documentation lists Ubuntu up to 24.04; on 26.04 the installer prints a "not in the list of recommended systems" warning and installs fine (Wazuh 4.14.9 at install, upgraded to 4.14.11 in v1.2 — [chapter 16.8](16-operating-procedures.md#168-upgrade-wazuh-central-components)). Check support before choosing an OS for a server product.

> ⚠️ **Watch out** — If the mirror test fails with "Temporary failure resolving", check that OPNsense and SRV-AD are running and that the IP settings were saved (card shows "static 10.2.0.102/28").

1. On SRV-AD: A record `siem01` → 10.2.0.102 with PTR.
2. `sudo apt update && sudo apt full-upgrade -y` · `sudo timedatectl set-timezone Europe/Paris`.
3. Time from the DC — Ubuntu 26.04 uses chrony (not systemd-timesyncd):

```bash
echo "server 10.2.0.70 iburst prefer" | sudo tee /etc/chrony/sources.d/lab.sources
sudo rm /etc/chrony/sources.d/ubuntu-ntp-pools.sources   # see the warning below
sudo systemctl restart chrony
chronyc sources          # ^* 10.2.0.70
```

> ⚠️ **Watch out** — Without removing Ubuntu's NTS pools, `chronyc sources` shows `^? 10.2.0.70`: chrony prefers authenticated (NTS) sources and never selects the domain controller. Found in v1.3; since then `chrony.yml` (Ansible, [chapter 20.10](20-auto01-ansible.md#2010-linux-baseline-time-and-host-firewall-v13)) applies this on every Linux server.

## 11.2 Install Wazuh (all-in-one)

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

10–20 minutes. At the end it prints `User: admin / Password: …` — store it immediately. To read it again:

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt | grep -A1 "'admin'"
```

## 11.3 Post-install fixes

1. **Indexer memory**: the script sets 1 GB. Edit `/etc/wazuh-indexer/jvm.options`, change the real lines at the bottom (not the `##` examples) to half the VM RAM: `-Xms2g` / `-Xmx2g` for 4 GB (the current size), `4g` for 8 GB, then `sudo systemctl restart wazuh-indexer`.

> ⚠️ **Watch out** — The heap must never be larger than half the RAM. After SIEM01 was reduced from 8 to 4 GB with `-Xmx4g` still set, the indexer stopped at boot with *Values less than -1 bytes are not supported* and the dashboard stayed on "Wazuh dashboard server is not ready yet". Change the RAM and the heap together.
2. **Keep the install archive** (passwords, root CA and all private keys): copy `wazuh-install-files.tar` to your home, `scp` it to the host, put it in `\\nas01\Sauvegardes\SIEM01`, delete the host copy. Re-running `-a` deletes it.
3. **Freeze the version** (agents must never be newer than the manager):

```bash
sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list
sudo apt update
sudo apt-mark hold wazuh-manager wazuh-indexer wazuh-dashboard filebeat
```

Since v1.2, `update.yml` (Ansible, [chapter 20](20-auto01-ansible.md)) re-applies the hold at every run. Upgrades are done on purpose, in order: [chapter 16.8](16-operating-procedures.md#168-upgrade-wazuh-central-components).

Dashboard: https://10.2.0.102 → `admin`. Changing the admin password must be done with `/usr/share/wazuh-indexer/plugins/opensearch-security/tools/wazuh-passwords-tool.sh -u admin -p '…'` (never only in the GUI: Filebeat uses the same account).

## 11.4 Agents

**☰ → Agents management → Summary → Deploy new agent**: package, server 10.2.0.102, agent name, group default → copy the generated command (it uses the server's version).

| Agent | Package | Start | Network prerequisite |
|---|---|---|---|
| SRV-AD, FS01 | Windows MSI | `NET START Wazuh` | SERVEURS → any (existing) |
| CLT01 | Windows MSI | `NET START Wazuh` | rule UTILISATEURS → SIEM01:WAZUH_PORTS |
| LNX01, PROXY01 | Linux DEB amd64 | `systemctl daemon-reload; enable --now wazuh-agent` | PROXY01: rule DMZ → SIEM01 |
| NAS01 | Linux DEB amd64 (run as root, remove "sudo") | idem | SSH or console temporarily |

```bash
# example of generated Linux command
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.11-1_amd64.deb && \
  sudo WAZUH_MANAGER='10.2.0.102' WAZUH_AGENT_NAME='LNX01' dpkg -i ./wazuh-agent_4.14.11-1_amd64.deb
```

> 📝 **Note** — Since v1.2, the Linux agents are installed and upgraded with Ansible from AUTO01 (`wazuh-agents.yml`, `wazuh-agent-install.yml` — [chapter 20.7](20-auto01-ansible.md#207-playbooks)). The commands above remain the method for a first install; since v1.4 the Windows and NAS01 agents are upgraded from the manager with `agent_upgrade` ([chapter 20.11](20-auto01-ansible.md#2011-attack-surface-ci-and-agent-versions-v14)).

> ✅ **Check** — Agents list: every agent active, version equal to or older than the manager (never newer). "Disconnected" = VM off (or agent stopped — a real warning sign on a running machine).

![Wazuh agents](../screenshots/22-wazuh-agents.png)

## 11.5 OPNsense logs by syslog

In `/var/ossec/etc/ossec.conf` (backup first: `sudo cp ossec.conf ossec.conf.bak`) add a second `remote` block just after the agents' block:

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>10.2.0.97</allowed-ips>
  <local_ip>10.2.0.102</local_ip>
</remote>
```

```bash
sudo systemctl restart wazuh-manager
sudo ss -ulnp | grep 514                      # 10.2.0.102:514 wazuh-remoted
sudo tcpdump -ni any udp port 514 -c 5        # packets from 10.2.0.97
```

Track A: OPNsense remote syslog ([2A.8](02-track-a-vmware-opnsense.md#2a8-remote-syslog-and-configuration-backup)) and Log ✓ on block rules ([2A.5](02-track-a-vmware-opnsense.md#2a5-firewall-rules)). Track B: `logging host` on the router and switch ([9B.2](02-track-b-cisco.md#9b2-syslog-to-siem01)) — add 10.2.0.98 to `allowed-ips`.

> 💡 **Why** — Rule 87701 ("pfSense firewall drop event") has `<options>no_log</options>`: single blocks are counted but never stored. Rule 87702 (level 10, MITRE T1110) fires when the same source is blocked 18 times in 45 s, then stays silent 240 s. OPNsense uses the pfSense log format, so Wazuh's built-in pf decoder works.

## 11.6 Detection tests

| Test | Action | Expected in Threat Hunting → Events |
|---|---|---|
| Account lockout | on FS01: `runas /user:LAB\test.recette cmd` with a wrong password 5× → 6th gives error 1909 | rule 60115 "User account locked out", level 9, agent SRV-AD; filter `data.win.system.eventID: 4740` |
| Scan / repeated blocks | on CLT01: `ping -t -w 200 10.2.0.97` for 1 min | rule 87702, level 10, agent siem01, srcip 10.2.0.10 |
| DMZ server moving laterally | on PROXY01: 25 × `timeout 1 bash -c '</dev/tcp/10.2.0.70/445'` | rule 87702 with srcip 10.2.0.114 |
| Noise filter | search `rule.level >= 7` | only significant alerts |

> 📝 **Note** — Unlock afterwards: `Unlock-ADAccount test.recette` (or **Compte → Déverrouiller**). The unlock box only appears in the account tab while the account is locked.

![Lockout detected](../screenshots/23-wazuh-lockout.png)

![Repeated blocks, rule 87702](../screenshots/24-wazuh-scan.png)

## 11.7 Diagnostic toolbox

| Tool | Use |
|---|---|
| `<logall>yes</logall>` in ossec.conf | stores every received event in `/var/ossec/logs/archives/archives.log` — diagnostics only, switch back to `no` (fills the disk) |
| `sudo /var/ossec/bin/wazuh-logtest` | paste one log line (no leading spaces) → shows pre-decoding, decoder, rule, "Alert to be generated" |
| `grep 8770 /var/ossec/logs/alerts/alerts.json` | were alerts really created? |
| `/var/ossec/logs/ossec.log` | manager errors (remoted, allowed IPs…) |

---

← [10. Backups and restore test](10-backups-restore.md) · [Contents](README.md) · [12. DMZ — publishing GLPI over HTTPS](12-dmz-https.md) →
