# Part 2 — Network, track A: VMware + OPNsense

The lab as built on the laptop: VMware virtual networks and an OPNsense firewall. Skip to [Part 3](02-track-b-cisco.md) if you build on real hardware.

## 1A. Host PC preparation

The laptop plays the role of the hardware: it hosts the virtual networks (the "switch") and is also the admin workstation, plugged into the ADMINISTRATION network.

### 1A.1 Install VMware Workstation and free some RAM

1. Install VMware Workstation Pro (free for personal use; download from the Broadcom portal, choose the Personal edition).
2. BIOS: F2 at boot (or Windows **Paramètres → Système → Récupération → Démarrage avancé → Dépannage → Options avancées → Paramètres du microprogramme UEFI**). In **Configuration**, set **UMA Frame Buffer Size = 1G**, then F10.
3. Before touching the BIOS, note the BitLocker recovery key (account.microsoft.com/devices/recoverykey). Check which key belongs to this PC with `manage-bde -protectors -get C:`.

> ✅ **Check** — Task Manager → **Performances → Mémoire**: usable RAM ≈ 30.8 GB instead of ≈ 27 GB.

### 1A.2 Virtual networks

**Edit → Virtual Network Editor** (**Modifier → Éditeur de réseau virtuel**), **Modifier les paramètres** (admin):

| Network | Type | Settings | Role |
|---|---|---|---|
| VMnet8 | NAT | subnet 192.168.10.0/24, DHCP on (default) | WAN of OPNsense = "Internet" |
| VMnet1 | Host-only | subnet 10.2.0.96, mask 255.255.255.240, untick "Utiliser le service DHCP local", keep "Connecter un adaptateur hôte" | ADMINISTRATION (VLAN 30) |
| SRV20 | LAN segment | created from a VM card (**Segments LAN… → Ajouter**) | SERVEURS (VLAN 20) |
| LAN10 | LAN segment | idem | UTILISATEURS (VLAN 10) |
| DMZ40 | LAN segment | idem | DMZ (VLAN 40) |

> 💡 **Why** — A LAN segment is a private virtual switch with no host access: perfect to emulate an isolated VLAN. Only ADMINISTRATION is host-only, because the laptop itself must sit in the admin network.

![VMware network editor](../screenshots/vmware-network-editor.png)

### 1A.3 Host adapter IP and route

1. `ncpa.cpl` → **VMware Network Adapter VMnet1 → Propriétés → TCP/IPv4**: IP 10.2.0.101, mask 255.255.255.240, no gateway, no DNS.
2. cmd as administrator — persistent route to the whole lab through OPNsense:

```bat
route -p add 10.2.0.0 mask 255.255.255.128 10.2.0.97
```

> 💡 **Why** — The adapter has no gateway on purpose (home Internet must not go through the lab). Without the route, traffic to 10.2.0.70 leaves through the home box and the ISP answers "destination network unreachable". `-p` keeps the route after reboots; you add it only once. 10.2.0.0/25 covers the four zones (.0 to .127).

> ✅ **Check** — `route print 10.2.0.0` shows the route under **Itinéraires persistants**. If it ever disappears: a VPN (ExpressVPN) or a reset of VMnet1 — just add it again.

## 2A. OPNsense firewall (fw01)

OPNsense replaces the Cisco router and the ACLs of the school project: one network card per zone, routing between them, filtering, NAT to the Internet, DHCP relay, logging to the SIEM.

### 2A.1 VM

| Setting | Value |
|---|---|
| Guest OS | Other → FreeBSD 14 64-bit |
| CPU / RAM / disk | 2 vCPU · 1–2 GB · 20 GB |
| Card 1 | NAT (VMnet8) → em0 WAN |
| Card 2 | Personnalisé: VMnet1 → em1 ADMINISTRATION |
| Card 3 | Segment LAN SRV20 → em2 SERVEURS |
| Card 4 | Segment LAN LAN10 → em3 UTILISATEURS |
| Card 5 | Segment LAN DMZ40 → em4 DMZ |
| ISO | OPNsense dvd image (amd64), `.iso.bz2` extracted with 7-Zip |

