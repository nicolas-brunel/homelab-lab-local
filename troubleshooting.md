# Troubleshooting log

Real problems met while building this lab (56 entries), with the cause found and the fix applied. Most of them are classic issues that also happen in production environments.

| Symptom | Cause | Fix |
|---|---|---|
| Host PC cannot reach 10.2.0.70; reply from 212.x.x.x “destination network unreachable” | no route to the lab: traffic leaves through the home box | route -p add 10.2.0.0 mask 255.255.255.128 10.2.0.97 |
| Nothing answers in the lab after rebooting the laptop | VMs off (OPNsense / SRV-AD not started) | start order OPNsense → SRV-AD → others; wait |
| OPNsense WAN has no IP after install | WAN assigned to the host-only card | reassign interfaces using the MAC table |
| Disk added to a VM invisible (Proxmox, orange) | pending hot-plug change | full shutdown/start from the hypervisor |
| D: unavailable on FS01 | CD-ROM holds D: | move the CD-ROM to E: |
| “Interface inconnue”, NETLOGON 5774, GroupPolicy 1054 after changing the DC's IP | AD/DNS still bound to the old IP | ipconfig /registerdns, restart netlogon, delete old A records, reboot the DC |
| DHCP event 1041; firewall profile “Privé” on the DC | the DC took its IP by DHCP | static IP before promotion |
| FS01 does not answer ping/SMB (Server 2025) | File and Printer Sharing rules disabled | Enable-NetFirewallRule -Group "@FirewallAPI.dll,-28502" |
| Local account refused after domain join | logon screen targets the domain | use .\Administrateur |
| Administrateur gets “accès refusé” on shares | by design (DL groups only) | use \\FS01\D$ or work locally |
| gpupdate hangs; wallpaper not applied | Group Policy client stuck | check DC/SYSVOL/time, then restart the client |
| Alias rejects 1514 / 67 | alias type left on Host(s) | choose Port(s) first |
| GLPI login refused for a business user in the evening | AD logon hours apply to LDAP | test in hours or use Informatique accounts |
| GLPI LDAP “Bad search filter (-7)” | matching-rule filter rejected / spaces in DN | (&(objectClass=user)(objectCategory=person)), DN without spaces |
| GLPI does not load right after boot | Apache/MariaDB still starting | wait one minute |
| lnx01.lab.local unknown from the host PC | host uses the home box as DNS | use IPs from the host |
| Scheduled backup on the DC refuses nas01\SVC-Backup | a DC has no local accounts | domain account LAB\SVC-Backup with the same name and password as on the NAS |
| Share login refused | Linux user names are case-sensitive | type SVC-Backup exactly |
| FS01 backup stuck at 0 KB, VM laggy | system state / VSS stuck | wbadmin stop job, reboot, back up D: only |
| Backup files dated wrong on the NAS | NAS clock 12 h off | OMV NTP → 10.2.0.70, Europe/Paris |
| chrony marks SRV-AD “^?” | DC on its own CMOS clock | w32tm manualpeerlist pool.ntp.org /reliable:yes |
| systemd-timesyncd not found (Ubuntu 26.04) | chrony is the time service | /etc/chrony/sources.d/lab.sources |
| Ubuntu mirror test fails | router/DC not started or IP not saved | start OPNsense + SRV-AD, check static config |
| Wazuh indexer slow / crashing | heap left at 1 GB | jvm.options -Xms/-Xmx = half the RAM |
| No OPNsense alerts in Wazuh | 87701 is no_log; block rules not logging | Log ✓ on block rules; look for 87702 |
| OPNsense logs flooded by devd cd0 | empty virtual CD drive | remove the CD drive from the VM |
| wazuh-logtest: “No decoder matched” | pasted line starts with spaces | paste the raw line starting with the date |
| Agent “disconnected” | VM off, or agent stopped | start the VM / service; investigate if running |
| PROXY01 → SIEM01 blocked | SIEM01 off, or Apply not clicked | start SIEM01, apply the rules |
| RAM at 97 % with all VMs | VMs reserve memory; iGPU reserved 4 GB | run by scenario; UMA buffer 1G in BIOS |


## Found during the verification run (October 2026)

Five more problems found while re-testing every feature to take the [screenshots](docs/screenshots/README.md). Each one was diagnosed, fixed and re-tested.

