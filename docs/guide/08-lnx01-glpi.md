# 8. LNX01 — GLPI server

A Debian server (no desktop) running Apache, PHP and MariaDB for GLPI, linked to Active Directory, administered by SSH key only.

## 8.1 VM and Debian installation

| Field | Value |
|---|---|
| VM | 06 - LNX01 · Debian 13 (netinst ISO) · 2 vCPU · 2 GB · 20 GB · segment SRV20 |
| Installer network | DHCP fails (none in SRV20) → **Configurer vous-même le réseau**: 10.2.0.72/27 · gw 10.2.0.65 · DNS 10.2.0.70 |
| Hostname / domain | lnx01 / lab.local |
| Root password | leave empty → sudo is installed and given to your user |
| User | e.g. lnxadmin (admin, sudo) |
| Disk | assisted, whole disk, single partition |
| Software | ✗ desktop environment · ✓ SSH server · ✓ standard system utilities |

1. After reboot: `sudo apt update && sudo apt full-upgrade -y` and `sudo apt install -y open-vm-tools`.
2. On SRV-AD: A record `lnx01` → 10.2.0.72 with PTR.
3. From the host: `ping 10.2.0.72`.

## 8.2 Web stack

```bash
sudo apt install -y apache2 mariadb-server php libapache2-mod-php php-mysql php-curl php-gd \
  php-intl php-xml php-mbstring php-bcmath php-zip php-bz2 php-ldap php-opcache php-apcu
sudo mariadb-secure-installation
```

> 📝 **Note** — Recent GLPI versions require a recent PHP and MariaDB (for example GLPI 11 needs PHP ≥ 8.2 and MariaDB ≥ 10.6); Debian 13 ships newer versions of both. Check the release notes of the GLPI version you install for its exact requirements.

## 8.3 Database

