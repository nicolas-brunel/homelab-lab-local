# Annexe D — Commandes show Cisco

| Objectif | Commande |
|---|---|
| Résumé des interfaces | `show ip interface brief` · `show interfaces status` |
| VLAN et trunks | `show vlan brief` · `show interfaces trunk` · `show interfaces gi0/1 switchport` |
| Spanning tree | `show spanning-tree vlan 10` · `show spanning-tree summary` |
| Voisins / câblage | `show cdp neighbors detail` · `show lldp neighbors` |
| Table MAC | `show mac address-table` · `show mac address-table interface fa0/5` |
| Port security / erreurs | `show port-security` · `show interfaces status err-disabled` |
| Routage | `show ip route` · `show ip protocols` |
| Relais DHCP | `show run interface g0/0.10` · `debug ip dhcp server packet` (prudence) |
| NAT | `show ip nat translations` · `show ip nat statistics` · `clear ip nat translation *` |
| ACLs | `show access-lists` · `show ip interface g0/0.10` |
| Gestion | `show ip ssh` · `show users` · `show run \| section line` |
| Heure et journaux | `show clock detail` · `show ntp associations` · `show logging` |
| Configuration | `show running-config` · `show startup-config` · `copy run start` · `show archive` |

# Annexe E — Aide-mémoire des commandes (Windows / Linux)

| Objectif | Commande |
|---|---|
| Configuration IP (Windows) | `ipconfig /all` · `ipconfig /renew` · `ipconfig /flushdns` · `ipconfig /registerdns` |
| Adresses MAC | Windows : `getmac /v` · Linux : `ip -br link` |
| Table de routage (hôte) | `route print 10.2.0.0` |
| Tester un port | Windows : `Test-NetConnection <ip> -Port <n>` · Linux : `timeout 3 bash -c '</dev/tcp/<ip>/<n>'` |
| Santé du contrôleur de domaine | `dcdiag /q` · `nltest /dsgetdc:lab.local` · `repadmin /replsummary` |
| Stratégie de groupe | `gpupdate /force` · `gpresult /r` · `gpresult /h rapport.html` |
| Stratégie de compte / verrouillage | `net accounts` · `Unlock-ADAccount <utilisateur>` · `Get-ADUser <u> -Properties LockedOut,badPwdCount` |
| Heure (Windows / Linux) | `w32tm /query /status` · `w32tm /resync` · `chronyc sources` · `timedatectl` |
| Sauvegardes (Windows) | `wbadmin get versions -backupTarget:<partage>` · `wbadmin stop job` · `vssadmin list writers` |
| Services (Linux) | `systemctl status <svc> --no-pager` · `journalctl -u <svc> -n 50` |
| Ports en écoute (Linux) | `ss -tlnp` · `ss -ulnp` |
| Pare-feu (Linux) | `ufw status verbose` |
| Configuration SSH effective | `sshd -T \| grep -Ei 'permitroot\|passwordauth'` |
| Wazuh | `systemctl status wazuh-manager` · `/var/ossec/bin/wazuh-logtest` · `tail /var/ossec/logs/ossec.log` |
| Capture de paquets | `tcpdump -ni any udp port 514 -c 5 [-A]` |
| Nginx | `nginx -t` · `systemctl reload nginx` · `curl -kI https://localhost` |
| PKI : état de l'AC | `certutil -cainfo type` · `pkiview.msc` · `certsrv.msc` |
| PKI : forcer l'inscription / la CRL | `certutil -pulse` (client) · `certutil -crl` (AC) |
| PKI : signer une CSR | `certreq -submit -attrib "CertificateTemplate:LAB-Serveur-Web" req.csr cert.cer` |
| PKI : sauvegarder l'AC | `certutil -backup C:\CABackup` |
| Vérification TLS (Linux) | `openssl s_client -connect hote:636 -brief` · `openssl x509 -in cert.crt -noout -subject -issuer` |
| Faire confiance à une racine (Debian) | copier le `.crt` dans `/usr/local/share/ca-certificates/` · `update-ca-certificates` |

---

← [Annexe C — Variante : OPNsense sur du matériel](annexe-c-opnsense-materiel.md) · [Sommaire](README.md)
