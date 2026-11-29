# 14. PKI — autorité de certification, LDAPS et certificats de confiance

Jusqu'ici, le lab avait deux points faibles : GLPI envoyait le mot de passe de svc-glpi au contrôleur de domaine en clair (LDAP 389), et chaque interface web utilisait un certificat auto-signé (avertissements du navigateur). Ce chapitre ajoute une PKI interne — l'autorité de certification de l'entreprise — pour chiffrer LDAP et délivrer des certificats de confiance, puis place l'AC elle-même sous la surveillance du SIEM.

## 14.1 Architecture

| Choix | Valeur | Pourquoi |
|---|---|---|
| Hiérarchie | un seul niveau : une AC racine d'entreprise | simple, intégrée à l'AD (modèles, inscription automatique) |
| Serveur | CA01, dédié (jamais sur le contrôleur de domaine) | une AC est un actif de niveau 0 ; une AC sur un DC est un constat d'audit classique |
| Nom | LAB-ROOT-CA | apparaît dans chaque certificat et dans les URL de la CRL — définitif, sans espace |
| Clé / hachage / validité | RSA 4096 · SHA-256 · 10 ans | une racine vit longtemps ; les certificats délivrés sont courts (1 an) |
| Révocation | CRL (1 semaine) + CRL delta (1 jour), publiées dans l'AD (LDAP) et en HTTP | le HTTP est nécessaire pour Linux, OPNsense et Wazuh |
| Certificats délivrés | contrôleur de domaine (LDAPS) · glpi.lab.local · fw01.lab.local · siem01.lab.local | un par service, validité 1 an |

> 💡 **Pourquoi** — En production, les moyennes et grandes organisations utilisent deux niveaux : une racine hors ligne (éteinte, souvent protégée par un HSM) qui ne signe qu'une AC émettrice en ligne. Si l'AC émettrice est compromise, on la révoque et on la remplace sans reconstruire la confiance partout. Un seul niveau sur un serveur dédié est courant et acceptable dans les petits environnements ; un répondeur en ligne (OCSP) peut remplacer le téléchargement des CRL. Beaucoup d'entreprises utilisent aussi désormais des services de PKI gérés dans le cloud au lieu de leur propre AC.

## 14.2 CA01 — VM et préparation

| Champ | Valeur |
|---|---|
| VM | 09 - CA01 · Windows Server 2025 (expérience de bureau) · 2 vCPU · 2–3 Go · 60 Go · segment SRV20 · dossier `C:\VMs\CA01` · bibliothèque 01-Infrastructure |
| Nom / IP | CA01 · 10.2.0.74/27 · pass. 10.2.0.65 · DNS 10.2.0.70 |
| Domaine | membre de lab.local, objet ordinateur dans l'UO SERVEURS |

1. VMware Tools → redémarrage · renommer `CA01` → redémarrage · IP fixe · `nslookup lab.local`.
2. Rejoindre `lab.local` → redémarrage → session `LAB\Administrateur` (`whoami` doit répondre `lab\administrateur`).
3. Sur SRV-AD : déplacer CA01 dans l'UO SERVEURS ; l'enregistrement A `ca01` → 10.2.0.74 se crée tout seul.

> ⚠️ **Attention** — **Nom définitif et domaine avant AD CS.** Une fois l'AC installée, le serveur ne peut plus être renommé ni changer de domaine. Et configurez AD CS en session `LAB\Administrateur` (membre des **Administrateurs de l'entreprise**) : avec le compte local, « AC d'entreprise » est grisée et l'assistant crée sans prévenir une AC autonome.

## 14.3 CAPolicy.inf

Créé **avant** le rôle, dans `C:\Windows\CAPolicy.inf` (Bloc-notes en administrateur, type **Tous les fichiers** pour ne pas obtenir un `.inf.txt`) :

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

`LoadDefaultTemplates=0` : l'AC démarre sans aucun modèle publié ; on n'ajoute que ceux dont on a besoin (moindre privilège). Le même fichier est dans [`services/pki/CAPolicy.inf`](../../services/pki/CAPolicy.inf).

## 14.4 Installer et configurer AD CS

