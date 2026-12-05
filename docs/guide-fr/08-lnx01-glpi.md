# 8. LNX01 — serveur GLPI

Un serveur Debian (sans interface graphique) qui fait tourner Apache, PHP et MariaDB pour GLPI, relié à l'Active Directory et administré uniquement par clé SSH.

## 8.1 VM et installation de Debian

| Champ | Valeur |
|---|---|
| VM | 06 - LNX01 · Debian 13 (ISO netinst) · 2 vCPU · 2 Go · 20 Go · segment SRV20 |
| Réseau de l'installeur | le DHCP échoue (aucun dans SRV20) → **Configurer vous-même le réseau** : 10.2.0.72/27 · pass. 10.2.0.65 · DNS 10.2.0.70 |
| Nom de machine / domaine | lnx01 / lab.local |
| Mot de passe root | laisser vide → sudo est installé et donné à votre utilisateur |
| Utilisateur | ex. lnxadmin (admin, sudo) |
| Disque | assisté, disque entier, une seule partition |
| Logiciels | ✗ environnement de bureau · ✓ serveur SSH · ✓ utilitaires usuels du système |

1. Après le redémarrage : `sudo apt update && sudo apt full-upgrade -y` et `sudo apt install -y open-vm-tools`.
2. Sur SRV-AD : enregistrement A `lnx01` → 10.2.0.72 avec PTR.
3. Depuis l'hôte : `ping 10.2.0.72`.

## 8.2 Pile web

```bash
sudo apt install -y apache2 mariadb-server php libapache2-mod-php php-mysql php-curl php-gd \
  php-intl php-xml php-mbstring php-bcmath php-zip php-bz2 php-ldap php-opcache php-apcu
sudo mariadb-secure-installation
```

> 📝 **Note** — Les versions récentes de GLPI demandent un PHP et un MariaDB récents (par exemple, GLPI 11 demande PHP ≥ 8.2 et MariaDB ≥ 10.6) ; Debian 13 fournit des versions plus récentes des deux. Vérifiez les notes de version de la version de GLPI que vous installez pour ses prérequis exacts.

## 8.3 Base de données

```sql
sudo mariadb
CREATE DATABASE glpi CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'glpi'@'localhost' IDENTIFIED BY '<mot de passe fort>';
GRANT ALL PRIVILEGES ON glpi.* TO 'glpi'@'localhost';
GRANT SELECT ON mysql.time_zone_name TO 'glpi'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

```bash
mariadb-tzinfo-to-sql /usr/share/zoneinfo | sudo mariadb mysql
```

## 8.4 Fichiers GLPI (organisation sécurisée)

Téléchargez la dernière archive depuis la page des releases GitHub de `glpi-project/glpi` (remplacez `X.Y.Z`). La configuration et les données sont déplacées hors du dossier web : c'est aussi cette organisation que le script de sauvegarde enregistre.

```bash
cd /tmp
wget https://github.com/glpi-project/glpi/releases/download/X.Y.Z/glpi-X.Y.Z.tgz
sudo tar xzf glpi-X.Y.Z.tgz -C /var/www/html/
sudo mkdir -p /etc/glpi /var/lib/glpi /var/log/glpi
sudo mv /var/www/html/glpi/config/* /etc/glpi/
sudo mv /var/www/html/glpi/files/* /var/lib/glpi/
```

Créez `/var/www/html/glpi/inc/downstream.php` :

```php
<?php
define('GLPI_CONFIG_DIR', '/etc/glpi/');
if (file_exists(GLPI_CONFIG_DIR . '/local_define.php')) {
    require_once GLPI_CONFIG_DIR . '/local_define.php';
}
```

Créez `/etc/glpi/local_define.php` :

```php
<?php
define('GLPI_VAR_DIR', '/var/lib/glpi');
define('GLPI_LOG_DIR', '/var/log/glpi');
```

```bash
sudo chown -R root:root /var/www/html/glpi
sudo chown -R www-data:www-data /etc/glpi /var/lib/glpi /var/log/glpi /var/www/html/glpi/marketplace
```

## 8.5 Hôte virtuel Apache

Créez `/etc/apache2/sites-available/glpi.conf` — la racine du site doit être `public` :

```apache
<VirtualHost *:80>
    ServerName lnx01.lab.local
    DocumentRoot /var/www/html/glpi/public
    <Directory /var/www/html/glpi/public>
        Require all granted
        RewriteEngine On
        RewriteCond %{HTTP:Authorization} ^(.+)$
        RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^(.*)$ index.php [QSA,L]
    </Directory>
</VirtualHost>
```

```bash
sudo a2enmod rewrite
sudo a2dissite 000-default
sudo a2ensite glpi
sudo sed -i 's/^session.cookie_httponly =.*/session.cookie_httponly = On/' /etc/php/*/apache2/php.ini
sudo systemctl restart apache2
```

## 8.6 Installeur web et durcissement

1. Depuis l'hôte : http://10.2.0.72 → langue → licence → **Installer** → vérification des prérequis → serveur SQL `localhost`, utilisateur `glpi`, son mot de passe → base `glpi` → terminer.
2. Connectez-vous en `glpi` (mot de passe par défaut `glpi`). Changez son mot de passe ; désactivez `tech`, `normal`, `post-only` (**Administration → Utilisateurs**).
3. `sudo rm /var/www/html/glpi/install/install.php`
4. Page d'accueil : **Désactiver les données de démonstration**.
5. **Configuration → Générale** : URL de l'application = `http://lnx01.lab.local`.

