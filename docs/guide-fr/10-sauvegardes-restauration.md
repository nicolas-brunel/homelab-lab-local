# 10. Sauvegardes et test de restauration

| Machine | Quoi | Quand | Outil | Cible |
|---|---|---|---|---|
| SRV-AD | Récupération complète (état du système + C: + EFI) | 21:00 | Sauvegarde Windows Server | `\\nas01\Sauvegardes\SRV-AD` |
| FS01 | D: uniquement (données + exports partages/ACL) | 21:30 | Sauvegarde Windows Server | `\\nas01\Sauvegardes\FS01` |
| LNX01 | base GLPI + fichiers + configs | 22:00 | script bash + cron | `\\nas01\Sauvegardes\LNX01` |
| OPNsense | XML de config (chiffré) | après chaque changement | téléchargement GUI | `…\OPNSENSE` |
| SIEM01 | wazuh-install-files.tar | une fois après l'installation | scp | `…\SIEM01` |

## 10.1 Compte de service

Une sauvegarde planifiée tourne sous le compte que vous saisissez. Un DC n'a pas de comptes locaux, le compte doit donc exister dans l'AD : `LAB\SVC-Backup` (membre de **Opérateurs de sauvegarde**), avec exactement le même nom et le même mot de passe que le `SVC-Backup` local du NAS. Samba l'accepte alors parce que le nom et le mot de passe correspondent.

> ⚠️ **Attention** — Vous changez un mot de passe → changez l'autre, sinon toutes les sauvegardes échouent.

## 10.2 SRV-AD

1. PowerShell admin : `Install-WindowsFeature Windows-Server-Backup`.
2. `net use * /delete` (efface les anciennes connexions au NAS).
3. `wbadmin.msc` → **Sauvegarde locale → Planification de sauvegarde** : Personnalisée → **Récupération complète du système** → une fois par jour 21:00 → **Dossier réseau partagé** `\\nas01\Sauvegardes\SRV-AD` → identifiants `LAB\SVC-Backup`.
4. Acceptez l'avertissement : un partage réseau ne garde que la dernière copie.
5. **Sauvegarde unique → Options de sauvegarde planifiée → Sauvegarde** (≈ 22 Go, 10–20 min).

## 10.3 FS01

1. `lusrmgr.msc` → **Groupes → Opérateurs de sauvegarde** → ajoutez `LAB\SVC-Backup` (un serveur membre a son propre groupe local).
2. Installez la fonctionnalité (même commande).
3. Exportez les définitions de partages et les ACL dans D:, pour qu'elles soient dans la sauvegarde (cmd admin) :

```bat
mkdir D:\CONFIG
reg export "HKLM\SYSTEM\CurrentControlSet\Services\LanmanServer\Shares" D:\CONFIG\partages.reg /y
icacls D:\PARTAGES /save D:\CONFIG\acl-partages.txt /t /c
```

4. Planification : Personnalisée → DATA (D:) uniquement → 21:30 → `\\nas01\Sauvegardes\FS01` → `LAB\SVC-Backup`. Lancez une **Sauvegarde unique**.

> 💡 **Pourquoi** — L'état du système de FS01 (≈ 17,5 Go) bloquait VSS et remplirait le miroir de 49 Go. Si FS01 meurt : réinstaller, rejoindre le domaine, restaurer D:, puis `partages.reg` et `icacls D:\ /restore D:\CONFIG\acl-partages.txt`.

> ⚠️ **Attention** — Si une sauvegarde reste à 0 Ko et que la VM rame, VSS est bloqué (souvent après une sauvegarde annulée) : `wbadmin stop job`, redémarrage, `vssadmin list writers` (tous « Stable / Aucune erreur »), nouvel essai.

## 10.4 LNX01 — script et cron

```bash
sudo apt install -y cifs-utils
sudo nano /root/.smb-nas                    # username=SVC-Backup / password=... / domain=nas01
sudo chmod 600 /root/.smb-nas
```

`/usr/local/sbin/backup-glpi.sh` (puis `sudo chmod 700`) — aussi dans [`scripts/linux/backup-glpi.sh`](../../scripts/linux/backup-glpi.sh) :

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
sudo crontab -e      # ajouter : 0 22 * * * /usr/local/sbin/backup-glpi.sh
```

> 💡 **Pourquoi** — Le NAS n'est monté que pendant la sauvegarde : un LNX01 compromis ne peut pas atteindre les sauvegardes le reste du temps. `/etc/glpi` contient `glpicrypt.key` : sans elle, les mots de passe enregistrés (liaison LDAP…) sont illisibles après une restauration. `--single-transaction` donne un dump cohérent sans arrêter GLPI.

## 10.5 Contrôles et test de restauration

| Contrôle | Comment |
|---|---|
| Tâche sans erreur | `wbadmin.msc` → Messages : Réussite ; `wbadmin get versions -backupTarget:\\nas01\Sauvegardes\SRV-AD` |
| Fichiers présents | `\\nas01\Sauvegardes\SRV-AD\WindowsImageBackup\…` · LNX01 : `glpi-db_…` et `glpi-files_…` |
| Espace libre | tableau de bord OMV / **Stockage → Systèmes de fichiers** (alerte à 85 %) |
| Journal LNX01 | `/var/log/backup-glpi.log` se termine par « sauvegarde OK » |

![Sauvegarde réussie](../screenshots/20-backup-success.png)

1. Sur FS01, créez `D:\PARTAGES\COMMUN\test-restauration.txt` avec un peu de texte ; lancez une **Sauvegarde unique**.
2. Supprimez le fichier et videz la Corbeille.
3. `wbadmin.msc` → **Récupérer… → Une sauvegarde stockée à un autre emplacement → Dossier partagé distant** → `\\nas01\Sauvegardes\FS01` → version du jour → **Fichiers et dossiers** → sélectionnez le fichier → **Emplacement d'origine**, ✓ **Restaurer les autorisations ACL** → **Récupérer**.
4. Le fichier revient avec son texte et ses droits (DL_FS_COMMUN_RW).

> 💡 **Pourquoi** — Une sauvegarde jamais restaurée ne prouve rien. Snapshot = retour arrière rapide d'une VM, stocké sur le même disque ; sauvegarde = copie indépendante sur un autre équipement.

![Restauration avec les droits](../screenshots/21-restore.png)

---

← [9. NAS01 — OpenMediaVault, RAID 1](09-nas01-omv.md) · [Sommaire](README.md) · [11. SIEM01 — Wazuh](11-siem01-wazuh.md) →
