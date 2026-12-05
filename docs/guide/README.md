# Home lab — complete rebuild guide

🇫🇷 [Version française](../guide-fr/README.md)

**Small-business infrastructure, virtual or hardware.** Active Directory · GPO · AGDLP file server · OPNsense or Cisco router + switch, with DMZ · GLPI help desk · NAS with RAID 1 · backups with restore test · Wazuh SIEM · internal PKI (AD CS) with LDAPS and trusted certificates · Ansible automation of the Linux servers.

| Item | Value |
|---|---|
| Domain | lab.local (NetBIOS: LAB) |
| Address block | 10.2.0.0/24 split with VLSM into 4 zones |
| Network, track A | VMware Workstation on a Windows 11 laptop + OPNsense (as built) |
| Network, track B | Cisco router + managed switch + Proxmox server (same IP plan, CCNA practice) |
| Virtual machines | 10 (firewall, domain controller, certificate authority, SIEM, NAS, file server, GLPI server, reverse proxy, client, Ansible control node) |
| Based on | the TSSR "NovaTech" project, rebuilt alone at home |
| Version | 1.4 — December 2026 (v1.1: PKI · v1.2: Ansible automation, Wazuh 4.14.11 · v1.3: time from the DC and host firewalls · v1.4: attack surface, CI, all agents current) |

> 📝 **Note** — No password is written in this guide. Every account points to its entry in the password manager (KeePass/Bitwarden). MAC addresses are those of the current build: VMware generates new ones if you rebuild the VMs, so update the inventory table after a rebuild.

This guide is also available as a PDF: [English](../HomeLab_Complete_Guide_EN.pdf) · [Français](../HomeLab_Guide_Complet_FR.pdf).

## Contents

**[Part 0 — Overview](00-overview.md)** · scope and hardware · RAM budget · diagrams

**[Part 1 — Reference sheets](01-reference-sheets.md)** · addressing plan · machine inventory · DNS · web interfaces · accounts · ports and flows · operating the lab

**[Part 2 — Network, track A: VMware + OPNsense](02-track-a-vmware-opnsense.md)**
- 1A. Host PC preparation
- 2A. OPNsense firewall (fw01)

**[Part 3 — Network, track B: real Cisco hardware](02-track-b-cisco.md)**
- 1B. From VMware to hardware · 2B. Equipment, cabling and plan · 3B. Console access and factory reset
- 4B. Baseline: identity, passwords, SSH · 5B. Switch: VLANs, access ports, trunks · 6B. Router: router-on-a-stick and DHCP relay
- 7B. NAT and GLPI publication · 8B. ACLs · 9B. Time, logs to Wazuh, configuration backups
- 10B. Proxmox on the trunk · 11B. Tests · 12B. Troubleshooting

**Part 4 — Servers and services (both tracks)**

| # | Chapter |
|---|---|
| 3 | [SRV-AD — domain controller, DNS, DHCP, time](03-srv-ad.md) (starts with the track B translation table) |
| 4 | [Active Directory structure (AGDLP)](04-ad-structure-agdlp.md) |
| 5 | [FS01 — file server](05-fs01-file-server.md) |
| 6 | [GPOs and logon hours](06-gpo-logon-hours.md) |
| 7 | [CLT01 — client workstation](07-clt01-client.md) |
| 8 | [LNX01 — GLPI server](08-lnx01-glpi.md) |
| 9 | [NAS01 — OpenMediaVault, RAID 1](09-nas01-omv.md) |
| 10 | [Backups and restore test](10-backups-restore.md) |
| 11 | [SIEM01 — Wazuh](11-siem01-wazuh.md) |
| 12 | [DMZ — publishing GLPI over HTTPS](12-dmz-https.md) |
| 13 | [GLPI in use](13-glpi-in-use.md) |
| 14 | [PKI — certificate authority, LDAPS and trusted certificates](14-pki-adcs.md) |

**Part 5 — Operations**

| # | Chapter |
|---|---|
| 15 | [Acceptance tests (recette)](15-acceptance-tests.md) |
| 16 | [Operating procedures](16-operating-procedures.md) |
| 17 | [Known problems and fixes](17-known-problems.md) |
| 18 | [Snapshot and backup policy](18-snapshot-backup-policy.md) |
| 19 | [Improvement ideas](19-improvement-ideas.md) |

