# 19. Improvement ideas

| Idea | Benefit |
|---|---|
| Two-tier PKI (offline root + issuing CA), OCSP responder | production-grade PKI design ([chapter 14.1](14-pki-adcs.md#141-design)) |
| Second DC (Server Core) | AD/DNS redundancy, replication practice |
| Off-site / external backup copy (3-2-1 rule) | survives loss of the laptop |
| Versioned backups (Veeam Agent, restic) | Windows Server Backup keeps only the last copy on a share |
| Public certificate (Let's Encrypt) on PROXY01 | only if GLPI is ever published on a real domain name |
| Static WAN address on OPNsense | certificate SAN never breaks |
| LAPS, AppLocker / PowerShell restrictions | local admin passwords, block PowerShell for business users |
| Wazuh e-mail alerts, active response | notifications, automatic blocking |
| Weekly backup of `/var/ossec/etc` to the NAS | SIEM configuration and custom rules safe |
| CA01 in the Windows Server Backup schedule | automatic CA backups (system state includes AD CS) |
| Disable SSH root and passwords everywhere; keys only | ✅ done for the Linux servers in v1.2 (`ssh-hardening.yml`, [chapter 20](20-auto01-ansible.md)); NAS01 still to do |
| Desktop host with 64 GB RAM, or a mini PC with Proxmox | run the whole lab permanently; realistic VM backups |
| Ansible roles (and collections from Ansible Galaxy) | reusable, testable structure as the project grows |
| Ansible for Windows (WinRM over HTTPS, certificate from LAB-ROOT-CA): updates | Windows patching from the same tool (agents are now upgraded from the manager, v1.4) |
| ~~Playbooks for chrony and ufw on every Linux server~~ | ✅ done in v1.3 ([chapter 20.10](20-auto01-ansible.md#2010-linux-baseline-time-and-host-firewall-v13)) |
| ~~Remove avahi and cups from LNX01; bind the Wazuh API to 127.0.0.1~~ | ✅ done in v1.4 (`reduce-surface.yml`) |
| Harden AUTO01 itself: ufw, key passphrase with `ssh-agent`, its own Wazuh rules | the control node is the most valuable target in the lab |
| ~~ansible-lint in GitHub Actions~~ | ✅ done in v1.4 |
| A desktop host with more RAM, or fewer VMs per session | the laptop froze twice with 7 VMs (SIEM01 and NAS01 damaged) |

See also the repository's [ROADMAP.md](../../ROADMAP.md).

---

← [18. Snapshot and backup policy](18-snapshot-backup-policy.md) · [Contents](README.md) · [Part 6 — Automation](20-auto01-ansible.md) →
