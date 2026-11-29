# 6. GPOs and logon hours

**Outils → Gestion de stratégie de groupe**. Names are imposed by the project.

![GPO list](../screenshots/gpo-list.png)

## 6.1 GPO-DOMAINE-Politique-Comptes (domain root)

1. Right-click `lab.local` → **Créer un objet GPO dans ce domaine, et le lier ici**.
2. **Configuration ordinateur → Stratégies → Paramètres Windows → Paramètres de sécurité → Stratégies de comptes**:

| Policy | Value |
|---|---|
| Historique des mots de passe | 5 |
| Longueur minimale | 12 |
| Complexité | Activé |
| Seuil de verrouillage (set first) | 5 tentatives |
| Durée de verrouillage | 15 min |
| Réinitialiser le compteur après | 15 min |

3. On the domain, tab **Objets de stratégie de groupe liés**: move it to link order 1 (above Default Domain Policy).

> ✅ **Check** — `gpupdate /force` then `net accounts` → 12 / 5 / 5 / 15 / 15.

![Password policy](../screenshots/09-password-policy.png)

## 6.2 GPO-UTIL-Fond-Ecran (OU UTILISATEURS)

**Configuration utilisateur → Stratégies → Modèles d'administration → Bureau → Bureau → Papier peint du Bureau**: Activé, `\\FS01\Commun\FondEcran\novatech.jpg`, style **Remplir**.

> ⚠️ **Watch out** — Use the share path (not `D:\`, not `D$`, not `\\FS01\PARTAGES` which is a folder), file name with its extension, no accents.

## 6.3 GPO-UTIL-Lecteurs (OU UTILISATEURS)

**Configuration utilisateur → Préférences → Paramètres Windows → Mappages de lecteurs → Nouveau → Lecteur mappé**: Action **Mettre à jour**, Reconnecter ✓. Tab **Commun → Ciblage au niveau de l'élément → Groupe de sécurité**; for two groups select the second line → **Options d'élément → Ou**.

| Letter | Location | Targeting |
|---|---|---|
| P: | `\\FS01\Commun` | none (everyone) |
| D: | `\\FS01\Direction` | GG_DIRECTION |
| F: | `\\FS01\Comptabilite` | GG_COMPTABILITE OU GG_DIRECTION |
| V: | `\\FS01\Commercial` | GG_COMMERCIAL OU GG_DIRECTION |
| T: | `\\FS01\Technique` | GG_TECHNIQUE OU GG_DIRECTION |
| I: | `\\FS01\Informatique` | GG_INFORMATIQUE |

> 💡 **Why** — The GPO only shows drives; access rights still come from AGDLP (Direction sees F:, V:, T: read-only). Targeting with **ET** instead of **OU** gives the drive to nobody.

![Drives for a Direction user](../screenshots/12-drives-direction.png)

## 6.4 GPO-METIERS-Blocage-CMD (4 business OUs)

1. Create it under **Objets de stratégie de groupe** (not linked).
2. **Configuration utilisateur → Stratégies → Modèles d'administration → Système → Désactiver l'accès à l'invite de commandes** → Activé, script processing **Non**.
3. **Lier un objet GPO existant** on DIRECTION, COMPTABILITE, COMMERCIAL, TECHNIQUE — never INFORMATIQUE, UTILISATEURS or COMPTES-ADMINISTRATION.

> ✅ **Check** — GPO → tab **Étendue**: exactly 4 links.

![CMD blocked](../screenshots/14-cmd-blocked.png)

## 6.5 Logon hours

1. In each business OU (DIRECTION, COMPTABILITE, COMMERCIAL, TECHNIQUE) select all users → **Propriétés → Compte** → tick **Horaires d'accès** → open it.
2. **Tout → Connexion refusée**, then drag Monday 8:00 → Friday 16:00–17:00 → **Connexion autorisée**.
3. Skip INFORMATIQUE and admin/service accounts.

> 📝 **Note** — AD also enforces these hours for LDAP logons: business users cannot log into GLPI outside Mon–Fri 08:00–17:00 either. An open session is not closed at 17:00.

![Logon hours denied](../screenshots/15-logon-hours-denied.png)

---

← [5. FS01 — file server](05-fs01-file-server.md) · [Contents](README.md) · [7. CLT01 — client workstation](07-clt01-client.md) →
