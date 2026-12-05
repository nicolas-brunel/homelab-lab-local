# 18. Snapshot and backup policy

| | Snapshot (VMware) | Backup |
|---|---|---|
| Where | same SSD as the VM | NAS01 (RAID 1) — another device |
| Purpose | rollback of one VM in seconds | rebuild after loss or deletion |
| If the SSD dies | lost | still available |
| Rule | before every risky change; 1–2 per VM; delete old ones | nightly; restore tested |

- Take snapshots with VMs shut down (smaller, faster). Names: `LAB-COMPLET-YYYY-MM-DD`, `AVANT-<change>`.
- Copy the VM folders to an external drive from time to time — the only copy that survives the laptop.
- **After a host freeze or a forced power-off**, check every VM that was running before trusting it: Linux — boot to the prompt (a manual `fsck` may be needed), then `dpkg -V | grep missing`; SIEM01 — `wazuh-control status`, `grep "wazuh-db:" ossec.log` for "malformed", indexer health. If system files are lost, revert to the last snapshot rather than repairing piece by piece (v1.4: NAS01 reverted, SIEM01 repaired).
- **Keep the RAM in check**: at most ≈5 VMs at once on this laptop. Two freezes in December 2026 happened with 7 VMs running.
- Re-export the OPNsense configuration after every change.
- Moving the lab to another PC: copy the shut-down VM folders, open each `.vmx`, answer "Je l'ai déplacée" (keeps MACs), recreate VMnet1 settings, the host IP and the route; the encrypted CLT01 needs its VM password.
- Moving the VMs to another disk (done in v1.2, `C:\VMs` → `D:\VMs` on a second NVMe): shut every VM down, copy the folders (Explorer or `robocopy C:\VMs D:\VMs /E`), remove the VMs from the library (**not** from the disk), open each `.vmx` from `D:`, answer "Je l'ai déplacée", start and check each VM, then delete the old copy. A nested-virtualisation VM (GNS3) may refuse to start after the move: untick *Virtualize Intel VT-x/EPT or AMD-V/RVI* in its processor settings.
- The Ansible project is code: it lives in Git (and in this repository), so AUTO01 can be rebuilt; only `~/.vault_pass` must come from the password manager.

---

← [17. Known problems and fixes](17-known-problems.md) · [Contents](README.md) · [19. Improvement ideas](19-improvement-ideas.md) →
