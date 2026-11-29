# 13. GLPI in use

## 13.1 Profiles and categories

1. **Administration → Utilisateurs** → maxime.roux → **Habilitations**: Entité racine, profil **Technician**, récursif Oui → **Ajouter**. Same for clara.garnier. (D = dynamic from LDAP, R = recursive.)
2. **Configuration → Intitulés → Catégories ITIL → +**: Utilisateur, Windows, Réseau, Serveur (optional: technicien responsable = maxime.roux).

## 13.2 Ticket workflow

**Nouveau → En cours (Attribué) → Résolu → Clos**. *Résolu* = the technician believes it is fixed; *Clos* = the requester approved (or automatic closure after a delay).

| Ticket | Type / category / source | Requester → technician | Follow-up and solution |
|---|---|---|---|
| #1 Lecteur F: absent | Incident / Windows / Phone | emma.laurent → maxime.roux | `gpresult /r` OK, user in GG_COMPTABILITE → session opened before the GPO; logoff/logon remaps F: |
| #2 Accès refusé à `\\FS01\Direction` | Demande / Réseau / E-Mail | jean.boulet → maxime.roux | AGDLP check: only GG_COMMERCIAL → normal behaviour, access needs Direction's approval |

1. Log in as maxime.roux (source AD lab.local), active profile Technician.
2. **Assistance → Créer un ticket**: remove Maxime from **Demandeur**, add the user; **Attribué à** = Roux Maxime (or the person icon "assign to me") → **Ajouter**.
3. **Répondre ⌄ → Suivi**, optional **Tâche** (duration, statut Fait), then **Solution**.
4. Approve as requester (or set Statut **Clos**). Closed tickets are hidden by the default status filter: **Filtrer par Statut → Tous**.

> 📝 **Note** — Business users cannot log into GLPI outside the logon hours (AD enforces them on LDAP binds). Out of hours, the helpdesk logs the ticket on their behalf.

![Closed GLPI ticket](../screenshots/glpi-ticket.png)

## 13.3 Knowledge base article

http://10.2.0.72/front/knowbaseitem.form.php (or **Outils → Base de connaissances → Ajouter**):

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

Then tab **Éléments liés → Ajouter → Ticket #1** to link it.

---

← [12. DMZ — publishing GLPI over HTTPS](12-dmz-https.md) · [Contents](README.md) · [14. PKI — certificate authority, LDAPS and trusted certificates](14-pki-adcs.md) →
