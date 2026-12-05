# Partie 2 — Réseau, parcours A : VMware + OPNsense

Le lab tel que construit sur le portable : réseaux virtuels VMware et pare-feu OPNsense. Passez à la [Partie 3](02-parcours-b-cisco.md) si vous montez sur du vrai matériel.

## 1A. Préparation du PC hôte

Le portable joue le rôle du matériel : il héberge les réseaux virtuels (le « switch ») et sert aussi de poste d'administration, branché sur le réseau ADMINISTRATION.

### 1A.1 Installer VMware Workstation et libérer de la RAM

1. Installez VMware Workstation Pro (gratuit en usage personnel ; à télécharger sur le portail Broadcom, édition Personal).
2. BIOS : F2 au démarrage (ou Windows **Paramètres → Système → Récupération → Démarrage avancé → Dépannage → Options avancées → Paramètres du microprogramme UEFI**). Dans **Configuration**, réglez **UMA Frame Buffer Size = 1G**, puis F10.
3. Avant de toucher au BIOS, notez la clé de récupération BitLocker (account.microsoft.com/devices/recoverykey). Vérifiez quelle clé correspond à ce PC avec `manage-bde -protectors -get C:`.

> ✅ **Vérification** — Gestionnaire des tâches → **Performances → Mémoire** : RAM utilisable ≈ 30,8 Go au lieu de ≈ 27 Go.

### 1A.2 Réseaux virtuels

**Modifier → Éditeur de réseau virtuel**, **Modifier les paramètres** (admin) :

| Réseau | Type | Paramètres | Rôle |
|---|---|---|---|
| VMnet8 | NAT | sous-réseau 192.168.10.0/24, DHCP actif (par défaut) | WAN d'OPNsense = « Internet » |
| VMnet1 | Host-only | sous-réseau 10.2.0.96, masque 255.255.255.240, décocher « Utiliser le service DHCP local », garder « Connecter un adaptateur hôte » | ADMINISTRATION (VLAN 30) |
| SRV20 | Segment LAN | créé depuis une carte de VM (**Segments LAN… → Ajouter**) | SERVEURS (VLAN 20) |
| LAN10 | Segment LAN | idem | UTILISATEURS (VLAN 10) |
| DMZ40 | Segment LAN | idem | DMZ (VLAN 40) |

> 💡 **Pourquoi** — Un segment LAN est un switch virtuel privé sans accès pour l'hôte : parfait pour émuler un VLAN isolé. Seul ADMINISTRATION est en host-only, car le portable lui-même doit être dans le réseau d'admin.

![Éditeur de réseau virtuel VMware](../screenshots/vmware-network-editor.png)

### 1A.3 IP de la carte hôte et route

1. `ncpa.cpl` → **VMware Network Adapter VMnet1 → Propriétés → TCP/IPv4** : IP 10.2.0.101, masque 255.255.255.240, pas de passerelle, pas de DNS.
2. cmd en administrateur — route persistante vers tout le lab via OPNsense :

```bat
route -p add 10.2.0.0 mask 255.255.255.128 10.2.0.97
```

> 💡 **Pourquoi** — La carte n'a volontairement pas de passerelle (l'Internet de la maison ne doit pas passer par le lab). Sans la route, le trafic vers 10.2.0.70 sort par la box et le FAI répond « réseau de destination inaccessible ». `-p` garde la route après redémarrage ; on ne l'ajoute qu'une fois. 10.2.0.0/25 couvre les quatre zones (.0 à .127).

> ✅ **Vérification** — `route print 10.2.0.0` affiche la route sous **Itinéraires persistants**. Si elle disparaît un jour : un VPN (ExpressVPN) ou une réinitialisation de VMnet1 — il suffit de la remettre.

## 2A. Pare-feu OPNsense (fw01)

OPNsense remplace le routeur Cisco et les ACL du projet de l'école : une carte réseau par zone, le routage entre elles, le filtrage, le NAT vers Internet, le relais DHCP et l'envoi des journaux au SIEM.

### 2A.1 VM

| Paramètre | Valeur |
|---|---|
| Système invité | Other → FreeBSD 14 64-bit |
| CPU / RAM / disque | 2 vCPU · 1–2 Go · 20 Go |
| Carte 1 | NAT (VMnet8) → em0 WAN |
| Carte 2 | Personnalisé : VMnet1 → em1 ADMINISTRATION |
| Carte 3 | Segment LAN SRV20 → em2 SERVEURS |
| Carte 4 | Segment LAN LAN10 → em3 UTILISATEURS |
| Carte 5 | Segment LAN DMZ40 → em4 DMZ |
| ISO | image dvd OPNsense (amd64), `.iso.bz2` décompressé avec 7-Zip |

