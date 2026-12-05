# 17. Known problems and fixes

Real issues met while building this lab — useful as diagnosis examples. The repository's [troubleshooting.md](../../troubleshooting.md) has the full write-ups.

| Symptom | Cause | Fix |
|---|---|---|
| Host PC cannot reach 10.2.0.70; reply from 212.x.x.x "destination network unreachable" | no route to the lab: traffic leaves through the home box | `route -p add 10.2.0.0 mask 255.255.255.128 10.2.0.97` |
| Nothing answers in the lab after rebooting the laptop | VMs off (OPNsense / SRV-AD not started) | start order OPNsense → SRV-AD → others; wait |
| OPNsense WAN has no IP after install | WAN assigned to the host-only card | reassign interfaces using the MAC table |
| Disk added to a VM invisible (Proxmox, orange) | pending hot-plug change | full shutdown/start from the hypervisor |
| D: unavailable on FS01 | CD-ROM holds D: | move the CD-ROM to E: |
| "Interface inconnue", NETLOGON 5774, GroupPolicy 1054 after changing the DC's IP | AD/DNS still bound to the old IP | `ipconfig /registerdns`, restart netlogon, delete old A records, reboot the DC |
| DHCP event 1041; firewall profile "Privé" on the DC | the DC took its IP by DHCP | static IP before promotion |
| FS01 does not answer ping/SMB (Server 2025) | File and Printer Sharing rules disabled | `Enable-NetFirewallRule -Group "@FirewallAPI.dll,-28502"` |
| Local account refused after domain join | logon screen targets the domain | use `.\Administrateur` |
| Administrateur gets "accès refusé" on shares | by design (DL groups only) | use `\\FS01\D$` or work locally |
| gpupdate hangs; wallpaper not applied | Group Policy client stuck | check DC/SYSVOL/time, then restart the client |
| Alias rejects 1514 / 67 | alias type left on Host(s) | choose Port(s) first |
| GLPI login refused for a business user in the evening | AD logon hours apply to LDAP | test in hours or use Informatique accounts |
| GLPI LDAP "Bad search filter (-7)" | matching-rule filter rejected / spaces in DN | `(&(objectClass=user)(objectCategory=person))`, DN without spaces |
| GLPI does not load right after boot | Apache/MariaDB still starting | wait one minute |
| lnx01.lab.local unknown from the host PC | host uses the home box as DNS | use IPs from the host |
| Scheduled backup on the DC refuses nas01\SVC-Backup | a DC has no local accounts | domain account `LAB\SVC-Backup` with the same name and password as on the NAS |
| Share login refused | Linux user names are case-sensitive | type `SVC-Backup` exactly |
| FS01 backup stuck at 0 KB, VM laggy | system state / VSS stuck | `wbadmin stop job`, reboot, back up D: only |
| Backup files dated wrong on the NAS | NAS clock 12 h off | OMV NTP → 10.2.0.70, Europe/Paris |
| chrony marks SRV-AD "^?" | DC on its own CMOS clock | `w32tm` manualpeerlist pool.ntp.org `/reliable:yes` |
| systemd-timesyncd not found (Ubuntu 26.04) | chrony is the time service | `/etc/chrony/sources.d/lab.sources` |
| Ubuntu mirror test fails | router/DC not started or IP not saved | start OPNsense + SRV-AD, check static config |
| Wazuh indexer slow / crashing | heap left at 1 GB | `jvm.options` -Xms/-Xmx = half the RAM |
| No OPNsense alerts in Wazuh | 87701 is no_log; block rules not logging | Log ✓ on block rules; look for 87702 |
| OPNsense logs flooded by devd cd0 | empty virtual CD drive | remove the CD drive from the VM |
| wazuh-logtest: "No decoder matched" | pasted line starts with spaces | paste the raw line starting with the date |
| Agent "disconnected" | VM off, or agent stopped | start the VM / service; investigate if running |
| PROXY01 → SIEM01 blocked | SIEM01 off, or Apply not clicked | start SIEM01, apply the rules |
| RAM at 97 % with all VMs | VMs reserve memory; iGPU reserved 4 GB | run by scenario; UMA buffer 1G in BIOS |
| CA created as standalone, no "Modèles de certificats" folder | AD CS configured while logged on with the local administrator | `Uninstall-AdcsCertificationAuthority`, log on as `LAB\Administrateur`, reconfigure as Enterprise CA |
| Delta CRL (LAB-ROOT-CA+.crl) not downloadable over HTTP | IIS blocks "+" in URLs | `appcmd … requestFiltering -allowDoubleEscaping:true` on CertEnroll |
| Template name cannot be changed | Appliquer clicked before naming: the name is locked once saved | delete the copy, duplicate again, set Compatibility then name before OK |
| PROXY01 cannot download the root certificate from CA01 | by design: the DMZ cannot reach the lab | copy the public root certificate by hand |
| OPNsense: "Invalid X509 certificate" | the request (.csr) pasted instead of the signed certificate (.cer) | paste the block `BEGIN CERTIFICATE` (no "REQUEST") |
| chown/chmod: "No such file or directory" with `lab-dashboard*.pem` | the `*` is expanded by the user's shell, which cannot list the protected folder | use full file names |
| CA events (4880, 4887…) absent from Wazuh | CA auditing off by default, then no built-in Wazuh rule | CA Audit tab + auditpol, custom rules 100200–100203 |
| Ansible: `Timeout (12s) waiting for privilege escalation prompt` on Ubuntu 26.04 hosts | Ubuntu 26.04 uses sudo-rs, whose prompt Ansible does not recognise | `sudo update-alternatives --config sudo` → `/usr/bin/sudo.ws` |
| Ansible `-K`: "Incorrect sudo password" on some hosts | one password sent to hosts whose accounts have different passwords | one become password per group in Ansible Vault |
| Wazuh dashboard "not ready yet"; indexer stops with "Values less than -1 bytes are not supported" | indexer heap (4g) too large after SIEM01 went from 8 to 4 GB RAM | `-Xms2g` / `-Xmx2g` in `jvm.options` |
| `apt` offers no Wazuh upgrade | repository disabled on purpose ([11.3](11-siem01-wazuh.md#113-post-install-fixes)) | enable it for the upgrade, disable it again ([16.8](16-operating-procedures.md#168-upgrade-wazuh-central-components)) |
| `curl -u admin` to the indexer: `Unauthorized` | Linux password typed instead of the Wazuh web admin's, or several lines pasted at once | web admin password; one command at a time |
| CLT01 stuck on "Préparation de la réparation automatique" | host PC froze while the VM was running | revert to the last snapshot |
| PowerShell output frozen, window title starts with "Sélection" | QuickEdit: a click started a text selection and paused the console | Esc or Enter; or use Windows Terminal |
| Ubuntu 26.04: `chronyc sources` → `^? 10.2.0.70` although SRV-AD answers | NTS pools shipped by Ubuntu + `authselectmode mix`: the unauthenticated DC stays in state T | remove `sources.d/ubuntu-ntp-pools.sources` (`chrony.yml`) |
| PROXY01 `NTPSynchronized=no` | the DMZ could not reach any time server | OPNsense rule "DMZ vers NTP" (UDP 123 → SRV-AD) above the block |
| AUTO01 one hour behind the logs of the other servers | time zone left on Etc/UTC at install | `chrony.yml` sets Europe/Paris everywhere |
| `agent_upgrade -a 001,005,007`: "Error 1701 - Agent does not exist" | IDs must be separated by spaces | `agent_upgrade -a 001 005 007` |
| Dashboard "No API available"; `agent_upgrade`: "Could not connect to wdb socket" although wazuh-db is running | `queue/db/000.db` (the manager's own database) corrupted by a host freeze: "database disk image is malformed" | stop the manager, move `000.db*` aside, start: wazuh-db recreates it |
| NAS01 stops in `(initramfs)`: "UNEXPECTED INCONSISTENCY; RUN fsck MANUALLY" | root filesystem damaged by a host freeze | `fsck -y /dev/sda1` (console in QWERTY); `dpkg -V` then showed `/etc` files lost → snapshot revert |
| The laptop freezes with 7 VMs running | ≈18–23 GB of VM RAM on 30.8 GB usable, plus Windows and the browser | at most ≈5 VMs at once; work in rounds |

---

← [16. Operating procedures](16-operating-procedures.md) · [Contents](README.md) · [18. Snapshot and backup policy](18-snapshot-backup-policy.md) →
