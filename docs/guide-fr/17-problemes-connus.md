# 17. Problèmes connus et solutions

De vrais problèmes rencontrés en construisant ce lab — utiles comme exemples de diagnostic. Le fichier [troubleshooting.md](../../troubleshooting.md) du dépôt (en anglais) donne le détail de chaque cas.

| Symptôme | Cause | Solution |
|---|---|---|
| Le PC hôte ne joint pas 10.2.0.70 ; réponse de 212.x.x.x « réseau de destination inaccessible » | pas de route vers le lab : le trafic sort par la box | `route -p add 10.2.0.0 mask 255.255.255.128 10.2.0.97` |
| Plus rien ne répond dans le lab après un redémarrage du portable | VM éteintes (OPNsense / SRV-AD non démarrés) | ordre de démarrage OPNsense → SRV-AD → les autres ; patienter |
| Le WAN d'OPNsense n'a pas d'IP après l'installation | WAN affecté à la carte host-only | réaffecter les interfaces à l'aide du tableau des MAC |
| Disque ajouté à une VM invisible (Proxmox, orange) | modification à chaud en attente | arrêt/démarrage complet depuis l'hyperviseur |
| D: indisponible sur FS01 | le CD-ROM occupe D: | passer le CD-ROM en E: |
| « Interface inconnue », NETLOGON 5774, GroupPolicy 1054 après changement d'IP du DC | AD/DNS encore liés à l'ancienne IP | `ipconfig /registerdns`, redémarrer netlogon, supprimer les anciens enregistrements A, redémarrer le DC |
| Événement DHCP 1041 ; profil de pare-feu « Privé » sur le DC | le DC a pris son IP par DHCP | IP fixe avant la promotion |
| FS01 ne répond ni au ping ni en SMB (Server 2025) | règles Partage de fichiers et d'imprimantes désactivées | `Enable-NetFirewallRule -Group "@FirewallAPI.dll,-28502"` |
| Compte local refusé après la jonction au domaine | l'écran de connexion vise le domaine | utiliser `.\Administrateur` |
| Administrateur reçoit « accès refusé » sur les partages | voulu (groupes DL uniquement) | utiliser `\\FS01\D$` ou travailler en local |
| gpupdate bloque ; fond d'écran non appliqué | client de stratégie de groupe bloqué | vérifier DC/SYSVOL/heure, puis redémarrer le client |
| L'alias refuse 1514 / 67 | type d'alias resté sur Host(s) | choisir Port(s) en premier |
| Connexion GLPI refusée le soir pour un utilisateur métier | les horaires d'accès AD s'appliquent au LDAP | tester pendant les horaires ou avec des comptes Informatique |
| GLPI LDAP « Bad search filter (-7) » | filtre avec règle de correspondance refusé / espaces dans le DN | `(&(objectClass=user)(objectCategory=person))`, DN sans espaces |
| GLPI ne charge pas juste après le démarrage | Apache/MariaDB encore en démarrage | attendre une minute |
| lnx01.lab.local inconnu depuis le PC hôte | l'hôte utilise la box comme DNS | utiliser les IP depuis l'hôte |
| La sauvegarde planifiée du DC refuse nas01\SVC-Backup | un DC n'a pas de comptes locaux | compte de domaine `LAB\SVC-Backup` avec le même nom et le même mot de passe que sur le NAS |
| Connexion au partage refusée | les noms d'utilisateur Linux sont sensibles à la casse | taper exactement `SVC-Backup` |
| Sauvegarde FS01 bloquée à 0 Ko, VM lente | état du système / VSS bloqué | `wbadmin stop job`, redémarrer, sauvegarder D: uniquement |
| Fichiers de sauvegarde mal datés sur le NAS | horloge du NAS décalée de 12 h | NTP OMV → 10.2.0.70, Europe/Paris |
| chrony marque SRV-AD « ^? » | DC sur sa propre horloge CMOS | `w32tm` manualpeerlist pool.ntp.org `/reliable:yes` |
| systemd-timesyncd introuvable (Ubuntu 26.04) | chrony est le service de temps | `/etc/chrony/sources.d/lab.sources` |
| Le test du miroir Ubuntu échoue | routeur/DC non démarrés ou IP non enregistrée | démarrer OPNsense + SRV-AD, vérifier la config statique |
| Indexeur Wazuh lent / qui plante | heap laissé à 1 Go | `jvm.options` -Xms/-Xmx = moitié de la RAM |
| Pas d'alerte OPNsense dans Wazuh | 87701 est en no_log ; règles de blocage non journalisées | Log ✓ sur les règles de blocage ; chercher 87702 |
| Journaux OPNsense inondés par devd cd0 | lecteur CD virtuel vide | retirer le lecteur CD de la VM |
| wazuh-logtest : « No decoder matched » | la ligne collée commence par des espaces | coller la ligne brute qui commence par la date |
| Agent « disconnected » | VM éteinte, ou agent arrêté | démarrer la VM / le service ; enquêter si elle tourne |
| PROXY01 → SIEM01 bloqué | SIEM01 éteint, ou Apply pas cliqué | démarrer SIEM01, appliquer les règles |
| RAM à 97 % avec toutes les VM | les VM réservent la mémoire ; l'iGPU réservait 4 Go | travailler par scénario ; UMA buffer 1G dans le BIOS |
| AC créée en autonome, pas de dossier « Modèles de certificats » | AD CS configuré en session administrateur local | `Uninstall-AdcsCertificationAuthority`, session `LAB\Administrateur`, reconfigurer en AC d'entreprise |
| CRL delta (LAB-ROOT-CA+.crl) non téléchargeable en HTTP | IIS bloque le « + » dans les URL | `appcmd … requestFiltering -allowDoubleEscaping:true` sur CertEnroll |
| Impossible de changer le nom du modèle | Appliquer cliqué avant de nommer : le nom est figé une fois enregistré | supprimer la copie, redupliquer, régler Compatibilité puis le nom avant OK |
| PROXY01 ne peut pas télécharger le certificat racine sur CA01 | voulu : la DMZ ne joint pas le lab | copier à la main le certificat racine (public) |
| OPNsense : « Invalid X509 certificate » | la demande (.csr) collée au lieu du certificat signé (.cer) | coller le bloc `BEGIN CERTIFICATE` (sans « REQUEST ») |
| chown/chmod : « No such file or directory » avec `lab-dashboard*.pem` | le `*` est développé par le shell de l'utilisateur, qui ne peut pas lister le dossier protégé | utiliser les noms complets |
| Événements de l'AC (4880, 4887…) absents de Wazuh | audit de l'AC désactivé par défaut, puis aucune règle Wazuh intégrée | onglet Audit de l'AC + auditpol, règles personnalisées 100200–100203 |
| Ansible : `Timeout (12s) waiting for privilege escalation prompt` sur les hôtes Ubuntu 26.04 | Ubuntu 26.04 utilise sudo-rs, dont Ansible ne reconnaît pas l'invite | `sudo update-alternatives --config sudo` → `/usr/bin/sudo.ws` |
| Ansible `-K` : « Incorrect sudo password » sur certains hôtes | un seul mot de passe envoyé à des hôtes dont les comptes ont des mots de passe différents | un mot de passe sudo par groupe dans Ansible Vault |
| Tableau de bord Wazuh « not ready yet » ; l'indexeur s'arrête sur « Values less than -1 bytes are not supported » | tas de l'indexeur (4g) trop grand après le passage de SIEM01 de 8 à 4 Go de RAM | `-Xms2g` / `-Xmx2g` dans `jvm.options` |
| `apt` ne propose aucune mise à niveau de Wazuh | dépôt désactivé volontairement ([11.3](11-siem01-wazuh.md#113-corrections-après-installation)) | l'activer pour la mise à niveau, puis le désactiver ([16.8](16-procedures-exploitation.md#168-mettre-à-niveau-les-composants-centraux-de-wazuh)) |
| `curl -u admin` vers l'indexeur : `Unauthorized` | mot de passe Linux saisi au lieu de celui de l'admin web de Wazuh, ou plusieurs lignes collées d'un coup | mot de passe de l'admin web ; une commande à la fois |
| CLT01 bloqué sur « Préparation de la réparation automatique » | le PC hôte a figé pendant que la VM tournait | revenir au dernier snapshot |
| Sortie PowerShell figée, le titre de la fenêtre commence par « Sélection » | mode QuickEdit : un clic a lancé une sélection et mis la console en pause | Échap ou Entrée ; ou utiliser Windows Terminal |
| Ubuntu 26.04 : `chronyc sources` → `^? 10.2.0.70` alors que SRV-AD répond | pools NTS livrés par Ubuntu + `authselectmode mix` : le DC non authentifié reste à l'état T | supprimer `sources.d/ubuntu-ntp-pools.sources` (`chrony.yml`) |
| PROXY01 `NTPSynchronized=no` | la DMZ ne pouvait joindre aucun serveur de temps | règle OPNsense « DMZ vers NTP » (UDP 123 → SRV-AD) au-dessus du blocage |
| AUTO01 décalé d'une heure par rapport aux journaux des autres serveurs | fuseau resté sur Etc/UTC à l'installation | `chrony.yml` règle Europe/Paris partout |
| `agent_upgrade -a 001,005,007` : « Error 1701 - Agent does not exist » | les identifiants doivent être séparés par des espaces | `agent_upgrade -a 001 005 007` |
| Tableau de bord « No API available » ; `agent_upgrade` : « Could not connect to wdb socket » alors que wazuh-db tourne | `queue/db/000.db` (la base du manager lui-même) corrompue par un gel de l'hôte : « database disk image is malformed » | arrêter le manager, mettre `000.db*` de côté, démarrer : wazuh-db la recrée |
| NAS01 s'arrête dans `(initramfs)` : « UNEXPECTED INCONSISTENCY; RUN fsck MANUALLY » | système de fichiers racine abîmé par un gel de l'hôte | `fsck -y /dev/sda1` (console en QWERTY) ; `dpkg -V` a ensuite montré des fichiers de `/etc` perdus → retour au snapshot |
| Le portable gèle avec 7 VM allumées | ≈18–23 Go de RAM de VM pour 30,8 Go utilisables, plus Windows et le navigateur | au plus ≈5 VM à la fois ; travailler par vagues |

---

← [16. Procédures d'exploitation](16-procedures-exploitation.md) · [Sommaire](README.md) · [18. Politique de snapshots et de sauvegardes](18-politique-snapshots-sauvegardes.md) →