1. **Gérer → Ajouter des rôles et fonctionnalités → Services de certificats Active Directory** → services de rôle **Autorité de certification** + **Inscription de l'autorité de certification via le Web** (installe IIS, qui publie la CRL en HTTP) → **Installer**.
2. Drapeau → **Configurer les services de certificats Active Directory** :

| Écran | Valeur |
|---|---|
| Type d'installation | AC d'entreprise |
| Type d'AC | AC racine |
| Clé privée / chiffrement | nouvelle clé · RSA#Microsoft Software Key Storage Provider · 4096 · SHA256 |
| Nom de l'AC | LAB-ROOT-CA (suffixe DC=lab,DC=local ajouté automatiquement) |
| Validité | 10 ans · chemins de la base par défaut |

> ✅ **Vérification** — `certutil -cainfo type` → *0 — racine d'entreprise*. Dans `certsrv.msc`, le dossier **Modèles de certificats** existe (il manque sur une AC autonome).

## 14.5 Publication (CRL, AIA)

IIS bloque le « + » du nom de fichier de la CRL delta (`LAB-ROOT-CA+.crl`). On l'autorise (cmd en administrateur) :

```bat
%windir%\system32\inetsrv\appcmd set config "Default Web Site/CertEnroll" -section:system.webServer/security/requestFiltering -allowDoubleEscaping:true
```

