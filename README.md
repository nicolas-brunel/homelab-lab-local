# Home Lab — Small-Business Infrastructure (`lab.local`)

A complete small-business IT infrastructure built from scratch and documented end to end: segmented network with a DMZ, Active Directory, file server with AGDLP permissions, GLPI helpdesk published over HTTPS, NAS with RAID 1 and tested restores, a Wazuh SIEM, an internal PKI (AD CS) for LDAPS and trusted certificates, and Ansible automation of the Linux servers.

The whole lab runs **virtually** (VMware Workstation + OPNsense firewall). The network also exists in a **Cisco version** (router-on-a-stick, managed switch, ACLs, NAT), designed in Packet Tracer and **tested on real Cisco equipment in my school's lab rack**; the guide also covers hosting the servers on Proxmox. Both versions use the same IP plan and the same security rules.

[![ansible-lint](https://github.com/nicolas-brunel/homelab-lab-local/actions/workflows/ansible-lint.yml/badge.svg)](https://github.com/nicolas-brunel/homelab-lab-local/actions/workflows/ansible-lint.yml) · current version **v1.4** (December 2026) · [changelog](CHANGELOG.md)

![Logical diagram](docs/diagrams/logical-diagram.png)

## In 30 seconds

- **10 VMs, 4 network zones + DMZ, default deny between zones** — OPNsense for the full virtual lab, Cisco IOS for the network (Packet Tracer, then real equipment at school), same IP plan and rules.
- **Windows infrastructure**: Active Directory (13 users, AGDLP, 4 GPOs), internal PKI (LDAPS, trusted HTTPS everywhere), GLPI published through a DMZ reverse proxy.
- **Security monitoring**: Wazuh SIEM with 8 agents, firewall syslog and custom detection rules (AD CS abuse, MITRE ATT&CK T1649).
- **Automation**: 7 idempotent Ansible playbooks (updates, agents, SSH hardening, time, host firewalls, attack surface), secrets in Vault, `ansible-lint` in CI on every push.
- **Operated, not just installed**: [56 real problems](troubleshooting.md) diagnosed and fixed, 46 [acceptance tests](docs/acceptance-tests.md), a 107-page rebuild guide in English and French.

## Where to look first

| If you have… | Open |
|---|---|
| 2 minutes | [`troubleshooting.md`](troubleshooting.md) — how each problem was diagnosed: symptom → cause → fix |
| 5 minutes | the [screenshot gallery](docs/screenshots/README.md) — every feature tested on the running lab |
| an interest in automation | [`ansible/`](ansible/README.md) — playbooks, design choices, CI |
| time to rebuild it | the [complete guide](docs/guide/README.md) ([français](docs/guide-fr/README.md), [PDF EN](docs/HomeLab_Complete_Guide_EN.pdf), [PDF FR](docs/HomeLab_Guide_Complet_FR.pdf)) |

## What the lab provides

| Service | Machine | Technology |
|---|---|---|
| Routing, filtering, NAT, DHCP relay, syslog | fw01 | OPNsense 26.7 — *or* Cisco ISR + Catalyst 2960 |
| Directory, DNS, DHCP, NTP, Group Policy | SRV-AD | Windows Server 2022 |
| Certificate authority: LDAPS, HTTPS certificates | CA01 | Windows Server 2025 · AD CS |
| File shares with AGDLP permissions | FS01 | Windows Server 2025 |
| Helpdesk and knowledge base (LDAPS to AD) | LNX01 | Debian 13 · GLPI · Apache · MariaDB |
| Backup storage (RAID 1) | NAS01 | OpenMediaVault |
| Security monitoring (SIEM) | SIEM01 | Ubuntu Server 26.04 · Wazuh 4.14.11 |
| Publication of GLPI over HTTPS | PROXY01 (DMZ) | Debian 13 · Nginx reverse proxy |
| User workstation | CLT01 | Windows 11 Pro |
| Automation of the Linux servers | AUTO01 | Ubuntu Server 26.04 · Ansible |

## Network design

`10.2.0.0/24` split with VLSM into four zones — largest need first, default deny between zones.

| Zone | VLAN | Network | Gateway | Who lives there |
|---|---|---|---|---|
| UTILISATEURS (users) | 10 | 10.2.0.0/26 | 10.2.0.1 | workstations — DHCP via relay |
| SERVEURS (servers) | 20 | 10.2.0.64/27 | 10.2.0.65 | AD, certificate authority, file server, GLPI, NAS |
| ADMINISTRATION | 30 | 10.2.0.96/28 | 10.2.0.97 | admin PC, SIEM, Ansible control node, device management |
| DMZ | 40 | 10.2.0.112/28 | 10.2.0.113 | reverse proxy only |

Key rules (full tables in [`network/opnsense`](network/opnsense/README.md) and [`network/cisco`](network/cisco)):

- Users reach servers and the Internet, but **never** the admin network or the firewall itself (blocked and logged).
- The only narrow exception from users to admin: Wazuh agent ports to the SIEM.
- The DMZ can reach only DNS, GLPI on port 80 and the SIEM agent ports. Everything else toward the lab is **blocked and logged**.
- From outside, only HTTPS 443 is forwarded — to the reverse proxy, never to GLPI directly.
- Firewall / device management is reachable from the admin network only.

| Track A — virtual (as built) | Track B — real hardware |
|---|---|
| ![VMware physical view](docs/diagrams/physical-vmware.png) | ![Hardware view](docs/diagrams/physical-hardware.png) |
| OPNsense VM, one virtual network per VLAN | Router-on-a-stick, 802.1Q trunks, extended ACLs, NAT/PAT, Proxmox VLAN-aware bridge |

## Highlights

- **Active Directory**: OU design, 13 users, AGDLP groups (5 global / 9 domain local), 4 GPOs (password & lockout policy, wallpaper, drive mapping with item-level targeting, CMD restriction), logon hours.
- **Firewall**: aliases, per-zone rules, DHCP relay, destination NAT, GUI restricted to the admin zone, remote syslog to the SIEM.
- **Cisco version**: VLANs, port security, BPDU guard, native VLAN 999, router-on-a-stick with `ip helper-address`, stateless ACLs with `established`, NAT overload + static PAT, SSH-only management with `access-class`, NTP and syslog.
- **GLPI**: secure file layout (config and data outside the web root), LDAPS authentication against AD, profiles, ITIL categories, ticket workflow and knowledge base.
- **Backups**: Windows Server Backup to the NAS with a domain service account, Linux backup script with cron (DB dump + files + `glpicrypt.key`), **documented restore test**.
- **SIEM**: Wazuh all-in-one, agents on every machine, firewall syslog ingestion, detection tests (account lockout — rule 60115, repeated blocks / scans — rule 87702).
- **DMZ**: Nginx TLS reverse proxy with a certificate from the internal CA, isolation verified from the DMZ host.
- **PKI**: Enterprise root CA on a dedicated server, CRL/AIA over LDAP and HTTP, minimal templates, auto-enrollment by GPO, LDAPS on the domain controller, CSR-based certificates for GLPI, OPNsense and Wazuh (private keys never leave the device), CA backup to the NAS.
- **Detection engineering**: CA auditing enabled and custom Wazuh rules for AD CS events (mapped to MITRE ATT&CK T1649).
- **Automation (Ansible)**: dedicated control node, inventory groups, Ansible Vault, idempotent playbooks for updates, Wazuh agent upgrades, SSH hardening, time (chrony) and host firewalls (ufw, per-host rules), `--check --diff` before every change, `ansible-lint` production profile run by GitHub Actions on every push, Git history.
- **Hardening**: SSH keys only, root login disabled and least-privilege host firewalls (ufw), both enforced by Ansible on the Linux servers; services reachable only where needed.

## Repository contents

```
├─ docs/
│   ├─ guide/                          complete rebuild guide in Markdown, one file per chapter
│   ├─ guide-fr/                       same guide in French (Markdown)
│   ├─ HomeLab_Complete_Guide_EN.pdf   same guide as PDF (107 pages) — English
│   ├─ HomeLab_Guide_Complet_FR.pdf    same guide as PDF — French
│   ├─ addressing.md                   IP plan, inventory, DNS, web interfaces, flows
│   ├─ acceptance-tests.md             46-test acceptance checklist
│   ├─ diagrams/                       logical and physical diagrams
│   └─ screenshots/                    proof screenshots
├─ .github/workflows/                ansible-lint on every change to ansible/ (CI)
├─ ansible/                          Ansible project (v1.2–1.4): inventory, host_vars, playbooks, lint config — no secrets
├─ network/
│   ├─ opnsense/                       aliases, rules, NAT, relay (track A)
│   ├─ cisco/                          SW-LAB, R-LAB, L3-switch variant (track B)
│   └─ proxmox/                        VLAN-aware bridge configuration
├─ services/                           GLPI (Apache), Nginx, Wazuh (syslog + AD CS rules), SSH, PKI (CAPolicy.inf)
├─ scripts/
│   ├─ linux/                          GLPI backup, ufw, trust the lab root CA
│   └─ windows/                        AD user creation, share/ACL export, NTP, CA backup
├─ troubleshooting.md                  real problems met: symptom → cause → fix
├─ CHANGELOG.md                        what changed in each version (v1.0 → v1.4)
└─ ROADMAP.md                          next steps (Python, more Ansible, Cisco hardware)
```


## Documentation

The [complete guide](docs/guide/README.md) rebuilds the whole lab from an empty computer, step by step, with a check after every step. It has two network tracks (VMware + OPNsense, or Cisco hardware + Proxmox) followed by the shared server chapters, then acceptance tests, operating procedures, known problems, a backup policy and the automation part. Also available [in French](docs/guide-fr/README.md), and as PDF: [English](docs/HomeLab_Complete_Guide_EN.pdf) · [French](docs/HomeLab_Guide_Complet_FR.pdf).

## Security note

No password, private key, Ansible Vault file or exported firewall configuration is stored in this repository. Configuration files use placeholders such as `<admin-secret>`. All addresses are private RFC 1918 addresses of an isolated lab.

## Skills demonstrated

`Windows Server` `Active Directory` `Group Policy` `DNS` `DHCP` `NTFS / AGDLP` `OPNsense` `Cisco IOS` `VLAN / 802.1Q` `ACL` `NAT / PAT` `Linux (Debian, Ubuntu)` `Apache` `Nginx` `MariaDB` `GLPI` `LDAP` `SSH hardening` `Host firewall (ufw)` `NTP / chrony` `Ansible` `Ansible Vault` `Git` `GitHub Actions (CI)` `OpenMediaVault` `RAID` `Backup & restore` `Wazuh / SIEM` `Detection rules (Wazuh)` `PKI / AD CS` `LDAPS` `TLS certificates` `VMware` `Proxmox` `Technical documentation (EN / FR)`

## Background

Rebuilt alone at home from a project of my systems & network training (TSSR, EQF level 5), then extended during my Bachelor in systems administration & cybersecurity (EQF level 6) with a DMZ, a SIEM, backups, a PKI, Ansible automation and a hardware version.

## Related certifications

Cisco CCNA · CompTIA Security+ · CompTIA Server+ · CompTIA Network+ · CompTIA A+ · Microsoft AZ-900

## License

- Scripts and configuration files: [MIT](LICENSE)
- Documentation, diagrams and screenshots: [CC BY 4.0](LICENSE-docs)
