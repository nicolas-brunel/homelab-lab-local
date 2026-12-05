# Partie 6 — Automatisation

La version 1.2 ajoute un nœud de contrôle et gère les serveurs Linux avec Ansible au lieu de le faire à la main.

# 20. AUTO01 — nœud de contrôle Ansible

AUTO01 est un petit serveur Ubuntu sur le réseau ADMINISTRATION. Depuis lui, une seule commande met à jour tous les serveurs Linux, met à niveau les agents Wazuh et applique la politique SSH. Le projet lui-même est dans [`ansible/`](../../ansible/README.md) à la racine du dépôt.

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

---

← [19. Pistes d'amélioration](19-pistes-amelioration.md) · [Sommaire](README.md) · [Annexe A — Configurations Cisco complètes](annexe-a-configs-cisco.md) →
