# Partie 1 — Fiches de référence

Tout pour retrouver une adresse, un lien ou un compte en quelques secondes.

## Plan d'adressage (VLSM)

Bloc 10.2.0.0/24, découpé du plus gros besoin au plus petit pour que chaque sous-réseau reste aligné. Les passerelles sont la première adresse utilisable de chaque sous-réseau (ce sont les interfaces d'OPNsense).

| Zone / VLAN | Besoin | Réseau | Masque | Plage utilisable | Passerelle | Broadcast |
|---|---|---|---|---|---|---|
| UTILISATEURS — 10 | 50 | 10.2.0.0/26 | 255.255.255.192 | .1 – .62 | 10.2.0.1 | 10.2.0.63 |
| SERVEURS — 20 | 20 | 10.2.0.64/27 | 255.255.255.224 | .65 – .94 | 10.2.0.65 | 10.2.0.95 |
| ADMINISTRATION — 30 | 10 | 10.2.0.96/28 | 255.255.255.240 | .97 – .110 | 10.2.0.97 | 10.2.0.111 |
| DMZ — 40 | ≤ 14 | 10.2.0.112/28 | 255.255.255.240 | .113 – .126 | 10.2.0.113 | 10.2.0.127 |
| Réserve | — | 10.2.0.128/25 | 255.255.255.128 | .129 – .254 | — | 10.2.0.255 |
| WAN (NAT VMware) | — | 192.168.10.0/24 | 255.255.255.0 | DHCP par VMware | 192.168.10.2 | — |

### DHCP

| Étendue | Plage | Options | Servie par |
|---|---|---|---|
| VLAN10-Utilisateurs (10.2.0.0/26) | 10.2.0.10 – 10.2.0.60 | 003 Routeur 10.2.0.1 · 006 DNS 10.2.0.70 · 015 Domaine lab.local | SRV-AD, via le relais DHCP d'OPNsense |

Les serveurs, les machines d'admin et de la DMZ sont tous en adresse statique. Les adresses .2–.9 et .61–.62 du VLAN 10 sont laissées libres pour des imprimantes ou d'autres équipements fixes.

## Inventaire des machines

### Identité et ressources

| # | VM (VMware) | Nom d'hôte / FQDN | OS | Rôle | Dossier VMware |
|---|---|---|---|---|---|
| 01 | 01 - OPNSense | fw01.lab.local | OPNsense 26.7 | pare-feu, routeur, NAT, relais | 01-Infrastructure |
| 02 | 02 - SRV-AD | SRV-AD.lab.local | Win Server 2022 Std | AD DS, DNS, DHCP, NTP | 01-Infrastructure |
| 03 | 03 - SIEM01 | siem01.lab.local | Ubuntu Server 26.04 | SIEM Wazuh | 02-Serveurs |
| 04 | 04 - NAS01 | nas01.lab.local | OpenMediaVault | stockage sauvegardes, RAID 1 | 02-Serveurs |
| 05 | 05 - FS01 | FS01.lab.local | Win Server 2025 DC | serveur de fichiers (AGDLP) | 02-Serveurs |
| 06 | 06 - LNX01 | lnx01.lab.local | Debian 13 | GLPI 12 | 02-Serveurs |
| 07 | 07 - PROXY01 | proxy01.lab.local | Debian 13 (sans GUI) | reverse proxy Nginx | 03-DMZ |
| 08 | 08 - CLT01 | CLT01.lab.local | Windows 11 Pro | poste client | 04-Clients |
| 09 | 09 - CA01 | CA01.lab.local | Win Server 2025 DC | AC racine d'entreprise (AD CS) | 01-Infrastructure |
| 10 | 10 - AUTO01 | auto01.lab.local | Ubuntu Server 26.04 | nœud de contrôle Ansible (v1.2) | 05-Administration |

### Réseau

| VM | Interface | IP / préfixe | Passerelle | DNS | Adresse MAC | Réseau VMware |
|---|---|---|---|---|---|---|
| OPNsense | em0 WAN | DHCP (192.168.10.136) | 192.168.10.2 | — | 00:0C:29:9D:D8:AC | NAT (VMnet8) |
| | em1 ADMIN | 10.2.0.97/28 | — | — | 00:0C:29:9D:D8:B6 | VMnet1 host-only |
| | em2 SERVEURS | 10.2.0.65/27 | — | — | 00:0C:29:9D:D8:C0 | segment SRV20 |
| | em3 UTILISATEURS | 10.2.0.1/26 | — | — | 00:0C:29:9D:D8:CA | segment LAN10 |
| | em4 DMZ | 10.2.0.113/28 | — | — | 00:50:56:2F:6E:75 | segment DMZ40 |
| SRV-AD | Ethernet0 | 10.2.0.70/27 | 10.2.0.65 | 127.0.0.1 | 00:0C:29:B4:64:C2 | SRV20 |
| FS01 | Ethernet0 | 10.2.0.71/27 | 10.2.0.65 | 10.2.0.70 | 00:0C:29:32:B6:2C | SRV20 |
| LNX01 | ens33 | 10.2.0.72/27 | 10.2.0.65 | 10.2.0.70 | 00:0C:29:BD:24:24 | SRV20 |
| NAS01 | ens33 | 10.2.0.73/27 | 10.2.0.65 | 10.2.0.70 | 00:0C:29:61:1E:46 | SRV20 |
| SIEM01 | ens33 | 10.2.0.102/28 | 10.2.0.97 | 10.2.0.70 | 00:0C:29:3A:97:99 | VMnet1 |
| PROXY01 | ens33 | 10.2.0.114/28 | 10.2.0.113 | 10.2.0.70 | 00:0C:29:8D:29:D0 | DMZ40 |
| CLT01 | Ethernet0 | DHCP (10.2.0.10) | 10.2.0.1 | 10.2.0.70 | 00:0C:29:BC:25:63 | LAN10 |
| CA01 | Ethernet0 | 10.2.0.74/27 | 10.2.0.65 | 10.2.0.70 | 00:0C:29:F1:DB:C3 | SRV20 |
| AUTO01 | ens32 | 10.2.0.103/28 | 10.2.0.97 | 10.2.0.70 | 00:0C:29:E6:39:DD | VMnet1 |
| PC hôte | carte VMnet1 | 10.2.0.101/28 | aucune | box | (hôte) | VMnet1 |

### Équipements réseau du parcours B

| Équipement | Interface | IP / préfixe | Accès |
|---|---|---|---|
| R-LAB (routeur) | G0/0.30 · .20 · .10 · .40 | 10.2.0.97 · .65 · .1 · .113 | SSH admin@10.2.0.97 (depuis ADMIN uniquement) |
| | G0/1 (extérieur) | DHCP de la box | — |
| SW-LAB (switch) | SVI VLAN 30 | 10.2.0.98/28, passerelle .97 | SSH admin@10.2.0.98 |
| Proxmox (pve) | vmbr0 (VLAN 30) | 10.2.0.100/28, passerelle .97 | https://10.2.0.100:8006 (root@pam) |
| PC d'admin | port access du switch VLAN 30 | 10.2.0.101/28, passerelle .97 | — |

> 📝 **Note** — En parcours B, les serveurs gardent les IP ci-dessus ; leurs MAC changent (Proxmox génère des adresses `BC:24:11:…`). Les MAC qui commencent par `00:0C:29` sont générées par VMware à la création d'une VM ; `00:50:56` est une autre plage VMware (utilisée ici pour la carte DMZ ajoutée plus tard). Les deux sont normales.

### Enregistrements DNS (zone lab.local et inverse 0.2.10.in-addr.arpa)

| Nom | Type | Adresse | PTR | Créé par |
|---|---|---|---|---|
| srv-ad | A | 10.2.0.70 | oui | automatique (DC) |
| FS01, CLT01, CA01 | A | 10.2.0.71 · 10.2.0.10 · 10.2.0.74 | oui | automatique (membres du domaine) |
| lnx01 | A | 10.2.0.72 | oui | manuel |
| nas01 | A | 10.2.0.73 | oui | manuel |
| siem01 | A | 10.2.0.102 | oui | manuel |
| proxy01 | A | 10.2.0.114 | oui | manuel |
| auto01 | A | 10.2.0.103 | oui | manuel |

## Interfaces web et liens

> ⚠️ **Attention** — Le PC hôte utilise la box comme serveur DNS : il ne connaît donc pas les noms `lab.local`. Depuis le PC hôte, utilisez toujours les adresses IP. Les machines du domaine (CLT01, serveurs) peuvent utiliser les noms. Depuis le [chapitre 14](14-pki-adcs.md), le PC hôte fait confiance à LAB-ROOT-CA (importée à la main, il n'est pas membre du domaine) : GLPI, OPNsense et Wazuh s'ouvrent avec un cadenas.

| Service | URL depuis le PC hôte (admin) | URL depuis le lab | Compte (source de connexion) | Joignable depuis |
|---|---|---|---|---|
| OPNsense | https://10.2.0.97 | — | root | ADMIN uniquement (la GUI n'écoute que sur ADMINISTRATION) · certificat fw01.lab.local |
| Tableau de bord Wazuh | https://10.2.0.102 | https://siem01.lab.local | admin | ADMIN uniquement · certificat siem01.lab.local |
| OpenMediaVault | http://10.2.0.73 | http://nas01.lab.local | admin (web) | ADMIN, SERVEURS |
| GLPI (interne) | http://10.2.0.72 | http://lnx01.lab.local | glpi (Base interne GLPI) · utilisateurs AD (AD lab.local) | toutes les zones internes |
| GLPI (publié) | https://192.168.10.136 (ou https://glpi.lab.local avec une entrée hosts) | — | comme ci-dessus | côté « Internet », via le NAT OPNsense → PROXY01 → LNX01 · certificat glpi.lab.local |
| AC (CRL, certificat de l'AC) | http://10.2.0.74/CertEnroll/ | http://ca01.lab.local/CertEnroll/ | lecture anonyme | zones internes (pas la DMZ) |
| Console de l'AC | certsrv.msc sur CA01 | — | LAB\Administrateur | admins uniquement |
| Partages de fichiers | \\\\FS01 (depuis les PC du domaine) | \\\\FS01\Commun … | utilisateurs AD | membres du domaine |
| Partage de sauvegarde | \\\\nas01\Sauvegardes | \\\\10.2.0.73\Sauvegardes | nas01\SVC-Backup | serveurs, admin |
| Partage admin FS01 | \\\\FS01\D$\PARTAGES | | LAB\Administrateur | admins uniquement |

### Accès SSH

| Serveur | Commande (depuis le PC hôte) | Authentification | Règles |
|---|---|---|---|
| LNX01 | `ssh tech1@10.2.0.72` | clé SSH uniquement | connexion root et mot de passe désactivés ; ufw : 22 depuis 10.2.0.96/28 uniquement |
| SIEM01 | `ssh nicolas@10.2.0.102` | clé SSH uniquement (depuis la v1.2, `ssh-hardening.yml`) | connexion root et mot de passe désactivés ; réseau d'admin uniquement |
| PROXY01 | `ssh nicolas@10.2.0.114` | clé SSH uniquement (depuis la v1.2, `ssh-hardening.yml`) | connexion root et mot de passe désactivés ; depuis ADMIN uniquement (la DMZ ne peut pas initier) |
| AUTO01 | `ssh lnxadmin@10.2.0.103` | mot de passe ou clé | réseau d'admin ; détient la clé Ansible qui ouvre les serveurs |
| NAS01 | `ssh <utilisateur>@10.2.0.73` | membre du groupe `_ssh` | connexion root désactivée (ou SSH désactivé) |

### Pare-feu locaux (ufw, depuis la v1.3)

Gérés par Ansible (`ansible/ufw.yml`, règles dans `ansible/host_vars/`). Par défaut : refus en entrée, autorisation en sortie.

| Serveur | Autorisé en entrée | Depuis |
|---|---|---|
| LNX01, SIEM01, PROXY01, AUTO01 | 22/tcp | ADMINISTRATION 10.2.0.96/28 |
| PROXY01 | 443/tcp, 80/tcp | tout (publié par NAT) |
| LNX01 | 80/tcp | 10.2.0.0/24 |
| SIEM01 | 443/tcp · 1514–1515/tcp · 514/udp | ADMIN · 10.2.0.0/24 · 10.2.0.97 |

## Comptes

Chaque mot de passe est rangé dans le gestionnaire de mots de passe, sous *Lab › &lt;machine&gt; › &lt;compte&gt;*. Aucun mot de passe n'est écrit dans cette documentation.

| Compte | Type | Où | Utilisé pour |
|---|---|---|---|
| root | local | OPNsense | interface web et console |
| LAB\Administrateur | admin du domaine | AD | administration des serveurs Windows et de l'AD |
| .\Administrateur | local | chaque machine Windows | admin local (après la jonction au domaine, préfixe `.\`) |
| DSRM | restauration | SRV-AD | mode de restauration des services d'annuaire |
| 13 utilisateurs (prenom.nom) | utilisateurs du domaine | UO UTILISATEURS\… | comptes métier (voir [chapitre 4](04-structure-ad-agdlp.md)) |
| test.recette | utilisateur du domaine | UO INFORMATIQUE | tests de verrouillage / stratégie de mot de passe |
| SVC-Backup | service (domaine) | UO COMPTES-ADMINISTRATION | Sauvegarde Windows Server (Opérateurs de sauvegarde) |
| SVC-Backup | local | NAS01 (OMV) | écriture sur Sauvegardes — même mot de passe que celui du domaine |
| svc-glpi | service (domaine) | UO COMPTES-ADMINISTRATION | liaison LDAP de GLPI (lecture seule, n'expire jamais) |
| glpi | local GLPI | LNX01 / GLPI | super-admin GLPI (Base interne GLPI) |
| tech, normal, post-only | local GLPI | GLPI | comptes par défaut — désactivés |
| maxime.roux, clara.garnier | AD → GLPI | GLPI | profils Technicien + Self-Service |
| lnxadmin / tech1 | Linux local | LNX01 | console / SSH par clé (sudo) |
| root | Linux local | LNX01 | root MariaDB via sudo |
| glpi (MariaDB) | base de données | LNX01 | utilisateur de la base GLPI (localhost uniquement) |
| nicolas | Linux local | SIEM01, PROXY01 | admin (sudo) — aussi le compte Ansible sur ces serveurs |
| lnxadmin | Linux local | AUTO01 | admin (sudo), lance Ansible |
| (clé du coffre Ansible) | fichier `~/.vault_pass` | AUTO01 (mode 600, hors Git) | déchiffre les mots de passe sudo ; une copie est dans le gestionnaire de mots de passe |
| admin | Wazuh | tableau de bord SIEM01 | généré à l'installation (conservé) |
| root / admin | local / web | NAS01 | console / interface web OMV |
| (chiffrement VM) | VMware | CLT01 | mot de passe de la VM chiffrée (vTPM) |
| (sauvegarde config) | OPNsense | XML exporté | mot de passe de chiffrement du fichier de sauvegarde |
| (clé BitLocker) | PC hôte | compte Microsoft | clé de récupération du portable |
| (sauvegarde de l'AC) | mot de passe du fichier | CA01 · \\\\nas01\Sauvegardes\CA01 | protège LAB-ROOT-CA.p12 (clé privée de l'AC) |

## Ports et flux

Seuls ces flux traversent le pare-feu entre les zones. Tout le reste est refusé (refus par défaut).

| Depuis | Vers | Port / proto | Objet | Règle OPNsense |
|---|---|---|---|---|
| UTILISATEURS | any (relais) | UDP 67 | requêtes DHCP | relais DHCP |
| UTILISATEURS | SIEM01 | TCP 1514, 1515 | agent Wazuh | Agents Wazuh vers SIEM01 |
| UTILISATEURS | ADMINISTRATION | any | bloqué + journalisé | Bloque Utilisateurs vers Admin |
| UTILISATEURS | This Firewall | any | bloqué + journalisé | Bloque accès au pare-feu |
| UTILISATEURS | any | any | serveurs + Internet | Utilisateurs vers tout |
| SERVEURS | any | any | sorties serveurs, agents, NTP, sauvegardes | Serveurs vers tout |
| ADMINISTRATION | any | any | administration | règle LAN autorisée par défaut |
| DMZ | SRV-AD | TCP/UDP 53 | DNS | DMZ vers DNS |
| DMZ | SRV-AD | UDP 123 | heure (NTP, v1.3) | DMZ vers NTP |
| DMZ | LNX01 | TCP 80 | proxy → GLPI | DMZ vers GLPI |
| DMZ | SIEM01 | TCP 1514, 1515 | agent Wazuh | DMZ vers SIEM |
| DMZ | 10.2.0.0/24 | any | bloqué + journalisé | Bloque DMZ vers le lab |
| DMZ | any | TCP 80, 443 | mises à jour | DMZ vers Internet (web) |
| WAN | PROXY01 | TCP 443 | publication de GLPI | NAT de destination + règle liée |
| OPNsense | SIEM01 | UDP 514 | syslog | (trafic propre du pare-feu) |
| Agents (tous) | SIEM01 | TCP 1514/1515 | événements / enrôlement | voir ci-dessus |
| SRV-AD, FS01, LNX01, CA01 | NAS01 | TCP 445 | sauvegardes (SMB) | même zone, pas de règle |
| LNX01 (GLPI) | SRV-AD | TCP 636 | liaison LDAPS (chiffrée) | même zone, pas de règle |
| Membres du domaine | CA01 | TCP 135 + RPC | inscription de certificats | même zone / Utilisateurs vers tout |
| Clients internes | CA01 | TCP 80 | téléchargement de la CRL et du certificat de l'AC | même zone / règles existantes |
| SRV-AD | pool.ntp.org | UDP 123 | source de temps du domaine | Serveurs vers tout |
| AUTO01 | SIEM01, LNX01, PROXY01 | TCP 22 | Ansible par SSH | règle LAN autorisée par défaut (ADMINISTRATION → tout) |
| AUTO01 | packages.wazuh.com | TCP 443 | paquet de l'agent Wazuh, téléchargé une fois | règle LAN autorisée par défaut |

## Exploitation du lab

### Bibliothèque VMware

```text
Home Lab
 ├─ 01-Infrastructure : 01 - OPNSense, 02 - SRV-AD, 09 - CA01
 ├─ 02-Serveurs       : 03 - SIEM01, 04 - NAS01, 05 - FS01, 06 - LNX01
 ├─ 03-DMZ            : 07 - PROXY01
 ├─ 04-Clients        : 08 - CLT01
 └─ 05-Administration : 10 - AUTO01
```

Les fichiers des VM sont dans `D:\VMs` (second SSD NVMe, depuis la v1.2 — `C:\VMs` avant), jamais dans un dossier synchronisé par OneDrive. Gardez les VM de l'école (Kali, Metasploitable, Proxmox) hors de ce dossier de la bibliothèque. Metasploitable doit rester sur son propre segment isolé, jamais en NAT ni en pont.

### Ordre de démarrage et d'arrêt

| Ordre | VM | Attendre avant la suivante | Pourquoi |
|---|---|---|---|
| 1 | OPNsense | ≈ 1 min | routage entre zones, Internet |
| 2 | SRV-AD | 2–3 min | DNS, AD, DHCP, heure — tout le monde en dépend |
| 3 | CA01 | ≈ 1 min | inscription de certificats, publication de la CRL |
| 4 | SIEM01 | 2–3 min | prêt à recevoir les journaux des autres |
| 5 | NAS01 | ≈ 1 min | cible des sauvegardes |
| 6 | FS01 | ≈ 1 min | a besoin de l'AD |
| 7 | LNX01 | ≈ 1 min | GLPI a besoin de l'AD/DNS pour LDAPS ; Apache/MariaDB démarrent lentement |
| 8 | PROXY01 | 30 s | a besoin de LNX01 |
| 9 | CLT01 | — | en dernier : domaine, partages, GPO disponibles |
| 10 | AUTO01 | — | seulement pour automatiser ; les serveurs qu'il gère doivent être démarrés |

Arrêtez dans l'ordre inverse (CLT01 → OPNsense), toujours proprement : Windows **Démarrer → Arrêter**, Linux `sudo poweroff`, console OPNsense option 5, OMV icône d'alimentation → **Arrêter**. Évitez « Power off » de VMware sauf pour une VM figée (risque pour MariaDB, l'indexeur Wazuh et l'AD).

> 📝 **Note** — Les sauvegardes planifiées (21h00–22h00) ne tournent que si les VM sont allumées à ce moment-là.

---

← [Partie 0 — Vue d'ensemble](00-vue-ensemble.md) · [Sommaire](README.md) · [Partie 2 — Réseau, parcours A : VMware + OPNsense](02-parcours-a-vmware-opnsense.md) →
