# Partie 5 — Exploitation

Recette, procédures courantes, problèmes connus et pistes d'amélioration.

# 15. Recette

Déroulez cette liste après une reconstruction. Remplissez la colonne « Résultat » et gardez une capture d'écran de chaque preuve — la [galerie de captures](../screenshots/README.md) contient celles de la version actuelle. Parcours B : lancez d'abord les tests réseau du [11B](02-parcours-b-cisco.md#11b-tests) ; les tests 3 à 5 portent alors sur les ACL du routeur au lieu d'OPNsense.

| # | Domaine | Test | Attendu | Résultat |
|---|---|---|---|---|
| 1 | Réseau | CLT01 obtient une adresse | 10.2.0.10–.60, serveur DHCP 10.2.0.70 (relais) | |
| 2 | Réseau | CLT01 pingue les serveurs par leur nom | srv-ad, fs01, lnx01 répondent | |
| 3 | Sécurité | CLT01 → GUI 10.2.0.97 / 10.2.0.1 | bloqué (journalisé dans Live View) | |
| 4 | Sécurité | CLT01 → SIEM01 :1514 / :443 | True / False | |
| 5 | Admin | le PC hôte ouvre OPNsense, Wazuh, OMV | les trois se chargent | |
| 6 | AD | `dcdiag /q` sur SRV-AD | aucune sortie | |
| 7 | Heure | `w32tm /query /status` sur SRV-AD | source pool.ntp.org, couche 2–4 | |
| 8 | DNS | `nslookup 10.2.0.72 10.2.0.70` | lnx01.lab.local | |
| 9 | Stratégie | `net accounts` | 12 / 5 / 5 / 15 / 15 | |
| 10 | Stratégie | redéfinir un mot de passe de 9 caractères | refusé | |
| 11 | Stratégie | 5 mauvais mots de passe sur test.recette | 6e tentative : erreur 1909, compte verrouillé | |
| 12 | GPO | connexion Compta / Direction / Info | lecteurs P F · P D F V T · P I | |
| 13 | GPO | fond d'écran | appliqué | |
| 14 | GPO | cmd en utilisateur métier / Informatique | bloqué / autorisé (`gpresult /r`) | |
| 15 | Horaires | connexion métier hors lun–ven 08–17 | refusée (Windows et GLPI) | |
| 16 | AGDLP | emma.laurent → Direction | accès refusé | |
| 17 | AGDLP | alice.martin → Comptabilite, créer un fichier | lecture OK, écriture refusée | |
| 18 | GLPI | connexion compte AD (maxime.roux) | OK, profils Technician + Self-Service | |
| 19 | SSH | `ssh tech1@10.2.0.72` / sans clé / depuis CLT01 | OK / Permission denied (publickey) / bloqué | |
| 20 | Sauvegarde | dernière tâche SRV-AD, FS01 ; journal LNX01 | Réussite · « sauvegarde OK » | |
| 21 | Restauration | fichier de test supprimé restauré | fichier revenu avec ses ACL | |
| 22 | SIEM | liste des agents | tous actifs, version ≤ manager (4.14.11) | |
| 23 | SIEM | test de verrouillage | règle 60115 sur SRV-AD | |
| 24 | SIEM | ping rapide de CLT01 vers 10.2.0.97 | règle 87702, srcip 10.2.0.10 | |
| 25 | DMZ | PROXY01 → 10.2.0.70:445 et 10.2.0.72:22 | BLOCKED | |
| 26 | DMZ | https://192.168.10.136 depuis l'hôte | page de connexion GLPI via Nginx | |
| 27 | DMZ | `curl -kI https://localhost` sur PROXY01 | Server: nginx (sans version) | |
| 28 | PKI | `pkiview.msc` sur CA01 | toutes les lignes OK (certificat de l'AC, AIA, CDP, CRL delta) | |
| 29 | PKI | `certlm.msc` sur SRV-AD → Personnel | certificat de LAB-ROOT-CA, modèle Authentification Kerberos | |
| 30 | PKI | annuaire LDAP de GLPI → Tester | port 636, 5 étapes vertes | |
| 31 | PKI | https://192.168.10.136 · https://10.2.0.97 · https://10.2.0.102 depuis l'hôte | cadenas, aucun avertissement | |
| 32 | PKI | `net stop certsvc && net start certsvc` sur CA01 | règle Wazuh 100200 (agent CA01) | |
| 33 | Automatisation | `ansible linux -m ping` sur AUTO01 | 4 × `pong` (siem01, proxy01, lnx01, auto01) | |
| 34 | Automatisation | `ansible-playbook update.yml`, puis une deuxième fois | deuxième passage : `changed=0 failed=0` sur chaque hôte | |
| 35 | Automatisation | `head -1 group_vars/servers/vault.yml` · `ansible linux -b -m command -a whoami` | `$ANSIBLE_VAULT;1.1;AES256` · 4 × `root`, sans mot de passe demandé | |
| 36 | Automatisation | `ssh -o PubkeyAuthentication=no nicolas@10.2.0.102` et `…@10.2.0.114` depuis le PC hôte | `Permission denied (publickey)` | |
| 37 | Automatisation | liste des agents Wazuh après `ansible-playbook wazuh-agents.yml` | agents Linux gérés par Ansible en 4.14.11 (= manager) ; un deuxième passage ne change rien | |
| 38 | Automatisation | `ansible-lint` dans le projet | `Passed … Profile 'production' was required, and it passed` | |
| 39 | Heure | `ansible linux -m command -a "chronyc -n sources"` | `^* 10.2.0.70` sur les 4 hôtes Linux | |
| 40 | Heure | `ansible-playbook chrony.yml` une deuxième fois · `timedatectl` | `changed=0` · Europe/Paris partout | |
| 41 | Pare-feu local | `ansible linux -b -m command -a "ufw status numbered"` | actif sur les 4 hôtes, règles = `host_vars/` | |
| 42 | Pare-feu local | `Test-NetConnection 10.2.0.102 -Port 55000` puis `-Port 443` depuis le PC hôte | False (ping True) · True | |
| 43 | Pare-feu local | GLPI https://192.168.10.136 · agents Wazuh · `ansible-playbook ufw.yml` à nouveau | la page se charge · agents allumés actifs · `changed=0` | |
| 44 | Surface d'attaque | `ansible lnx01.lab.local,siem01.lab.local -b -m command -a "ss -tulnH"` | LNX01 : seulement 22 et 80 vers l'extérieur · SIEM01 : `127.0.0.1:55000` | |
| 45 | CI | GitHub → **Actions** après une modification dans `ansible/` · badge dans `ansible/README.md` | exécution ✅ verte, sans annotation · badge « passing » | |
| 46 | SIEM | `sudo /var/ossec/bin/agent_upgrade -l` sur SIEM01 · Endpoints | `All agents are updated.` · 8 agents en v4.14.11 | |

---

← [14. PKI — autorité de certification, LDAPS et certificats de confiance](14-pki-adcs.md) · [Sommaire](README.md) · [16. Procédures d'exploitation](16-procedures-exploitation.md) →
