# Partie 6 — Automatisation

La version 1.2 ajoute un nœud de contrôle et gère les serveurs Linux avec Ansible au lieu de le faire à la main. La version 1.3 complète leur socle commun : l'heure du contrôleur de domaine et un pare-feu local. La version 1.4 retire les services en écoute inutiles, ajoute une CI sur GitHub et amène chaque agent Wazuh à la version du manager.

# 20. AUTO01 — nœud de contrôle Ansible

AUTO01 est un petit serveur Ubuntu sur le réseau ADMINISTRATION. Depuis lui, une seule commande met à jour tous les serveurs Linux, met à niveau les agents Wazuh et applique les politiques SSH, de temps et de pare-feu local. Le projet lui-même est dans [`ansible/`](../../ansible/README.md) à la racine du dépôt.

## 20.1 Conception

| Choix | Raison |
|---|---|
| Une VM dédiée | un serveur, un rôle — l'outil qui détient les clés d'admin n'est pas un serveur de production |
| Sur le réseau ADMINISTRATION (10.2.0.103) | le SSH vers les serveurs n'est autorisé que depuis ADMINISTRATION : les règles existantes s'appliquent telles quelles |
| Pas sur LNX01 | Ansible et ses paquets Python ne doivent pas pouvoir casser GLPI |
| Pas sur Kali | une machine d'attaque ne doit jamais détenir des clés qui ouvrent tous les serveurs |
| Ubuntu Server LTS, sans interface graphique | base stable (Kali est en « rolling ») et ce qu'utilisent les nœuds de contrôle en entreprise |
| D'abord les cibles Linux | Windows (WinRM) est une étape ultérieure ([chapitre 19](19-pistes-amelioration.md)) |

## 20.2 VM et installation d'Ubuntu

