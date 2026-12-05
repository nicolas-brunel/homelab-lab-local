# Partie 3 — Réseau, parcours B : vrai matériel Cisco

Router-on-a-stick, switch manageable et serveur Proxmox. Même plan IP et mêmes règles que le [parcours A](02-parcours-a-vmware-opnsense.md), traduits en commandes IOS.

## 1B. De VMware au matériel

Dans le lab VMware, OPNsense faisait routeur, pare-feu et NAT, et chaque réseau VMware était un VLAN. Sur du matériel, les mêmes rôles sont répartis entre plusieurs équipements :

| Fonction | Lab VMware | Version matérielle |
|---|---|---|
| Zones / VLAN | VMnet1, segments LAN SRV20, LAN10, DMZ40 | VLAN 30, 20, 10, 40 sur le switch |
| Faire passer plusieurs zones sur un câble | — | trunks 802.1Q (switch ↔ routeur, switch ↔ Proxmox) |
| Routage entre zones | interfaces OPNsense em1–em4 | sous-interfaces du routeur G0/0.10/.20/.30/.40 |
| Filtrage | règles OPNsense (stateful) | ACL étendues (stateless : réponses autorisées avec `established`) |
| Relais DHCP | Services → DHCRelay | `ip helper-address 10.2.0.70` |
| Accès Internet | NAT sur le WAN | NAT overload (PAT) sur G0/1 |
| Publication de GLPI | NAT de destination 443 → PROXY01 | PAT statique 443 → 10.2.0.114 |
| Journaux vers le SIEM | syslog distant | `logging host 10.2.0.102` |
| Accès d'administration | GUI sur ADMINISTRATION uniquement | SSH uniquement, vty limitées à 10.2.0.96/28 |
| Hyperviseur | VMware Workstation | Proxmox, cartes des VM taguées sur un bridge VLAN-aware |

