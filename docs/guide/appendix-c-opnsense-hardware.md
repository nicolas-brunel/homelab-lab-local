# Appendix C — Variant: OPNsense on hardware

You can also keep the exact VMware firewall configuration: run OPNsense as a Proxmox VM (or on a small PC with two NICs) and give it VLAN interfaces instead of separate cards:

1. OPNsense WAN on its own NIC (or on a dedicated VLAN to the ISP box).
2. **Interfaces → Devices → VLAN**: create VLANs 10, 20, 30, 40 on the LAN NIC (parent = the trunk side).
3. **Interfaces → Assignments**: assign each VLAN device, then use the same IPs, aliases, rules, relay, NAT and syslog as in [chapter 2A](02-track-a-vmware-opnsense.md#2a-opnsense-firewall-fw01).
4. The Cisco switch keeps the trunk/access configuration of [chapter 5B](02-track-b-cisco.md#5b-switch-vlans-access-ports-trunks); the router is no longer needed.

> 💡 **Why** — This variant is what most small companies run: a stateful firewall with a GUI, a managed switch for the VLANs, and the hypervisor on a trunk.

---

← [Appendix B — Variant: layer-3 switch (CCNA)](appendix-b-l3-switch.md) · [Contents](README.md) · [Appendix D — Cisco show commands](appendix-d-e-cheat-sheets.md) →