```sql
sudo mariadb
CREATE DATABASE glpi CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'glpi'@'localhost' IDENTIFIED BY '<strong password>';
GRANT ALL PRIVILEGES ON glpi.* TO 'glpi'@'localhost';
GRANT SELECT ON mysql.time_zone_name TO 'glpi'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

```bash
mariadb-tzinfo-to-sql /usr/share/zoneinfo | sudo mariadb mysql
```

## 8.4 GLPI files (secure layout)

Download the latest release archive from the GitHub releases page of `glpi-project/glpi` (replace `X.Y.Z`). Configuration and data are moved outside the web folder: that layout is also what the backup script saves.

```bash
cd /tmp
wget https://github.com/glpi-project/glpi/releases/download/X.Y.Z/glpi-X.Y.Z.tgz
sudo tar xzf glpi-X.Y.Z.tgz -C /var/www/html/
sudo mkdir -p /etc/glpi /var/lib/glpi /var/log/glpi
sudo mv /var/www/html/glpi/config/* /etc/glpi/
sudo mv /var/www/html/glpi/files/* /var/lib/glpi/
```

Create `/var/www/html/glpi/inc/downstream.php`:

```php
<?php
define('GLPI_CONFIG_DIR', '/etc/glpi/');
if (file_exists(GLPI_CONFIG_DIR . '/local_define.php')) {
    require_once GLPI_CONFIG_DIR . '/local_define.php';
}
```

Create `/etc/glpi/local_define.php`:

```php
<?php
define('GLPI_VAR_DIR', '/var/lib/glpi');
define('GLPI_LOG_DIR', '/var/log/glpi');
```

```bash
sudo chown -R root:root /var/www/html/glpi
sudo chown -R www-data:www-data /etc/glpi /var/lib/glpi /var/log/glpi /var/www/html/glpi/marketplace
```

## 8.5 Apache virtual host

Create `/etc/apache2/sites-available/glpi.conf` — the document root must be `public`:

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

## 8.6 Web installer and hardening

1. From the host: http://10.2.0.72 → language → licence → **Installer** → requirements check → SQL server `localhost`, user `glpi`, its password → database `glpi` → finish.
2. Log in `glpi` (default password `glpi`). Change its password; disable `tech`, `normal`, `post-only` (**Administration → Utilisateurs**).
3. `sudo rm /var/www/html/glpi/install/install.php`
4. Home page: **Désactiver les données de démonstration**.
5. **Configuration → Générale**: URL de l'application = `http://lnx01.lab.local`.

> ⚠️ **Watch out** — Right after a reboot, Apache and MariaDB take a moment: if GLPI does not answer, wait one minute before investigating.

## 8.7 Link GLPI to Active Directory (LDAP)

Prerequisite: account `svc-glpi` in COMPTES-ADMINISTRATION (normal user, password never expires) and `php -m | grep ldap` shows `ldap`. **Configuration → Authentification → Annuaires LDAP → Ajouter**:

| Field | Value |
|---|---|
| Nom | AD lab.local |
| Serveur par défaut / Actif | Oui / Oui |
| Serveur / Port | srv-ad.lab.local / 389 — after [chapter 14](14-pki-adcs.md#148-ldaps-for-glpi): ldaps://srv-ad.lab.local / 636 |
| Filtre de connexion | `(&(objectClass=user)(objectCategory=person))` |
| BaseDN | `OU=UTILISATEURS,DC=lab,DC=local` (no spaces around commas) |
| DN du compte / mot de passe | `svc-glpi@lab.local` / its password |
| Champ de l'identifiant | samaccountname |

> ⚠️ **Watch out** — The filter with the AD matching rule `userAccountControl:1.2.840.113556.1.4.803:=2` is rejected by this GLPI version ("Bad search filter"). The simple filter above works; disabled accounts still cannot log in because AD refuses them. No spaces anywhere in a filter or DN.

1. Tab **Tester**: the 5 steps run automatically on opening (F5 to rerun); step 5 "Chercher" must be green.
2. **Administration → Utilisateurs → Liaison annuaire LDAP → Importation de nouveaux utilisateurs → Rechercher** → select → **Actions → Importer** (or let users be created at first login).
3. Login page: choose **Source de connexion** = AD lab.local for AD users, Base interne GLPI for `glpi`.

> 📝 **Note** — Port 389 sends the bind password in clear text. [Chapter 14](14-pki-adcs.md) adds the internal PKI and switches this link to LDAPS (636), encrypted with the domain controller's certificate.

![GLPI LDAP test](../screenshots/glpi-ldap-test.png)

![GLPI login with an AD account](../screenshots/18-glpi-ldap-login.png)

## 8.8 SSH by key, then firewall

1. On LNX01: `sudo adduser tech1` and `sudo usermod -aG sudo tech1`.
2. From the host (PowerShell): first login `ssh tech1@10.2.0.72` (answer yes), then `ssh-keygen -t ed25519 -C "tech1@admin-pc"` (answer n if a key already exists: reuse it).
3. Copy the public key (Windows has no `ssh-copy-id`):

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh tech1@10.2.0.72 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

4. `ssh tech1@10.2.0.72` → logs in without password. **Keep this session open.**
5. Create `/etc/ssh/sshd_config.d/10-novatech.conf` with `PermitRootLogin no` and `PubkeyAuthentication yes` → `sudo sshd -t` → `sudo systemctl restart ssh`.
6. Test in a second window. Only then add `PasswordAuthentication no` and `KbdInteractiveAuthentication no`, test the syntax, restart.

```bash
sudo sshd -T | grep -Ei 'permitrootlogin|passwordauthentication'   # both: no
ssh -o PubkeyAuthentication=no tech1@10.2.0.72                     # Permission denied (publickey)
```

Firewall — allow SSH **before** enabling ufw:

```bash
sudo apt install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 10.2.0.96/28 to any port 22 proto tcp
sudo ufw allow from 10.2.0.0/24 to any port 80 proto tcp   # GLPI: proxy and users, not the whole world
sudo ufw enable
sudo ufw status verbose
sudo ss -tlnp            # MariaDB 3306 on 127.0.0.1 only
```

> 📝 **Note** — Since v1.3 this firewall is managed by Ansible (`ufw.yml`, [chapter 20.10](20-auto01-ansible.md#2010-linux-baseline-time-and-host-firewall-v13)): port 80 is open to the lab (10.2.0.0/24) only — PROXY01 and the users — instead of from anywhere.

> ✅ **Check** — From CLT01: GLPI opens; `Test-NetConnection 10.2.0.72 -Port 22` → False. From the host: SSH works with the key.

![SSH key only](../screenshots/19-ssh-key-only.png)

---

← [7. CLT01 — client workstation](07-clt01-client.md) · [Contents](README.md) · [9. NAS01 — OpenMediaVault, RAID 1](09-nas01-omv.md) →
