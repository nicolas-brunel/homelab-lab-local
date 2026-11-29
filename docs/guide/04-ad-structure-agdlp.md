# 4. Active Directory structure (AGDLP)

## 4.1 Organisational units

```text
lab.local
 ├─ COMPTES-ADMINISTRATION   (SVC-Backup, svc-glpi, admin accounts)
 ├─ GROUPES                  (GG_* and DL_FS_*)
 ├─ ORDINATEURS              (CLT01)
 ├─ SERVEURS                 (FS01 — SRV-AD stays in Domain Controllers)
 └─ UTILISATEURS
     ├─ COMMERCIAL
     ├─ COMPTABILITE
     ├─ DIRECTION
     ├─ INFORMATIQUE
     └─ TECHNIQUE
```

`dsa.msc` → right-click the domain (or UTILISATEURS) → **Nouveau → Unité d'organisation**. To move an OU later: **Affichage → Fonctionnalités avancées** → OU → **Propriétés → Objet** → untick **Protéger l'objet des suppressions accidentelles** → **Déplacer**.

![AD structure](../screenshots/ad-structure.png)

## 4.2 Users

**Nouveau → Utilisateur** in the service OU. Logon name `prenom.nom` without accents; password ≥ 12 characters with complexity; untick "doit changer" for the lab.

| OU | Users (logon names) | Global group |
|---|---|---|
| DIRECTION | alice.martin, hugo.bernard | GG_DIRECTION |
| COMPTABILITE | emma.laurent, lea.robert, nina.lopez | GG_COMPTABILITE |
| COMMERCIAL | jean.boulet, ines.durand, lucas.morel | GG_COMMERCIAL |
| TECHNIQUE | sarah.petit, noah.leroy, yasmine.fontaine | GG_TECHNIQUE |
| INFORMATIQUE | maxime.roux, clara.garnier, test.recette | GG_INFORMATIQUE (not test.recette) |
| COMPTES-ADMINISTRATION | SVC-Backup (member of Opérateurs de sauvegarde), svc-glpi — both "mot de passe n'expire jamais" | — |

Optional PowerShell for one account (password asked in hidden mode):

```powershell
$mdp = Read-Host -AsSecureString "Mot de passe"
New-ADUser -Name "Test Recette" -GivenName Test -Surname Recette -SamAccountName test.recette `
  -UserPrincipalName test.recette@lab.local `
  -Path "OU=INFORMATIQUE,OU=UTILISATEURS,DC=lab,DC=local" `
  -AccountPassword $mdp -Enabled $true -ChangePasswordAtLogon $false
```

## 4.3 Groups and nesting

In GROUPES: 5 global groups (scope **Globale**) and 9 domain local groups (scope **Domaine local** — the dialog defaults to Globale). Nest from each GG: **Membre de → Ajouter**, names separated by `;`, **Vérifier les noms**.

| Global group (members = users) | Member of (domain local groups) |
|---|---|
| GG_DIRECTION | DL_FS_COMMUN_RW; DL_FS_DIRECTION_RW; DL_FS_COMPTABILITE_R; DL_FS_COMMERCIAL_R; DL_FS_TECHNIQUE_R |
| GG_COMPTABILITE | DL_FS_COMMUN_RW; DL_FS_COMPTABILITE_RW |
| GG_COMMERCIAL | DL_FS_COMMUN_RW; DL_FS_COMMERCIAL_RW |
| GG_TECHNIQUE | DL_FS_COMMUN_RW; DL_FS_TECHNIQUE_RW |
| GG_INFORMATIQUE | DL_FS_COMMUN_RW; DL_FS_INFORMATIQUE_RW |

> 💡 **Why** — AGDLP: **A**ccounts → **G**lobal groups (who: the service) → **D**omain **L**ocal groups (what: one resource + one access level) → **P**ermissions given only to DL groups. Moving a person = changing one membership, never editing folder permissions.

> ✅ **Check** — DL_FS_COMMUN_RW → **Membres** lists the 5 GG. Type column: 9 × "Domaine local", 5 × "Global".

![AGDLP nesting](../screenshots/ad-agdlp-group.png)

---

← [Part 4 — Servers and services (both tracks)](03-srv-ad.md) · [Contents](README.md) · [5. FS01 — file server](05-fs01-file-server.md) →
