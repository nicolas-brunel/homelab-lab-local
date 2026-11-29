# 14. PKI — certificate authority, LDAPS and trusted certificates

Until now the lab had two weak points: GLPI sent the svc-glpi password to the domain controller in clear text (LDAP 389), and every web interface used a self-signed certificate (browser warnings). This chapter adds an internal PKI — the company's own certificate authority — to encrypt LDAP and issue trusted certificates, then puts the CA itself under SIEM monitoring.

## 14.1 Design

| Choice | Value | Why |
|---|---|---|
| Hierarchy | single tier: one Enterprise Root CA | simple, integrated with AD (templates, auto-enrollment) |
| Server | CA01, dedicated (never on the domain controller) | a CA is a tier-0 asset; a CA on a DC is a classic audit finding |
| Name | LAB-ROOT-CA | appears in every certificate and CRL URL — permanent, no spaces |
| Key / hash / validity | RSA 4096 · SHA-256 · 10 years | a root lives long; issued certificates are short (1 year) |
| Revocation | CRL (1 week) + delta CRL (1 day), published in AD (LDAP) and over HTTP | HTTP is needed by Linux, OPNsense and Wazuh |
| Certificates issued | domain controller (LDAPS) · glpi.lab.local · fw01.lab.local · siem01.lab.local | one per service, 1-year validity |

> 💡 **Why** — In production, mid-size and large organisations use two tiers: an offline root (powered off, often protected by an HSM) that only signs an online issuing CA. If the issuing CA is compromised, it is revoked and replaced without rebuilding trust everywhere. A single tier on a dedicated server is common and acceptable in small environments; an online responder (OCSP) can replace CRL downloads. Many companies now also use managed cloud PKI services instead of their own CA.

## 14.2 CA01 — VM and preparation

| Field | Value |
|---|---|
| VM | 09 - CA01 · Windows Server 2025 (Desktop Experience) · 2 vCPU · 2–3 GB · 60 GB · segment SRV20 · folder `C:\VMs\CA01` · library 01-Infrastructure |
| Name / IP | CA01 · 10.2.0.74/27 · gw 10.2.0.65 · DNS 10.2.0.70 |
| Domain | member of lab.local, computer object in OU SERVEURS |

1. VMware Tools → reboot · rename `CA01` → reboot · static IP · `nslookup lab.local`.
2. Join `lab.local` → reboot → log on as `LAB\Administrateur` (`whoami` must answer `lab\administrateur`).
3. On SRV-AD: move CA01 to OU SERVEURS; the A record `ca01` → 10.2.0.74 is created automatically.

