# Annexe C — Variante : OPNsense sur du matériel

Vous pouvez aussi garder exactement la configuration du pare-feu VMware : faites tourner OPNsense en VM Proxmox (ou sur un petit PC à deux cartes réseau) et donnez-lui des interfaces VLAN au lieu de cartes séparées :

1. WAN d'OPNsense sur sa propre carte (ou sur un VLAN dédié vers la box).
2. **Interfaces → Devices → VLAN** : créez les VLAN 10, 20, 30, 40 sur la carte LAN (parent = côté trunk).
3. **Interfaces → Assignments** : affectez chaque périphérique VLAN, puis reprenez les mêmes IP, alias, règles, relais, NAT et syslog qu'au [chapitre 2A](02-parcours-a-vmware-opnsense.md#2a-pare-feu-opnsense-fw01).
4. Le switch Cisco garde la configuration trunk/access du [chapitre 5B](02-parcours-b-cisco.md#5b-switch--vlan-ports-access-trunks) ; le routeur n'est plus nécessaire.

> 💡 **Pourquoi** — Cette variante est ce que font la plupart des petites entreprises : un pare-feu stateful avec une GUI, un switch manageable pour les VLAN et l'hyperviseur sur un trunk.

---

← [Annexe B — Variante : switch de niveau 3 (CCNA)](annexe-b-switch-niveau-3.md) · [Sommaire](README.md) · [Annexe D — Commandes show Cisco](annexe-d-e-aide-memoire.md) →
