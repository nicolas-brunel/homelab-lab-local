# Part 4 — Servers and services (both tracks)

Active Directory, file server, GPOs, client, GLPI, NAS, backups, SIEM, DMZ, PKI. Identical for both tracks; only the way a VM is plugged into its VLAN changes.

## Track B translation table

The chapters are written with VMware words. On track B (Proxmox), translate them with this table:

| Track A (VMware Workstation) | Track B (Proxmox + Cisco) |
|---|---|
| Card on segment SRV20 | vmbr0, VLAN tag 20 |
| Card on VMnet1 (admin) | vmbr0, VLAN tag 30 |
| Card on segment LAN10 | vmbr0, VLAN tag 10 |
| Card on segment DMZ40 | vmbr0, VLAN tag 40 |
| VMware Tools / open-vm-tools | QEMU guest agent (VM → Options → Enabled; Windows: virtio-win ISO; Linux: qemu-guest-agent) |
| Disk / NIC type | VirtIO SCSI + VirtIO net (load virtio-win drivers during Windows setup) or SATA + e1000 |
| VMware snapshot | Proxmox snapshot (take `BASE-PROPRE` right after OS install + updates) |
| "OPNsense rule X" / alias | matching ACL line in [8B](02-track-b-cisco.md#8b-acls--the-firewall-rules-in-ios) |
| OPNsense DHCP relay | `ip helper-address` ([6B](02-track-b-cisco.md#6b-router-router-on-a-stick-and-dhcp-relay)) |
| OPNsense remote syslog | `logging host` ([9B](02-track-b-cisco.md#9b-time-logs-to-wazuh-configuration-backups)) |
| Destination NAT 443 | `ip nat inside source static tcp … 443` ([7B](02-track-b-cisco.md#7b-nat-and-glpi-publication)) |
| Host PC route 10.2.0.0/25 | not needed: the admin PC has gateway 10.2.0.97 |
| Gateway .65 / .97 / .1 / .113 = OPNsense | same addresses = router sub-interfaces |

> 📝 **Note** — Gateways, IPs, DNS, accounts and every server setting are the same in both tracks — that is the point of keeping one IP plan.

---

# 3. SRV-AD — domain controller, DNS, DHCP, time

The heart of the lab. Golden rule: static IP and final name **before** promoting the server.

## 3.1 VM and installation

| Field | Value |
|---|---|
| VM | 02 - SRV-AD · Windows Server 2022 · 2 vCPU · 3–4 GB · 60 GB · segment SRV20 |
| Edition | Windows Server 2022 Standard Evaluation (expérience de bureau) |
| After install | VMware Tools → reboot · Windows Update |

## 3.2 Name and IP

1. **Gestionnaire de serveur → Serveur local** → computer name → **Modifier…** → `SRV-AD` → reboot.
2. **Ethernet0 → TCP/IPv4**: IP 10.2.0.70, mask 255.255.255.224, gateway 10.2.0.65, DNS 127.0.0.1 (use 1.1.1.1 temporarily if you run Windows Update before promotion).

> ✅ **Check** — `ping 10.2.0.65` and `ping 1.1.1.1` answer (SERVEURS rule + NAT).

## 3.3 Roles and promotion

1. **Gérer → Ajouter des rôles et fonctionnalités**: AD DS, Serveur DNS, Serveur DHCP.
2. Flag → **Promouvoir ce serveur en contrôleur de domaine → Ajouter une nouvelle forêt** → `lab.local` (NetBIOS `LAB`) → DSRM password → install → reboot.
3. Check DNS is 127.0.0.1 after promotion.

```bat
dcdiag /q                              (no output = healthy)
nltest /dsgetdc:lab.local              (ends with "La commande a réussi")
nslookup lab.local                     (answers 10.2.0.70)
```

> 📝 **Note** — `.local` is also used by mDNS (Bonjour). It is fine for a Windows lab; for a new real domain prefer a sub-domain of a name you own (e.g. `ad.example.com`) or a reserved name (`lab.home.arpa`).

## 3.4 DNS: forwarders and reverse zone

1. **Outils → DNS** → right-click SRV-AD → **Propriétés → Redirecteurs**: 1.1.1.1, 8.8.8.8.
2. **Zones de recherche inversée → Nouvelle zone**: Zone principale, stored in AD, to all DNS servers of the domain, IPv4, network ID 10.2.0, secure dynamic updates only.
3. Later, for each Linux server, **lab.local → Nouvel hôte (A)** with ✓ **Créer un pointeur PTR associé** (lnx01 .72, nas01 .73, siem01 .102, proxy01 .114). Windows members register themselves.

> ✅ **Check** — `nslookup 10.2.0.72 10.2.0.70` → `lnx01.lab.local`. On the DC itself `nslookup` may show "Serveur: UnKnown / ::1": that is IPv6 localhost without PTR, harmless.

## 3.5 Time source (NTP)

The DC holding the PDC emulator role is the time source of the domain. Without configuration it follows its own clock ("Local CMOS Clock") and Linux clients refuse it.

```bat
w32tm /config /manualpeerlist:"0.fr.pool.ntp.org 1.fr.pool.ntp.org" /syncfromflags:manual /reliable:yes /update
net stop w32time
net start w32time
w32tm /resync
w32tm /query /status          (Source: x.fr.pool.ntp.org · Couche 2–4)
```

> 💡 **Why** — Kerberos refuses logons when clocks differ by more than 5 minutes, and the SIEM needs one common time to put events from different machines in the right order.

## 3.6 DHCP

1. **Outils → DHCP** → right-click the server → **Autoriser** → F5 (IPv4 turns green).
2. **IPv4 → Nouvelle étendue…**:

| Field | Value |
|---|---|
| Nom | VLAN10-Utilisateurs |
| Plage | 10.2.0.10 → 10.2.0.60, longueur 26 (255.255.255.192) |
| Exclusions / bail | none / 8 jours |
| 003 Routeur | 10.2.0.1 |
| 006 DNS / 015 Domaine | 10.2.0.70 / lab.local (remove any other DNS) |
| WINS | none |
| Activer | Oui |

> ⚠️ **Watch out** — A DC must never get its own IP by DHCP: event 1041 (DHCP refuses to serve) and the firewall profile stuck on "Privé" instead of "Domaine" are typical symptoms.

![DHCP lease](../screenshots/dhcp-lease.png)

---

← [Part 3 — Network, track B: real Cisco hardware](02-track-b-cisco.md) · [Contents](README.md) · [4. Active Directory structure (AGDLP)](04-ad-structure-agdlp.md) →
