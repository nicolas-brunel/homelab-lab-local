# Home lab — guide complet de reconstruction

🇬🇧 [English version](../guide/README.md)

**Infrastructure de PME, virtuelle ou matérielle.** Active Directory · GPO · serveur de fichiers AGDLP · OPNsense ou routeur + switch Cisco, avec DMZ · helpdesk GLPI · NAS en RAID 1 · sauvegardes avec test de restauration · SIEM Wazuh · PKI interne (AD CS) avec LDAPS et certificats de confiance · automatisation des serveurs Linux avec Ansible.

| Élément | Valeur |
|---|---|
| Domaine | lab.local (NetBIOS : LAB) |
| Bloc d'adresses | 10.2.0.0/24 découpé en VLSM en 4 zones |
| Réseau, parcours A | VMware Workstation sur un PC portable Windows 11 + OPNsense (tel que construit) |
| Réseau, parcours B | Routeur Cisco + switch manageable + serveur Proxmox (même plan IP, pratique CCNA) |
| Machines virtuelles | 10 (pare-feu, contrôleur de domaine, autorité de certification, SIEM, NAS, serveur de fichiers, serveur GLPI, reverse proxy, client, nœud de contrôle Ansible) |
| Basé sur | le projet TSSR « NovaTech », refait seul à la maison |
| Version | 1.4 — décembre 2026 (v1.1 : PKI · v1.2 : automatisation Ansible, Wazuh 4.14.11 · v1.3 : heure du DC et pare-feu locaux · v1.4 : surface d'attaque, CI, agents à jour) |

> 📝 **Note** — Aucun mot de passe n'est écrit dans ce guide. Chaque compte renvoie à son entrée dans le gestionnaire de mots de passe (KeePass/Bitwarden). Les adresses MAC sont celles de la version actuelle : VMware en génère de nouvelles si vous recréez les VM, mettez donc le tableau d'inventaire à jour après une reconstruction.

Ce guide existe aussi en PDF : [Français](../HomeLab_Guide_Complet_FR.pdf) · [English](../HomeLab_Complete_Guide_EN.pdf).

## Sommaire

**[Partie 0 — Vue d'ensemble](00-vue-ensemble.md)** · périmètre et matériel · budget RAM · schémas

**[Partie 1 — Fiches de référence](01-fiches-reference.md)** · plan d'adressage · inventaire · DNS · interfaces web · comptes · ports et flux · exploitation du lab

**[Partie 2 — Réseau, parcours A : VMware + OPNsense](02-parcours-a-vmware-opnsense.md)**
- 1A. Préparation du PC hôte
- 2A. Pare-feu OPNsense (fw01)

**[Partie 3 — Réseau, parcours B : vrai matériel Cisco](02-parcours-b-cisco.md)**
- 1B. De VMware au matériel · 2B. Matériel, câblage et plan · 3B. Accès console et remise à zéro
- 4B. Base commune : identité, mots de passe, SSH · 5B. Switch : VLAN, ports access, trunks · 6B. Routeur : router-on-a-stick et relais DHCP
- 7B. NAT et publication de GLPI · 8B. ACL · 9B. Heure, journaux vers Wazuh, sauvegarde des configurations
- 10B. Proxmox sur le trunk · 11B. Tests · 12B. Dépannage

**Partie 4 — Serveurs et services (les deux parcours)**

| # | Chapitre |
|---|---|
| 3 | [SRV-AD — contrôleur de domaine, DNS, DHCP, heure](03-srv-ad.md) (commence par le tableau de correspondance du parcours B) |
| 4 | [Structure Active Directory (AGDLP)](04-structure-ad-agdlp.md) |
| 5 | [FS01 — serveur de fichiers](05-fs01-serveur-fichiers.md) |
| 6 | [GPO et horaires de connexion](06-gpo-horaires.md) |
| 7 | [CLT01 — poste client](07-clt01-poste-client.md) |
| 8 | [LNX01 — serveur GLPI](08-lnx01-glpi.md) |
| 9 | [NAS01 — OpenMediaVault, RAID 1](09-nas01-omv.md) |
| 10 | [Sauvegardes et test de restauration](10-sauvegardes-restauration.md) |
| 11 | [SIEM01 — Wazuh](11-siem01-wazuh.md) |
| 12 | [DMZ — publier GLPI en HTTPS](12-dmz-https.md) |
| 13 | [GLPI en service](13-glpi-en-service.md) |
| 14 | [PKI — autorité de certification, LDAPS et certificats de confiance](14-pki-adcs.md) |

**Partie 5 — Exploitation**

| # | Chapitre |
|---|---|
| 15 | [Recette](15-recette.md) |
| 16 | [Procédures d'exploitation](16-procedures-exploitation.md) |
| 17 | [Problèmes connus et solutions](17-problemes-connus.md) |
| 18 | [Politique de snapshots et de sauvegardes](18-politique-snapshots-sauvegardes.md) |
| 19 | [Pistes d'amélioration](19-pistes-amelioration.md) |

**Partie 6 — Automatisation**

| # | Chapitre |
|---|---|
| 20 | [AUTO01 — nœud de contrôle Ansible](20-auto01-ansible.md) |

**Annexes**
- [A — Configurations Cisco complètes](annexe-a-configs-cisco.md)
- [B — Variante : switch de niveau 3 (CCNA)](annexe-b-switch-niveau-3.md)
- [C — Variante : OPNsense sur du matériel](annexe-c-opnsense-materiel.md)
- [D — Commandes show Cisco · E — Aide-mémoire des commandes (Windows / Linux)](annexe-d-e-aide-memoire.md)

## Comment utiliser ce guide

Ce guide permet de reconstruire tout le lab à partir d'un ordinateur vide, dans le bon ordre, en comprenant pourquoi chaque choix a été fait.

### Choisir son parcours réseau

| | Parcours A — tout virtualisé | Parcours B — vrai matériel |
|---|---|---|
| À lire | [Partie 2](02-parcours-a-vmware-opnsense.md) (chapitres 1A–2A) | [Partie 3](02-parcours-b-cisco.md) (chapitres 1B–12B) |
| Pare-feu / routage | VM OPNsense (pare-feu stateful) | Routeur Cisco : sous-interfaces, ACL, NAT |
| VLAN | Réseaux VMware (VMnet1, segments LAN) | VLAN 802.1Q sur un switch Cisco manageable |
| Les serveurs tournent sur | VMware Workstation (PC portable) | Proxmox VE (bridge VLAN-aware sur un trunk) |
| Coût | gratuit, un PC avec 32 Go de RAM | ≈ 150–300 € de matériel d'occasion + un PC pour Proxmox |
| Idéal pour | apprendre tout le lab rapidement | pratiquer le CCNA, un vrai réseau câblé |

Les deux parcours donnent le même plan IP, les mêmes passerelles, zones et règles. Après votre parcours réseau, continuez avec la Partie 4 (serveurs), commune aux deux : le tableau d'ouverture du [chapitre 3](03-srv-ad.md#tableau-de-correspondance-pour-le-parcours-b) traduit les quelques termes VMware pour Proxmox. Les montages mixtes marchent aussi — par exemple OPNsense sur un petit PC avec le switch Cisco ([Annexe C](annexe-c-opnsense-materiel.md)).

### Comment chaque chapitre est écrit

| Élément | Ce qu'il apporte |
|---|---|
| Intro (2–3 lignes) | ce que l'on construit et pourquoi |
| Étapes numérotées | exactement où cliquer et quoi taper ; les libellés Windows/OMV sont en **gras**, tels qu'ils apparaissent à l'écran |
| Tableaux de paramètres | champ → valeur, prêts à recopier |
| Blocs de code | commandes à coller telles quelles (remplacer les valeurs entre `<chevrons>`) |
| ✅ **Vérification** | le test qui prouve que l'étape fonctionne, avec le résultat attendu |
| ⚠️ **Attention** | les vrais pièges rencontrés en construisant ce lab |
| 💡 **Pourquoi** | la notion derrière un choix (utile pour les examens et les entretiens) |
| 📝 **Note** | contexte complémentaire |

### Ordre de construction

| # | Chapitre | Dépend de |
|---|---|---|
| 1A–2A | Parcours A : PC hôte, réseaux VMware, OPNsense | — |
| 1B–12B | Parcours B : câblage, switch, routeur, NAT, ACL, Proxmox, tests | — |
| 3 | SRV-AD : contrôleur de domaine, DNS, DHCP, NTP | votre parcours |
| 4 | Structure AD : UO, utilisateurs, groupes (AGDLP) | 3 |
| 5 | FS01 : serveur de fichiers et partages | 4 |
| 6 | GPO et horaires de connexion | 5 |
| 7 | CLT01 : poste client et tests | 6 |
| 8 | LNX01 : GLPI, LDAP, SSH par clé, ufw | 3 |
| 9 | NAS01 : OpenMediaVault, RAID 1 | 3 |
| 10 | Sauvegardes et test de restauration | 5, 8, 9 |
| 11 | SIEM01 : Wazuh, agents, syslog du pare-feu/routeur | parcours, 3 |
| 12 | DMZ : PROXY01, Nginx HTTPS, redirection de port | 8, 11 |
| 13 | GLPI en service : profils, tickets, base de connaissances | 8 |
| 14 | PKI : CA01, modèles, inscription automatique, LDAPS, certificats de confiance, supervision de l'AC | 3, 8, 11, 12 |
| 15–19 | Recette, procédures, problèmes connus, politiques, améliorations | tout |
| 20 | AUTO01 : Ansible, clés SSH, coffre, playbooks (mises à jour, agents Wazuh, durcissement SSH, chrony, ufw, surface d'attaque), lint, CI | 8, 11, 12 |
