# Partie 0 — Vue d'ensemble

Périmètre, matériel et les trois schémas du lab.

## Périmètre et matériel

### Ce que fournit le lab

| Service | Machine | Technologie |
|---|---|---|
| Routage, filtrage, NAT, relais DHCP, syslog | OPNsense (fw01) | OPNsense 26.7 |
| Annuaire, DNS, DHCP, heure, GPO | SRV-AD | Windows Server 2022 |
| Autorité de certification (PKI) : LDAPS, certificats HTTPS | CA01 | Windows Server 2025 · AD CS |
| Partages de fichiers avec droits AGDLP | FS01 | Windows Server 2025 |
| Helpdesk et base de connaissances | LNX01 | Debian 13 · GLPI 12 · Apache · MariaDB |
| Stockage des sauvegardes (RAID 1) | NAS01 | OpenMediaVault (Debian 13) |
| Supervision de sécurité (SIEM) | SIEM01 | Ubuntu Server 26.04 · Wazuh 4.14.11 |
| Publication de GLPI en HTTPS | PROXY01 (DMZ) | Debian 13 · Nginx |
| Poste utilisateur | CLT01 | Windows 11 Pro |
| Automatisation des serveurs Linux (v1.2) | AUTO01 | Ubuntu Server 26.04 · Ansible |

### Ordinateur hôte

| Élément | Valeur | Remarque |
|---|---|---|
| Modèle | Lenovo IdeaPad Pro 5 | |
| CPU | AMD Ryzen 7 8845HS — 8 cœurs / 16 threads | AMD-V activé ; le CPU n'est jamais le goulot (≈5 % avec 8 VM) |
| RAM | 32 Go LPDDR5X 7500 (soudée) — 30,8 Go utilisables | BIOS : UMA Frame Buffer Size = 1G (4G par défaut) rend ≈4 Go |
| Disques | 2 × SSD NVMe 1 To : système (C:) + Samsung 990 pour les VM (`D:\VMs`, depuis la v1.2) | disques des VM en allocation dynamique |
| Hyperviseur | VMware Workstation Pro (gratuit en usage personnel) | |

### Budget RAM

Lancer toutes les VM en même temps remplit le portable (≈97 % de RAM au repos avec les 8 premières VM) et peut le geler — deux fois en décembre 2026 avec 7 VM, ce qui en a abîmé deux ([chapitre 18](18-politique-snapshots-sauvegardes.md)). Travaillez par scénario : base = OPNsense + SRV-AD, puis ajoutez seulement ce dont la tâche a besoin.

| VM | RAM | vCPU | Disque(s) |
|---|---|---|---|
| 01 OPNsense | 1–2 Go | 2 | 20 Go |
| 02 SRV-AD | 3–4 Go | 2 | 60 Go |
| 03 SIEM01 | 4–8 Go (tas de l'indexeur = ½ RAM) | 4 | 60 Go (tout sur `/`) |
| 04 NAS01 | 1,5–2 Go | 2 | 16–20 Go système + 2 × 50 Go données |
| 05 FS01 | 3–4 Go | 2 | 60 Go système + 40 Go données (D:) |
| 06 LNX01 | 2 Go | 2 | 20 Go |
| 07 PROXY01 | 1 Go | 1 | 10 Go |
| 08 CLT01 | 3–4 Go | 2 | 64 Go (vTPM, VM chiffrée) |
| 09 CA01 | 2–3 Go | 2 | 60 Go |
| 10 AUTO01 | 1–2 Go | 2 | 25 Go |
| **Total** | **≈ 22–32 Go** | | |

| Scénario | VM à démarrer | ≈ RAM |
|---|---|---|
| Base (toujours) | OPNsense, SRV-AD | 4–6 Go |
| Tests partages / GPO | + FS01, CLT01 | 10–14 Go |
| GLPI | + LNX01 (+ CLT01) | 6–10 Go |
| Sauvegardes | + NAS01 + serveurs à sauvegarder | 8–14 Go |
| SIEM | + SIEM01 + machines surveillées | 10–16 Go |
| DMZ | + LNX01 + PROXY01 (+ SIEM01) | 7–13 Go |
| PKI | + CA01 (+ LNX01, PROXY01, SIEM01 pour leurs certificats) | 7–18 Go |
| Automatisation (Ansible) | + AUTO01 + les serveurs Linux qu'il gère (SIEM01, LNX01, PROXY01) | 12–19 Go |

## Schémas

### Schéma logique

![Schéma logique](../diagrams/logical-diagram.png)

*Figure 1 — Vue logique : zones, adresses et ce que chaque zone peut joindre.*

### Schéma physique — home lab (VMware)

![Schéma physique, VMware](../diagrams/physical-vmware.png)

*Figure 2 — Vue physique du home lab : chaque réseau virtuel joue le rôle d'un VLAN. Chaque carte de VM est reliée à un réseau virtuel = un VLAN du schéma. OPNsense est la seule machine reliée aux cinq.*

### Schéma physique — vrai matériel (parcours B)

![Schéma physique, matériel](../diagrams/physical-hardware.png)

*Figure 3 — Parcours B : routeur Cisco (router-on-a-stick), switch manageable, serveur Proxmox. Même plan IP que le lab VMware — seul le transport des VLAN change.*

> 📝 **Note** — Les libellés des schémas sont en anglais.

---

[Sommaire](README.md) · [Partie 1 — Fiches de référence](01-fiches-reference.md) →