| Symptom | Cause | Fix |
|---|---|---|
| New user's first logon: black wallpaper, command prompt not blocked, drives missing | *Fast Logon Optimization*: at first logon Windows opens the session without waiting for the network and applies user GPOs in the background | log off/on (sometimes twice); in production, computer GPO "Toujours attendre le réseau lors du démarrage et de l'ouverture de session" |
| Direction user gets P: and D: but not F:, V:, T: | item-level targeting with two groups: the second condition was joined with **AND** (default) → "member of both groups", which matches nobody | Targeting → select the second condition → Item options → **OR**; gpupdate /force + log off/on |
| `dcdiag` fails DFSREvent / SystemLog; DHCP events 1035, 1036, 1059 after each DC boot | on a single-DC lab the DHCP service starts before AD DS is ready; the DHCP local security groups were missing | `netsh dhcp add securitygroups`, restart DHCP, `sc config dhcpserver start= delayed-auto`; verified clean at the next boot (only 1044 "authorized") |
| Scheduled and one-time backups fail: "cannot read the backup destination"; ping, port 445 and `net use` with the same account all work | the credentials stored in the backup schedule were outdated | `net use * /delete`, then Backup Schedule → Modify → re-enter LAB\SVC-Backup at the destination step; backup succeeded |
| Backup progress window stuck at "0 KB transferred" for 30 minutes | the progress dialog does not refresh; the backup had actually finished | check the main wbadmin page (F5) before cancelling; if it is really stuck, see the VSS entry above |

## Found while adding the PKI (v1.1, October 2026)

Seven more problems met while adding the internal certificate authority (chapter 14 of the guide).

| Symptom | Cause | Fix |
|---|---|---|
| CA created as **standalone**; no "Modèles de certificats" folder in certsrv; `certutil -cainfo type` → 3 | AD CS configured while logged on with the **local** administrator: "AC d'entreprise" was greyed out | `Uninstall-AdcsCertificationAuthority`, log on as **LAB\Administrateur** (Enterprise Admins), reconfigure as Enterprise root CA |
| Delta CRL `LAB-ROOT-CA+.crl` not downloadable over HTTP | IIS request filtering blocks the **+** in URLs | `appcmd set config "Default Web Site/CertEnroll" -section:system.webServer/security/requestFiltering -allowDoubleEscaping:true` |
| Certificate template name cannot be changed | **Appliquer** clicked before typing the name: once saved, a template name is locked | delete the copy, duplicate again, set **Compatibility first**, type the name, then OK |
| PROXY01 cannot `wget` the root certificate from CA01 | by design: the DMZ is not allowed to reach the lab (isolation verified) | copy the public root certificate by hand, `update-ca-certificates` |
| OPNsense: entry with empty Issuer, then "Invalid X509 certificate" on import | wrong method (self-signed) at creation, then the **.csr** pasted instead of the signed **.cer** | recreate with "Create a Certificate Signing Request"; paste the block `BEGIN CERTIFICATE` (no "REQUEST") |
| `chown`/`chmod ... lab-dashboard*.pem`: "No such file or directory" | the `*` is expanded by the user's shell **before** sudo, and the user cannot list the protected certs folder | use full file names |
| CA events (4880, 4887...) absent from Wazuh although the agent is active | CA auditing is **off by default**, and no built-in Wazuh rule raises AD CS events | CA Audit tab + `auditpol` (Certification Services), custom rules 100200–100203 in `local_rules.xml` |

## Found while adding automation (v1.2, December 2026)

Seven more problems met while adding the Ansible control node, upgrading Wazuh and moving the VMs to a second disk (chapter 20 of the guide, [`ansible/`](ansible/README.md)).

| Symptom | Cause | Fix |
|---|---|---|
| Ansible: `Timeout (12s) waiting for privilege escalation prompt` on SIEM01 and AUTO01 only | Ubuntu 26.04 ships **sudo-rs**; its prompt `[sudo: authenticate] Password:` is not the one Ansible waits for (the Debian servers were fine) | `sudo update-alternatives --config sudo` → `/usr/bin/sudo.ws` on the Ubuntu hosts |
| `ansible-playbook -K`: "Incorrect sudo password" on some hosts | `-K` sends **one** password to every host; AUTO01 (lnxadmin) and the servers (nicolas, tech1) have different ones | per-group `ansible_become_password` from **Ansible Vault** (`group_vars/<group>/vault.yml`); `-K` no longer needed |
| Wazuh dashboard "server is not ready yet" after a reboot; indexer fails with `Values less than -1 bytes are not supported` | SIEM01 RAM reduced from 8 to 4 GB with the indexer heap still at `-Xmx4g`: heap = all the RAM, the KNN circuit breaker gets a negative size | heap at half the RAM: `-Xms2g` / `-Xmx2g` in `/etc/wazuh-indexer/jvm.options`; cluster green |
| `apt` shows no candidate for the Wazuh upgrade | the Wazuh repository is **disabled on purpose** after install (and the packages are held) so routine updates never upgrade the SIEM | enable the repo and unhold for the upgrade, then disable and hold again |
| `curl -u admin https://127.0.0.1:9200/...`: `Unauthorized` | the Linux password was typed instead of the **Wazuh web admin** password; another time several commands were pasted at once and the next line was consumed as the password | web admin password from the password manager; paste one command at a time |
| CLT01 loops on "Préparation de la réparation automatique" | the host PC froze while the VM was running; Windows was damaged by the hard stop | revert to the last snapshot (taken before the session) |
| PowerShell output stops; window title starts with "Sélection" | QuickEdit mode: a click in the window started a selection and paused the console | Esc or Enter to resume; use Windows Terminal |