> ⚠️ **Watch out** — **Final name and domain membership before AD CS.** Once the CA is installed, the server can no longer be renamed or moved to another domain. And configure AD CS logged on as `LAB\Administrateur` (member of **Administrateurs de l'entreprise**): with the local account, "AC d'entreprise" is greyed out and the wizard silently creates a standalone CA.

## 14.3 CAPolicy.inf

Created **before** the role, in `C:\Windows\CAPolicy.inf` (Notepad as administrator, type **Tous les fichiers** so it is not saved as `.inf.txt`):

```ini
[Version]
Signature="$Windows NT$"

[Certsrv_Server]
RenewalKeyLength=4096
RenewalValidityPeriod=Years
RenewalValidityPeriodUnits=10
CRLPeriod=Weeks
CRLPeriodUnits=1
CRLDeltaPeriod=Days
CRLDeltaPeriodUnits=1
LoadDefaultTemplates=0
```

`LoadDefaultTemplates=0`: the CA starts with no published template; only the ones needed are added (least privilege). The same file is in [`services/pki/CAPolicy.inf`](../../services/pki/CAPolicy.inf).

## 14.4 Install and configure AD CS

1. **Gérer → Ajouter des rôles et fonctionnalités → Services de certificats Active Directory** → role services **Autorité de certification** + **Inscription de l'autorité de certification via le Web** (installs IIS, which publishes the CRL over HTTP) → **Installer**.
2. Flag → **Configurer les services de certificats Active Directory**:

| Screen | Value |
|---|---|
| Type d'installation | AC d'entreprise |
| Type d'AC | AC racine |
| Clé privée / chiffrement | new key · RSA#Microsoft Software Key Storage Provider · 4096 · SHA256 |
| Nom de l'AC | LAB-ROOT-CA (suffix DC=lab,DC=local added automatically) |
| Validité | 10 ans · database paths by default |

> ✅ **Check** — `certutil -cainfo type` → *0 — racine d'entreprise*. In `certsrv.msc` the **Modèles de certificats** folder exists (it is missing on a standalone CA).

## 14.5 Publication (CRL, AIA)

IIS blocks the "+" of the delta CRL file name (`LAB-ROOT-CA+.crl`). Allow it (cmd as administrator):

```bat
%windir%\system32\inetsrv\appcmd set config "Default Web Site/CertEnroll" -section:system.webServer/security/requestFiltering -allowDoubleEscaping:true
```

1. `certsrv.msc` → LAB-ROOT-CA → **Propriétés → Extensions**: on the `http://…/CertEnroll/` lines, CDP has ✓ "Inclure dans les CRL… delta" and ✓ "Inclure dans l'extension CDP des certificats émis"; AIA has ✓ "Inclure dans l'extension AIA des certificats émis" (defaults).
2. **Certificats révoqués → Toutes les tâches → Publier → Nouvelle liste de révocation**.
3. `pkiview.msc`: every line OK (CA certificate, AIA #1/#2, CDP #1/#2, delta CRL #1/#2).

> ✅ **Check** — On any domain member, after `gpupdate /force`: `certlm.msc` → **Autorités de certification racines de confiance** → LAB-ROOT-CA is present. An Enterprise CA publishes its certificate in AD; every domain machine trusts it without manual installation.

![pkiview: all OK](../screenshots/pki-pkiview.png)

![Root trusted automatically](../screenshots/pki-root-trusted.png)

## 14.6 Certificate templates

| Template | How | Used for |
|---|---|---|
| Authentification Kerberos | publish the existing template: **Modèles de certificats → Nouveau → Modèle de certificat à délivrer** | domain controller certificate → LDAPS |
| LAB-Serveur-Web | **Modèles de certificats → Gérer → Serveur Web → Dupliquer le modèle**, then publish it | HTTPS certificates (GLPI, OPNsense, Wazuh) |

| Tab (LAB-Serveur-Web) | Setting |
|---|---|
| Compatibilité — first | CA Windows Server 2016 · recipient Windows 10 / Server 2016 (enables the Key Storage Provider) |
| Général | name LAB-Serveur-Web · validity 1 year · renewal 6 weeks |
| Traitement de la demande | ✓ Autoriser l'exportation de la clé privée |
| Chiffrement / Nom du sujet / Sécurité | RSA 2048, SHA256 · Fournir dans la demande · defaults |

> ⚠️ **Watch out** — Do not click **Appliquer** before typing the name: the template is saved and its name is locked for good. Microsoft templates are never edited — always duplicated.

![Published templates](../screenshots/pki-templates.png)

## 14.7 Auto-enrollment by GPO

1. **Gestion de stratégie de groupe** → lab.local → new GPO `GPO-DOMAINE-PKI-Inscription-Auto`, linked at the domain root.
2. **Configuration ordinateur → Stratégies → Paramètres Windows → Paramètres de sécurité → Stratégies de clé publique → Client des services de certificats – Inscription automatique**: Activé, ✓ renew expired / update pending / remove revoked, ✓ update certificates that use templates.
3. On SRV-AD: `gpupdate /force` then `certutil -pulse`.

> ✅ **Check** — `certsrv.msc` → **Certificats délivrés**: request from `LAB\SRV-AD$`, template Authentification Kerberos, valid 1 year. The domain controller enrolled on its own and will renew on its own.

![Auto-enrollment GPO](../screenshots/pki-autoenroll-gpo.png)

![Issued certificates](../screenshots/pki-issued-certs.png)

## 14.8 LDAPS for GLPI

The domain controller loads its new certificate and listens on 636. Test on SRV-AD with `ldp` → **Connexion → Se connecter** → srv-ad.lab.local, port 636, ✓ SSL → expected *Host supports SSL, SSL cipher strength = 256 bits · Established connection*.

![LDAPS with ldp](../screenshots/pki-ldaps-ldp.png)

LNX01 is not a domain member: it must be taught to trust LAB-ROOT-CA (the CA serves its certificate in DER, Linux expects PEM):

```bash
cd /tmp
wget http://ca01.lab.local/CertEnroll/CA01.lab.local_LAB-ROOT-CA.crt
openssl x509 -inform DER -in CA01.lab.local_LAB-ROOT-CA.crt -out LAB-ROOT-CA.crt
sudo cp LAB-ROOT-CA.crt /usr/local/share/ca-certificates/
sudo update-ca-certificates                                        # 1 added
openssl s_client -connect srv-ad.lab.local:636 -brief </dev/null   # Verification: OK
sudo systemctl restart apache2
```

GLPI → **Configuration → Authentification → Annuaires LDAP → AD lab.local**: Serveur `ldaps://srv-ad.lab.local`, Port `636`, "Utiliser TLS" **unticked** (that is STARTTLS on 389) → **Sauvegarder → Tester**.

> ✅ **Check** — **Tester**: "Connexion à srv-ad.lab.local sur le port 636 réussie" and the 5 steps green; log in as an AD user (source AD lab.local). The bind password now travels inside TLS.

![GLPI over LDAPS](../screenshots/pki-ldaps-glpi.png)

## 14.9 HTTPS certificate for GLPI (PROXY01)

Method used for every non-Windows device: the private key is generated on the device and never leaves it; only the request (CSR, public) goes to the CA.

```bash
sudo mkdir -p /etc/ssl/lab && cd /etc/ssl/lab
sudo openssl req -new -newkey rsa:2048 -nodes -keyout glpi.key -out glpi.csr \
  -subj "/CN=glpi.lab.local" \
  -addext "subjectAltName=DNS:glpi.lab.local,DNS:proxy01.lab.local,IP:192.168.10.136,IP:10.2.0.114"
sudo chmod 600 glpi.key
cat glpi.csr
```

On CA01: save the block as `C:\PKI\glpi.csr`, then (cmd as administrator):

```bat
certreq -submit -attrib "CertificateTemplate:LAB-Serveur-Web" C:\PKI\glpi.csr C:\PKI\glpi.cer
```

Open `glpi.cer` in Notepad, paste it on PROXY01 as `/etc/ssl/lab/glpi.crt` and check:

```bash
sudo openssl x509 -in glpi.crt -noout -subject -issuer -ext subjectAltName
sudo openssl x509 -in glpi.crt -noout -modulus | md5sum      # same value as the key
sudo openssl rsa -in glpi.key -noout -modulus | md5sum
```

In `/etc/nginx/sites-available/glpi`: `ssl_certificate /etc/ssl/lab/glpi.crt;` and `ssl_certificate_key /etc/ssl/lab/glpi.key;` → `sudo nginx -t && sudo systemctl reload nginx`. The old self-signed files stay in place for a rollback.

> 📝 **Note** — PROXY01 cannot download the root certificate from CA01: the DMZ is not allowed to reach the lab — the isolation works. Copy the root certificate by hand (it is public) into `/usr/local/share/ca-certificates/LAB-ROOT-CA.crt`, run `update-ca-certificates`, then `curl -sSI https://glpi.lab.local --resolve glpi.lab.local:443:127.0.0.1` → HTTP 200 with no certificate error.

1. Host PC (not a domain member): browse http://10.2.0.74/CertEnroll/CA01.lab.local_LAB-ROOT-CA.crt → **Installer un certificat → Ordinateur local → Autorités de certification racines de confiance**.
2. Optional: add `192.168.10.136 glpi.lab.local` to `C:\Windows\System32\drivers\etc\hosts`.
3. Close every Edge window, then open https://192.168.10.136 (or https://glpi.lab.local): padlock, no warning.

![GLPI with a trusted certificate](../screenshots/pki-glpi-https-trusted.png)

![Certificate chain](../screenshots/pki-cert-chain.png)

## 14.10 OPNsense web interface

1. **System → Trust → Authorities → +** → **Import an existing Certificate Authority** → paste LAB-ROOT-CA's certificate, no private key.
2. **System → Trust → Certificates → +** → Method **Create a Certificate Signing Request** · Server Certificate · RSA-2048 · SHA256 · CN `fw01.lab.local` · DNS `fw01.lab.local` · IP `10.2.0.97`.
3. Copy the CSR → sign it on CA01 with `certreq` (same command, `fw01.csr` / `fw01.cer`).
4. Edit the entry → Method **Import certificate (signed by CA)** → paste `fw01.cer` → **Save** (Issuer shows LAB-ROOT-CA).
5. **System → Settings → Administration → SSL Certificate** `fw01.lab.local` → **Save**.

> ⚠️ **Watch out** — If the new entry shows an empty Issuer and a lifetime, it was created as self-signed (wrong method). And "Invalid X509 certificate" on import means the `.csr` was pasted instead of the `.cer`: the block must start with `BEGIN CERTIFICATE`, without "REQUEST".

![OPNsense with a trusted certificate](../screenshots/pki-opnsense-trusted.png)

## 14.11 Wazuh dashboard

Wazuh keeps its own internal PKI between indexer, manager and dashboard — it is not touched. Only the certificate of the web interface (port 443) is replaced.

```bash
sudo mkdir -p /etc/ssl/lab && cd /etc/ssl/lab
sudo openssl req -new -newkey rsa:2048 -nodes -keyout siem01.key -out siem01.csr \
  -subj "/CN=siem01.lab.local" -addext "subjectAltName=DNS:siem01.lab.local,IP:10.2.0.102"
# sign siem01.csr on CA01, paste the result as /etc/ssl/lab/siem01.crt
sudo cp /etc/ssl/lab/siem01.crt /etc/wazuh-dashboard/certs/lab-dashboard.pem
sudo cp /etc/ssl/lab/siem01.key /etc/wazuh-dashboard/certs/lab-dashboard-key.pem
sudo chown wazuh-dashboard:wazuh-dashboard /etc/wazuh-dashboard/certs/lab-dashboard.pem /etc/wazuh-dashboard/certs/lab-dashboard-key.pem
sudo chmod 400 /etc/wazuh-dashboard/certs/lab-dashboard.pem /etc/wazuh-dashboard/certs/lab-dashboard-key.pem
sudo cp /etc/wazuh-dashboard/opensearch_dashboards.yml /etc/wazuh-dashboard/opensearch_dashboards.yml.bak
```

In `opensearch_dashboards.yml`, change only the file names of `server.ssl.key` (`lab-dashboard-key.pem`) and `server.ssl.certificate` (`lab-dashboard.pem`), then `sudo systemctl restart wazuh-dashboard` (30–60 s).

> ⚠️ **Watch out** — Use full file names: in `sudo chown … lab-dashboard*.pem`, the `*` is expanded by your shell, which cannot list the protected certs folder — the command then fails with "No such file". Rollback if the dashboard does not start: restore the `.bak` and restart.

![Wazuh with a trusted certificate](../screenshots/pki-wazuh-trusted.png)

## 14.12 Monitoring the CA with Wazuh

A CA is a tier-0 server: whoever controls it can issue a certificate in anyone's name. Two layers are needed, because CA auditing is off by default:

1. `certsrv.msc` → LAB-ROOT-CA → **Propriétés → Audit**: tick the 7 boxes → **Appliquer**.
2. Enable the matching audit subcategory (language-independent GUID):

```bat
auditpol /set /subcategory:"{0CCE9221-69AE-11D9-BED3-505054503030}" /success:enable /failure:enable
```

3. Install the Wazuh agent on CA01 (**Deploy new agent → Windows MSI** → name CA01) → `NET START Wazuh`.
4. The events reach Wazuh but no built-in rule raises them. Add custom rules on SIEM01 at the end of `/var/ossec/etc/rules/local_rules.xml` (back it up first) — also in [`services/wazuh/local_rules-adcs.xml`](../../services/wazuh/local_rules-adcs.xml):

```xml
<group name="windows,adcs,">
  <rule id="100200" level="5">
    <if_sid>60103</if_sid>
    <field name="win.system.eventID">^4880$|^4881$</field>
    <description>AD CS: Certificate Services started or stopped</description>
  </rule>
  <rule id="100201" level="5">
    <if_sid>60103</if_sid>
    <field name="win.system.eventID">^4887$</field>
    <description>AD CS: certificate issued by the CA</description>
  </rule>
  <rule id="100202" level="10">
    <if_sid>60103</if_sid>
    <field name="win.system.eventID">^4882$|^4885$|^4890$|^4899$|^4900$</field>
    <description>AD CS: CA security, configuration or template changed</description>
    <mitre><id>T1649</id></mitre>
  </rule>
  <rule id="100203" level="10">
    <if_sid>60103</if_sid>
    <field name="win.system.eventID">^4876$|^4877$</field>
    <description>AD CS: CA database and keys backed up or restored</description>
  </rule>
</group>
```

```bash
sudo /var/ossec/bin/wazuh-analysisd -t        # no output = syntax OK
sudo systemctl restart wazuh-manager
```

> ✅ **Check** — On CA01: `net stop certsvc && net start certsvc` → Threat Hunting, `rule.groups: adcs` → two alerts 100200, agent CA01. IDs 100000–120000 are reserved for custom rules; T1649 = MITRE "Steal or Forge Authentication Certificates".

![Wazuh custom AD CS rule](../screenshots/pki-wazuh-custom-rule.png)

## 14.13 Back up the CA

```bat
mkdir C:\CABackup
certutil -backup C:\CABackup                       (asks for a password protecting the .p12)
reg export HKLM\SYSTEM\CurrentControlSet\Services\CertSvc\Configuration C:\CABackup\CertSvc-config.reg
copy C:\Windows\CAPolicy.inf C:\CABackup\
net use \\nas01\Sauvegardes /user:nas01\SVC-Backup *
mkdir \\nas01\Sauvegardes\CA01
robocopy C:\CABackup \\nas01\Sauvegardes\CA01 /E /R:2 /W:5
net use * /delete
```

> 💡 **Why** — Without a backup, losing CA01 means rebuilding the whole PKI and redeploying trust everywhere. `/R:2 /W:5` stops robocopy from retrying a million times every 30 s when the share is unreachable. Store the `.p12` password in the password manager (*Lab › CA01 › CA backup*).

## 14.14 Checks

| Check | Expected |
|---|---|
| `pkiview.msc` | all OK |
| Certificats délivrés | SRV-AD$ (Kerberos), glpi, fw01, siem01 (LAB-Serveur-Web) |
| `ldp` on 636 / GLPI Tester | SSL 256 bits / port 636, 5 steps green |
| https://192.168.10.136 · https://10.2.0.97 · https://10.2.0.102 | padlock, chain LAB-ROOT-CA → service |
| Wazuh `rule.groups: adcs` | alerts from agent CA01 |
| `\\nas01\Sauvegardes\CA01` | LAB-ROOT-CA.p12, DataBase, CertSvc-config.reg, CAPolicy.inf |

---

← [13. GLPI in use](13-glpi-in-use.md) · [Contents](README.md) · [Part 5 — Operations](15-acceptance-tests.md) →
