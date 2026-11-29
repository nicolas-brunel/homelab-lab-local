# 12. DMZ — publier GLPI en HTTPS

Le seul serveur exposé à « Internet » est seul dans la DMZ. S'il est compromis, l'attaquant ne peut joindre que le port 80 de GLPI, le DNS et le port de l'agent SIEM — tout le reste est bloqué et journalisé.

```text
Exterieur (PC hote via le NAT VMware, 192.168.10.x)
     │ HTTPS 443
[ WAN OPNsense 192.168.10.136 ] NAT de destination 443 → 10.2.0.114
     │
DMZ 10.2.0.112/28 ── PROXY01 10.2.0.114 (Nginx, TLS)
     │ HTTP 80 uniquement
SERVEURS ── LNX01 10.2.0.72 (GLPI)
```

La partie réseau est déjà faite dans votre parcours. **Parcours A** : interface em4 ([2A.2](02-parcours-a-vmware-opnsense.md#2a2-installation-et-console)), alias ([2A.4](02-parcours-a-vmware-opnsense.md#2a4-alias)), règles DMZ ([2A.5](02-parcours-a-vmware-opnsense.md#2a5-règles-de-pare-feu)), GUI sur ADMIN uniquement et réseaux privés autorisés sur le WAN ([2A.7](02-parcours-a-vmware-opnsense.md#2a7-journalisation-exposition-de-la-gui-et-options-wan)), redirection de port ci-dessous. **Parcours B** : sous-interface G0/0.40 ([6B](02-parcours-b-cisco.md#6b-routeur--router-on-a-stick-et-relais-dhcp)), ACL-DMZ ([8B.2](02-parcours-b-cisco.md#8b2-dmz-vlan-40)), PAT statique 443 ([7B](02-parcours-b-cisco.md#7b-nat-et-publication-de-glpi)) — sautez le 12.3.

## 12.1 PROXY01

| Champ | Valeur |
|---|---|
| VM | 07 - PROXY01 · Debian 13 netinst · 1 vCPU · 1 Go · 10 Go · segment DMZ40 |
| Réseau | manuel : 10.2.0.114/28 · pass. 10.2.0.113 · DNS 10.2.0.70 · proxy01 / lab.local |
| Mot de passe root | vide (sudo pour l'utilisateur) |
| Logiciels | ✗ bureau · ✓ serveur SSH · ✓ utilitaires usuels |

Sur SRV-AD : enregistrement A `proxy01` → 10.2.0.114 avec PTR. Vérifiez ensuite l'isolement depuis PROXY01 :

```bash
sudo apt update && sudo apt install -y curl                                # Internet 80/443 : OK
getent hosts lnx01.lab.local                                               # DNS : 10.2.0.72
curl -I http://10.2.0.72                                                   # HTTP/1.1 200 OK, Server: Apache
timeout 3 bash -c '</dev/tcp/10.2.0.70/445' && echo OPEN || echo BLOCKED   # BLOCKED
timeout 3 bash -c '</dev/tcp/10.2.0.72/22' && echo OPEN || echo BLOCKED    # BLOCKED
```

![Isolement de la DMZ](../screenshots/25-dmz-isolation.png)

## 12.2 Nginx avec TLS

```bash
sudo apt install -y nginx
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/glpi.key -out /etc/ssl/certs/glpi.crt \
  -subj "/CN=glpi.lab.local" \
  -addext "subjectAltName=DNS:glpi.lab.local,IP:192.168.10.136"
```

`/etc/nginx/sites-available/glpi` :

```nginx
server {
    listen 80;
    server_name _;
    return 301 https://$host$request_uri;
}
server {
    listen 443 ssl;
    server_name _;
    ssl_certificate      /etc/ssl/certs/glpi.crt;
    ssl_certificate_key  /etc/ssl/private/glpi.key;
    ssl_protocols        TLSv1.2 TLSv1.3;
    server_tokens off;
    location / {
        proxy_pass http://10.2.0.72;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/glpi /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
curl -kI https://localhost          # 200 OK, "Server: nginx" sans version, pas d'Apache
```

> 💡 **Pourquoi** — `server_tokens off` et le proxy cachent la vraie version du serveur ; les en-têtes `X-Forwarded-*` transmettent à GLPI l'IP du visiteur et le schéma HTTPS. Le dossier de la clé privée n'est lisible que par root — « Permission non accordée » pour un utilisateur normal est attendu.

> 📝 **Note** — Le certificat contient l'IP WAN 192.168.10.136, obtenue par DHCP auprès de VMware. Si elle change, régénérez le certificat — ou donnez au WAN une adresse fixe (192.168.10.136/24, passerelle 192.168.10.2).

> 📝 **Note** — Ce certificat auto-signé est le point de départ. Le [chapitre 14.9](14-pki-adcs.md#149-certificat-https-pour-glpi-proxy01) le remplace par un certificat délivré par l'AC interne (LAB-ROOT-CA) : plus d'avertissement du navigateur.

## 12.3 Redirection de port

**Firewall → NAT → Destination NAT → +** :

| Champ | Valeur |
|---|---|
| Description | Publication GLPI via PROXY01 |
| Interface / Version / Protocol | WAN / IPv4 / TCP |
| Source | any |
| Destination / port | WAN address / HTTPS (443) |
| Redirect target IP / port | 10.2.0.114 / HTTPS (443) |
| Firewall rule | l'option qui enregistre la règle associée (pas « Manual ») |
| Log | ✓ (facultatif) |

> ✅ **Vérification** — **Firewall → Rules → WAN → Automatically generated rules** : pass TCP → 10.2.0.114:443 avec une icône de chaîne (la destination est l'adresse traduite : le NAT a lieu avant le filtrage). Depuis l'hôte : https://192.168.10.136 → avertissement de certificat → connexion GLPI → connectez-vous avec un compte AD. Les détails du certificat affichent CN = glpi.lab.local.

![NAT de destination OPNsense](../screenshots/opnsense-nat.png)

![GLPI en HTTPS via la DMZ](../screenshots/26-glpi-https-dmz.png)

Pour finir, installez l'agent Wazuh sur PROXY01 ([chapitre 11.4](11-siem01-wazuh.md#114-agents)) — le serveur exposé est celui qu'il faut le plus surveiller.

---

← [11. SIEM01 — Wazuh](11-siem01-wazuh.md) · [Sommaire](README.md) · [13. GLPI en service](13-glpi-en-service.md) →
