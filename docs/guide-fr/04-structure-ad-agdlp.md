# 4. Structure Active Directory (AGDLP)

## 4.1 Unités d'organisation

```text
lab.local
 ├─ COMPTES-ADMINISTRATION   (SVC-Backup, svc-glpi, comptes admin)
 ├─ GROUPES                  (GG_* et DL_FS_*)
 ├─ ORDINATEURS              (CLT01)
 ├─ SERVEURS                 (FS01 — SRV-AD reste dans Domain Controllers)
 └─ UTILISATEURS
     ├─ COMMERCIAL
     ├─ COMPTABILITE
     ├─ DIRECTION
     ├─ INFORMATIQUE
     └─ TECHNIQUE
```

`dsa.msc` → clic droit sur le domaine (ou UTILISATEURS) → **Nouveau → Unité d'organisation**. Pour déplacer une UO plus tard : **Affichage → Fonctionnalités avancées** → UO → **Propriétés → Objet** → décocher **Protéger l'objet des suppressions accidentelles** → **Déplacer**.

![Structure AD](../screenshots/ad-structure.png)

## 4.2 Utilisateurs

**Nouveau → Utilisateur** dans l'UO du service. Nom d'ouverture de session `prenom.nom` sans accents ; mot de passe ≥ 12 caractères avec complexité ; décocher « doit changer » pour le lab.

| UO | Utilisateurs (noms de connexion) | Groupe global |
|---|---|---|
| DIRECTION | alice.martin, hugo.bernard | GG_DIRECTION |
| COMPTABILITE | emma.laurent, lea.robert, nina.lopez | GG_COMPTABILITE |
| COMMERCIAL | jean.boulet, ines.durand, lucas.morel | GG_COMMERCIAL |
| TECHNIQUE | sarah.petit, noah.leroy, yasmine.fontaine | GG_TECHNIQUE |
| INFORMATIQUE | maxime.roux, clara.garnier, test.recette | GG_INFORMATIQUE (pas test.recette) |
| COMPTES-ADMINISTRATION | SVC-Backup (membre de Opérateurs de sauvegarde), svc-glpi — tous deux « le mot de passe n'expire jamais » | — |

PowerShell facultatif pour un compte (mot de passe demandé en mode masqué) :

```powershell
$mdp = Read-Host -AsSecureString "Mot de passe"
New-ADUser -Name "Test Recette" -GivenName Test -Surname Recette -SamAccountName test.recette `
  -UserPrincipalName test.recette@lab.local `
  -Path "OU=INFORMATIQUE,OU=UTILISATEURS,DC=lab,DC=local" `
  -AccountPassword $mdp -Enabled $true -ChangePasswordAtLogon $false
```

## 4.3 Groupes et imbrication

Dans GROUPES : 5 groupes globaux (étendue **Globale**) et 9 groupes de domaine local (étendue **Domaine local** — la fenêtre propose Globale par défaut). Imbriquez depuis chaque GG : **Membre de → Ajouter**, noms séparés par `;`, **Vérifier les noms**.

| Groupe global (membres = utilisateurs) | Membre de (groupes de domaine local) |
|---|---|
| GG_DIRECTION | DL_FS_COMMUN_RW; DL_FS_DIRECTION_RW; DL_FS_COMPTABILITE_R; DL_FS_COMMERCIAL_R; DL_FS_TECHNIQUE_R |
| GG_COMPTABILITE | DL_FS_COMMUN_RW; DL_FS_COMPTABILITE_RW |
| GG_COMMERCIAL | DL_FS_COMMUN_RW; DL_FS_COMMERCIAL_RW |
| GG_TECHNIQUE | DL_FS_COMMUN_RW; DL_FS_TECHNIQUE_RW |
| GG_INFORMATIQUE | DL_FS_COMMUN_RW; DL_FS_INFORMATIQUE_RW |

> 💡 **Pourquoi** — AGDLP : comptes (**A**ccounts) → groupes **G**lobaux (qui : le service) → groupes de **D**omaine **L**ocal (quoi : une ressource + un niveau d'accès) → **P**ermissions données uniquement aux groupes DL. Changer une personne de service = changer une appartenance, jamais toucher aux droits des dossiers.

> ✅ **Vérification** — DL_FS_COMMUN_RW → **Membres** liste les 5 GG. Colonne Type : 9 × « Domaine local », 5 × « Global ».

![Imbrication AGDLP](../screenshots/ad-agdlp-group.png)

---

← [Partie 4 — Serveurs et services (les deux parcours)](03-srv-ad.md) · [Sommaire](README.md) · [5. FS01 — serveur de fichiers](05-fs01-serveur-fichiers.md) →
