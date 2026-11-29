# 18. Snapshot and backup policy

| | Snapshot (VMware) | Backup |
|---|---|---|
| Where | same SSD as the VM | NAS01 (RAID 1) — another device |
| Purpose | rollback of one VM in seconds | rebuild after loss or deletion |
| If the SSD dies | lost | still available |
| Rule | before every risky change; 1–2 per VM; delete old ones | nightly; restore tested |

- Take snapshots with VMs shut down (smaller, faster). Names: `LAB-COMPLET-YYYY-MM-DD`, `AVANT-<change>`.
- Copy the VM folders to an external drive from time to time — the only copy that survives the laptop.
- Re-export the OPNsense configuration after every change.
- Moving the lab to another PC: copy the shut-down VM folders, open each `.vmx`, answer "Je l'ai déplacée" (keeps MACs), recreate VMnet1 settings, the host IP and the route; the encrypted CLT01 needs its VM password.

---

← [17. Known problems and fixes](17-known-problems.md) · [Contents](README.md) · [19. Improvement ideas](19-improvement-ideas.md) →