> ⚠️ **Attention** — Juste après un redémarrage, Apache et MariaDB mettent un moment à démarrer : si GLPI ne répond pas, attendez une minute avant de chercher la panne.

## 8.7 Relier GLPI à l'Active Directory (LDAP)

Prérequis : compte `svc-glpi` dans COMPTES-ADMINISTRATION (utilisateur normal, mot de passe qui n'expire jamais) et `php -m | grep ldap` affiche `ldap`. **Configuration → Authentification → Annuaires LDAP → Ajouter** :

| Champ | Valeur |
|---|---|
| Nom | AD lab.local |
| Serveur par défaut / Actif | Oui / Oui |
| Serveur / Port | srv-ad.lab.local / 389 — après le [chapitre 14](14-pki-adcs.md#148-ldaps-pour-glpi) : ldaps://srv-ad.lab.local / 636 |
| Filtre de connexion | `(&(objectClass=user)(objectCategory=person))` |
| BaseDN | `OU=UTILISATEURS,DC=lab,DC=local` (pas d'espaces autour des virgules) |
| DN du compte / mot de passe | `svc-glpi@lab.local` / son mot de passe |
| Champ de l'identifiant | samaccountname |

> ⚠️ **Attention** — Le filtre avec la règle de correspondance AD `userAccountControl:1.2.840.113556.1.4.803:=2` est refusé par cette version de GLPI (« Bad search filter »). Le filtre simple ci-dessus fonctionne ; les comptes désactivés ne peuvent toujours pas se connecter, car l'AD les refuse. Aucun espace dans un filtre ou un DN.

1. Onglet **Tester** : les 5 étapes se lancent à l'ouverture (F5 pour relancer) ; l'étape 5 « Chercher » doit être verte.
2. **Administration → Utilisateurs → Liaison annuaire LDAP → Importation de nouveaux utilisateurs → Rechercher** → sélectionner → **Actions → Importer** (ou laisser les comptes se créer à la première connexion).
3. Page de connexion : choisissez **Source de connexion** = AD lab.local pour les utilisateurs AD, Base interne GLPI pour `glpi`.

> 📝 **Note** — Le port 389 envoie le mot de passe de liaison en clair. Le [chapitre 14](14-pki-adcs.md) ajoute la PKI interne et passe cette liaison en LDAPS (636), chiffrée avec le certificat du contrôleur de domaine.

![Test LDAP de GLPI](../screenshots/glpi-ldap-test.png)

![Connexion GLPI avec un compte AD](../screenshots/18-glpi-ldap-login.png)

## 8.8 SSH par clé, puis pare-feu

1. Sur LNX01 : `sudo adduser tech1` et `sudo usermod -aG sudo tech1`.
2. Depuis l'hôte (PowerShell) : première connexion `ssh tech1@10.2.0.72` (répondre yes), puis `ssh-keygen -t ed25519 -C "tech1@admin-pc"` (répondre n si une clé existe déjà : on la réutilise).
3. Copiez la clé publique (Windows n'a pas `ssh-copy-id`) :

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh tech1@10.2.0.72 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

4. `ssh tech1@10.2.0.72` → connexion sans mot de passe. **Gardez cette session ouverte.**
5. Créez `/etc/ssh/sshd_config.d/10-novatech.conf` avec `PermitRootLogin no` et `PubkeyAuthentication yes` → `sudo sshd -t` → `sudo systemctl restart ssh`.
6. Testez dans une deuxième fenêtre. Seulement ensuite, ajoutez `PasswordAuthentication no` et `KbdInteractiveAuthentication no`, testez la syntaxe, redémarrez le service.

```bash
sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'   # les deux : no
ssh -o PubkeyAuthentication=no tech1@10.2.0.72                     # Permission denied (publickey)
```

Pare-feu — autorisez SSH **avant** d'activer ufw :

```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 10.2.0.96/28 to any port 22 proto tcp
sudo ufw allow from 10.2.0.0/24 to any port 80 proto tcp   # GLPI: proxy and users, not the whole world
sudo ufw enable
sudo ufw status verbose
sudo ss -tlnp            # MariaDB 3306 sur 127.0.0.1 uniquement
```

> 📝 **Note** — Depuis la v1.3, ce pare-feu est géré par Ansible (`ufw.yml`, [chapitre 20.10](20-auto01-ansible.md#2010-socle-linux--heure-et-pare-feu-local-v13)) : le port 80 n'est ouvert qu'au lab (10.2.0.0/24) — PROXY01 et les utilisateurs — au lieu de partout.

> ✅ **Vérification** — Depuis CLT01 : GLPI s'ouvre ; `Test-NetConnection 10.2.0.72 -Port 22` → False. Depuis l'hôte : SSH fonctionne avec la clé.

![SSH par clé uniquement](../screenshots/19-ssh-key-only.png)

---

← [7. CLT01 — poste client](07-clt01-poste-client.md) · [Sommaire](README.md) · [9. NAS01 — OpenMediaVault, RAID 1](09-nas01-omv.md) →