| Champ | Valeur |
|---|---|
| VM | 10 - AUTO01 · Ubuntu 64-bit · 2 vCPU · 2 Go · 25 Go (fichier unique) · VMnet1 (réseau d'admin) · dossier `D:\VMs\AUTO01` · bibliothèque 05-Administration |
| Création | « J'installerai le système d'exploitation plus tard » ; supprimer la carte son et le contrôleur USB |
| ISO | Ubuntu Server 26.04 (live-server) |
| Réseau | ens32 → Edit IPv4 → Manual : subnet 10.2.0.96/28 · address 10.2.0.103 · gateway 10.2.0.97 · name servers 10.2.0.70 · search lab.local |
| Stockage | disque entier, **sans** LVM (tout le disque est utilisé d'emblée) |
| Profil / extras | nom du serveur auto01 · utilisateur lnxadmin · passer Ubuntu Pro · ✓ Install OpenSSH server · aucun snap |

> ⚠️ **Attention** — « autoconfiguration failed » sur l'écran réseau est normal : il n'y a pas de DHCP sur ADMINISTRATION. Ne cliquez pas sur « Continue without network ». Le test du miroir a aussi besoin d'OPNsense et de SRV-AD démarrés (passerelle et DNS).

1. Sur SRV-AD : enregistrement A `auto01` → 10.2.0.103 avec PTR.
2. Travaillez en SSH depuis le PC hôte (le copier-coller fonctionne, pas dans la console VMware d'un serveur sans interface graphique) : `ssh lnxadmin@10.2.0.103`.
3. `sudo apt update && sudo apt full-upgrade -y`, puis redémarrer.

> ✅ **Vérification** — `ip -br a` affiche 10.2.0.103/28 sur ens32 ; `ping -c 3 srv-ad.lab.local` répond. Un ping vers Internet peut rester sans réponse (beaucoup de sites ignorent l'ICMP) : le vrai test est `apt update`.

## 20.3 Ansible, Git et le piège de sudo-rs

```bash
sudo apt install -y ansible git ansible-lint
ansible --version                      # ansible [core 2.20.x]
sudo update-alternatives --config sudo # choisir /usr/bin/sudo.ws
```

Faites le même `update-alternatives` sur **SIEM01** (l'autre hôte Ubuntu 26.04). Les serveurs Debian utilisent déjà le sudo classique.

> 💡 **Pourquoi** — Ubuntu 26.04 livre **sudo-rs**, une réécriture de sudo dont l'invite de mot de passe est `[sudo: authenticate] Password:`. Ansible attend l'invite classique et s'arrête sur *Timeout (12s) waiting for privilege escalation prompt*. Les deux sudo sont installés ; `update-alternatives` sélectionne le classique.

## 20.4 Clés SSH

```bash
ssh-keygen -t ed25519 -C "ansible@auto01"     # phrase de passe vide : Ansible tourne sans intervention
ssh-copy-id nicolas@siem01.lab.local
ssh-copy-id nicolas@proxy01.lab.local
```

LNX01 refuse les mots de passe (chapitre 8), donc `ssh-copy-id` ne peut pas se connecter. Ajoutez la clé d'AUTO01 par l'accès qui fonctionne déjà — la clé du PC hôte :

```bash
cat ~/.ssh/id_ed25519.pub                     # sur AUTO01 : copier la ligne
ssh tech1@10.2.0.72                           # depuis le PC hôte
echo "ssh-ed25519 AAAA… ansible@auto01" >> ~/.ssh/authorized_keys
```

> ⚠️ **Attention** — Deux `>` (ajout). Un seul `>` remplace le fichier et supprime l'accès du PC hôte.

> ✅ **Vérification** — Depuis AUTO01, `ssh nicolas@siem01.lab.local`, `ssh nicolas@proxy01.lab.local` et `ssh tech1@lnx01.lab.local` s'ouvrent sans mot de passe.

## 20.5 Projet, inventaire et configuration

```text
~/ansible-lab/
 ├─ ansible.cfg            inventaire, interpréteur, clé du coffre
 ├─ inventory.ini          groupes servers / admin / linux
 ├─ group_vars/<groupe>/   vars.yml (dans Git) · vault.yml (chiffré, jamais dans Git)
 ├─ files/                 clés publiques, fichier sshd
 ├─ *.yml                  playbooks
 ├─ .ansible-lint          profil production
 └─ .gitignore             *.retry · vault*.yml · .vault_pass*
```

`inventory.ini` :

```ini
[servers]
siem01.lab.local ansible_user=nicolas
proxy01.lab.local ansible_user=nicolas
lnx01.lab.local ansible_user=tech1

[admin]
auto01.lab.local ansible_connection=local

[linux:children]
servers
admin
```

`ansible.cfg` :

```ini
[defaults]
inventory = inventory.ini
interpreter_python = auto_silent
vault_password_file = ~/.vault_pass
```

Mettez le projet sous Git dès le premier fichier (`git init`, un commit par fonctionnalité). Identité : `git config --global user.email "<utilisateur>@users.noreply.github.com"` garde l'adresse personnelle hors de l'historique.

> ✅ **Vérification** — `ansible linux -m ping` → quatre `"ping": "pong"` (siem01 et auto01 avec Python 3.14, les serveurs Debian avec Python 3.13).

![Ping Ansible](../screenshots/ansible-ping.png)

## 20.6 Secrets : Ansible Vault

```bash
openssl rand -base64 32 > ~/.vault_pass && chmod 600 ~/.vault_pass   # la ranger aussi dans le gestionnaire de mots de passe
mkdir -p group_vars/servers group_vars/admin
EDITOR=nano ansible-vault create group_vars/servers/vault.yml        # vault_become_password: "<mot de passe sudo de nicolas/tech1>"
EDITOR=nano ansible-vault create group_vars/admin/vault.yml          # vault_become_password: "<mot de passe sudo de lnxadmin>"
echo 'ansible_become_password: "{{ vault_become_password }}"' > group_vars/servers/vars.yml
echo 'ansible_become_password: "{{ vault_become_password }}"' > group_vars/admin/vars.yml
```

Ce sont deux mots de passe sudo **Linux** — aucun n'est le mot de passe web de Wazuh.

> 💡 **Pourquoi** — `-K` demande un seul mot de passe et l'envoie à tous les hôtes ; AUTO01 (lnxadmin) et les serveurs (nicolas, tech1) ne le partagent pas. Avec un coffre chiffré par groupe, Ansible choisit tout seul le bon mot de passe. `vars.yml` reste lisible et dit d'où vient la valeur ; seul `vault.yml` contient le secret.

> ✅ **Vérification** — `cat group_vars/servers/vault.yml` commence par `$ANSIBLE_VAULT;1.1;AES256`. `ansible linux -b -m command -a whoami` → quatre `root`, sans mot de passe demandé. `git status` n'affiche jamais de `vault.yml`.

![Coffre chiffré](../screenshots/ansible-vault-aes256.png)

## 20.7 Playbooks

| Playbook | Cibles | Points clés |
|---|---|---|
| [`update.yml`](../../ansible/update.yml) | `linux` | `package_facts` + `dpkg_selections: hold` sur les paquets Wazuh présents sur chaque hôte (`when: item in ansible_facts.packages`), `apt: upgrade=dist`, signale `/var/run/reboot-required` |
| [`wazuh-agents.yml`](../../ansible/wazuh-agents.yml) | `linux` | version dans `vars` ; téléchargement unique sur AUTO01 (`delegate_to: localhost`, `run_once`) ; le `block` ne s'exécute que là où l'agent existe et est plus ancien (`version(…, '<')`) : copie → libérer → installer → bloquer ; un handler redémarre l'agent |
| [`wazuh-agent-install.yml`](../../ansible/wazuh-agent-install.yml) | `admin` | `environment: WAZUH_MANAGER=10.2.0.102`, `WAZUH_AGENT_NAME` à partir de `inventory_hostname_short \| upper` ; blocage ; `systemd: enabled, started` |
| [`ssh-hardening.yml`](../../ansible/ssh-hardening.yml) | `servers` | `authorized_key` pour le PC d'admin et AUTO01 **d'abord**, puis `copy` de [`sshd-hardening.conf`](../../ansible/files/sshd-hardening.conf) avec `validate: /usr/sbin/sshd -t -f %s` ; un handler *recharge* ssh |
| [`chrony.yml`](../../ansible/chrony.yml) (v1.3) | `linux` | fuseau horaire, SRV-AD comme source de temps, pools NTS d'Ubuntu supprimés — [20.10](#2010-socle-linux--heure-et-pare-feu-local-v13) |
| [`reduce-surface.yml`](../../ansible/reduce-surface.yml) (v1.4) | lnx01, siem01 | avahi et cups masqués sur LNX01, API Wazuh liée à 127.0.0.1 — [20.11](#2011-surface-dattaque-ci-et-versions-des-agents-v14) |
| [`ufw.yml`](../../ansible/ufw.yml) (v1.3) | `linux` | règles lues dans `host_vars/<hôte>.yml`, règles trop larges supprimées, refus entrant par défaut — [20.10](#2010-socle-linux--heure-et-pare-feu-local-v13) |

Lancez chaque nouveau playbook d'abord avec `--check --diff`, puis pour de vrai :

```bash
ansible-playbook ssh-hardening.yml --check --diff
ansible-playbook ssh-hardening.yml
```

> ⚠️ **Attention** — Le durcissement SSH peut vous enfermer dehors. Gardez la clé de la machine depuis laquelle vous vous connectez dans la liste **avant** de désactiver les mots de passe, et gardez la console VMware en dernier recours (les connexions en console acceptent toujours le mot de passe).

> 💡 **Pourquoi** — Idempotence : un playbook décrit un état, pas une suite d'actions. Le deuxième passage de `update.yml` affiche `changed=0` parce qu'il n'y a plus rien à faire.

![Deuxième passage, rien à changer](../screenshots/ansible-update-recap.png)

![Agents déjà à la version cible](../screenshots/ansible-wazuh-agents-idempotent.png)

> ✅ **Vérification** — Depuis le PC hôte : `ssh nicolas@10.2.0.114` s'ouvre avec la clé ; `ssh -o PubkeyAuthentication=no nicolas@10.2.0.114` → `Permission denied (publickey)`. Même chose sur 10.2.0.102. Faites le test depuis le PC hôte, pas depuis le serveur lui-même.

![Mots de passe refusés](../screenshots/ansible-ssh-hardening-proof.png)

## 20.8 Qualité et publication

1. `ansible-lint` → *Passed … Profile 'production' was required, and it passed.* Les lignes `DeprecationWarning` affichées au-dessus viennent des bibliothèques de l'outil lui-même.
2. Un commit après chaque fonctionnalité ; `git log --oneline` raconte l'histoire du projet.
3. Sortez le projet d'AUTO01 avec `git archive --format=zip -o ~/ansible-lab.zip HEAD` : seuls les fichiers suivis par Git sont emballés, donc aucun coffre ni aucune clé privée ne peut sortir par erreur.

![ansible-lint, profil production](../screenshots/ansible-lint-passed.png)

![Historique Git](../screenshots/ansible-git-log.png)

## 20.9 Vérifications

Tests 33–38 de la [recette](15-recette.md) : ping des quatre hôtes, deuxième passage avec `changed=0`, sudo par le coffre, mots de passe refusés sur SIEM01 et PROXY01, agents Wazuh à la version du manager, `ansible-lint` validé.

![Agents Wazuh après la v1.2](../screenshots/wazuh-agents-v1.2.png)

## 20.10 Socle Linux : heure et pare-feu local (v1.3)

Deux playbooks de plus terminent le socle commun des serveurs Linux : la même source de temps partout, et un pare-feu local sur chaque serveur.

### L'heure du contrôleur de domaine (`chrony.yml`)

État constaté avant le playbook (`timedatectl`, `systemctl is-active chrony systemd-timesyncd`) :

| Hôte | Fuseau | Service | Synchronisé |
|---|---|---|---|
| auto01 | **Etc/UTC** | chrony | oui (Internet) |
| lnx01 | Europe/Paris | systemd-timesyncd | oui (Internet) |
| proxy01 | Europe/Paris | systemd-timesyncd | **non** — la DMZ ne pouvait joindre aucun serveur de temps |
| siem01 | Europe/Paris | chrony | oui — mais pas sur SRV-AD (voir plus bas) |

1. OPNsense, **Firewall → Rules → DMZ** : Pass · UDP · DMZ network → SRV_AD · port NTP · journalisé · `DMZ vers NTP`, placée **au-dessus** de « Bloque DMZ vers le lab » ([2A.5](02-parcours-a-vmware-opnsense.md#2a5-règles-de-pare-feu)). Parcours B : `permit udp host 10.2.0.114 host 10.2.0.70 eq ntp` dans ACL-DMZ ([8B.2](02-parcours-b-cisco.md#8b2-dmz-vlan-40)).
2. Playbook [`chrony.yml`](../../ansible/chrony.yml) : installe chrony (apt retire systemd-timesyncd), règle Europe/Paris, écrit `server 10.2.0.70 iburst prefer` dans `/etc/chrony/sources.d/lab.sources`, supprime `ubuntu-ntp-pools.sources`, un handler redémarre chrony.

![Règle DMZ pour NTP](../screenshots/opnsense-dmz-ntp.png)

> ⚠️ **Attention** — Sur Ubuntu 26.04, `chronyc sources` affichait `^? 10.2.0.70` alors que SRV-AD répondait (Reach 377). `chronyc -n selectdata` a donné la raison : Ubuntu livre des pools authentifiés NTS (Auth **Y**), le mode par défaut de chrony `authselectmode mix` leur donne *trust* et *require*, et le DC non authentifié (Auth **N**) reste à l'état **T**, jamais sélectionné. Windows ne fait pas de NTS, donc le fichier des pools est supprimé sur les membres du domaine : SRV-AD se synchronise sur pool.ntp.org, chaque membre sur SRV-AD — la hiérarchie de temps standard d'AD. SIEM01 était dans cet état depuis le chapitre 11 sans que personne ne le remarque.

![Pourquoi SRV-AD n'était pas choisi](../screenshots/chrony-selectdata-nts.png)

> ✅ **Vérification** — `ansible linux -m command -a "chronyc -n sources"` → `^* 10.2.0.70` sur les quatre hôtes (écart inférieur à 1 ms). Sur PROXY01, les pools Internet restent `^?` avec Reach 0 : la DMZ n'autorise le NTP que vers le DC. Un deuxième passage de `chrony.yml` → `changed=0`.

![Tous les serveurs sur SRV-AD](../screenshots/chrony-sources.png)

### Pare-feu local (`ufw.yml` + `host_vars/`)

1. D'abord l'inventaire des ports en écoute, ensuite les règles : `ansible linux -b -m command -a "ss -tulnH"`. Constats : l'API Wazuh (55000) écoutait sur toutes les interfaces de SIEM01 ; LNX01 fait tourner avahi et cups (restes d'une installation de type poste de travail) et autorisait le port 80 depuis n'importe où.
2. Un fichier de règles par hôte dans [`host_vars/`](../../ansible/host_vars/), un seul playbook pour tous ([`ufw.yml`](../../ansible/ufw.yml)) : règles d'autorisation (SSH en premier), suppression des règles trop larges, refus entrant / autorisation sortante par défaut, puis activation.

| Hôte | Autorisé en entrée | Depuis |
|---|---|---|
| tous | 22/tcp | ADMINISTRATION 10.2.0.96/28 (AUTO01 en fait partie, Ansible garde donc l'accès) |
| proxy01 | 443/tcp, 80/tcp | tout (publié par NAT ; 80 ne fait que rediriger) |
| lnx01 | 80/tcp | 10.2.0.0/24 (PROXY01 et les utilisateurs) |
| siem01 | 443/tcp · 1514–1515/tcp · 514/udp | ADMIN · 10.2.0.0/24 (agents de toutes les zones) · 10.2.0.97 (OPNsense) |

3. `ansible-playbook ufw.yml --check --diff` sur tous les hôtes, puis pour de vrai **un hôte à la fois** avec `-l`, avec un test après chacun : PROXY01 (GLPI en HTTPS depuis l'hôte) → LNX01 (GLPI à nouveau) → SIEM01 (tableau de bord, agents actifs, aucun `UFW BLOCK` dans `journalctl -k`) → AUTO01.

> ⚠️ **Attention** — Autorisez le SSH depuis le réseau d'où vous travaillez **avant** d'activer ufw, gardez la console VMware du serveur sous la main, et n'appliquez jamais une modification de pare-feu à tous les hôtes d'un coup.

> ✅ **Vérification** — Depuis le PC hôte : `Test-NetConnection 10.2.0.102 -Port 55000` → `TcpTestSucceeded : False` (avec `PingSucceeded : True` : le serveur répond, c'est ufw qui refuse le port) ; `-Port 443` → `True`. GLPI se charge toujours sur https://192.168.10.136. Un deuxième passage de `ufw.yml` → `changed=0` sur les quatre hôtes.

![Règles de SIEM01](../screenshots/ufw-siem01.png)

![Bloqué et autorisé](../screenshots/ufw-proof-55000.png)

![Deuxième passage](../screenshots/ufw-idempotent.png)

Les tests 39–43 de la [recette](15-recette.md) couvrent cette section.

## 20.11 Surface d'attaque, CI et versions des agents (v1.4)

### Moins de services en écoute (`reduce-surface.yml`)

L'inventaire des ports du 20.10 a montré deux services qu'ufw bloque mais qui ne devraient pas écouter du tout :

| Hôte | Constat | Correction dans [`reduce-surface.yml`](../../ansible/reduce-surface.yml) |
|---|---|---|
| LNX01 | avahi (mDNS, 5353/udp + ports UDP aléatoires) et cups (impression, 631) — restes d'une installation de type poste de travail | `systemd_service` : arrêtés, désactivés et **masqués** — les sockets d'abord, sinon l'activation par socket relance le service. Masquer plutôt que `apt remove` : sur Debian, retirer cups peut emporter des paquets du bureau ; le masquage est propre et réversible |
| SIEM01 | API Wazuh sur `0.0.0.0:55000` et `[::]:55000` | `lineinfile` sur `/var/ossec/api/configuration/api.yaml` : la valeur par défaut commentée `# host: ['0.0.0.0', '::']` devient `host: ['127.0.0.1']` (`backup: true`), un handler redémarre wazuh-manager. Le tableau de bord utilise déjà `https://127.0.0.1:55000` |

> ✅ **Vérification** — `ansible lnx01.lab.local,siem01.lab.local -b -m command -a "ss -tulnH"` : LNX01 n'expose plus que 22 et 80 (MariaDB 3306 et chrony 323 restent sur 127.0.0.1) ; SIEM01 affiche `127.0.0.1:55000`. Tableau de bord → **Dashboard management → Server APIs** : *Online*. Deuxième passage → `changed=0`.

![Après reduce-surface.yml](../screenshots/reduce-surface-ss.png)

> 💡 **Pourquoi** — Défense en profondeur : ufw bloquait déjà ces ports ; désormais plus rien n'écoute derrière, donc une future erreur de pare-feu n'exposerait rien.

### ansible-lint sur GitHub (CI)

[`.github/workflows/ansible-lint.yml`](../../.github/workflows/ansible-lint.yml) lance `ansible-lint` (profil production, depuis `ansible/.ansible-lint`) sur les serveurs de GitHub à chaque push qui touche `ansible/` :

1. `actions/checkout@v5`, `actions/setup-python@v6` (Node 24 — les versions v4/v5 lèvent un avertissement d'obsolescence de Node 20) ;
2. `pip install ansible-core ansible-lint`, puis `ansible-galaxy collection install -r ansible/requirements.yml` (community.general, ansible.posix) ;
3. un `~/.vault_pass` **factice** : `ansible.cfg` y fait référence et Ansible s'arrête s'il manque ; il ne déchiffre rien, puisqu'aucun fichier de coffre n'est dans le dépôt ;
4. `ansible-lint` dans `ansible/`.

Le badge en haut de [`ansible/README.md`](../../ansible/README.md) affiche le résultat en direct.

![Exécutions de la CI](../screenshots/ci-ansible-lint-green.png)

### Tous les agents à la version du manager (`agent_upgrade`)

Les agents Linux ont été mis à niveau avec Ansible (20.7). Les agents Windows et NAS01 (hors de l'inventaire Ansible) sont mis à niveau **depuis le manager** : il télécharge le paquet signé (WPK) et le pousse à chaque agent par sa connexion existante.

```bash
sudo /var/ossec/bin/agent_upgrade -l              # agents obsolètes (lecture seule)
sudo /var/ossec/bin/agent_upgrade -a 001 005 007  # identifiants séparés par des espaces
sudo /var/ossec/bin/agent_upgrade -l              # → « All agents are updated. »
```

> ⚠️ **Attention** — Les agents doivent être **actifs** (sinon erreur 1707), et les identifiants sont séparés par des **espaces** : `-a 001,005,007` est lu comme un seul agent qui n'existe pas (erreur 1701). Sur un portable de 32 Go, procédez par vagues (SRV-AD + CA01 + NAS01, puis FS01 + CLT01) au lieu de démarrer toutes les VM d'un coup — voir le [chapitre 18](18-politique-snapshots-sauvegardes.md).

> ✅ **Vérification** — Endpoints : les 8 agents en **v4.14.11**, plus de point rouge sur la version ; *Upgrade tasks : 5 Done*.

![Tous les agents en 4.14.11](../screenshots/wazuh-agents-4.14.11-all.png)

Les tests 44–46 de la [recette](15-recette.md) couvrent cette section.

---

← [19. Pistes d'amélioration](19-pistes-amelioration.md) · [Sommaire](README.md) · [Annexe A — Configurations Cisco complètes](annexe-a-configs-cisco.md) →
