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
| Disable SSH root and passwords everywhere; keys only | consistent hardening |
| Desktop host with 64 GB RAM, or a mini PC with Proxmox | run the whole lab permanently; realistic VM backups |

See also the repository's [ROADMAP.md](../../ROADMAP.md).

---

← [18. Snapshot and backup policy](18-snapshot-backup-policy.md) · [Contents](README.md) · [Appendix A — Complete Cisco configurations](appendix-a-cisco-configs.md) →
