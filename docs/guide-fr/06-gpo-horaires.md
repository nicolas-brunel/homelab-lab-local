# 6. GPO et horaires de connexion

**Outils → Gestion de stratégie de groupe**. Les noms sont imposés par le projet.

![Liste des GPO](../screenshots/gpo-list.png)

## 6.1 GPO-DOMAINE-Politique-Comptes (racine du domaine)

1. Clic droit `lab.local` → **Créer un objet GPO dans ce domaine, et le lier ici**.
2. **Configuration ordinateur → Stratégies → Paramètres Windows → Paramètres de sécurité → Stratégies de comptes** :

| Stratégie | Valeur |
|---|---|
| Historique des mots de passe | 5 |
| Longueur minimale | 12 |
| Complexité | Activé |
| Seuil de verrouillage (à régler en premier) | 5 tentatives |
| Durée de verrouillage | 15 min |
| Réinitialiser le compteur après | 15 min |

3. Sur le domaine, onglet **Objets de stratégie de groupe liés** : passez-la en ordre de liaison 1 (au-dessus de Default Domain Policy).

> ✅ **Vérification** — `gpupdate /force` puis `net accounts` → 12 / 5 / 5 / 15 / 15.

![Stratégie de mot de passe](../screenshots/09-password-policy.png)

## 6.2 GPO-UTIL-Fond-Ecran (UO UTILISATEURS)

**Configuration utilisateur → Stratégies → Modèles d'administration → Bureau → Bureau → Papier peint du Bureau** : Activé, `\\FS01\Commun\FondEcran\novatech.jpg`, style **Remplir**.

> ⚠️ **Attention** — Utilisez le chemin du partage (pas `D:\`, pas `D$`, pas `\\FS01\PARTAGES` qui est un dossier), le nom de fichier avec son extension, sans accents.

## 6.3 GPO-UTIL-Lecteurs (UO UTILISATEURS)

**Configuration utilisateur → Préférences → Paramètres Windows → Mappages de lecteurs → Nouveau → Lecteur mappé** : Action **Mettre à jour**, Reconnecter ✓. Onglet **Commun → Ciblage au niveau de l'élément → Groupe de sécurité** ; pour deux groupes, sélectionnez la deuxième ligne → **Options d'élément → Ou**.

| Lettre | Emplacement | Ciblage |
|---|---|---|
| P: | `\\FS01\Commun` | aucun (tout le monde) |
| D: | `\\FS01\Direction` | GG_DIRECTION |
| F: | `\\FS01\Comptabilite` | GG_COMPTABILITE OU GG_DIRECTION |
| V: | `\\FS01\Commercial` | GG_COMMERCIAL OU GG_DIRECTION |
| T: | `\\FS01\Technique` | GG_TECHNIQUE OU GG_DIRECTION |
| I: | `\\FS01\Informatique` | GG_INFORMATIQUE |

> 💡 **Pourquoi** — La GPO ne fait qu'afficher les lecteurs ; les droits d'accès viennent toujours de l'AGDLP (la Direction voit F:, V:, T: en lecture seule). Un ciblage avec **ET** au lieu de **OU** ne donne le lecteur à personne.

![Lecteurs d'un utilisateur de la Direction](../screenshots/12-drives-direction.png)

## 6.4 GPO-METIERS-Blocage-CMD (4 UO métier)

1. Créez-la sous **Objets de stratégie de groupe** (non liée).
2. **Configuration utilisateur → Stratégies → Modèles d'administration → Système → Désactiver l'accès à l'invite de commandes** → Activé, traitement des scripts **Non**.
3. **Lier un objet GPO existant** sur DIRECTION, COMPTABILITE, COMMERCIAL, TECHNIQUE — jamais sur INFORMATIQUE, UTILISATEURS ou COMPTES-ADMINISTRATION.

> ✅ **Vérification** — GPO → onglet **Étendue** : exactement 4 liaisons.

![Invite de commandes bloquée](../screenshots/14-cmd-blocked.png)

## 6.5 Horaires de connexion

1. Dans chaque UO métier (DIRECTION, COMPTABILITE, COMMERCIAL, TECHNIQUE), sélectionnez tous les utilisateurs → **Propriétés → Compte** → cochez **Horaires d'accès** → ouvrez-le.
2. **Tout → Connexion refusée**, puis faites glisser de lundi 8:00 à vendredi 16:00–17:00 → **Connexion autorisée**.
3. Ne touchez pas à INFORMATIQUE ni aux comptes d'admin/de service.

> 📝 **Note** — L'AD applique aussi ces horaires aux connexions LDAP : les utilisateurs métier ne peuvent pas non plus se connecter à GLPI en dehors du lundi–vendredi 08:00–17:00. Une session ouverte n'est pas fermée à 17:00.

![Connexion hors horaires refusée](../screenshots/15-logon-hours-denied.png)

---

← [5. FS01 — serveur de fichiers](05-fs01-serveur-fichiers.md) · [Sommaire](README.md) · [7. CLT01 — poste client](07-clt01-poste-client.md) →
