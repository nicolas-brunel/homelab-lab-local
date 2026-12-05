# Part 3 — Network, track B: real Cisco hardware

Router-on-a-stick, managed switch and Proxmox server. Same IP plan and same rules as [track A](02-track-a-vmware-opnsense.md), translated into IOS commands.

## 1B. From VMware to hardware

In the VMware lab, OPNsense was router, firewall and NAT, and each VMware network was a VLAN. On hardware, the same jobs are split between devices:

| Function | VMware lab | Hardware version |
|---|---|---|
| Zones / VLANs | VMnet1, LAN segments SRV20, LAN10, DMZ40 | VLANs 30, 20, 10, 40 on the switch |
| Carrying several zones on one cable | — | 802.1Q trunks (switch ↔ router, switch ↔ Proxmox) |
| Routing between zones | OPNsense interfaces em1–em4 | router sub-interfaces G0/0.10/.20/.30/.40 |
| Filtering | OPNsense rules (stateful) | extended ACLs (stateless: replies allowed with `established`) |
| DHCP relay | Services → DHCRelay | `ip helper-address 10.2.0.70` |
| Internet access | NAT on the WAN | NAT overload (PAT) on G0/1 |
| GLPI publication | Destination NAT 443 → PROXY01 | static PAT 443 → 10.2.0.114 |
| Logs to the SIEM | remote syslog | `logging host 10.2.0.102` |
| Admin access | GUI on ADMINISTRATION only | SSH only, vty restricted to 10.2.0.96/28 |
| Hypervisor | VMware Workstation | Proxmox, VM NICs tagged on a VLAN-aware bridge |