> ⚠️ **Watch out** — Note each card's MAC (card → **Avancé…**). OPNsense names cards em0…em4; the MAC is the only reliable way to know which is which. Remove the CD drive after install: an empty drive floods the logs with `devd … cd0` errors.

### 2A.2 Installation and console

1. Boot, log in `installer` / `opnsense`, keymap French, **Install (UFS)** on the 20 GB disk, set the root password, reboot, disconnect the ISO.
2. Log in as root. Option **1) Assign interfaces**: LAGG n, VLAN n, then WAN em0, LAN em1, OPT1 em2, OPT2 em3, OPT3 em4, Enter, y. (Ctrl+C cancels the wizard without saving.)
3. Option **2) Set interface IP address**, once per interface (DHCP n, no upstream gateway, IPv6 n, DHCP server n, keep HTTPS GUI):

| Interface | Card | IPv4 | Bits |
|---|---|---|---|
| LAN | em1 | 10.2.0.97 | 28 |
| OPT1 | em2 | 10.2.0.65 | 27 |
| OPT2 | em3 | 10.2.0.1 | 26 |
| OPT3 | em4 | 10.2.0.113 | 28 |

> ✅ **Check** — From the host: `ping 10.2.0.97`. The console shows WAN with a 192.168.10.x address.

### 2A.3 Web wizard and updates

1. Browse https://10.2.0.97 (accept the self-signed certificate), log in root.
2. Wizard: hostname `fw01`, domain `lab.local`, timezone Europe/Paris; WAN = DHCP; LAN keep 10.2.0.97/28 and untick **Configure DHCP server**; untick **Optimize for Multiwan** and **Automatic DHCP/DNS registration**; root password empty (unchanged); **Apply**.
3. **System → Firmware → Status → Check for updates → Update** (reboot if asked).
4. **Interfaces → [OPT1/OPT2/OPT3/LAN]**: tick **Enable**, Description = SERVEURS, UTILISATEURS, DMZ, ADMINISTRATION → **Save → Apply changes**.
5. **System → Settings → General**: Timezone Europe/Paris.

![OPNsense dashboard](../screenshots/opnsense-dashboard.png)

### 2A.4 Aliases

**Firewall → Aliases → +**. Choose the **Type** first, then type each value and press Enter so it becomes a tag. Save each alias, then **Apply**.

| Name | Type | Content | Description |
|---|---|---|---|
| DHCP_SERVER | Port(s) | 67 | Port DHCP serveur |
| SRV_AD | Host(s) | 10.2.0.70 | Contrôleur de domaine |
| LNX01 | Host(s) | 10.2.0.72 | Serveur GLPI |
| SIEM01 | Host(s) | 10.2.0.102 | Serveur Wazuh |
| LAB_NETS | Network(s) | 10.2.0.0/24 | Tous les réseaux du lab |
| PORT_DNS | Port(s) | 53 | DNS |
| PORT_HTTP | Port(s) | 80 | HTTP |
| PORT_WEB | Port(s) | 80, 443 | Web sortant |
| WAZUH_PORTS | Port(s) | 1514, 1515 | Ports agents Wazuh |

> ⚠️ **Watch out** — If the Type stays on Host(s), port numbers are rejected ("not a valid hostname, IP address or range").

### 2A.5 Firewall rules

**Firewall → Rules**, choose the interface in the selector, red **+**. For every rule: Direction **In**, Version **IPv4**, **Quick** ticked. Rules are read top to bottom, first match wins; reorder with the arrows in **Commands**, then **Apply**. In 26.x the source "net" is called *&lt;zone&gt; network*.

#### ADMINISTRATION

Keep the automatic **Default allow LAN to any** rules (and the anti-lockout rule).

#### SERVEURS

| # | Action | Proto | Source | Destination | Port | Description |
|---|---|---|---|---|---|---|
| 1 | Pass | any | SERVEURS network | any | any | Serveurs vers tout |

#### UTILISATEURS

