# Appendix B — Variant: layer-3 switch (CCNA)

With a Catalyst 3560/3650, inter-VLAN routing moves to the switch (SVIs); the router keeps only NAT and the WAN. The router–switch link becomes a routed point-to-point link.

```cisco
! ---- L3 switch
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

! ---- router
interface g0/0
 ip address 10.255.255.1 255.255.255.252
 ip nat inside
ip route 10.2.0.0 255.255.255.0 10.255.255.2
```

> 📝 **Note** — Same ACLs as [chapter 8B](02-track-b-cisco.md#8b-acls--the-firewall-rules-in-ios), applied on the SVIs. NAT-LAB stays on the router (it still matches 10.2.0.0/24). Compare both designs: router-on-a-stick is cheaper; SVIs route at wire speed and scale better.

---

← [Appendix A — Complete Cisco configurations](appendix-a-cisco-configs.md) · [Contents](README.md) · [Appendix C — Variant: OPNsense on hardware](appendix-c-opnsense-hardware.md) →
