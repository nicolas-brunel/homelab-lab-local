# 9. NAS01 — OpenMediaVault, RAID 1

## 9.1 VM et installation

| Champ | Valeur |
|---|---|
| VM | 04 - NAS01 · Linux → Debian 64-bit · 2 vCPU · 1,5–2 Go · segment SRV20 |
| Disques | 16–20 Go système + 2 × 50 Go de données (pour le miroir) |
| Installeur | français ; réseau manuel : 10.2.0.73/27 · pass. 10.2.0.65 · DNS 10.2.0.70 · nas01 / lab.local ; mot de passe root ; miroir France |
| Disque d'installation | le petit disque système — OMV prend tout le disque et ne peut pas y stocker de données |

1. Sur SRV-AD : enregistrement A `nas01` → 10.2.0.73 avec PTR.
2. Ouvrez http://10.2.0.73, connectez-vous en `admin` / `openmediavault`, changez tout de suite le mot de passe (icône utilisateur → **Change Password**).
3. **Système → Gestion des mises à jour** : installez les mises à jour.
4. **Système → Date & heure** : Europe/Paris, NTP ✓ serveur 10.2.0.70.

> ⚠️ **Attention** — OMV applique les changements en deux temps : **Enregistrer**, puis le bandeau jaune **Appliquer**.

## 9.2 RAID 1, système de fichiers, partage

1. **Stockage → Disques** : effacez `/dev/sdb` puis `/dev/sdc` l'un après l'autre (gomme → **Rapide**). Jamais `sda`.
2. **Système → Plugins** : installez `openmediavault-md`, F5.
3. **Stockage → Multiple Device → +** : niveau **Miroir**, périphériques sdb + sdc → **Enregistrer → Appliquer** ; attendez l'état *clean*.
4. **Stockage → Systèmes de fichiers → +** → EXT4 sur `/dev/md0`, puis montez-le (seuil d'alerte 85 %).
5. **Stockage → Dossiers partagés → +** : `Sauvegardes` sur md0, permissions Administrateur l/é, Utilisateurs l/é, Autres : aucun.
6. **Utilisateurs → +** : `SVC-Backup` (casse exacte), mot de passe fort (le même que SVC-Backup du domaine). Retour dans **Dossiers partagés → Sauvegardes → Permissions** : SVC-Backup lecture/écriture.
7. **Services → SMB/CIFS → Paramètres** : Activé, groupe de travail `LAB` (NetBIOS, sans point), dossiers personnels désactivés. **Partages → +** : Sauvegardes, Public Non, lecture seule ✗, corbeille facultative. **Appliquer**.
8. Depuis SRV-AD, ouvrez `\\nas01\Sauvegardes` en tant que `nas01\SVC-Backup` et créez les dossiers SRV-AD, FS01, LNX01, OPNSENSE, SIEM01.

> 💡 **Pourquoi** — Le RAID 1 survit à la panne d'un disque ; ce n'est **pas** une sauvegarde : un fichier supprimé ou un ransomware est recopié instantanément sur le miroir. Les noms d'utilisateur Linux sont sensibles à la casse : `SVC-Backup` ≠ `svc-backup`.

![RAID 1](../screenshots/omv-raid1.png)

![Système de fichiers OMV](../screenshots/omv-filesystem.png)

![Dossiers de sauvegarde](../screenshots/omv-backup-folders.png)

## 9.3 Politique SSH

**Services → SSH** : soit désactivé (surface d'attaque minimale), soit activé avec connexion root désactivée et un utilisateur admin dédié membre du groupe `_ssh` (utilisez `su -` une fois connecté — sudo n'est pas installé sur OMV). Activez-le temporairement quand vous avez besoin d'un shell (installation de l'agent Wazuh).

---

← [8. LNX01 — serveur GLPI](08-lnx01-glpi.md) · [Sommaire](README.md) · [10. Sauvegardes et test de restauration](10-sauvegardes-restauration.md) →