**Part 6 — Automation**

| # | Chapter |
|---|---|
| 20 | [AUTO01 — Ansible control node](20-auto01-ansible.md) |

**Appendices**
- [A — Complete Cisco configurations](appendix-a-cisco-configs.md)
- [B — Variant: layer-3 switch (CCNA)](appendix-b-l3-switch.md)
- [C — Variant: OPNsense on hardware](appendix-c-opnsense-hardware.md)
- [D — Cisco show commands · E — Command cheat sheet (Windows / Linux)](appendix-d-e-cheat-sheets.md)

## How to use this guide

This guide lets you rebuild the whole lab from an empty computer, in the right order, and understand why each choice was made.

### Pick your network track

| | Track A — full virtualisation | Track B — real hardware |
|---|---|---|
| Read | [Part 2](02-track-a-vmware-opnsense.md) (chapters 1A–2A) | [Part 3](02-track-b-cisco.md) (chapters 1B–12B) |
| Firewall / routing | OPNsense VM (stateful firewall) | Cisco router: sub-interfaces, ACLs, NAT |
| VLANs | VMware networks (VMnet1, LAN segments) | 802.1Q VLANs on a managed Cisco switch |
| Servers run on | VMware Workstation (laptop) | Proxmox VE (VLAN-aware bridge on a trunk) |
| Cost | free, one PC with 32 GB RAM | ≈ €150–300 used gear + a PC for Proxmox |
| Best for | learning the whole lab quickly | CCNA practice, a real cabled network |

Both tracks give the same IP plan, gateways, zones and rules. After your network track, continue with Part 4 (servers), which is shared: the opening table of [chapter 3](03-srv-ad.md#track-b-translation-table) translates the few VMware words for Proxmox. Mixed setups also work — for example OPNsense on a small PC with the Cisco switch ([Appendix C](appendix-c-opnsense-hardware.md)).

### How each chapter is written

| Element | What it gives you |
|---|---|
| Intro (2–3 lines) | what you are building and why |
| Numbered steps | exactly where to click and what to type; Windows/OMV labels are shown in French in **bold**, as they appear on screen |
| Settings tables | field → value, ready to copy |
| Code blocks | commands to paste as-is (replace values in `<angle brackets>`) |
| ✅ **Check** | the test that proves the step works, with the expected result |
| ⚠️ **Watch out** | real traps met while building this lab |
| 💡 **Why** | the concept behind a choice (useful for exams and interviews) |
| 📝 **Note** | extra context |

### Build order

| # | Chapter | Depends on |
|---|---|---|
| 1A–2A | Track A: host PC, VMware networks, OPNsense | — |
| 1B–12B | Track B: cabling, switch, router, NAT, ACLs, Proxmox, tests | — |
| 3 | SRV-AD: domain controller, DNS, DHCP, NTP | your track |
| 4 | AD structure: OUs, users, groups (AGDLP) | 3 |
| 5 | FS01: file server and shares | 4 |
| 6 | GPOs and logon hours | 5 |
| 7 | CLT01: client workstation and tests | 6 |
| 8 | LNX01: GLPI, LDAP, SSH by key, ufw | 3 |
| 9 | NAS01: OpenMediaVault, RAID 1 | 3 |
| 10 | Backups and restore test | 5, 8, 9 |
| 11 | SIEM01: Wazuh, agents, firewall/router syslog | track, 3 |
| 12 | DMZ: PROXY01, Nginx HTTPS, port forwarding | 8, 11 |
| 13 | GLPI in use: profiles, tickets, knowledge base | 8 |
| 14 | PKI: CA01, templates, auto-enrollment, LDAPS, trusted certificates, CA monitoring | 3, 8, 11, 12 |
| 15–19 | Tests, procedures, known problems, policies, improvements | all |
| 20 | AUTO01: Ansible, SSH keys, Vault, playbooks (updates, Wazuh agents, SSH hardening, chrony, ufw, attack surface), lint, CI | 8, 11, 12 |