| # | Action | Proto | Source | Destination | Port | Log | Description |
|---|---|---|---|---|---|---|---|
| 1 | Pass | UDP | any | any | DHCP_SERVER | | DHCP relay |
| 2 | Pass | TCP | UTILISATEURS network | SIEM01 | WAZUH_PORTS | | Agents Wazuh vers SIEM01 |
| 3 | Block | any | UTILISATEURS network | ADMINISTRATION network | any | ✓ | Bloque Utilisateurs vers Admin |
| 4 | Block | any | UTILISATEURS network | This Firewall | any | ✓ | Bloque accès au pare-feu |
| 5 | Pass | any | UTILISATEURS network | any | any | | Utilisateurs vers tout |

> 💡 **Why** — Rule 2 is a narrow exception (one host, two ports) placed above the block. Rule 4 replaces the Cisco `access-class` on vty lines: without it, CLT01 could open the firewall GUI on 10.2.0.1.

![OPNsense rules, UTILISATEURS](../screenshots/opnsense-rules.png)

#### DMZ

| # | Action | Proto | Source | Destination | Port | Log | Description |
|---|---|---|---|---|---|---|---|
| 1 | Pass | TCP/UDP | DMZ network | SRV_AD | PORT_DNS | | DMZ vers DNS |
| 2 | Pass | UDP | DMZ network | SRV_AD | NTP (123) | ✓ | DMZ vers NTP (v1.3) |
| 3 | Pass | TCP | DMZ network | LNX01 | PORT_HTTP | | DMZ vers GLPI |
| 4 | Pass | TCP | DMZ network | SIEM01 | WAZUH_PORTS | | DMZ vers SIEM (agent Wazuh) |
| 5 | Block | any | DMZ network | LAB_NETS | any | ✓ | Bloque DMZ vers le lab |
| 6 | Pass | TCP | DMZ network | any | PORT_WEB | | DMZ vers Internet (web) |

> 💡 **Why** — Rule 5 comes before rule 6, so "any" in rule 6 can only mean the Internet. Rule 2 (added in v1.3) lets PROXY01 take its time from the domain controller like every other server ([chapter 20.10](20-auto01-ansible.md#2010-linux-baseline-time-and-host-firewall-v13)). DNS uses UDP and falls back to TCP for large answers, hence TCP/UDP.

### 2A.6 DHCP relay

1. **Services → DHCRelay**. Top table **Destinations → +**: Name `SRV-AD`, Server `10.2.0.70` → **Save**.
2. Bottom table **Relays → +**: Enabled ✓, Interface UTILISATEURS, Destination SRV-AD → **Save → Apply**.

> 📝 **Note** — Equivalent of `ip helper-address 10.2.0.70` on a Cisco sub-interface. No DHCP server may run on the same interface (Kea/Dnsmasq stay disabled).

### 2A.7 Logging, GUI exposure and WAN options

| Menu | Setting | Value | Why |
|---|---|---|---|
| Firewall → Settings → Advanced | Log default block / bogons / private | ✓ | unexpected traffic is visible |
| | Log default pass | ✗ | removes NTP / anti-lockout noise |
| | Log automatic source NAT | ✗ | noise |
| System → Settings → Administration | Listen Interfaces | ADMINISTRATION only | the GUI must never answer on the WAN; frees port 443 for the DMZ publication |
| Interfaces → [WAN] | Block private networks | ✗ (lab only) | the lab WAN is itself private (VMware NAT); keep ✓ in production |
| Interfaces → [DMZ] | Block private / bogon | ✗ | internal zone |

### 2A.8 Remote syslog and configuration backup

1. **System → Settings → Logging → Remote → +**: Enabled ✓, Transport UDP(4), Applications empty (= all), Hostname `10.2.0.102`, Port `514`, rfc5424 ✗, Description `Wazuh SIEM01` → **Save → Apply**. (Wazuh side: [chapter 11.5](11-siem01-wazuh.md#115-opnsense-logs-by-syslog).)
2. **System → Configuration → Backups → Download**: tick **Encrypt this configuration file**, password, keep "Do not backup RRD data" → **Download configuration**. Copy the XML to `\\nas01\Sauvegardes\OPNSENSE`. Repeat after every change.

---

← [Part 1 — Reference sheets](01-reference-sheets.md) · [Contents](README.md) · [Part 3 — Network, track B: real Cisco hardware](02-track-b-cisco.md) →