1. `certsrv.msc` → LAB-ROOT-CA → **Propriétés → Extensions** : sur les lignes `http://…/CertEnroll/`, la CDP a ✓ « Inclure dans les CRL… delta » et ✓ « Inclure dans l'extension CDP des certificats émis » ; l'AIA a ✓ « Inclure dans l'extension AIA des certificats émis » (valeurs par défaut).
2. **Certificats révoqués → Toutes les tâches → Publier → Nouvelle liste de révocation**.
3. `pkiview.msc` : toutes les lignes OK (certificat de l'AC, AIA #1/#2, CDP #1/#2, CRL delta #1/#2).

> ✅ **Vérification** — Sur n'importe quel membre du domaine, après `gpupdate /force` : `certlm.msc` → **Autorités de certification racines de confiance** → LAB-ROOT-CA est présente. Une AC d'entreprise publie son certificat dans l'AD ; chaque machine du domaine lui fait confiance sans installation manuelle.

![pkiview : tout OK](../screenshots/pki-pkiview.png)

![Racine approuvée automatiquement](../screenshots/pki-root-trusted.png)

## 14.6 Modèles de certificats

| Modèle | Comment | Sert à |
|---|---|---|
| Authentification Kerberos | publier le modèle existant : **Modèles de certificats → Nouveau → Modèle de certificat à délivrer** | certificat du contrôleur de domaine → LDAPS |
| LAB-Serveur-Web | **Modèles de certificats → Gérer → Serveur Web → Dupliquer le modèle**, puis le publier | certificats HTTPS (GLPI, OPNsense, Wazuh) |

| Onglet (LAB-Serveur-Web) | Réglage |
|---|---|
| Compatibilité — en premier | AC Windows Server 2016 · destinataire Windows 10 / Server 2016 (active le fournisseur de stockage de clés) |
| Général | nom LAB-Serveur-Web · validité 1 an · renouvellement 6 semaines |
| Traitement de la demande | ✓ Autoriser l'exportation de la clé privée |
| Chiffrement / Nom du sujet / Sécurité | RSA 2048, SHA256 · Fournir dans la demande · par défaut |

> ⚠️ **Attention** — Ne cliquez pas sur **Appliquer** avant d'avoir tapé le nom : le modèle est enregistré et son nom est figé définitivement. On ne modifie jamais les modèles Microsoft — on les duplique toujours.

![Modèles publiés](../screenshots/pki-templates.png)

## 14.7 Inscription automatique par GPO

1. **Gestion de stratégie de groupe** → lab.local → nouvelle GPO `GPO-DOMAINE-PKI-Inscription-Auto`, liée à la racine du domaine.
2. **Configuration ordinateur → Stratégies → Paramètres Windows → Paramètres de sécurité → Stratégies de clé publique → Client des services de certificats – Inscription automatique** : Activé, ✓ renouveler les certificats expirés / en attente / révoqués, ✓ mettre à jour les certificats qui utilisent les modèles.
3. Sur SRV-AD : `gpupdate /force` puis `certutil -pulse`.

> ✅ **Vérification** — `certsrv.msc` → **Certificats délivrés** : demande de `LAB\SRV-AD$`, modèle Authentification Kerberos, valable 1 an. Le contrôleur de domaine s'est inscrit tout seul et se renouvellera tout seul.

![GPO d'inscription automatique](../screenshots/pki-autoenroll-gpo.png)

![Certificats délivrés](../screenshots/pki-issued-certs.png)

## 14.8 LDAPS pour GLPI

Le contrôleur de domaine charge son nouveau certificat et écoute sur le 636. Test sur SRV-AD avec `ldp` → **Connexion → Se connecter** → srv-ad.lab.local, port 636, ✓ SSL → attendu *Host supports SSL, SSL cipher strength = 256 bits · Established connection*.

![LDAPS avec ldp](../screenshots/pki-ldaps-ldp.png)

LNX01 n'est pas membre du domaine : il faut lui apprendre à faire confiance à LAB-ROOT-CA (l'AC sert son certificat en DER, Linux attend du PEM) :

```bash
cd /tmp
wget http://ca01.lab.local/CertEnroll/CA01.lab.local_LAB-ROOT-CA.crt
openssl x509 -inform DER -in CA01.lab.local_LAB-ROOT-CA.crt -out LAB-ROOT-CA.crt
sudo cp LAB-ROOT-CA.crt /usr/local/share/ca-certificates/
sudo update-ca-certificates                                        # 1 added
openssl s_client -connect srv-ad.lab.local:636 -brief </dev/null   # Verification: OK
sudo systemctl restart apache2
```

GLPI → **Configuration → Authentification → Annuaires LDAP → AD lab.local** : Serveur `ldaps://srv-ad.lab.local`, Port `636`, « Utiliser TLS » **décoché** (c'est STARTTLS sur le 389) → **Sauvegarder → Tester**.

> ✅ **Vérification** — **Tester** : « Connexion à srv-ad.lab.local sur le port 636 réussie » et les 5 étapes vertes ; connexion avec un utilisateur AD (source AD lab.local). Le mot de passe de liaison voyage désormais dans TLS.

![GLPI en LDAPS](../screenshots/pki-ldaps-glpi.png)

## 14.9 Certificat HTTPS pour GLPI (PROXY01)

Méthode utilisée pour tout équipement non Windows : la clé privée est générée sur l'équipement et ne le quitte jamais ; seule la demande (CSR, publique) va à l'AC.

```bash
sudo mkdir -p /etc/ssl/lab && cd /etc/ssl/lab
sudo openssl req -new -newkey rsa:2048 -nodes -keyout glpi.key -out glpi.csr \
  -subj "/CN=glpi.lab.local" \
  -addext "subjectAltName=DNS:glpi.lab.local,DNS:proxy01.lab.local,IP:192.168.10.136,IP:10.2.0.114"
sudo chmod 600 glpi.key
cat glpi.csr
```

Sur CA01 : enregistrez le bloc dans `C:\PKI\glpi.csr`, puis (cmd en administrateur) :

```bat
certreq -submit -attrib "CertificateTemplate:LAB-Serveur-Web" C:\PKI\glpi.csr C:\PKI\glpi.cer
```

Ouvrez `glpi.cer` dans le Bloc-notes, collez-le sur PROXY01 dans `/etc/ssl/lab/glpi.crt` et vérifiez :

```bash
sudo openssl x509 -in glpi.crt -noout -subject -issuer -ext subjectAltName
sudo openssl x509 -in glpi.crt -noout -modulus | md5sum      # même valeur que la clé
sudo openssl rsa -in glpi.key -noout -modulus | md5sum
```

Dans `/etc/nginx/sites-available/glpi` : `ssl_certificate /etc/ssl/lab/glpi.crt;` et `ssl_certificate_key /etc/ssl/lab/glpi.key;` → `sudo nginx -t && sudo systemctl reload nginx`. Les anciens fichiers auto-signés restent en place pour un retour arrière.

> 📝 **Note** — PROXY01 ne peut pas télécharger le certificat racine sur CA01 : la DMZ n'a pas le droit de joindre le lab — l'isolement fonctionne. Copiez à la main le certificat racine (il est public) dans `/usr/local/share/ca-certificates/LAB-ROOT-CA.crt`, lancez `update-ca-certificates`, puis `curl -sSI https://glpi.lab.local --resolve glpi.lab.local:443:127.0.0.1` → HTTP 200 sans erreur de certificat.

1. PC hôte (non membre du domaine) : ouvrez http://10.2.0.74/CertEnroll/CA01.lab.local_LAB-ROOT-CA.crt → **Installer un certificat → Ordinateur local → Autorités de certification racines de confiance**.
2. Facultatif : ajoutez `192.168.10.136 glpi.lab.local` à `C:\Windows\System32\drivers\etc\hosts`.
3. Fermez toutes les fenêtres d'Edge, puis ouvrez https://192.168.10.136 (ou https://glpi.lab.local) : cadenas, aucun avertissement.

![GLPI avec un certificat de confiance](../screenshots/pki-glpi-https-trusted.png)

![Chaîne de certification](../screenshots/pki-cert-chain.png)

## 14.10 Interface web d'OPNsense

1. **System → Trust → Authorities → +** → **Import an existing Certificate Authority** → collez le certificat de LAB-ROOT-CA, sans clé privée.
2. **System → Trust → Certificates → +** → Method **Create a Certificate Signing Request** · Server Certificate · RSA-2048 · SHA256 · CN `fw01.lab.local` · DNS `fw01.lab.local` · IP `10.2.0.97`.
3. Copiez la CSR → signez-la sur CA01 avec `certreq` (même commande, `fw01.csr` / `fw01.cer`).
4. Modifiez l'entrée → Method **Import certificate (signed by CA)** → collez `fw01.cer` → **Save** (Issuer affiche LAB-ROOT-CA).
5. **System → Settings → Administration → SSL Certificate** `fw01.lab.local` → **Save**.

> ⚠️ **Attention** — Si la nouvelle entrée affiche un Issuer vide et une durée de vie, elle a été créée en auto-signée (mauvaise méthode). Et « Invalid X509 certificate » à l'import signifie que la `.csr` a été collée au lieu de la `.cer` : le bloc doit commencer par `BEGIN CERTIFICATE`, sans « REQUEST ».

![OPNsense avec un certificat de confiance](../screenshots/pki-opnsense-trusted.png)

## 14.11 Tableau de bord Wazuh

Wazuh garde sa propre PKI interne entre l'indexeur, le manager et le tableau de bord — on n'y touche pas. Seul le certificat de l'interface web (port 443) est remplacé.

```bash
sudo mkdir -p /etc/ssl/lab && cd /etc/ssl/lab
sudo openssl req -new -newkey rsa:2048 -nodes -keyout siem01.key -out siem01.csr \
  -subj "/CN=siem01.lab.local" -addext "subjectAltName=DNS:siem01.lab.local,IP:10.2.0.102"
# signer siem01.csr sur CA01, coller le résultat dans /etc/ssl/lab/siem01.crt
sudo cp /etc/ssl/lab/siem01.crt /etc/wazuh-dashboard/certs/lab-dashboard.pem
sudo cp /etc/ssl/lab/siem01.key /etc/wazuh-dashboard/certs/lab-dashboard-key.pem
sudo chown wazuh-dashboard:wazuh-dashboard /etc/wazuh-dashboard/certs/lab-dashboard.pem /etc/wazuh-dashboard/certs/lab-dashboard-key.pem
sudo chmod 400 /etc/wazuh-dashboard/certs/lab-dashboard.pem /etc/wazuh-dashboard/certs/lab-dashboard-key.pem
sudo cp /etc/wazuh-dashboard/opensearch_dashboards.yml /etc/wazuh-dashboard/opensearch_dashboards.yml.bak
```

Dans `opensearch_dashboards.yml`, ne changez que les noms de fichiers de `server.ssl.key` (`lab-dashboard-key.pem`) et `server.ssl.certificate` (`lab-dashboard.pem`), puis `sudo systemctl restart wazuh-dashboard` (30–60 s).

> ⚠️ **Attention** — Utilisez les noms complets : dans `sudo chown … lab-dashboard*.pem`, le `*` est développé par votre shell, qui ne peut pas lister le dossier certs protégé — la commande échoue alors avec « No such file ». Retour arrière si le tableau de bord ne démarre pas : restaurez le `.bak` et redémarrez.

![Wazuh avec un certificat de confiance](../screenshots/pki-wazuh-trusted.png)

## 14.12 Superviser l'AC avec Wazuh

Une AC est un serveur de niveau 0 : qui la contrôle peut délivrer un certificat au nom de n'importe qui. Il faut deux couches, car l'audit de l'AC est désactivé par défaut :

1. `certsrv.msc` → LAB-ROOT-CA → **Propriétés → Audit** : cochez les 7 cases → **Appliquer**.
2. Activez la sous-catégorie d'audit correspondante (GUID indépendant de la langue) :

```bat
auditpol /set /subcategory:"{0CCE9221-69AE-11D9-BED3-505054503030}" /success:enable /failure:enable
```

3. Installez l'agent Wazuh sur CA01 (**Deploy new agent → Windows MSI** → nom CA01) → `NET START Wazuh`.
4. Les événements arrivent à Wazuh mais aucune règle intégrée ne les remonte. Ajoutez des règles personnalisées sur SIEM01, à la fin de `/var/ossec/etc/rules/local_rules.xml` (sauvegarde d'abord) — aussi dans [`services/wazuh/local_rules-adcs.xml`](../../services/wazuh/local_rules-adcs.xml) :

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
sudo /var/ossec/bin/wazuh-analysisd -t        # aucune sortie = syntaxe OK
sudo systemctl restart wazuh-manager
```

> ✅ **Vérification** — Sur CA01 : `net stop certsvc && net start certsvc` → Threat Hunting, `rule.groups: adcs` → deux alertes 100200, agent CA01. Les ID 100000–120000 sont réservés aux règles personnalisées ; T1649 = MITRE « Steal or Forge Authentication Certificates ».

![Règle Wazuh personnalisée AD CS](../screenshots/pki-wazuh-custom-rule.png)

## 14.13 Sauvegarder l'AC

```bat
mkdir C:\CABackup
certutil -backup C:\CABackup                       (demande un mot de passe qui protège le .p12)
reg export HKLM\SYSTEM\CurrentControlSet\Services\CertSvc\Configuration C:\CABackup\CertSvc-config.reg
copy C:\Windows\CAPolicy.inf C:\CABackup\
net use \\nas01\Sauvegardes /user:nas01\SVC-Backup *
mkdir \\nas01\Sauvegardes\CA01
robocopy C:\CABackup \\nas01\Sauvegardes\CA01 /E /R:2 /W:5
net use * /delete
```

> 💡 **Pourquoi** — Sans sauvegarde, perdre CA01 oblige à reconstruire toute la PKI et à redéployer la confiance partout. `/R:2 /W:5` empêche robocopy de réessayer un million de fois toutes les 30 s quand le partage est injoignable. Rangez le mot de passe du `.p12` dans le gestionnaire (*Lab › CA01 › sauvegarde AC*).

## 14.14 Vérifications

| Vérification | Attendu |
|---|---|
| `pkiview.msc` | tout OK |
| Certificats délivrés | SRV-AD$ (Kerberos), glpi, fw01, siem01 (LAB-Serveur-Web) |
| `ldp` sur 636 / Tester de GLPI | SSL 256 bits / port 636, 5 étapes vertes |
| https://192.168.10.136 · https://10.2.0.97 · https://10.2.0.102 | cadenas, chaîne LAB-ROOT-CA → service |
| Wazuh `rule.groups: adcs` | alertes de l'agent CA01 |
| `\\nas01\Sauvegardes\CA01` | LAB-ROOT-CA.p12, DataBase, CertSvc-config.reg, CAPolicy.inf |

---

← [13. GLPI en service](13-glpi-en-service.md) · [Sommaire](README.md) · [Partie 5 — Exploitation](15-recette.md) →
