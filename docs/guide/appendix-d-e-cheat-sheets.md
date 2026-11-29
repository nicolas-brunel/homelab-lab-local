# Appendix D — Cisco show commands

| Goal | Command |
|---|---|
| Interfaces summary | `show ip interface brief` · `show interfaces status` |
| VLANs and trunks | `show vlan brief` · `show interfaces trunk` · `show interfaces gi0/1 switchport` |
| Spanning tree | `show spanning-tree vlan 10` · `show spanning-tree summary` |
| Neighbours / cabling | `show cdp neighbors detail` · `show lldp neighbors` |
| MAC table | `show mac address-table` · `show mac address-table interface fa0/5` |
| Port security / errors | `show port-security` · `show interfaces status err-disabled` |
| Routing | `show ip route` · `show ip protocols` |
| DHCP relay | `show run interface g0/0.10` · `debug ip dhcp server packet` (careful) |
| NAT | `show ip nat translations` · `show ip nat statistics` · `clear ip nat translation *` |
| ACLs | `show access-lists` · `show ip interface g0/0.10` |
| Management | `show ip ssh` · `show users` · `show run \| section line` |
| Time and logs | `show clock detail` · `show ntp associations` · `show logging` |
| Configuration | `show running-config` · `show startup-config` · `copy run start` · `show archive` |

# Appendix E — Command cheat sheet (Windows / Linux)

| Goal | Command |
|---|---|
| IP configuration (Windows) | `ipconfig /all` · `ipconfig /renew` · `ipconfig /flushdns` · `ipconfig /registerdns` |
| MAC addresses | Windows: `getmac /v` · Linux: `ip -br link` |
| Route table (host) | `route print 10.2.0.0` |
| Test a port | Windows: `Test-NetConnection <ip> -Port <n>` · Linux: `timeout 3 bash -c '</dev/tcp/<ip>/<n>'` |
| Domain controller health | `dcdiag /q` · `nltest /dsgetdc:lab.local` · `repadmin /replsummary` |
| Group Policy | `gpupdate /force` · `gpresult /r` · `gpresult /h rapport.html` |
| Account policy / lockout | `net accounts` · `Unlock-ADAccount <user>` · `Get-ADUser <u> -Properties LockedOut,badPwdCount` |
| Time (Windows / Linux) | `w32tm /query /status` · `w32tm /resync` · `chronyc sources` · `timedatectl` |
| Backups (Windows) | `wbadmin get versions -backupTarget:<share>` · `wbadmin stop job` · `vssadmin list writers` |
| Services (Linux) | `systemctl status <svc> --no-pager` · `journalctl -u <svc> -n 50` |
| Listening ports (Linux) | `ss -tlnp` · `ss -ulnp` |
| Firewall (Linux) | `ufw status verbose` |
| SSH effective config | `sshd -T \| grep -Ei 'permitroot\|passwordauth'` |
| Wazuh | `systemctl status wazuh-manager` · `/var/ossec/bin/wazuh-logtest` · `tail /var/ossec/logs/ossec.log` |
| Packet capture | `tcpdump -ni any udp port 514 -c 5 [-A]` |
| Nginx | `nginx -t` · `systemctl reload nginx` · `curl -kI https://localhost` |
| PKI: CA state | `certutil -cainfo type` · `pkiview.msc` · `certsrv.msc` |
| PKI: force enrollment / CRL | `certutil -pulse` (client) · `certutil -crl` (CA) |
| PKI: sign a CSR | `certreq -submit -attrib "CertificateTemplate:LAB-Serveur-Web" req.csr cert.cer` |
| PKI: back up the CA | `certutil -backup C:\CABackup` |
| TLS check (Linux) | `openssl s_client -connect host:636 -brief` · `openssl x509 -in cert.crt -noout -subject -issuer` |
| Trust a root (Debian) | copy `.crt` to `/usr/local/share/ca-certificates/` · `update-ca-certificates` |

---

← [Appendix C — Variant: OPNsense on hardware](appendix-c-opnsense-hardware.md) · [Contents](README.md)