> ⚠️ **Attention** — Notez la MAC de chaque carte (carte → **Avancé…**). OPNsense nomme les cartes em0…em4 ; la MAC est le seul moyen fiable de savoir laquelle est laquelle. Retirez le lecteur CD après l'installation : un lecteur vide inonde les journaux d'erreurs `devd … cd0`.

### 2A.2 Installation et console

1. Démarrez, connectez-vous en `installer` / `opnsense`, clavier français, **Install (UFS)** sur le disque de 20 Go, définissez le mot de passe root, redémarrez, déconnectez l'ISO.
2. Connectez-vous en root. Option **1) Assign interfaces** : LAGG n, VLAN n, puis WAN em0, LAN em1, OPT1 em2, OPT2 em3, OPT3 em4, Entrée, y. (Ctrl+C annule l'assistant sans enregistrer.)
3. Option **2) Set interface IP address**, une fois par interface (DHCP n, pas de passerelle amont, IPv6 n, serveur DHCP n, garder la GUI en HTTPS) :

| Interface | Carte | IPv4 | Bits |
|---|---|---|---|
| LAN | em1 | 10.2.0.97 | 28 |
| OPT1 | em2 | 10.2.0.65 | 27 |
| OPT2 | em3 | 10.2.0.1 | 26 |
| OPT3 | em4 | 10.2.0.113 | 28 |

> ✅ **Vérification** — Depuis l'hôte : `ping 10.2.0.97`. La console affiche le WAN avec une adresse 192.168.10.x.

### 2A.3 Assistant web et mises à jour

1. Ouvrez https://10.2.0.97 (acceptez le certificat auto-signé), connectez-vous en root.
2. Assistant : hostname `fw01`, domaine `lab.local`, fuseau Europe/Paris ; WAN = DHCP ; LAN garder 10.2.0.97/28 et décocher **Configure DHCP server** ; décocher **Optimize for Multiwan** et **Automatic DHCP/DNS registration** ; mot de passe root vide (inchangé) ; **Apply**.
3. **System → Firmware → Status → Check for updates → Update** (redémarrer si demandé).
4. **Interfaces → [OPT1/OPT2/OPT3/LAN]** : cocher **Enable**, Description = SERVEURS, UTILISATEURS, DMZ, ADMINISTRATION → **Save → Apply changes**.
5. **System → Settings → General** : Timezone Europe/Paris.

![Tableau de bord OPNsense](../screenshots/opnsense-dashboard.png)

### 2A.4 Alias

**Firewall → Aliases → +**. Choisissez d'abord le **Type**, puis tapez chaque valeur et appuyez sur Entrée pour qu'elle devienne une étiquette. Enregistrez chaque alias, puis **Apply**.

| Nom | Type | Contenu | Description |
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

> ⚠️ **Attention** — Si le Type reste sur Host(s), les numéros de port sont refusés (« not a valid hostname, IP address or range »).

### 2A.5 Règles de pare-feu

**Firewall → Rules**, choisissez l'interface dans le sélecteur, **+** rouge. Pour chaque règle : Direction **In**, Version **IPv4**, **Quick** coché. Les règles sont lues de haut en bas, la première qui correspond gagne ; réordonnez avec les flèches de **Commands**, puis **Apply**. En 26.x, la source « net » s'appelle *&lt;zone&gt; network*.

#### ADMINISTRATION

Gardez les règles automatiques **Default allow LAN to any** (et la règle anti-lockout).

#### SERVEURS

| # | Action | Proto | Source | Destination | Port | Description |
|---|---|---|---|---|---|---|
| 1 | Pass | any | SERVEURS network | any | any | Serveurs vers tout |

#### UTILISATEURS

| # | Action | Proto | Source | Destination | Port | Log | Description |
|---|---|---|---|---|---|---|---|
| 1 | Pass | UDP | any | any | DHCP_SERVER | | Relais DHCP |
| 2 | Pass | TCP | UTILISATEURS network | SIEM01 | WAZUH_PORTS | | Agents Wazuh vers SIEM01 |
| 3 | Block | any | UTILISATEURS network | ADMINISTRATION network | any | ✓ | Bloque Utilisateurs vers Admin |
| 4 | Block | any | UTILISATEURS network | This Firewall | any | ✓ | Bloque accès au pare-feu |
| 5 | Pass | any | UTILISATEURS network | any | any | | Utilisateurs vers tout |

