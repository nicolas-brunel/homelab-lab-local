# Annexe B — Variante : switch de niveau 3 (CCNA)

Avec un Catalyst 3560/3650, le routage inter-VLAN passe sur le switch (SVI) ; le routeur ne garde que le NAT et le WAN. Le lien routeur–switch devient un lien point à point routé.

```cisco
! ---- switch L3
ip routing
interface vlan 10
 ip address 10.2.0.1 255.255.255.192
 ip helper-address 10.2.0.70
 ip access-group ACL-USERS in
interface vlan 20
 ip address 10.2.0.65 255.255.255.224
interface vlan 30
 ip address 10.2.0.97 255.255.255.240
interface vlan 40
 ip address 10.2.0.113 255.255.255.240
 ip access-group ACL-DMZ in
interface gi0/1
 description LIEN-ROUTEUR
 no switchport
 ip address 10.255.255.2 255.255.255.252
ip route 0.0.0.0 0.0.0.0 10.255.255.1

! ---- routeur
interface g0/0
 ip address 10.255.255.1 255.255.255.252
 ip nat inside
ip route 10.2.0.0 255.255.255.0 10.255.255.2
```

> 📝 **Note** — Mêmes ACL qu'au [chapitre 8B](02-parcours-b-cisco.md#8b-acl--les-règles-de-pare-feu-en-ios), appliquées sur les SVI. NAT-LAB reste sur le routeur (il correspond toujours à 10.2.0.0/24). Comparez les deux architectures : le router-on-a-stick coûte moins cher ; les SVI routent à la vitesse du câble et passent mieux à l'échelle.

---

← [Annexe A — Configurations Cisco complètes](annexe-a-configs-cisco.md) · [Sommaire](README.md) · [Annexe C — Variante : OPNsense sur du matériel](annexe-c-opnsense-materiel.md) →
