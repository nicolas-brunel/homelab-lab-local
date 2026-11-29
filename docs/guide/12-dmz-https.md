# 12. DMZ — publishing GLPI over HTTPS

The only server exposed to the "Internet" sits alone in the DMZ. If it is compromised, the attacker can only reach GLPI's port 80, the DNS and the SIEM agent port — everything else is blocked and logged.

```text
Outside (host PC through VMware NAT, 192.168.10.x)
     │ HTTPS 443
[ OPNsense WAN 192.168.10.136 ] Destination NAT 443 → 10.2.0.114
     │
DMZ 10.2.0.112/28 ── PROXY01 10.2.0.114 (Nginx, TLS)
     │ HTTP 80 only
SERVEURS ── LNX01 10.2.0.72 (GLPI)
```

Network parts are already done in your track. **Track A**: interface em4 ([2A.2](02-track-a-vmware-opnsense.md#2a2-installation-and-console)), aliases ([2A.4](02-track-a-vmware-opnsense.md#2a4-aliases)), DMZ rules ([2A.5](02-track-a-vmware-opnsense.md#2a5-firewall-rules)), GUI on ADMIN only and WAN private networks allowed ([2A.7](02-track-a-vmware-opnsense.md#2a7-logging-gui-exposure-and-wan-options)), port forwarding below. **Track B**: sub-interface G0/0.40 ([6B](02-track-b-cisco.md#6b-router-router-on-a-stick-and-dhcp-relay)), ACL-DMZ ([8B.2](02-track-b-cisco.md#8b2-dmz-vlan-40)), static PAT 443 ([7B](02-track-b-cisco.md#7b-nat-and-glpi-publication)) — skip 12.3.

## 12.1 PROXY01

| Field | Value |
|---|---|
| VM | 07 - PROXY01 · Debian 13 netinst · 1 vCPU · 1 GB · 10 GB · segment DMZ40 |
| Network | manual: 10.2.0.114/28 · gw 10.2.0.113 · DNS 10.2.0.70 · proxy01 / lab.local |
| Root password | empty (sudo for the user) |
| Software | ✗ desktop · ✓ SSH server · ✓ standard utilities |

On SRV-AD: A record `proxy01` → 10.2.0.114 with PTR. Then check the isolation from PROXY01:

```bash
sudo apt update && sudo apt install -y curl                                # Internet 80/443: OK
getent hosts lnx01.lab.local                                               # DNS: 10.2.0.72
curl -I http://10.2.0.72                                                   # HTTP/1.1 200 OK, Server: Apache
timeout 3 bash -c '</dev/tcp/10.2.0.70/445' && echo OPEN || echo BLOCKED   # BLOCKED
timeout 3 bash -c '</dev/tcp/10.2.0.72/22' && echo OPEN || echo BLOCKED    # BLOCKED
```

![DMZ isolation](../screenshots/25-dmz-isolation.png)

## 12.2 Nginx with TLS

```bash
sudo apt install -y nginx
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/private/glpi.key -out /etc/ssl/certs/glpi.crt \
  -subj "/CN=glpi.lab.local" \
  -addext "subjectAltName=DNS:glpi.lab.local,IP:192.168.10.136"
```

`/etc/nginx/sites-available/glpi`:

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
curl -kI https://localhost          # 200 OK, "Server: nginx" without version, no Apache
```

> 💡 **Why** — `server_tokens off` and the proxy hide the real server version; `X-Forwarded-*` pass the visitor's IP and the HTTPS scheme to GLPI. The private key folder is readable by root only — "Permission non accordée" for a normal user is expected.

> 📝 **Note** — The certificate contains the WAN IP 192.168.10.136, obtained by DHCP from VMware. If it changes, regenerate the certificate — or give the WAN a static address (192.168.10.136/24, gateway 192.168.10.2).

> 📝 **Note** — This self-signed certificate is the starting point. [Chapter 14.9](14-pki-adcs.md#149-https-certificate-for-glpi-proxy01) replaces it with a certificate issued by the internal CA (LAB-ROOT-CA): no more browser warning.

## 12.3 Port forwarding

**Firewall → NAT → Destination NAT → +**:

| Field | Value |
|---|---|
| Description | Publication GLPI via PROXY01 |
| Interface / Version / Protocol | WAN / IPv4 / TCP |
| Source | any |
| Destination / port | WAN address / HTTPS (443) |
| Redirect target IP / port | 10.2.0.114 / HTTPS (443) |
| Firewall rule | the option that registers the associated rule (not "Manual") |
| Log | ✓ (optional) |

> ✅ **Check** — **Firewall → Rules → WAN → Automatically generated rules**: pass TCP → 10.2.0.114:443 with a chain-link icon (destination is the translated address: NAT happens before filtering). From the host: https://192.168.10.136 → certificate warning → GLPI login → log in with an AD account. Certificate details show CN = glpi.lab.local.

![OPNsense destination NAT](../screenshots/opnsense-nat.png)

![GLPI over HTTPS through the DMZ](../screenshots/26-glpi-https-dmz.png)

Finally install the Wazuh agent on PROXY01 ([chapter 11.4](11-siem01-wazuh.md#114-agents)) — the exposed server is the one you most need to watch.

---

← [11. SIEM01 — Wazuh](11-siem01-wazuh.md) · [Contents](README.md) · [13. GLPI in use](13-glpi-in-use.md) →
