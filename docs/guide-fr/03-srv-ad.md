# Partie 4 — Serveurs et services (les deux parcours)

Active Directory, serveur de fichiers, GPO, client, GLPI, NAS, sauvegardes, SIEM, DMZ, PKI. Identique pour les deux parcours ; seule la façon de brancher une VM sur son VLAN change.

## Tableau de correspondance pour le parcours B

Les chapitres sont écrits avec le vocabulaire VMware. En parcours B (Proxmox), traduisez-les avec ce tableau :

| Parcours A (VMware Workstation) | Parcours B (Proxmox + Cisco) |
|---|---|
| Carte sur le segment SRV20 | vmbr0, VLAN tag 20 |
| Carte sur VMnet1 (admin) | vmbr0, VLAN tag 30 |
| Carte sur le segment LAN10 | vmbr0, VLAN tag 10 |
| Carte sur le segment DMZ40 | vmbr0, VLAN tag 40 |
| VMware Tools / open-vm-tools | QEMU guest agent (VM → Options → Enabled ; Windows : ISO virtio-win ; Linux : qemu-guest-agent) |
| Type de disque / carte | VirtIO SCSI + VirtIO net (charger les pilotes virtio-win pendant l'installation de Windows) ou SATA + e1000 |
| Snapshot VMware | Snapshot Proxmox (prendre `BASE-PROPRE` juste après l'installation de l'OS + mises à jour) |
| « Règle OPNsense X » / alias | ligne d'ACL correspondante en [8B](02-parcours-b-cisco.md#8b-acl--les-règles-de-pare-feu-en-ios) |
| Relais DHCP OPNsense | `ip helper-address` ([6B](02-parcours-b-cisco.md#6b-routeur--router-on-a-stick-et-relais-dhcp)) |
| Syslog distant OPNsense | `logging host` ([9B](02-parcours-b-cisco.md#9b-heure-journaux-vers-wazuh-sauvegarde-des-configurations)) |
| NAT de destination 443 | `ip nat inside source static tcp … 443` ([7B](02-parcours-b-cisco.md#7b-nat-et-publication-de-glpi)) |
| Route du PC hôte 10.2.0.0/25 | inutile : le PC admin a la passerelle 10.2.0.97 |
| Passerelle .65 / .97 / .1 / .113 = OPNsense | mêmes adresses = sous-interfaces du routeur |

> 📝 **Note** — Passerelles, IP, DNS, comptes et tous les réglages des serveurs sont identiques dans les deux parcours — c'est tout l'intérêt de garder un seul plan IP.

---

# 3. SRV-AD — contrôleur de domaine, DNS, DHCP, heure

Le cœur du lab. Règle d'or : IP fixe et nom définitif **avant** de promouvoir le serveur.

## 3.1 VM et installation

| Champ | Valeur |
|---|---|
| VM | 02 - SRV-AD · Windows Server 2022 · 2 vCPU · 3–4 Go · 60 Go · segment SRV20 |
| Édition | Windows Server 2022 Standard Evaluation (expérience de bureau) |
| Après l'installation | VMware Tools → redémarrage · Windows Update |

## 3.2 Nom et IP

1. **Gestionnaire de serveur → Serveur local** → nom de l'ordinateur → **Modifier…** → `SRV-AD` → redémarrage.
2. **Ethernet0 → TCP/IPv4** : IP 10.2.0.70, masque 255.255.255.224, passerelle 10.2.0.65, DNS 127.0.0.1 (mettez 1.1.1.1 temporairement si vous lancez Windows Update avant la promotion).

> ✅ **Vérification** — `ping 10.2.0.65` et `ping 1.1.1.1` répondent (règle SERVEURS + NAT).

## 3.3 Rôles et promotion

1. **Gérer → Ajouter des rôles et fonctionnalités** : AD DS, Serveur DNS, Serveur DHCP.
2. Drapeau → **Promouvoir ce serveur en contrôleur de domaine → Ajouter une nouvelle forêt** → `lab.local` (NetBIOS `LAB`) → mot de passe DSRM → installer → redémarrage.
3. Vérifiez que le DNS est bien 127.0.0.1 après la promotion.

```bat
dcdiag /q                               (aucune sortie = en bonne sante)
nltest /dsgetdc:lab.local               (se termine par "La commande a réussi")
nslookup lab.local                      (repond 10.2.0.70)
```

> 📝 **Note** — `.local` est aussi utilisé par mDNS (Bonjour). Ça convient pour un lab Windows ; pour un vrai nouveau domaine, préférez un sous-domaine d'un nom que vous possédez (ex. `ad.example.com`) ou un nom réservé (`lab.home.arpa`).

## 3.4 DNS : redirecteurs et zone inverse

1. **Outils → DNS** → clic droit SRV-AD → **Propriétés → Redirecteurs** : 1.1.1.1, 8.8.8.8.
2. **Zones de recherche inversée → Nouvelle zone** : Zone principale, stockée dans l'AD, vers tous les serveurs DNS du domaine, IPv4, ID réseau 10.2.0, mises à jour dynamiques sécurisées uniquement.
3. Plus tard, pour chaque serveur Linux, **lab.local → Nouvel hôte (A)** avec ✓ **Créer un pointeur PTR associé** (lnx01 .72, nas01 .73, siem01 .102, proxy01 .114). Les membres Windows s'enregistrent tout seuls.

> ✅ **Vérification** — `nslookup 10.2.0.72 10.2.0.70` → `lnx01.lab.local`. Sur le DC lui-même, `nslookup` peut afficher « Serveur : UnKnown / ::1 » : c'est le localhost IPv6 sans PTR, sans gravité.

## 3.5 Source de temps (NTP)

Le DC qui détient le rôle d'émulateur PDC est la source de temps du domaine. Sans configuration, il suit sa propre horloge (« Local CMOS Clock ») et les clients Linux la refusent.

```bat
w32tm /config /manualpeerlist:"0.fr.pool.ntp.org 1.fr.pool.ntp.org" /syncfromflags:manual /reliable:yes /update
net stop w32time
net start w32time
w32tm /resync
w32tm /query /status          (Source : x.fr.pool.ntp.org · Couche 2–4)
```

> 💡 **Pourquoi** — Kerberos refuse les connexions quand les horloges diffèrent de plus de 5 minutes, et le SIEM a besoin d'une heure commune pour remettre dans l'ordre les événements de machines différentes.

## 3.6 DHCP

1. **Outils → DHCP** → clic droit sur le serveur → **Autoriser** → F5 (IPv4 passe au vert).
2. **IPv4 → Nouvelle étendue…** :

| Champ | Valeur |
|---|---|
| Nom | VLAN10-Utilisateurs |
| Plage | 10.2.0.10 → 10.2.0.60, longueur 26 (255.255.255.192) |
| Exclusions / bail | aucune / 8 jours |
| 003 Routeur | 10.2.0.1 |
| 006 DNS / 015 Domaine | 10.2.0.70 / lab.local (retirer tout autre DNS) |
| WINS | aucun |
| Activer | Oui |

> ⚠️ **Attention** — Un DC ne doit jamais recevoir son IP par DHCP : l'événement 1041 (le DHCP refuse de servir) et le profil de pare-feu bloqué sur « Privé » au lieu de « Domaine » en sont les symptômes typiques.

![Bail DHCP](../screenshots/dhcp-lease.png)

---

← [Partie 3 — Réseau, parcours B : vrai matériel Cisco](02-parcours-b-cisco.md) · [Sommaire](README.md) · [4. Structure Active Directory (AGDLP)](04-structure-ad-agdlp.md) →
