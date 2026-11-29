# 9. NAS01 — OpenMediaVault, RAID 1

## 9.1 VM and installation

| Field | Value |
|---|---|
| VM | 04 - NAS01 · Linux → Debian 64-bit · 2 vCPU · 1.5–2 GB · segment SRV20 |
| Disks | 16–20 GB system + 2 × 50 GB data (for the mirror) |
| Installer | French; network manual: 10.2.0.73/27 · gw 10.2.0.65 · DNS 10.2.0.70 · nas01 / lab.local; root password; mirror France |
| Install disk | the small system disk — OMV takes the whole disk and cannot store data on it |

1. On SRV-AD: A record `nas01` → 10.2.0.73 with PTR.
2. Browse http://10.2.0.73, log in `admin` / `openmediavault`, change the password immediately (user icon → **Change Password**).
3. **Système → Gestion des mises à jour**: install updates.
4. **Système → Date & heure**: Europe/Paris, NTP ✓ server 10.2.0.70.

> ⚠️ **Watch out** — OMV applies changes in two steps: **Save**, then the yellow **Apply** banner.

## 9.2 RAID 1, file system, share

1. **Stockage → Disques**: wipe `/dev/sdb` then `/dev/sdc` one at a time (eraser → **Rapide**). Never `sda`.
2. **Système → Plugins**: install `openmediavault-md`, F5.
3. **Stockage → Multiple Device → +**: niveau **Miroir**, devices sdb + sdc → **Save → Apply**; wait for state *clean*.
4. **Stockage → Systèmes de fichiers → +** → EXT4 on `/dev/md0`, then mount it (warning threshold 85%).
5. **Stockage → Dossiers partagés → +**: `Sauvegardes` on md0, permissions Administrateur r/w, Utilisateurs r/w, Autres: aucun.
6. **Utilisateurs → +**: `SVC-Backup` (exact case), strong password (same as the domain SVC-Backup). Back in **Dossiers partagés → Sauvegardes → Permissions**: SVC-Backup lecture/écriture.
7. **Services → SMB/CIFS → Paramètres**: Activé, workgroup `LAB` (NetBIOS, no dot), home folders off. **Partages → +**: Sauvegardes, Public Non, read-only ✗, recycle bin optional. **Apply**.
8. From SRV-AD open `\\nas01\Sauvegardes` as `nas01\SVC-Backup`, create folders SRV-AD, FS01, LNX01, OPNSENSE, SIEM01.

> 💡 **Why** — RAID 1 survives one disk failure; it is **not** a backup: a deleted file or ransomware is mirrored instantly. Linux user names are case-sensitive: `SVC-Backup` ≠ `svc-backup`.

![RAID 1](../screenshots/omv-raid1.png)

![OMV file system](../screenshots/omv-filesystem.png)

![Backup folders](../screenshots/omv-backup-folders.png)

## 9.3 SSH policy

**Services → SSH**: either disabled (smallest attack surface), or enabled with root login off and a dedicated admin user member of group `_ssh` (use `su -` once connected — sudo is not installed on OMV). Enable it temporarily when you need a shell (Wazuh agent install).

---

← [8. LNX01 — GLPI server](08-lnx01-glpi.md) · [Contents](README.md) · [10. Backups and restore test](10-backups-restore.md) →