> 💡 **Pourquoi** — La règle 2 est une exception étroite (un hôte, deux ports) placée au-dessus du blocage. La règle 4 remplace l'`access-class` Cisco des lignes vty : sans elle, CLT01 pourrait ouvrir la GUI du pare-feu sur 10.2.0.1.

![Règles OPNsense, UTILISATEURS](../screenshots/opnsense-rules.png)

#### DMZ

| # | Action | Proto | Source | Destination | Port | Log | Description |
|---|---|---|---|---|---|---|---|
| 1 | Pass | TCP/UDP | DMZ network | SRV_AD | PORT_DNS | | DMZ vers DNS |
| 2 | Pass | UDP | DMZ network | SRV_AD | NTP (123) | ✓ | DMZ vers NTP (v1.3) |
| 3 | Pass | TCP | DMZ network | LNX01 | PORT_HTTP | | DMZ vers GLPI |
| 4 | Pass | TCP | DMZ network | SIEM01 | WAZUH_PORTS | | DMZ vers SIEM (agent Wazuh) |
| 5 | Block | any | DMZ network | LAB_NETS | any | ✓ | Bloque DMZ vers le lab |
| 6 | Pass | TCP | DMZ network | any | PORT_WEB | | DMZ vers Internet (web) |

> 💡 **Pourquoi** — La règle 5 passe avant la règle 6 : le « any » de la règle 6 ne peut donc plus désigner qu'Internet. La règle 2 (ajoutée dans la v1.3) permet à PROXY01 de prendre l'heure sur le contrôleur de domaine comme tous les autres serveurs ([chapitre 20.10](20-auto01-ansible.md#2010-socle-linux--heure-et-pare-feu-local-v13)). Le DNS utilise UDP et bascule en TCP pour les grosses réponses, d'où TCP/UDP.

### 2A.6 Relais DHCP

1. **Services → DHCRelay**. Tableau du haut **Destinations → +** : Name `SRV-AD`, Server `10.2.0.70` → **Save**.
2. Tableau du bas **Relays → +** : Enabled ✓, Interface UTILISATEURS, Destination SRV-AD → **Save → Apply**.

> 📝 **Note** — Équivalent de `ip helper-address 10.2.0.70` sur une sous-interface Cisco. Aucun serveur DHCP ne doit tourner sur la même interface (Kea/Dnsmasq restent désactivés).

### 2A.7 Journalisation, exposition de la GUI et options WAN

| Menu | Paramètre | Valeur | Pourquoi |
|---|---|---|---|
| Firewall → Settings → Advanced | Log default block / bogons / private | ✓ | le trafic inattendu est visible |
| | Log default pass | ✗ | supprime le bruit NTP / anti-lockout |
| | Log automatic source NAT | ✗ | bruit |
| System → Settings → Administration | Listen Interfaces | ADMINISTRATION uniquement | la GUI ne doit jamais répondre sur le WAN ; libère le port 443 pour la publication DMZ |
| Interfaces → [WAN] | Block private networks | ✗ (lab uniquement) | le WAN du lab est lui-même privé (NAT VMware) ; garder ✓ en production |
| Interfaces → [DMZ] | Block private / bogon | ✗ | zone interne |

### 2A.8 Syslog distant et sauvegarde de la configuration

1. **System → Settings → Logging → Remote → +** : Enabled ✓, Transport UDP(4), Applications vide (= toutes), Hostname `10.2.0.102`, Port `514`, rfc5424 ✗, Description `Wazuh SIEM01` → **Save → Apply**. (Côté Wazuh : [chapitre 11.5](11-siem01-wazuh.md#115-journaux-dopnsense-par-syslog).)
2. **System → Configuration → Backups → Download** : cocher **Encrypt this configuration file**, mot de passe, garder « Do not backup RRD data » → **Download configuration**. Copiez le XML dans `\\nas01\Sauvegardes\OPNSENSE`. Recommencez après chaque modification.

---

← [Partie 1 — Fiches de référence](01-fiches-reference.md) · [Sommaire](README.md) · [Partie 3 — Réseau, parcours B : vrai matériel Cisco](02-parcours-b-cisco.md) →
