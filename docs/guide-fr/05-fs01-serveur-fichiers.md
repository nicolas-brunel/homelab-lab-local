# 5. FS01 — serveur de fichiers

## 5.1 VM, nom, IP, domaine

| Champ | Valeur |
|---|---|
| VM | 05 - FS01 · Windows Server 2025 Datacenter Evaluation (expérience de bureau) · 2 vCPU · 3–4 Go · segment SRV20 |
| Disques | 60 Go système + 40 Go de données ajoutés à la création (même type de bus) |
| Nom / IP | FS01 · 10.2.0.71/27 · pass. 10.2.0.65 · DNS 10.2.0.70 |

1. VMware Tools → renommer `FS01` → redémarrage → IP fixe.
2. Testez `nslookup lab.local` (→ 10.2.0.70), puis `sysdm.cpl` → **Modifier → Domaine** `lab.local` avec `LAB\Administrateur` → redémarrage.
3. Connectez-vous en `LAB\Administrateur` (admin local : `.\Administrateur`).
4. Sur SRV-AD, déplacez l'objet ordinateur FS01 dans l'UO SERVEURS.

## 5.2 Ouvrir le partage de fichiers dans le pare-feu Windows

Windows Server 2025 garde les règles Partage de fichiers et d'imprimantes désactivées : FS01 ne répond ni au ping ni en SMB. PowerShell en admin (identifiant de groupe indépendant de la langue) :

```powershell
Get-NetConnectionProfile                         # NetworkCategory : DomainAuthenticated
Enable-NetFirewallRule -Group "@FirewallAPI.dll,-28502"
```

> ✅ **Vérification** — Depuis CLT01 ou SRV-AD : `Test-NetConnection 10.2.0.71 -Port 445` → `TcpTestSucceeded True`.

## 5.3 Disque de données

1. **Gestion des disques** → initialiser le disque de 40 Go en GPT.
2. Si le CD-ROM occupe D:, passez-le en E: (clic droit → **Modifier la lettre de lecteur**).
3. **Nouveau volume simple** → lettre D, NTFS, nom DATA.
4. Créez `D:\PARTAGES\` avec COMMUN, DIRECTION, COMPTABILITE, COMMERCIAL, TECHNIQUE, INFORMATIQUE.

## 5.4 Droits NTFS et partages

Pour chaque dossier : **Sécurité → Avancé → Désactiver l'héritage → Convertir**, supprimez *Utilisateurs*, gardez *Système / Administrateurs / CREATEUR PROPRIETAIRE*, ajoutez le ou les groupes DL. Puis **Partage avancé → Partager ce dossier → Autorisations** : supprimez *Tout le monde*, ajoutez le ou les mêmes groupes DL.

| Partage | Groupe DL | NTFS | Autorisation de partage |
|---|---|---|---|
| COMMUN | DL_FS_COMMUN_RW | Modification | Modifier + Lecture |
| DIRECTION | DL_FS_DIRECTION_RW | Modification | Modifier + Lecture |
| COMPTABILITE | DL_FS_COMPTABILITE_RW / _R | Modification / Lecture et exécution | Modifier / Lecture |
| COMMERCIAL | DL_FS_COMMERCIAL_RW / _R | Modification / Lecture et exécution | Modifier / Lecture |
| TECHNIQUE | DL_FS_TECHNIQUE_RW / _R | Modification / Lecture et exécution | Modifier / Lecture |
| INFORMATIQUE | DL_FS_INFORMATIQUE_RW | Modification | Modifier + Lecture |

> ⚠️ **Attention** — RW = **Modification**, jamais **Contrôle total** (les utilisateurs pourraient changer les droits). Par le réseau, c'est le plus restrictif des droits de partage et NTFS qui s'applique. Vérifiez que **Emplacements** = lab.local quand vous ajoutez les groupes.

> 💡 **Pourquoi** — `LAB\Administrateur` reçoit « accès refusé » sur `\\FS01\Commun` : c'est normal, il n'est dans aucun groupe DL. Les admins travaillent en local ou via `\\FS01\D$\PARTAGES`.

![Accès refusé, comme prévu](../screenshots/16-access-denied.png)

## 5.5 Dossier du fond d'écran

1. Dans `D:\PARTAGES\COMMUN`, créez `FondEcran` et copiez-y une image nommée `novatech.jpg` (affichez les extensions pour éviter `novatech.jpg.jpg`).
2. FondEcran → désactiver l'héritage (**Convertir**) → DL_FS_COMMUN_RW : lecture seule (décocher **Modification**, **Écriture**).

---

← [4. Structure Active Directory (AGDLP)](04-structure-ad-agdlp.md) · [Sommaire](README.md) · [6. GPO et horaires de connexion](06-gpo-horaires.md) →
