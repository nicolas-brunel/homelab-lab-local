# 10. Backups and restore test

| Machine | What | When | Tool | Target |
|---|---|---|---|---|
| SRV-AD | Full recovery (system state + C: + EFI) | 21:00 | Sauvegarde Windows Server | `\\nas01\Sauvegardes\SRV-AD` |
| FS01 | D: only (data + share/ACL exports) | 21:30 | Sauvegarde Windows Server | `\\nas01\Sauvegardes\FS01` |
| LNX01 | GLPI database + files + configs | 22:00 | bash script + cron | `\\nas01\Sauvegardes\LNX01` |
| OPNsense | config XML (encrypted) | after each change | GUI download | `…\OPNSENSE` |
| SIEM01 | wazuh-install-files.tar | once after install | scp | `…\SIEM01` |

## 10.1 Service account

A scheduled backup runs under the account you enter. A DC has no local accounts, so the account must exist in AD: `LAB\SVC-Backup` (member of **Opérateurs de sauvegarde**), with exactly the same name and password as the local `SVC-Backup` on the NAS. Samba then accepts it because name and password match.

> ⚠️ **Watch out** — Change one password → change the other, or every backup fails.

## 10.2 SRV-AD

1. PowerShell admin: `Install-WindowsFeature Windows-Server-Backup`.
2. `net use * /delete` (clear old connections to the NAS).
3. `wbadmin.msc` → **Sauvegarde locale → Planification de sauvegarde**: Personnalisée → **Récupération complète du système** → une fois par jour 21:00 → **Dossier réseau partagé** `\\nas01\Sauvegardes\SRV-AD` → identifiants `LAB\SVC-Backup`.
4. Accept the warning: a network share keeps only the latest copy.
5. **Sauvegarde unique → Options de sauvegarde planifiée → Sauvegarde** (≈ 22 GB, 10–20 min).

## 10.3 FS01

1. `lusrmgr.msc` → **Groupes → Opérateurs de sauvegarde** → add `LAB\SVC-Backup` (a member server has its own local group).
2. Install the feature (same command).
3. Export share definitions and ACLs into D:, so they are inside the backup (cmd admin):

```bat
mkdir D:\CONFIG
reg export "HKLM\SYSTEM\CurrentControlSet\Services\LanmanServer\Shares" D:\CONFIG\partages.reg /y
icacls D:\PARTAGES /save D:\CONFIG\acl-partages.txt /t /c
```

4. Schedule: Personnalisée → DATA (D:) only → 21:30 → `\\nas01\Sauvegardes\FS01` → `LAB\SVC-Backup`. Run a **Sauvegarde unique**.

> 💡 **Why** — System state of FS01 (≈ 17.5 GB) blocked VSS and would fill the 49 GB mirror. If FS01 dies: reinstall, rejoin the domain, restore D:, then `partages.reg` and `icacls D:\ /restore D:\CONFIG\acl-partages.txt`.

> ⚠️ **Watch out** — If a backup sits at 0 KB and the VM lags, VSS is stuck (often after a cancelled backup): `wbadmin stop job`, reboot, `vssadmin list writers` (all "Stable / Aucune erreur"), retry.

## 10.4 LNX01 — script and cron

```bash
sudo apt install -y cifs-utils
sudo nano /root/.smb-nas                   # username=SVC-Backup / password=... / domain=nas01
sudo chmod 600 /root/.smb-nas
```

`/usr/local/sbin/backup-glpi.sh` (then `sudo chmod 700`) — also in [`scripts/linux/backup-glpi.sh`](../../scripts/linux/backup-glpi.sh):

```bash
#!/bin/bash
set -e
DATE=$(date +%F_%H%M)
MNT=/mnt/nas
DEST=$MNT/LNX01
mkdir -p $MNT
mount -t cifs //10.2.0.73/Sauvegardes $MNT -o credentials=/root/.smb-nas,vers=3.0
mkdir -p $DEST
mysqldump --single-transaction glpi | gzip > $DEST/glpi-db_$DATE.sql.gz
tar czf $DEST/glpi-files_$DATE.tar.gz --exclude=/var/lib/glpi/_cache \
  --exclude=/var/lib/glpi/_sessions --exclude=/var/lib/glpi/_tmp \
  /var/www/html/glpi /etc/glpi /var/lib/glpi /etc/apache2/sites-available /etc/ssh/sshd_config.d
find $DEST -name "glpi-*" -mtime +7 -delete
umount $MNT
echo "$(date) sauvegarde OK" >> /var/log/backup-glpi.log
```

```bash
sudo /usr/local/sbin/backup-glpi.sh && cat /var/log/backup-glpi.log
sudo crontab -e      # add: 0 22 * * * /usr/local/sbin/backup-glpi.sh
```

> 💡 **Why** — The NAS is mounted only during the backup, so a compromised LNX01 cannot reach the backups the rest of the time. `/etc/glpi` holds `glpicrypt.key`: without it, stored passwords (LDAP bind…) are unreadable after a restore. `--single-transaction` gives a consistent dump without stopping GLPI.

## 10.5 Checks and restore test

| Check | How |
|---|---|
| Job without error | `wbadmin.msc` → Messages: Réussite; `wbadmin get versions -backupTarget:\\nas01\Sauvegardes\SRV-AD` |
| Files present | `\\nas01\Sauvegardes\SRV-AD\WindowsImageBackup\…` · LNX01: `glpi-db_…` and `glpi-files_…` |
| Free space | OMV dashboard / **Stockage → Systèmes de fichiers** (alert at 85%) |
| LNX01 log | `/var/log/backup-glpi.log` ends with "sauvegarde OK" |

![Backup success](../screenshots/20-backup-success.png)

1. On FS01 create `D:\PARTAGES\COMMUN\test-restauration.txt` with some text; run a **Sauvegarde unique**.
2. Delete the file and empty the Recycle Bin.
3. `wbadmin.msc` → **Récupérer… → Une sauvegarde stockée à un autre emplacement → Dossier partagé distant** → `\\nas01\Sauvegardes\FS01` → today's version → **Fichiers et dossiers** → select the file → **Emplacement d'origine**, ✓ **Restaurer les autorisations ACL** → **Récupérer**.
4. The file is back with its text and its permissions (DL_FS_COMMUN_RW).

> 💡 **Why** — A backup never restored proves nothing. Snapshot = fast rollback of one VM, stored on the same disk; backup = independent copy on another device.

![Restore with permissions](../screenshots/21-restore.png)

---

← [9. NAS01 — OpenMediaVault, RAID 1](09-nas01-omv.md) · [Contents](README.md) · [11. SIEM01 — Wazuh](11-siem01-wazuh.md) →
