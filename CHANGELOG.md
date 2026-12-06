# Changelog

What changed in each version of the lab, newest first. Versions from v1.3 on are also published as GitHub [releases](https://github.com/nicolas-brunel/homelab-lab-local/releases).

## v1.4 — Attack surface, CI and agent versions (December 2026)

| | Before | After |
|---|---|---|
| Listening services | LNX01: avahi (mDNS) and cups; SIEM01: Wazuh API on every interface — blocked by ufw only | `reduce-surface.yml`: avahi/cups masked, API on 127.0.0.1 — nothing listens that is not needed |
| Quality gate | `ansible-lint` run by hand on AUTO01 | GitHub Actions on every change to `ansible/`, live badge |
| Wazuh agents | Windows and NAS01 on 4.14.9 | all 8 on 4.14.11, Windows/NAS01 upgraded from the manager (`agent_upgrade`, signed WPK) |

The last step met a real incident: the host laptop froze with 7 VMs, which corrupted SIEM01's internal database and NAS01's system disk. Diagnosed from the logs, SIEM01 repaired, NAS01 checked with `fsck` and `dpkg -V` then reverted to a snapshot — written up in [`troubleshooting.md`](troubleshooting.md).

## v1.3 — Linux baseline: time and host firewalls (December 2026)

Two more playbooks give every Linux server the same baseline ([chapter 20.10](docs/guide/20-auto01-ansible.md#2010-linux-baseline-time-and-host-firewall-v13)):

| | Before | After |
|---|---|---|
| Time source | mixed: internet pools, SRV-AD on one server, **none** on PROXY01 (DMZ), AUTO01 in UTC | `chrony.yml`: every server on SRV-AD (`^* 10.2.0.70`), Europe/Paris; one narrow DMZ rule (UDP 123 → DC) |
| Host firewall | LNX01 only, port 80 open to anyone | `ufw.yml` + `host_vars/`: least-privilege rules per server, deny by default — the Wazuh API (55000) is no longer reachable from the network |

Found on the way: Ubuntu 26.04 never selected the domain controller as time source (NTS pools + `authselectmode mix`), on SIEM01 since its install. Diagnosed with `chronyc selectdata`, fixed for every server in the playbook.

## v1.2 — Automation (December 2026)

Until v1.1 every Linux server was updated by hand, one SSH session at a time, and two of them still accepted passwords. Version 1.2 adds **AUTO01**, an Ansible control node on the admin network, and an Ansible project ([`ansible/`](ansible/README.md)):

| | Before | After |
|---|---|---|
| Linux updates | `apt` on each server by hand | `ansible-playbook update.yml` — all servers, Wazuh packages held, reboot needs reported |
| Wazuh agents (Linux) | download + `dpkg` on each server | `wazuh-agents.yml`: downloaded once, upgraded only where older, idempotent |
| SSH on SIEM01, PROXY01 | password accepted | keys only, no root login — `sshd -t` validation before the file is written |
| Secrets | typed at the prompt (`-K`) | Ansible Vault (AES-256), never in Git |
| Quality | — | `ansible-lint` production profile passes; every change committed in Git |
| Wazuh | 4.14.9 | 4.14.11, central components upgraded in the documented order |

Design choice: a dedicated control node — not the GLPI server (production) and not Kali (an attacker machine must not hold the admin keys). Build steps in [chapter 20](docs/guide/20-auto01-ansible.md) of the guide.

## v1.1 — PKI (October 2026)

The first version had two weak points: GLPI sent its LDAP bind password **in clear text** (port 389), and every web interface used a **self-signed** certificate. Version 1.1 adds an internal certificate authority:

| | Before | After |
|---|---|---|
| GLPI ↔ AD | LDAP 389, clear text | **LDAPS 636**, TLS |
| GLPI, OPNsense, Wazuh web interfaces | self-signed, browser warning | certificates from **LAB-ROOT-CA**, padlock |
| Domain machines | — | trust the CA automatically, auto-enrollment by GPO |
| CA monitoring | — | AD CS auditing + custom Wazuh rules |

Design choice: single-tier Enterprise root CA on a dedicated server, appropriate for a small environment. The guide also documents the production design (offline root + issuing CA).

## v1.0 — Initial lab

Segmented network with DMZ (OPNsense and Cisco versions), Active Directory with AGDLP and GPOs, file server, GLPI helpdesk published through an Nginx reverse proxy, NAS with RAID 1 and tested restores, Wazuh SIEM with firewall syslog and detection tests. Complete rebuild guide in English and French.