The hardware topology is Figure 3 in [Part 0](00-overview.md#physical-diagram--real-hardware-track-b).

## 2B. Equipment, cabling and plan

### 2B.1 Shopping list (used gear is fine)

| Item | Model examples | Note |
|---|---|---|
| Router | Cisco ISR 1941 or 2901 (IOS 15.x) | avoid 1841 (IOS 12.4); 2 GE ports needed |
| Switch | Catalyst 2960 / 2960-Plus / 2960-X, or fanless 2960-8TC-L / 2960C | 48-port models are loud |
| Console cable | USB → RJ45 (FTDI chip) | mandatory for the first configuration |
| Hypervisor | PC or mini PC with Proxmox (e.g. Lenovo M920q, 32 GB) | a 2nd disk for backups |
| Cables | RJ45 patch cables (+1 crossover for very old ports) | |
| Optional | Catalyst 3560 (layer 3) | inter-VLAN routing with SVIs ([Appendix B](appendix-b-l3-switch.md)) |

### 2B.2 Addressing plan

| Zone | VLAN | Network | Gateway (router) | Static devices |
|---|---|---|---|---|
| UTILISATEURS | 10 | 10.2.0.0/26 | 10.2.0.1 | DHCP .10–.60 from SRV-AD |
| SERVEURS | 20 | 10.2.0.64/27 | 10.2.0.65 | SRV-AD .70 · FS01 .71 · LNX01 .72 · NAS01 .73 |
| ADMINISTRATION | 30 | 10.2.0.96/28 | 10.2.0.97 | switch .98 · Proxmox .100 · admin PCs .101, .104–.108 · SIEM01 .102 · AUTO01 .103 |
| DMZ | 40 | 10.2.0.112/28 | 10.2.0.113 | PROXY01 .114 |
| Parking | 999 | — | — | unused ports and native VLAN of trunks |
| WAN | — | ISP box LAN (e.g. 192.168.1.0/24) | ISP box | router G0/1 by DHCP |

> 📝 **Note** — SIEM01 moves to the ADMINISTRATION VLAN as in the VMware lab; the admin PC overlaps it at .101–.108, so give your admin PCs .101, .104–.108 and keep .102 for SIEM01 and .103 for AUTO01 (Ansible control node, v1.2).

### 2B.3 Port and cabling table

| Device | Port | Mode | VLAN | Connected to |
|---|---|---|---|---|
| Router | G0/1 | routed (outside) | — | ISP box |
| Router | G0/0 | trunk (sub-interfaces) | 10, 20, 30, 40 | switch Gi0/1 |
| Switch | Gi0/1 | trunk | 10, 20, 30, 40 (native 999) | router G0/0 |
| Switch | Gi0/2 | trunk | 10, 20, 30, 40 (native 999) | Proxmox NIC |
| Switch | Fa0/1–4 | access | 30 | admin PCs |
| Switch | Fa0/5–8 | access | 10 | user PCs |
| Switch | Fa0/9–24 | access, shutdown | 999 | unused |
| Admin PC | NIC | — | 30 | static 10.2.0.101/28 · gw 10.2.0.97 · DNS 10.2.0.70 |

> 💡 **Why** — The admin PC now has a real gateway (10.2.0.97): no persistent route is needed any more, unlike the VMware lab where the host adapter had no gateway.

## 3B. Console access and factory reset

### 3B.1 Connect

1. Plug the console cable into the CONSOLE port (blue/RJ45) and a USB port of the admin PC.
2. Windows: **Gestionnaire de périphériques → Ports (COM et LPT)** → note the COM number.
3. PuTTY (or Tera Term): Serial, COMx, 9600 baud, 8 data bits, no parity, 1 stop bit, flow control none.
4. Press Enter. Answer `no` to "Would you like to enter the initial configuration dialog?".

### 3B.2 Start from a clean configuration (used equipment)

```cisco
! ---- switch
enable
delete flash:vlan.dat                  (confirm with Enter)
erase startup-config
reload                                 (answer "no" if asked to save)

! ---- router
enable
erase startup-config
reload
```

> ⚠️ **Watch out** — On a switch, VLANs are stored in `vlan.dat`, not in the configuration: erasing only the startup-config keeps the old VLANs. If an enable password blocks you, use the password-recovery procedure of the model (break sequence / MODE button) — good practice for the CCNA anyway.

## 4B. Baseline: identity, passwords, SSH

The same base on both devices (shown for the switch; change the hostname to `R-LAB` on the router and use `line vty 0 4`).

```cisco
enable
configure terminal
hostname SW-LAB
no ip domain-lookup
ip domain-name lab.local
enable secret <enable-secret>
service password-encryption
username admin privilege 15 secret <admin-secret>
banner motd # Acces reserve aux administrateurs du lab #
!
line console 0
  login local
  logging synchronous
  exec-timeout 10 0
!
crypto key generate rsa modulus 2048
ip ssh version 2
ip ssh time-out 60
ip ssh authentication-retries 3
!
access-list 30 remark Admin network only
access-list 30 permit 10.2.0.96 0.0.0.15
line vty 0 15
  transport input ssh
  login local
  access-class 30 in
  exec-timeout 10 0
end
copy running-config startup-config
```

| Command | Why |
|---|---|
| `no ip domain-lookup` | a typo is not sent to a DNS lookup that freezes the console |
| `enable secret` / `username … secret` | hashed secrets (type 9/5) instead of reversible passwords |
| `crypto key …` / `ip ssh version 2` | SSH needs a hostname, a domain name and an RSA key |
| `transport input ssh` | Telnet (clear text) refused |
| `access-class 30 in` | SSH only from 10.2.0.96/28 — replaces the OPNsense rule "GUI on ADMINISTRATION only" |

> ✅ **Check** — `show ip ssh` → *SSH Enabled - version 2.0*. Later, from the admin PC: `ssh admin@10.2.0.98` (switch) and `ssh admin@10.2.0.97` (router).

## 5B. Switch: VLANs, access ports, trunks

### 5B.1 VLANs

```cisco
configure terminal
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
exit
```

### 5B.2 Access ports

```cisco
spanning-tree mode rapid-pvst
!
interface range fa0/1 - 4
  description PC-ADMIN
  switchport mode access
  switchport access vlan 30
  switchport nonegotiate
  spanning-tree portfast
  spanning-tree bpduguard enable
!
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
!
interface range fa0/9 - 24
  description NON-UTILISE
  switchport mode access
  switchport access vlan 999
  shutdown
```

> 💡 **Why** — `portfast`: an access port forwards immediately (no 30 s STP wait at boot, DHCP works). `bpduguard`: if someone plugs a switch there, the port goes err-disabled instead of creating a loop. `port-security` limits the MAC addresses on user ports. Unused ports are shut and parked in VLAN 999.

### 5B.3 Trunks

```cisco
interface gi0/1
  description TRUNK-ROUTEUR
  switchport mode trunk
  switchport trunk native vlan 999
  switchport trunk allowed vlan 10,20,30,40
  switchport nonegotiate
!
interface gi0/2
  description TRUNK-PROXMOX
  switchport mode trunk
  switchport trunk native vlan 999
  switchport trunk allowed vlan 10,20,30,40
  switchport nonegotiate
```

> ⚠️ **Watch out** — On a layer-3 switch (3560/3650) add `switchport trunk encapsulation dot1q` before `switchport mode trunk`. The native VLAN must be the same at both ends of a trunk (CDP reports "native VLAN mismatch"); 999 carries nothing, which avoids VLAN-hopping tricks.

### 5B.4 Management address

```cisco
interface vlan 30
 description MANAGEMENT
 ip address 10.2.0.98 255.255.255.240
 no shutdown
interface vlan 1
 shutdown
ip default-gateway 10.2.0.97
end
copy running-config startup-config
```

> ✅ **Check** — `show vlan brief` (ports in the right VLANs) · `show interfaces trunk` (Gi0/1, Gi0/2 trunking, allowed 10,20,30,40, native 999) · `show interfaces status` · `show port-security`.

## 6B. Router: router-on-a-stick and DHCP relay

```cisco
configure terminal
interface g0/0
  description TRUNK-SWITCH
  no ip address
  no shutdown
!
interface g0/0.10
  description VLAN10-UTILISATEURS
  encapsulation dot1Q 10
  ip address 10.2.0.1 255.255.255.192
  ip helper-address 10.2.0.70
!
interface g0/0.20
  description VLAN20-SERVEURS
  encapsulation dot1Q 20
  ip address 10.2.0.65 255.255.255.224
!
interface g0/0.30
  description VLAN30-ADMINISTRATION
  encapsulation dot1Q 30
  ip address 10.2.0.97 255.255.255.240
!
interface g0/0.40
  description VLAN40-DMZ
  encapsulation dot1Q 40
  ip address 10.2.0.113 255.255.255.240
!
interface g0/1
  description WAN-BOX
  ip address dhcp
  no shutdown
end
```

> 💡 **Why** — One physical port, four logical gateways: each sub-interface handles the frames tagged with its VLAN. `ip helper-address` turns the DHCP broadcasts of VLAN 10 into unicast packets to SRV-AD (option 003 of the scope must be 10.2.0.1). `ip address dhcp` on G0/1 also installs the default route given by the ISP box.

> ✅ **Check** — `show ip interface brief` (all up/up) · `show ip route` (four connected networks + default route) · from the admin PC: `ping 10.2.0.1`, `.65`, `.97`, `.113` · a user PC gets 10.2.0.10–.60 with DHCP server 10.2.0.70.

## 7B. NAT and GLPI publication

```cisco
configure terminal
interface g0/0.10
  ip nat inside
interface g0/0.20
  ip nat inside
interface g0/0.30
  ip nat inside
interface g0/0.40
  ip nat inside
interface g0/1
  ip nat outside
!
ip access-list standard NAT-LAB
  permit 10.2.0.0 0.0.0.255
ip nat inside source list NAT-LAB interface g0/1 overload
!
ip nat inside source static tcp 10.2.0.114 443 interface g0/1 443
end
```

| Line | Role |
|---|---|
| `ip nat inside` / `outside` | which side is the lab, which side is the Internet (swapping them = no NAT at all) |
| `… list NAT-LAB interface g0/1 overload` | PAT: the whole lab goes out with the WAN address (equivalent of OPNsense's automatic outbound NAT) |
| `static tcp 10.2.0.114 443 interface g0/1 443` | port forwarding: WAN:443 → PROXY01:443 (Destination NAT) |

> 📝 **Note** — To test the publication, browse the router's WAN address from a PC on the ISP box network. On a real Internet line, also forward 443 on the ISP box to the router (or put the router in the box's DMZ). The GUI/HTTP server of the router stays off: `no ip http server` and `no ip http secure-server`.

> ✅ **Check** — `show ip nat translations` · `show ip nat statistics` · from a server: `ping 1.1.1.1`.

## 8B. ACLs — the firewall rules in IOS

Extended ACLs are applied inbound on the sub-interface of the zone they protect against. Unlike OPNsense, an ACL is stateless: it does not remember connections. Replies to TCP sessions opened from elsewhere are allowed with `established`; replies to traffic leaving the zone are not filtered because the ACL only checks packets entering the router from that zone.

### 8B.1 UTILISATEURS (VLAN 10)

```cisco
ip access-list extended ACL-USERS
  remark --- DHCP to the relay
  permit udp any any eq bootps
  remark --- replies to sessions opened from other zones
  permit tcp 10.2.0.0 0.0.0.63 any established
  permit icmp 10.2.0.0 0.0.0.63 any echo-reply
  remark --- Wazuh agents to SIEM01 only
  permit tcp 10.2.0.0 0.0.0.63 host 10.2.0.102 range 1514 1515
  remark --- admin network and router management are forbidden
  deny   ip 10.2.0.0 0.0.0.63 10.2.0.96 0.0.0.15 log
  deny   tcp 10.2.0.0 0.0.0.63 host 10.2.0.1 eq 22 log
  remark --- everything else (servers, Internet)
  permit ip 10.2.0.0 0.0.0.63 any
!
interface g0/0.10
  ip access-group ACL-USERS in
```

### 8B.2 DMZ (VLAN 40)

```cisco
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
!
interface g0/0.40
  ip access-group ACL-DMZ in
```

> 💡 **Why** — Same logic as the OPNsense DMZ rules: DNS, GLPI:80, the SIEM agent ports and NTP to the DC (added in v1.3) are the only ways into the lab; the deny to 10.2.0.0/24 (logged) comes before the Internet permits; the final deny is implicit anyway but adding `log` makes it visible.

### 8B.3 SERVEURS and ADMINISTRATION

No ACL, as in the VMware lab ("Serveurs vers tout", "Default allow LAN"). Optional hardening: restrict servers' outbound Internet to 80/443/123/53 with an `ACL-SERVERS` built the same way.

### 8B.4 Editing an ACL safely

```cisco
show access-lists ACL-USERS          (each line has a sequence number: 10, 20, 30…)
configure terminal
ip access-list extended ACL-USERS
 15 permit tcp 10.2.0.0 0.0.0.63 host 10.2.0.71 eq 445    (inserted between 10 and 20)
 no 40                                                    (removes line 40)
```

> ⚠️ **Watch out** — Order matters and the end of every ACL is an invisible `deny any`. Apply a new ACL from the console (not over SSH) or schedule a safety reload: `reload in 10` before the change, `reload cancel` once it works.

> ✅ **Check** — `show access-lists` (match counters increase) · `show ip interface g0/0.10` ("Inbound access list is ACL-USERS") · from a user PC: `ping 10.2.0.97` fails, `Test-NetConnection 10.2.0.102 -Port 1514` True, `-Port 443` False.

## 9B. Time, logs to Wazuh, configuration backups

### 9B.1 NTP and timestamps (both devices)

```cisco
configure terminal
clock timezone CET 1 0
clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00
ntp server 10.2.0.70
service timestamps log datetime msec localtime show-timezone
service timestamps debug datetime msec localtime
end
show ntp associations          (* in front of 10.2.0.70 = synchronised)
```

### 9B.2 Syslog to SIEM01

```cisco
configure terminal
logging host 10.2.0.102
logging trap informational
logging source-interface g0/0.30                   (router; on the switch: vlan 30)
end
```

On SIEM01, allow the two devices in the syslog block of `/var/ossec/etc/ossec.conf`, then restart `wazuh-manager`:

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>10.2.0.97</allowed-ips>
  <allowed-ips>10.2.0.98</allowed-ips>
  <local_ip>10.2.0.102</local_ip>
</remote>
```

> 📝 **Note** — Wazuh ships decoders and rules for Cisco IOS messages (`%SEC-6-IPACCESSLOGP` for logged ACL hits, `%SYS-5-CONFIG_I` for configuration changes, login failures…). Check what your messages produce with `wazuh-logtest`, exactly as for OPNsense.

### 9B.3 Saving configurations

| Method | Command |
|---|---|
| Local | `copy running-config startup-config` (after every change) |
| TFTP to the admin PC (Tftpd64) | `copy running-config tftp:` → 10.2.0.101 → R-LAB.cfg |
| Manual | `terminal length 0` · `show running-config` → paste into R-LAB.txt / SW-LAB.txt on the NAS |

Keep dated copies in `\\nas01\Sauvegardes\CISCO` (equivalent of the OPNsense XML).

## 10B. Proxmox on the trunk

### 10B.1 Management address in VLAN 30

Install Proxmox, then edit `/etc/network/interfaces` from the physical console (keep a copy: `cp /etc/network/interfaces /root/interfaces.bak`) — also in [`network/proxmox/interfaces`](../../network/proxmox/interfaces):

```text
auto lo
iface lo inet loopback

iface eno1 inet manual

auto vmbr0
iface vmbr0 inet manual
    bridge-ports eno1
    bridge-stp off
    bridge-fd 0
    bridge-vlan-aware yes
    bridge-vids 10 20 30 40

auto vmbr0.30
iface vmbr0.30 inet static
    address 10.2.0.100/28
    gateway 10.2.0.97
```

`ifreload -a`, then from the admin PC: https://10.2.0.100:8006. Rollback: restore the `.bak` file and `ifreload -a`.

### 10B.2 VM network cards

| VM | Bridge | VLAN Tag | IP (unchanged) |
|---|---|---|---|
| SRV-AD, FS01, LNX01, NAS01, CA01 | vmbr0 | 20 | .70 / .71 / .72 / .73 / .74 |
| SIEM01 | vmbr0 | 30 | .102 |
| PROXY01 | vmbr0 | 40 | .114 |
| CLT01 (test VM) | vmbr0 | 10 | DHCP |

> 📝 **Note** — Windows sees a new network card when a VM moves from VMware to Proxmox (VirtIO or e1000): set its static IP again inside the VM. VirtIO cards need the virtio-win drivers.

### 10B.3 Snapshots and backups

- Snapshot `BASE-PROPRE` of each VM right after OS install and updates.
- Third disk → **Datacenter → Storage → Add → Directory**, content *VZDump backup file*.
- **Datacenter → Backup → Add**: all VMs, mode Snapshot, ZSTD, retention 3, nightly.
- Restore test to a new VMID with **Unique** (new MAC) while the original is stopped — never a copy of the DC while the original runs.

## 11B. Tests

| # | Test | From | Expected |
|---|---|---|---|
| 1 | `show interfaces trunk` | switch | Gi0/1, Gi0/2 trunking, VLANs 10,20,30,40, native 999 |
| 2 | `show ip interface brief` | router | G0/0.x and G0/1 up/up |
| 3 | ping the 4 gateways | admin PC | all reply |
| 4 | `ipconfig /all` | user PC | 10.2.0.10–.60, gw 10.2.0.1, DHCP server 10.2.0.70 |
| 5 | `ping srv-ad.lab.local` / `1.1.1.1` | user PC | reply / reply |
| 6 | `ping 10.2.0.97`, `ssh admin@10.2.0.1` | user PC | fail (ACL hits visible in `show access-lists`) |
| 7 | `Test-NetConnection 10.2.0.102 -Port 1514` / `443` | user PC | True / False |
| 8 | `ssh admin@10.2.0.97` / `.98` | admin PC | OK |
| 9 | ssh from a user PC | user PC | refused (access-class) |
| 10 | PROXY01 → 10.2.0.70:445 and 10.2.0.72:22 | PROXY01 | blocked, logged |
| 11 | `https://<router WAN IP>` | PC on ISP network | GLPI login page through PROXY01 |
| 12 | `show ip nat translations` | router | PAT entries + static 443 |
| 13 | `show ntp associations` | both | synchronised to 10.2.0.70 |
| 14 | Wazuh Threat Hunting, location 10.2.0.97 | admin PC | Cisco events (ACL hits, config changes) |
| 15 | plug a small switch on Fa0/5 | — | port err-disabled (bpduguard) |

## 12B. Troubleshooting

| Symptom | Likely cause | Check / fix |
|---|---|---|
| Users get 169.254.x.x | no helper-address, ACL blocks bootps, scope inactive, port in wrong VLAN | `show run int g0/0.10` · `show vlan brief` · DHCP console on SRV-AD |
| A VLAN cannot reach its gateway | VLAN not allowed on the trunk / wrong dot1Q number | `show interfaces trunk` · `show run int g0/0.x` |
| CDP: native VLAN mismatch | native VLAN different at each end | same native vlan on both trunk ends |
| Trunk does not come up | DTP disabled on one side only, encapsulation missing (L3 switch) | `switchport mode trunk` on both, `trunk encapsulation dot1q` |
| Port down "err-disabled" | bpduguard or port-security violation | `show interfaces status err-disabled` · fix the cause · `shutdown` / `no shutdown` |
| No Internet from the lab | `ip nat inside/outside` swapped, NAT ACL wrong, no default route | `show ip nat statistics` · `show ip route` |
| Everything blocked after applying an ACL | implicit deny, missing established/return traffic | `show access-lists` counters · `reload in 10` before testing |
| SSH refused from the admin PC | no RSA key, access-class, transport input | `show ip ssh` · `show run \| section line vty` |
| No logs in Wazuh | allowed-ips missing, wrong source interface, ACL | `tcpdump -ni any udp port 514` on SIEM01 |
| Wrong time in logs | NTP not synchronised, timezone missing | `show clock detail` · `show ntp status` |
| Proxmox unreachable after network change | VLAN 30 not on the trunk, wrong vmbr0.30 config | console: `ip a`, `cat /etc/network/interfaces`, restore `.bak` |

---

← [Part 2 — Network, track A: VMware + OPNsense](02-track-a-vmware-opnsense.md) · [Contents](README.md) · [Part 4 — Servers and services (both tracks)](03-srv-ad.md) →
