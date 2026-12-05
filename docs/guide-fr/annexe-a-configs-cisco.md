# Annexe A — Configurations Cisco complètes

Prêtes à coller sur des équipements remis à zéro (remplacez les `<secrets>`). Les mêmes fichiers sont dans [`network/cisco/`](../../network/cisco/) (`SW-LAB.cfg`, `R-LAB.cfg`). Même contenu que les chapitres [4B–9B](02-parcours-b-cisco.md#4b-base-commune--identité-mots-de-passe-ssh).

## A.1 SW-LAB

```cisco
enable
configure terminal
hostname SW-LAB
no ip domain-lookup
ip domain-name lab.local
enable secret <secret-enable>
service password-encryption
username admin privilege 15 secret <secret-admin>
banner motd # Acces reserve aux administrateurs du lab #
clock timezone CET 1 0
clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00
service timestamps log datetime msec localtime show-timezone
spanning-tree mode rapid-pvst
vlan 10
 name UTILISATEURS
vlan 20
 name SERVEURS
vlan 30
 name ADMINISTRATION
vlan 40
 name DMZ
vlan 999
 name PARKING
interface range fa0/1 - 4
 description PC-ADMIN
 switchport mode access
 switchport access vlan 30
 switchport nonegotiate
 spanning-tree portfast
 spanning-tree bpduguard enable
interface range fa0/5 - 8
 description PC-UTILISATEUR
 switchport mode access
 switchport access vlan 10
 switchport nonegotiate
 spanning-tree portfast
 spanning-tree bpduguard enable
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation restrict
 switchport port-security mac-address sticky
interface range fa0/9 - 24
 description NON-UTILISE
 switchport mode access
 switchport access vlan 999
 shutdown
interface range gi0/1 - 2
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,40
 switchport nonegotiate
interface gi0/1
 description TRUNK-ROUTEUR
interface gi0/2
 description TRUNK-PROXMOX
interface vlan 1
 shutdown
interface vlan 30
 description MANAGEMENT
 ip address 10.2.0.98 255.255.255.240
 no shutdown
ip default-gateway 10.2.0.97
ntp server 10.2.0.70
logging host 10.2.0.102
logging trap informational
logging source-interface vlan 30
access-list 30 permit 10.2.0.96 0.0.0.15
line console 0
 login local
 logging synchronous
 exec-timeout 10 0
line vty 0 15
 transport input ssh
 login local
 access-class 30 in
 exec-timeout 10 0
crypto key generate rsa modulus 2048
ip ssh version 2
end
copy running-config startup-config
```

## A.2 R-LAB

```cisco
enable
configure terminal
hostname R-LAB
no ip domain-lookup
ip domain-name lab.local
enable secret <secret-enable>
service password-encryption
username admin privilege 15 secret <secret-admin>
banner motd # Acces reserve aux administrateurs du lab #
no ip http server
no ip http secure-server
clock timezone CET 1 0
clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00
service timestamps log datetime msec localtime show-timezone
!
interface g0/0
  description TRUNK-SWITCH
  no ip address
  no shutdown
interface g0/0.10
  description VLAN10-UTILISATEURS
  encapsulation dot1Q 10
  ip address 10.2.0.1 255.255.255.192
  ip helper-address 10.2.0.70
  ip nat inside
interface g0/0.20
  description VLAN20-SERVEURS
  encapsulation dot1Q 20
  ip address 10.2.0.65 255.255.255.224
  ip nat inside
interface g0/0.30
  description VLAN30-ADMINISTRATION
  encapsulation dot1Q 30
  ip address 10.2.0.97 255.255.255.240
  ip nat inside
interface g0/0.40
  description VLAN40-DMZ
  encapsulation dot1Q 40
  ip address 10.2.0.113 255.255.255.240
  ip nat inside
interface g0/1
  description WAN-BOX
  ip address dhcp
  ip nat outside
  no shutdown
!
ip access-list standard NAT-LAB
  permit 10.2.0.0 0.0.0.255
ip nat inside source list NAT-LAB interface g0/1 overload
ip nat inside source static tcp 10.2.0.114 443 interface g0/1 443
!
ip access-list extended ACL-USERS
  permit udp any any eq bootps
  permit tcp 10.2.0.0 0.0.0.63 any established
  permit icmp 10.2.0.0 0.0.0.63 any echo-reply
  permit tcp 10.2.0.0 0.0.0.63 host 10.2.0.102 range 1514 1515
  deny   ip 10.2.0.0 0.0.0.63 10.2.0.96 0.0.0.15 log
  deny   tcp 10.2.0.0 0.0.0.63 host 10.2.0.1 eq 22 log
  permit ip 10.2.0.0 0.0.0.63 any
ip access-list extended ACL-DMZ
  permit tcp any any established
  permit udp host 10.2.0.114 host 10.2.0.70 eq domain
  permit tcp host 10.2.0.114 host 10.2.0.70 eq domain
  permit tcp host 10.2.0.114 host 10.2.0.72 eq www
  permit tcp host 10.2.0.114 host 10.2.0.102 range 1514 1515
  permit udp host 10.2.0.114 host 10.2.0.70 eq ntp
  deny   ip any 10.2.0.0 0.0.0.255 log
  permit tcp host 10.2.0.114 any eq www
  permit tcp host 10.2.0.114 any eq 443
  permit udp host 10.2.0.114 any eq ntp
  deny   ip any any log
interface g0/0.10
  ip access-group ACL-USERS in
interface g0/0.40
  ip access-group ACL-DMZ in
!
ntp server 10.2.0.70
logging host 10.2.0.102
logging trap informational
logging source-interface g0/0.30
access-list 30 permit 10.2.0.96 0.0.0.15
line console 0
  login local
  logging synchronous
  exec-timeout 10 0
line vty 0 4
  transport input ssh
  login local
  access-class 30 in
  exec-timeout 10 0
crypto key generate rsa modulus 2048
ip ssh version 2
end
copy running-config startup-config
```

---

← [20. AUTO01 — nœud de contrôle Ansible](20-auto01-ansible.md) · [Sommaire](README.md) · [Annexe B — Variante : switch de niveau 3 (CCNA)](annexe-b-switch-niveau-3.md) →