## Found while building the Linux baseline (v1.3, December 2026)

Three problems found while enforcing the time source and host firewalls with Ansible (chapter 20.10 of the guide). None of them caused a visible outage — which is exactly why they had gone unnoticed.

| Symptom | Cause | Fix |
|---|---|---|
| SIEM01 and AUTO01: `chronyc sources` → `^? 10.2.0.70` although SRV-AD answers (Reach 377); the selected source is an internet server | Ubuntu 26.04 ships NTS-authenticated pools (`sources.d/ubuntu-ntp-pools.sources`); with chrony's default `authselectmode mix` they get *trust/require* and the unauthenticated DC stays in state **T** (`chronyc -n selectdata`). Windows has no NTS. SIEM01 had been like this since its install | remove the pools file on domain members (`chrony.yml`): SRV-AD → `^*` on every Linux server |
| PROXY01 `NTPSynchronized=no` | the DMZ rules allowed DNS to the DC and web to the internet, but no NTP at all | OPNsense rule "DMZ vers NTP" (UDP 123 → SRV_AD, logged) **above** "Bloque DMZ vers le lab"; track B: `permit udp host 10.2.0.114 host 10.2.0.70 eq ntp` before the deny |
| AUTO01 timestamps one hour behind the other servers | time zone left on `Etc/UTC` by the installer | `community.general.timezone` in `chrony.yml`: Europe/Paris everywhere |

## Found while finishing the automation (v1.4, December 2026)

Four problems met while upgrading the last Wazuh agents — three of them caused by the host laptop freezing with too many VMs running.

| Symptom | Cause | Fix |
|---|---|---|
| `agent_upgrade -a 001,005,007` → "Error 1701 - Agent does not exist" | the option takes IDs **separated by spaces**; the comma list was read as one agent ID | `agent_upgrade -a 001 005 007`; an inactive agent is refused with error 1707 |
| Wazuh dashboard "[API connection] No API available"; `agent_upgrade -l` → "Could not connect to wdb socket: Connection refused" while `wazuh-control status` shows wazuh-db **running** | after a host freeze, `queue/db/000.db` (the manager's own agent database: its FIM, rootcheck, inventory) was corrupted — the log showed `SQLite: database disk image is malformed` only after a restart; wazuh-db had started but never served its socket | stop wazuh-manager, move `000.db*` to `/root/wazuh-db-corrupt/`, start: wazuh-db recreates it and the next scans refill it. Indexer checked `green` afterwards |
| NAS01 stops at boot in `(initramfs)`: "UNEXPECTED INCONSISTENCY; RUN fsck MANUALLY", "directory corrupted" | the root filesystem was being written when the host froze | `fsck -y /dev/sda1` until "clean" (the emergency console is in QWERTY: `/` is on the `!` key). It booted, but `dpkg -V` then listed `/etc/default`, `/etc/udev`, `/etc/dbus-1`… as **missing** (moved to `lost+found`) → snapshot revert instead of a partial repair. RAID 1 data disks were intact (`[UU]`) |
| The host laptop freezes; a forced power-off is needed | 7 VMs running (≈18–23 GB of VM RAM on 30.8 GB usable) plus Windows and the browser | at most ≈5 VMs at once; upgrade or test in rounds; after a freeze, check every VM that was running (chapter 18 of the guide) |

## Method used

1. Reproduce the problem and note the exact error message or event ID.
2. Check from the bottom up: link and VLAN, IP and route, DNS, firewall rule, service, application.
3. Change one thing at a time and test again.
4. Write down symptom, cause and fix here, so the next occurrence takes minutes.
