# Part 0 — Overview

Scope, hardware, and the three diagrams of the lab.

## Scope and hardware

### What the lab provides

| Service | Machine | Technology |
|---|---|---|
| Routing, filtering, NAT, DHCP relay, syslog | OPNsense (fw01) | OPNsense 26.7 |
| Directory, DNS, DHCP, time, GPO | SRV-AD | Windows Server 2022 |
| Certificate authority (PKI): LDAPS, HTTPS certificates | CA01 | Windows Server 2025 · AD CS |
| File shares with AGDLP permissions | FS01 | Windows Server 2025 |
| Help desk and knowledge base | LNX01 | Debian 13 · GLPI 12 · Apache · MariaDB |
| Backup storage (RAID 1) | NAS01 | OpenMediaVault (Debian 13) |
| Security monitoring (SIEM) | SIEM01 | Ubuntu Server 26.04 · Wazuh 4.14.11 |
| Publication of GLPI over HTTPS | PROXY01 (DMZ) | Debian 13 · Nginx |
| User workstation | CLT01 | Windows 11 Pro |
| Automation of the Linux servers (v1.2) | AUTO01 | Ubuntu Server 26.04 · Ansible |

### Host computer

| Item | Value | Note |
|---|---|---|
| Model | Lenovo IdeaPad Pro 5 | |
| CPU | AMD Ryzen 7 8845HS — 8 cores / 16 threads | AMD-V enabled; CPU is never the bottleneck (≈5% with 8 VMs) |
| RAM | 32 GB LPDDR5X 7500 (soldered) — 30.8 GB usable | BIOS: UMA Frame Buffer Size = 1G (default 4G) gives back ≈4 GB |
| Disks | 2 × 1 TB NVMe SSD: system (C:) + Samsung 990 for the VMs (`D:\VMs`, since v1.2) | VM disks thin-provisioned |
| Hypervisor | VMware Workstation Pro (free for personal use) | |

### RAM budget

Running every VM at once fills the laptop (≈97% RAM at idle with the first 8 VMs) and can freeze it — twice in December 2026 with 7 VMs, which damaged two of them ([chapter 18](18-snapshot-backup-policy.md)). Work by scenario: base = OPNsense + SRV-AD, then add only what the task needs.

| VM | RAM | vCPU | Disk(s) |
|---|---|---|---|
| 01 OPNsense | 1–2 GB | 2 | 20 GB |
| 02 SRV-AD | 3–4 GB | 2 | 60 GB |
| 03 SIEM01 | 4–8 GB (indexer heap = ½ RAM) | 4 | 60 GB (all to `/`) |
| 04 NAS01 | 1.5–2 GB | 2 | 16–20 GB system + 2 × 50 GB data |
| 05 FS01 | 3–4 GB | 2 | 60 GB system + 40 GB data (D:) |
| 06 LNX01 | 2 GB | 2 | 20 GB |
| 07 PROXY01 | 1 GB | 1 | 10 GB |
| 08 CLT01 | 3–4 GB | 2 | 64 GB (vTPM, encrypted VM) |
| 09 CA01 | 2–3 GB | 2 | 60 GB |
| 10 AUTO01 | 1–2 GB | 2 | 25 GB |
| **Total** | **≈ 22–32 GB** | | |

| Scenario | VMs to start | ≈ RAM |
|---|---|---|
| Base (always) | OPNsense, SRV-AD | 4–6 GB |
| Shares / GPO tests | + FS01, CLT01 | 10–14 GB |
| GLPI | + LNX01 (+ CLT01) | 6–10 GB |
| Backups | + NAS01 + servers to back up | 8–14 GB |
| SIEM | + SIEM01 + monitored machines | 10–16 GB |
| DMZ | + LNX01 + PROXY01 (+ SIEM01) | 7–13 GB |
| PKI | + CA01 (+ LNX01, PROXY01, SIEM01 for their certificates) | 7–18 GB |
| Automation (Ansible) | + AUTO01 + the Linux servers it manages (SIEM01, LNX01, PROXY01) | 12–19 GB |

## Diagrams

### Logical diagram

![Logical diagram](../diagrams/logical-diagram.png)

*Figure 1 — Logical view: zones, addresses, and what each zone may reach.*

### Physical diagram — home lab (VMware)

![Physical diagram, VMware](../diagrams/physical-vmware.png)

*Figure 2 — Physical view of the home lab: each virtual network plays the role of one VLAN. Each VM card is attached to one virtual network = one VLAN of the design. OPNsense is the only machine attached to all five.*

### Physical diagram — real hardware (track B)

![Physical diagram, hardware](../diagrams/physical-hardware.png)

*Figure 3 — Track B: Cisco router (router-on-a-stick), managed switch, Proxmox server. Same IP plan as the VMware lab — only the transport of the VLANs changes.*

---

[Contents](README.md) · [Part 1 — Reference sheets](01-reference-sheets.md) →
