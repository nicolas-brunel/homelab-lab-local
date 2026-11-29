# 16. Operating procedures

## 16.1 New employee (arrival)

1. GLPI ticket (Demande, category Utilisateur).
2. `dsa.msc` → service OU → **Nouveau → Utilisateur** (prenom.nom, temporary password, ✓ "doit changer le mot de passe").
3. Add to the service global group (GG_…) — never give folder permissions directly.
4. Business service: set logon hours Mon–Fri 08–17.
5. Test on CLT01: logon, drives, wallpaper; GLPI login (AD source).
6. Close the ticket.

## 16.2 Change of department (access change)

1. Ticket with the manager's approval.
2. Remove from old GG, add to new GG.
3. Move the account to the new service OU (GPO targeting and CMD policy follow the OU).
4. User logs off/on (Kerberos token refreshed); check access with **Accès effectif** on FS01.

## 16.3 Departure

1. Ticket. Disable the account (do not delete yet).
2. Remove from GG groups, reset the password.
3. Move to a disabled-accounts OU; archive personal data; delete after the retention period.
4. GLPI: the account can no longer authenticate (AD refuses it); deactivate it in GLPI as well.

## 16.4 Restore

| Need | Procedure |
|---|---|
| A deleted file on FS01 | `wbadmin.msc` → **Récupérer → Fichiers et dossiers** ([chapter 10.5](10-backups-restore.md#105-checks-and-restore-test)) |
| Share definitions / ACLs | import `D:\CONFIG\partages.reg` · `icacls D:\ /restore D:\CONFIG\acl-partages.txt` |
| GLPI | reinstall packages, extract `glpi-files_*.tar.gz` at `/`, `gunzip -c glpi-db_*.sql.gz \| sudo mariadb glpi`, restart Apache (`glpicrypt.key` comes with `/etc/glpi`) |
| OPNsense | fresh install → **System → Configuration → Backups → Restore** → XML + password |
| Wazuh | certificates and passwords from `wazuh-install-files.tar` |
| A whole VM after a bad change | VMware snapshot → **Revenir à l'instantané** |
| The DC | Windows Server Backup bare-metal / system state recovery (one-DC lab: a snapshot rollback is also acceptable) |
| The CA | new server with the same name, AD CS role, then `certutil -restore` from `\\nas01\Sauvegardes\CA01` (key .p12 + database) and import `CertSvc-config.reg` ([chapter 14.13](14-pki-adcs.md#1413-back-up-the-ca)) |

## 16.5 GLPI ticket

Create (type, category, source, requester, urgency) → assign → follow-ups / tasks with duration → solution → approval or closure → knowledge-base article if the problem can come back.

## 16.6 Certificates

| Task | When / how |
|---|---|
| CRL validity | the full CRL is valid 1 week: start CA01 at least once a week (it republishes on its own), or run `certutil -crl` after a long shutdown |
| Domain controller certificate | renewed automatically by the auto-enrollment GPO |
| Web certificates (GLPI, OPNsense, Wazuh) | valid 1 year: new CSR on the device + `certreq` on CA01 about 6 weeks before expiry |
| Revoke a certificate | `certsrv.msc` → **Certificats délivrés** → right-click → **Révoquer**, then publish a new CRL |
| CA backup | after any change on the CA: `certutil -backup` + copy to the NAS ([chapter 14.13](14-pki-adcs.md#1413-back-up-the-ca)) |

---

← [Part 5 — Operations](15-acceptance-tests.md) · [Contents](README.md) · [17. Known problems and fixes](17-known-problems.md) →