La topologie matérielle est la Figure 3 de la [Partie 0](00-vue-ensemble.md#schéma-physique--vrai-matériel-parcours-b).

## 2B. Matériel, câblage et plan

### 2B.1 Liste d'achat (l'occasion suffit)

| Élément | Exemples de modèles | Remarque |
|---|---|---|
| Routeur | Cisco ISR 1941 ou 2901 (IOS 15.x) | éviter le 1841 (IOS 12.4) ; 2 ports GE nécessaires |
| Switch | Catalyst 2960 / 2960-Plus / 2960-X, ou sans ventilateur 2960-8TC-L / 2960C | les modèles 48 ports sont bruyants |
| Câble console | USB → RJ45 (puce FTDI) | obligatoire pour la première configuration |
| Hyperviseur | PC ou mini PC avec Proxmox (ex. Lenovo M920q, 32 Go) | un 2e disque pour les sauvegardes |
| Câbles | cordons RJ45 (+1 croisé pour les très vieux ports) | |
| Option | Catalyst 3560 (niveau 3) | routage inter-VLAN avec des SVI ([Annexe B](annexe-b-switch-niveau-3.md)) |

### 2B.2 Plan d'adressage

| Zone | VLAN | Réseau | Passerelle (routeur) | Équipements fixes |
|---|---|---|---|---|
| UTILISATEURS | 10 | 10.2.0.0/26 | 10.2.0.1 | DHCP .10–.60 par SRV-AD |
| SERVEURS | 20 | 10.2.0.64/27 | 10.2.0.65 | SRV-AD .70 · FS01 .71 · LNX01 .72 · NAS01 .73 |
| ADMINISTRATION | 30 | 10.2.0.96/28 | 10.2.0.97 | switch .98 · Proxmox .100 · PC admin .101, .104–.108 · SIEM01 .102 · AUTO01 .103 |
| DMZ | 40 | 10.2.0.112/28 | 10.2.0.113 | PROXY01 .114 |
| Parking | 999 | — | — | ports inutilisés et VLAN natif des trunks |
| WAN | — | LAN de la box (ex. 192.168.1.0/24) | box | G0/1 du routeur en DHCP |

> 📝 **Note** — SIEM01 passe dans le VLAN ADMINISTRATION comme dans le lab VMware ; la plage des PC admin (.101–.108) le chevauche, donnez donc à vos PC admin .101, .104–.108 et gardez .102 pour SIEM01 et .103 pour AUTO01 (nœud de contrôle Ansible, v1.2).

### 2B.3 Tableau des ports et du câblage

| Équipement | Port | Mode | VLAN | Relié à |
|---|---|---|---|---|
| Routeur | G0/1 | routé (extérieur) | — | box |
| Routeur | G0/0 | trunk (sous-interfaces) | 10, 20, 30, 40 | switch Gi0/1 |
| Switch | Gi0/1 | trunk | 10, 20, 30, 40 (natif 999) | routeur G0/0 |
| Switch | Gi0/2 | trunk | 10, 20, 30, 40 (natif 999) | carte du Proxmox |
| Switch | Fa0/1–4 | access | 30 | PC admin |
| Switch | Fa0/5–8 | access | 10 | PC utilisateurs |
| Switch | Fa0/9–24 | access, shutdown | 999 | inutilisés |
| PC admin | carte | — | 30 | fixe 10.2.0.101/28 · pass. 10.2.0.97 · DNS 10.2.0.70 |

> 💡 **Pourquoi** — Le PC admin a maintenant une vraie passerelle (10.2.0.97) : plus besoin de route persistante, contrairement au lab VMware où la carte hôte n'avait pas de passerelle.

## 3B. Accès console et remise à zéro

### 3B.1 Se connecter

1. Branchez le câble console sur le port CONSOLE (bleu/RJ45) et sur un port USB du PC admin.
2. Windows : **Gestionnaire de périphériques → Ports (COM et LPT)** → notez le numéro du port COM.
3. PuTTY (ou Tera Term) : Serial, COMx, 9600 bauds, 8 bits de données, pas de parité, 1 bit d'arrêt, pas de contrôle de flux.
4. Appuyez sur Entrée. Répondez `no` à « Would you like to enter the initial configuration dialog? ».

### 3B.2 Partir d'une configuration propre (matériel d'occasion)

```cisco
! ---- switch
enable
delete flash:vlan.dat                   (confirmer avec Entree)
erase startup-config
reload                                  (repondre "no" s'il propose d'enregistrer)

! ---- routeur
enable
erase startup-config
reload
```

> ⚠️ **Attention** — Sur un switch, les VLAN sont stockés dans `vlan.dat`, pas dans la configuration : effacer seulement la startup-config garde les anciens VLAN. Si un mot de passe enable vous bloque, utilisez la procédure de récupération de mot de passe du modèle (séquence break / bouton MODE) — un bon entraînement pour le CCNA.

## 4B. Base commune : identité, mots de passe, SSH

La même base sur les deux équipements (montrée pour le switch ; sur le routeur, mettez le hostname `R-LAB` et utilisez `line vty 0 4`).

```cisco
enable
configure terminal
hostname SW-LAB
no ip domain-lookup
ip domain-name lab.local
enable secret <secret-enable>
service password-encryption
username admin privilege 15 secret <secret-admin>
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
access-list 30 remark Reseau admin uniquement
access-list 30 permit 10.2.0.96 0.0.0.15
line vty 0 15
  transport input ssh
  login local
  access-class 30 in
  exec-timeout 10 0
end
copy running-config startup-config
```

| Commande | Pourquoi |
|---|---|
| `no ip domain-lookup` | une faute de frappe ne lance pas une résolution DNS qui fige la console |
| `enable secret` / `username … secret` | secrets hachés (type 9/5) au lieu de mots de passe réversibles |
| `crypto key …` / `ip ssh version 2` | SSH a besoin d'un hostname, d'un nom de domaine et d'une clé RSA |
| `transport input ssh` | Telnet (en clair) refusé |
| `access-class 30 in` | SSH uniquement depuis 10.2.0.96/28 — remplace la règle OPNsense « GUI sur ADMINISTRATION uniquement » |

> ✅ **Vérification** — `show ip ssh` → *SSH Enabled - version 2.0*. Plus tard, depuis le PC admin : `ssh admin@10.2.0.98` (switch) et `ssh admin@10.2.0.97` (routeur).

## 5B. Switch : VLAN, ports access, trunks

### 5B.1 VLAN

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

### 5B.2 Ports access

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

> 💡 **Pourquoi** — `portfast` : un port access transmet tout de suite (pas d'attente STP de 30 s au démarrage, le DHCP fonctionne). `bpduguard` : si quelqu'un y branche un switch, le port passe en err-disabled au lieu de créer une boucle. `port-security` limite les adresses MAC sur les ports utilisateurs. Les ports inutilisés sont éteints et parqués dans le VLAN 999.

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

> ⚠️ **Attention** — Sur un switch de niveau 3 (3560/3650), ajoutez `switchport trunk encapsulation dot1q` avant `switchport mode trunk`. Le VLAN natif doit être le même aux deux bouts d'un trunk (CDP signale « native VLAN mismatch ») ; le 999 ne transporte rien, ce qui évite les attaques de type VLAN hopping.

### 5B.4 Adresse de gestion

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

> ✅ **Vérification** — `show vlan brief` (ports dans les bons VLAN) · `show interfaces trunk` (Gi0/1, Gi0/2 en trunking, autorisés 10,20,30,40, natif 999) · `show interfaces status` · `show port-security`.

## 6B. Routeur : router-on-a-stick et relais DHCP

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

> 💡 **Pourquoi** — Un port physique, quatre passerelles logiques : chaque sous-interface traite les trames étiquetées avec son VLAN. `ip helper-address` transforme les broadcasts DHCP du VLAN 10 en paquets unicast vers SRV-AD (l'option 003 de l'étendue doit être 10.2.0.1). `ip address dhcp` sur G0/1 installe aussi la route par défaut donnée par la box.

> ✅ **Vérification** — `show ip interface brief` (tout en up/up) · `show ip route` (quatre réseaux connectés + route par défaut) · depuis le PC admin : `ping 10.2.0.1`, `.65`, `.97`, `.113` · un PC utilisateur reçoit 10.2.0.10–.60 avec le serveur DHCP 10.2.0.70.

## 7B. NAT et publication de GLPI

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

| Ligne | Rôle |
|---|---|
| `ip nat inside` / `outside` | quel côté est le lab, quel côté est Internet (les inverser = plus de NAT du tout) |
| `… list NAT-LAB interface g0/1 overload` | PAT : tout le lab sort avec l'adresse WAN (équivalent du NAT sortant automatique d'OPNsense) |
| `static tcp 10.2.0.114 443 interface g0/1 443` | redirection de port : WAN:443 → PROXY01:443 (NAT de destination) |

> 📝 **Note** — Pour tester la publication, ouvrez l'adresse WAN du routeur depuis un PC du réseau de la box. Sur une vraie ligne Internet, redirigez aussi le 443 de la box vers le routeur (ou mettez le routeur en DMZ de la box). Le serveur GUI/HTTP du routeur reste coupé : `no ip http server` et `no ip http secure-server`.

> ✅ **Vérification** — `show ip nat translations` · `show ip nat statistics` · depuis un serveur : `ping 1.1.1.1`.

## 8B. ACL — les règles de pare-feu en IOS

Les ACL étendues sont appliquées en entrée sur la sous-interface de la zone dont on veut se protéger. Contrairement à OPNsense, une ACL est stateless : elle ne se souvient pas des connexions. Les réponses aux sessions TCP ouvertes depuis ailleurs sont autorisées avec `established` ; les réponses au trafic qui sort de la zone ne sont pas filtrées, car l'ACL ne contrôle que les paquets qui entrent dans le routeur depuis cette zone.

### 8B.1 UTILISATEURS (VLAN 10)

```cisco
ip access-list extended ACL-USERS
  remark --- DHCP vers le relais
  permit udp any any eq bootps
  remark --- reponses aux sessions ouvertes depuis d'autres zones
  permit tcp 10.2.0.0 0.0.0.63 any established
  permit icmp 10.2.0.0 0.0.0.63 any echo-reply
  remark --- agents Wazuh vers SIEM01 uniquement
  permit tcp 10.2.0.0 0.0.0.63 host 10.2.0.102 range 1514 1515
  remark --- reseau admin et gestion du routeur interdits
  deny   ip 10.2.0.0 0.0.0.63 10.2.0.96 0.0.0.15 log
  deny   tcp 10.2.0.0 0.0.0.63 host 10.2.0.1 eq 22 log
  remark --- tout le reste (serveurs, Internet)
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

> 💡 **Pourquoi** — Même logique que les règles DMZ d'OPNsense : DNS, GLPI:80, les ports de l'agent SIEM et le NTP vers le DC (ajouté dans la v1.3) sont les seules entrées vers le lab ; le refus vers 10.2.0.0/24 (journalisé) passe avant les autorisations Internet ; le refus final est implicite de toute façon, mais ajouter `log` le rend visible.

### 8B.3 SERVEURS et ADMINISTRATION

Pas d'ACL, comme dans le lab VMware (« Serveurs vers tout », « Default allow LAN »). Durcissement facultatif : limiter l'Internet sortant des serveurs à 80/443/123/53 avec une `ACL-SERVERS` construite de la même façon.

### 8B.4 Modifier une ACL sans risque

```cisco
show access-lists ACL-USERS          (chaque ligne a un numero de sequence : 10, 20, 30...)
configure terminal
ip access-list extended ACL-USERS
 15 permit tcp 10.2.0.0 0.0.0.63 host 10.2.0.71 eq 445    (inseree entre 10 et 20)
 no 40                                                    (supprime la ligne 40)
```

> ⚠️ **Attention** — L'ordre compte et chaque ACL se termine par un `deny any` invisible. Appliquez une nouvelle ACL depuis la console (pas en SSH) ou programmez un redémarrage de secours : `reload in 10` avant la modification, `reload cancel` une fois que ça marche.

> ✅ **Vérification** — `show access-lists` (les compteurs de correspondances augmentent) · `show ip interface g0/0.10` (« Inbound access list is ACL-USERS ») · depuis un PC utilisateur : `ping 10.2.0.97` échoue, `Test-NetConnection 10.2.0.102 -Port 1514` True, `-Port 443` False.

## 9B. Heure, journaux vers Wazuh, sauvegarde des configurations

### 9B.1 NTP et horodatage (les deux équipements)

```cisco
configure terminal
clock timezone CET 1 0
clock summer-time CEST recurring last Sun Mar 2:00 last Sun Oct 3:00
ntp server 10.2.0.70
service timestamps log datetime msec localtime show-timezone
service timestamps debug datetime msec localtime
end
show ntp associations          (* devant 10.2.0.70 = synchronise)
```

### 9B.2 Syslog vers SIEM01

```cisco
configure terminal
logging host 10.2.0.102
logging trap informational
logging source-interface g0/0.30                   (routeur ; sur le switch : vlan 30)
end
```

Sur SIEM01, autorisez les deux équipements dans le bloc syslog de `/var/ossec/etc/ossec.conf`, puis redémarrez `wazuh-manager` :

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

> 📝 **Note** — Wazuh fournit des décodeurs et des règles pour les messages Cisco IOS (`%SEC-6-IPACCESSLOGP` pour les correspondances d'ACL journalisées, `%SYS-5-CONFIG_I` pour les changements de configuration, échecs de connexion…). Vérifiez ce que produisent vos messages avec `wazuh-logtest`, exactement comme pour OPNsense.

### 9B.3 Sauvegarder les configurations

| Méthode | Commande |
|---|---|
| Locale | `copy running-config startup-config` (après chaque modification) |
| TFTP vers le PC admin (Tftpd64) | `copy running-config tftp:` → 10.2.0.101 → R-LAB.cfg |
| Manuelle | `terminal length 0` · `show running-config` → coller dans R-LAB.txt / SW-LAB.txt sur le NAS |

Gardez des copies datées dans `\\nas01\Sauvegardes\CISCO` (équivalent du XML d'OPNsense).

## 10B. Proxmox sur le trunk

### 10B.1 Adresse de gestion dans le VLAN 30

Installez Proxmox, puis modifiez `/etc/network/interfaces` depuis la console physique (gardez une copie : `cp /etc/network/interfaces /root/interfaces.bak`) — aussi dans [`network/proxmox/interfaces`](../../network/proxmox/interfaces) :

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

`ifreload -a`, puis depuis le PC admin : https://10.2.0.100:8006. Retour arrière : restaurez le fichier `.bak` et `ifreload -a`.

### 10B.2 Cartes réseau des VM

| VM | Bridge | VLAN Tag | IP (inchangée) |
|---|---|---|---|
| SRV-AD, FS01, LNX01, NAS01, CA01 | vmbr0 | 20 | .70 / .71 / .72 / .73 / .74 |
| SIEM01 | vmbr0 | 30 | .102 |
| PROXY01 | vmbr0 | 40 | .114 |
| CLT01 (VM de test) | vmbr0 | 10 | DHCP |

> 📝 **Note** — Windows voit une nouvelle carte réseau quand une VM passe de VMware à Proxmox (VirtIO ou e1000) : remettez son IP fixe dans la VM. Les cartes VirtIO ont besoin des pilotes virtio-win.

### 10B.3 Snapshots et sauvegardes

- Snapshot `BASE-PROPRE` de chaque VM juste après l'installation de l'OS et les mises à jour.
- Troisième disque → **Datacenter → Storage → Add → Directory**, contenu *VZDump backup file*.
- **Datacenter → Backup → Add** : toutes les VM, mode Snapshot, ZSTD, rétention 3, chaque nuit.
- Test de restauration vers un nouveau VMID avec **Unique** (nouvelle MAC) pendant que l'original est arrêté — jamais une copie du DC pendant que l'original tourne.

## 11B. Tests

| # | Test | Depuis | Attendu |
|---|---|---|---|
| 1 | `show interfaces trunk` | switch | Gi0/1, Gi0/2 en trunking, VLAN 10,20,30,40, natif 999 |
| 2 | `show ip interface brief` | routeur | G0/0.x et G0/1 up/up |
| 3 | ping des 4 passerelles | PC admin | toutes répondent |
| 4 | `ipconfig /all` | PC utilisateur | 10.2.0.10–.60, pass. 10.2.0.1, serveur DHCP 10.2.0.70 |
| 5 | `ping srv-ad.lab.local` / `1.1.1.1` | PC utilisateur | réponse / réponse |
| 6 | `ping 10.2.0.97`, `ssh admin@10.2.0.1` | PC utilisateur | échec (correspondances visibles dans `show access-lists`) |
| 7 | `Test-NetConnection 10.2.0.102 -Port 1514` / `443` | PC utilisateur | True / False |
| 8 | `ssh admin@10.2.0.97` / `.98` | PC admin | OK |
| 9 | ssh depuis un PC utilisateur | PC utilisateur | refusé (access-class) |
| 10 | PROXY01 → 10.2.0.70:445 et 10.2.0.72:22 | PROXY01 | bloqué, journalisé |
| 11 | `https://<IP WAN du routeur>` | PC du réseau de la box | page de connexion GLPI via PROXY01 |
| 12 | `show ip nat translations` | routeur | entrées PAT + statique 443 |
| 13 | `show ntp associations` | les deux | synchronisés sur 10.2.0.70 |
| 14 | Wazuh Threat Hunting, location 10.2.0.97 | PC admin | événements Cisco (ACL, changements de config) |
| 15 | brancher un petit switch sur Fa0/5 | — | port err-disabled (bpduguard) |

## 12B. Dépannage

| Symptôme | Cause probable | Vérification / correction |
|---|---|---|
| Les utilisateurs ont 169.254.x.x | pas de helper-address, ACL qui bloque bootps, étendue inactive, port dans le mauvais VLAN | `show run int g0/0.10` · `show vlan brief` · console DHCP sur SRV-AD |
| Un VLAN ne joint pas sa passerelle | VLAN non autorisé sur le trunk / mauvais numéro dot1Q | `show interfaces trunk` · `show run int g0/0.x` |
| CDP : native VLAN mismatch | VLAN natif différent à chaque bout | même native vlan aux deux bouts du trunk |
| Le trunk ne monte pas | DTP désactivé d'un seul côté, encapsulation manquante (switch L3) | `switchport mode trunk` des deux côtés, `trunk encapsulation dot1q` |
| Port down « err-disabled » | bpduguard ou violation de port-security | `show interfaces status err-disabled` · corriger la cause · `shutdown` / `no shutdown` |
| Pas d'Internet depuis le lab | `ip nat inside/outside` inversés, mauvaise ACL de NAT, pas de route par défaut | `show ip nat statistics` · `show ip route` |
| Tout est bloqué après une ACL | deny implicite, trafic de retour/established oublié | compteurs de `show access-lists` · `reload in 10` avant de tester |
| SSH refusé depuis le PC admin | pas de clé RSA, access-class, transport input | `show ip ssh` · `show run \| section line vty` |
| Pas de journaux dans Wazuh | allowed-ips manquant, mauvaise interface source, ACL | `tcpdump -ni any udp port 514` sur SIEM01 |
| Mauvaise heure dans les journaux | NTP non synchronisé, fuseau manquant | `show clock detail` · `show ntp status` |
| Proxmox injoignable après un changement réseau | VLAN 30 absent du trunk, mauvaise config vmbr0.30 | console : `ip a`, `cat /etc/network/interfaces`, restaurer le `.bak` |

---

← [Partie 2 — Réseau, parcours A : VMware + OPNsense](02-parcours-a-vmware-opnsense.md) · [Sommaire](README.md) · [Partie 4 — Serveurs et services (les deux parcours)](03-srv-ad.md) →
