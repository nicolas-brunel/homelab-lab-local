# 13. GLPI en service

## 13.1 Profils et catégories

1. **Administration → Utilisateurs** → maxime.roux → **Habilitations** : Entité racine, profil **Technician**, récursif Oui → **Ajouter**. Pareil pour clara.garnier. (D = dynamique depuis LDAP, R = récursif.)
2. **Configuration → Intitulés → Catégories ITIL → +** : Utilisateur, Windows, Réseau, Serveur (facultatif : technicien responsable = maxime.roux).

## 13.2 Cycle de vie d'un ticket

**Nouveau → En cours (Attribué) → Résolu → Clos**. *Résolu* = le technicien pense que c'est réparé ; *Clos* = le demandeur a validé (ou fermeture automatique après un délai).

| Ticket | Type / catégorie / source | Demandeur → technicien | Suivi et solution |
|---|---|---|---|
| #1 Lecteur F: absent | Incident / Windows / Téléphone | emma.laurent → maxime.roux | `gpresult /r` OK, utilisatrice dans GG_COMPTABILITE → session ouverte avant la GPO ; déconnexion/reconnexion remappe F: |
| #2 Accès refusé à `\\FS01\Direction` | Demande / Réseau / E-Mail | jean.boulet → maxime.roux | contrôle AGDLP : seulement GG_COMMERCIAL → comportement normal, l'accès demande l'accord de la Direction |

1. Connectez-vous en maxime.roux (source AD lab.local), profil actif Technician.
2. **Assistance → Créer un ticket** : retirez Maxime du champ **Demandeur**, ajoutez l'utilisateur ; **Attribué à** = Roux Maxime (ou l'icône personne « m'attribuer ») → **Ajouter**.
3. **Répondre ⌄ → Suivi**, **Tâche** facultative (durée, statut Fait), puis **Solution**.
4. Validez en tant que demandeur (ou passez le Statut à **Clos**). Les tickets clos sont masqués par le filtre de statut par défaut : **Filtrer par Statut → Tous**.

> 📝 **Note** — Les utilisateurs métier ne peuvent pas se connecter à GLPI en dehors des horaires d'accès (l'AD les applique aux liaisons LDAP). Hors horaires, le helpdesk saisit le ticket à leur place.

![Ticket GLPI clos](../screenshots/glpi-ticket.png)

## 13.3 Article de la base de connaissances

http://10.2.0.72/front/knowbaseitem.form.php (ou **Outils → Base de connaissances → Ajouter**) :

```text
Sujet : Lecteur réseau absent après ouverture de session

Symptôme : un lecteur réseau (P:, F:, D:…) n'apparaît pas dans l'Explorateur.
Diagnostic :
1. Sur le poste, lancer gpresult /r et vérifier que GPO-UTIL-Lecteurs est appliquée.
2. Vérifier que l'utilisateur est membre du bon groupe global (ex. GG_COMPTABILITE pour F:).
3. Vérifier que le partage \\FS01\<partage> est accessible.
Solution :
- Fermer puis rouvrir la session.
- Si besoin : gpupdate /force puis nouvelle ouverture de session.
Ticket d'origine : #1
```

Puis onglet **Éléments liés → Ajouter → Ticket #1** pour le relier.

---

← [12. DMZ — publier GLPI en HTTPS](12-dmz-https.md) · [Sommaire](README.md) · [14. PKI — autorité de certification, LDAPS et certificats de confiance](14-pki-adcs.md) →
