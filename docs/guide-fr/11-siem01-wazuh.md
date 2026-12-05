# 11. SIEM01 — Wazuh

## 11.1 VM et installation d'Ubuntu

| Champ | Valeur |
|---|---|
| VM | 03 - SIEM01 · Ubuntu 64-bit · 4 vCPU · 4–8 Go · 60 Go · VMnet1 (réseau d'admin) |
| Création | « J'installerai le système d'exploitation plus tard » (évite l'Easy Install de VMware) |
| ISO | Ubuntu Server 26.04 (live-server) |
| Réseau | ens33 → Edit IPv4 → Manual : subnet 10.2.0.96/28 · address 10.2.0.102 · gateway 10.2.0.97 · name servers 10.2.0.70 · search lab.local |
| Stockage | disque entier, LVM — puis ubuntu-lv → Edit → Size = max (par défaut, seule la moitié est utilisée) |
| Profil / extras | nom du serveur siem01 · utilisateur nicolas · passer Ubuntu Pro · ✓ Install OpenSSH server · aucun snap |

> 📝 **Note** — La documentation Wazuh liste Ubuntu jusqu'en 24.04 ; sur 26.04, l'installeur affiche un avertissement « not in the list of recommended systems » et s'installe sans problème (Wazuh 4.14.9 à l'installation, mis à niveau en 4.14.11 dans la v1.2 — [chapitre 16.8](16-procedures-exploitation.md#168-mettre-à-niveau-les-composants-centraux-de-wazuh)). Vérifiez le support avant de choisir un OS pour un produit serveur.

> ⚠️ **Attention** — Si le test du miroir échoue avec « Temporary failure resolving », vérifiez qu'OPNsense et SRV-AD sont allumés et que les réglages IP ont été enregistrés (la carte affiche « static 10.2.0.102/28 »).

1. Sur SRV-AD : enregistrement A `siem01` → 10.2.0.102 avec PTR.
2. `sudo apt update && sudo apt full-upgrade -y` · `sudo timedatectl set-timezone Europe/Paris`.
3. Heure depuis le DC — Ubuntu 26.04 utilise chrony (pas systemd-timesyncd) :

```bash
echo "server 10.2.0.70 iburst prefer" | sudo tee /etc/chrony/sources.d/lab.sources
sudo rm /etc/chrony/sources.d/ubuntu-ntp-pools.sources   # voir l'avertissement ci-dessous
sudo systemctl restart chrony
chronyc sources          # ^* 10.2.0.70
```

> ⚠️ **Attention** — Sans supprimer les pools NTS d'Ubuntu, `chronyc sources` affiche `^? 10.2.0.70` : chrony préfère les sources authentifiées (NTS) et ne sélectionne jamais le contrôleur de domaine. Constaté dans la v1.3 ; depuis, `chrony.yml` (Ansible, [chapitre 20.10](20-auto01-ansible.md#2010-socle-linux--heure-et-pare-feu-local-v13)) l'applique sur tous les serveurs Linux.

## 11.2 Installer Wazuh (tout-en-un)

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
sudo bash ./wazuh-install.sh -a
```

10 à 20 minutes. À la fin, il affiche `User: admin / Password: …` — rangez-le immédiatement. Pour le relire :

```bash
sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt | grep -A1 "'admin'"
```

## 11.3 Corrections après installation

1. **Mémoire de l'indexeur** : le script met 1 Go. Modifiez `/etc/wazuh-indexer/jvm.options`, changez les vraies lignes en bas (pas les exemples en `##`) à la moitié de la RAM de la VM : `-Xms2g` / `-Xmx2g` pour 4 Go (la taille actuelle), `4g` pour 8 Go, puis `sudo systemctl restart wazuh-indexer`.

> ⚠️ **Attention** — Le tas ne doit jamais dépasser la moitié de la RAM. Après le passage de SIEM01 de 8 à 4 Go avec `-Xmx4g` toujours en place, l'indexeur s'arrêtait au démarrage sur *Values less than -1 bytes are not supported* et le tableau de bord restait sur « Wazuh dashboard server is not ready yet ». Modifiez la RAM et le tas ensemble.
2. **Conservez l'archive d'installation** (mots de passe, CA racine et toutes les clés privées) : copiez `wazuh-install-files.tar` dans votre dossier personnel, transférez-la sur l'hôte avec `scp`, rangez-la dans `\\nas01\Sauvegardes\SIEM01`, supprimez la copie de l'hôte. Relancer `-a` l'efface.
3. **Figez la version** (les agents ne doivent jamais être plus récents que le manager) :

```bash
sudo sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list
sudo apt update
sudo apt-mark hold wazuh-manager wazuh-indexer wazuh-dashboard filebeat
```

Depuis la v1.2, `update.yml` (Ansible, [chapitre 20](20-auto01-ansible.md)) réapplique ce blocage à chaque passage. Les mises à niveau se font volontairement, dans l'ordre : [chapitre 16.8](16-procedures-exploitation.md#168-mettre-à-niveau-les-composants-centraux-de-wazuh).

Tableau de bord : https://10.2.0.102 → `admin`. Le changement du mot de passe admin doit se faire avec `/usr/share/wazuh-indexer/plugins/opensearch-security/tools/wazuh-passwords-tool.sh -u admin -p '…'` (jamais seulement dans la GUI : Filebeat utilise le même compte).

## 11.4 Agents

**☰ → Agents management → Summary → Deploy new agent** : paquet, serveur 10.2.0.102, nom de l'agent, groupe default → copiez la commande générée (elle utilise la version du serveur).

| Agent | Paquet | Démarrage | Prérequis réseau |
|---|---|---|---|
| SRV-AD, FS01 | MSI Windows | `NET START Wazuh` | SERVEURS → any (existant) |
| CLT01 | MSI Windows | `NET START Wazuh` | règle UTILISATEURS → SIEM01:WAZUH_PORTS |
| LNX01, PROXY01 | DEB Linux amd64 | `systemctl daemon-reload ; enable --now wazuh-agent` | PROXY01 : règle DMZ → SIEM01 |
| NAS01 | DEB Linux amd64 (en root, retirer « sudo ») | idem | SSH ou console temporairement |

```bash
# exemple de commande Linux générée
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.14.11-1_amd64.deb && \
  sudo WAZUH_MANAGER='10.2.0.102' WAZUH_AGENT_NAME='LNX01' dpkg -i ./wazuh-agent_4.14.11-1_amd64.deb
```

> 📝 **Note** — Depuis la v1.2, les agents Linux sont installés et mis à niveau avec Ansible depuis AUTO01 (`wazuh-agents.yml`, `wazuh-agent-install.yml` — [chapitre 20.7](20-auto01-ansible.md#207-playbooks)). Les commandes ci-dessus restent la méthode pour une première installation ; depuis la v1.4, les agents Windows et NAS01 sont mis à niveau depuis le manager avec `agent_upgrade` ([chapitre 20.11](20-auto01-ansible.md#2011-surface-dattaque-ci-et-versions-des-agents-v14)).

> ✅ **Vérification** — Liste des agents : chaque agent est *active*, version égale ou plus ancienne que le manager (jamais plus récente). « Disconnected » = VM éteinte (ou agent arrêté — un vrai signal d'alerte sur une machine allumée).

![Agents Wazuh](../screenshots/22-wazuh-agents.png)

## 11.5 Journaux d'OPNsense par syslog

Dans `/var/ossec/etc/ossec.conf` (copie de sécurité d'abord : `sudo cp ossec.conf ossec.conf.bak`), ajoutez un second bloc `remote` juste après celui des agents :

```xml
<remote>
  <connection>syslog</connection>
  <port>514</port>
  <protocol>udp</protocol>
  <allowed-ips>10.2.0.97</allowed-ips>
  <local_ip>10.2.0.102</local_ip>
</remote>
```

```bash
sudo systemctl restart wazuh-manager
sudo ss -ulnp | grep 514                      # 10.2.0.102:514 wazuh-remoted
sudo tcpdump -ni any udp port 514 -c 5        # paquets venant de 10.2.0.97
```

Parcours A : syslog distant d'OPNsense ([2A.8](02-parcours-a-vmware-opnsense.md#2a8-syslog-distant-et-sauvegarde-de-la-configuration)) et Log ✓ sur les règles de blocage ([2A.5](02-parcours-a-vmware-opnsense.md#2a5-règles-de-pare-feu)). Parcours B : `logging host` sur le routeur et le switch ([9B.2](02-parcours-b-cisco.md#9b2-syslog-vers-siem01)) — ajoutez 10.2.0.98 dans `allowed-ips`.

> 💡 **Pourquoi** — La règle 87701 (« pfSense firewall drop event ») a `<options>no_log</options>` : les blocages isolés sont comptés mais jamais enregistrés. La règle 87702 (niveau 10, MITRE T1110) se déclenche quand la même source est bloquée 18 fois en 45 s, puis reste muette 240 s. OPNsense utilise le format de journal de pfSense, donc le décodeur pf intégré à Wazuh fonctionne.

## 11.6 Tests de détection

| Test | Action | Attendu dans Threat Hunting → Events |
|---|---|---|
| Verrouillage de compte | sur FS01 : `runas /user:LAB\test.recette cmd` avec un mauvais mot de passe 5× → le 6e donne l'erreur 1909 | règle 60115 « User account locked out », niveau 9, agent SRV-AD ; filtre `data.win.system.eventID: 4740` |
| Scan / blocages répétés | sur CLT01 : `ping -t -w 200 10.2.0.97` pendant 1 min | règle 87702, niveau 10, agent siem01, srcip 10.2.0.10 |
| Serveur DMZ qui tente de rebondir | sur PROXY01 : 25 × `timeout 1 bash -c '</dev/tcp/10.2.0.70/445'` | règle 87702 avec srcip 10.2.0.114 |
| Filtre anti-bruit | rechercher `rule.level >= 7` | seulement les alertes importantes |

> 📝 **Note** — Déverrouillez ensuite : `Unlock-ADAccount test.recette` (ou **Compte → Déverrouiller**). La case de déverrouillage n'apparaît dans l'onglet Compte que tant que le compte est verrouillé.

![Verrouillage détecté](../screenshots/23-wazuh-lockout.png)

![Blocages répétés, règle 87702](../screenshots/24-wazuh-scan.png)

## 11.7 Boîte à outils de diagnostic

| Outil | Usage |
|---|---|
| `<logall>yes</logall>` dans ossec.conf | enregistre chaque événement reçu dans `/var/ossec/logs/archives/archives.log` — pour le diagnostic uniquement, remettre à `no` (remplit le disque) |
| `sudo /var/ossec/bin/wazuh-logtest` | coller une ligne de journal (sans espace au début) → affiche le pré-décodage, le décodeur, la règle, « Alert to be generated » |
| `grep 8770 /var/ossec/logs/alerts/alerts.json` | les alertes ont-elles vraiment été créées ? |
| `/var/ossec/logs/ossec.log` | erreurs du manager (remoted, IP autorisées…) |

---

← [10. Sauvegardes et test de restauration](10-sauvegardes-restauration.md) · [Sommaire](README.md) · [12. DMZ — publier GLPI en HTTPS](12-dmz-https.md) →
