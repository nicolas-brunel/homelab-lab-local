# 19. Pistes d'amélioration

| Idée | Bénéfice |
|---|---|
| PKI à deux niveaux (racine hors ligne + AC émettrice), répondeur OCSP | architecture de PKI de production ([chapitre 14.1](14-pki-adcs.md#141-architecture)) |
| Second DC (Server Core) | redondance AD/DNS, pratique de la réplication |
| Copie de sauvegarde hors site / externe (règle 3-2-1) | survit à la perte du portable |
| Sauvegardes versionnées (Veeam Agent, restic) | Sauvegarde Windows Server ne garde que la dernière copie sur un partage |
| Certificat public (Let's Encrypt) sur PROXY01 | seulement si GLPI est un jour publié sur un vrai nom de domaine |
| Adresse WAN fixe sur OPNsense | le SAN du certificat ne casse jamais |
| LAPS, AppLocker / restrictions PowerShell | mots de passe admin locaux, blocage de PowerShell pour les métiers |
| Alertes e-mail Wazuh, réponse active | notifications, blocage automatique |
| Sauvegarde hebdomadaire de `/var/ossec/etc` vers le NAS | configuration du SIEM et règles personnalisées à l'abri |
| CA01 dans la planification Sauvegarde Windows Server | sauvegardes automatiques de l'AC (l'état du système inclut AD CS) |
| Désactiver partout SSH root et les mots de passe ; clés uniquement | ✅ fait pour les serveurs Linux dans la v1.2 (`ssh-hardening.yml`, [chapitre 20](20-auto01-ansible.md)) ; reste NAS01 |
| PC fixe avec 64 Go de RAM, ou mini PC sous Proxmox | faire tourner tout le lab en permanence ; vraies sauvegardes de VM |
| Rôles Ansible (et collections d'Ansible Galaxy) | structure réutilisable et testable quand le projet grandit |
| Ansible pour Windows (WinRM en HTTPS, certificat de LAB-ROOT-CA) : mises à jour | correctifs Windows depuis le même outil (les agents sont désormais mis à niveau depuis le manager, v1.4) |
| ~~Playbooks chrony et ufw sur chaque serveur Linux~~ | ✅ fait dans la v1.3 ([chapitre 20.10](20-auto01-ansible.md#2010-socle-linux--heure-et-pare-feu-local-v13)) |
| ~~Retirer avahi et cups de LNX01 ; lier l'API Wazuh à 127.0.0.1~~ | ✅ fait dans la v1.4 (`reduce-surface.yml`) |
| Durcir AUTO01 lui-même : ufw, phrase de passe sur la clé avec `ssh-agent`, règles Wazuh dédiées | le nœud de contrôle est la cible la plus précieuse du lab |
| ~~ansible-lint dans GitHub Actions~~ | ✅ fait dans la v1.4 |
| Un PC fixe avec plus de RAM, ou moins de VM par session | le portable a gelé deux fois avec 7 VM (SIEM01 et NAS01 abîmés) |

Voir aussi le [ROADMAP.md](../../ROADMAP.md) du dépôt (en anglais).

---

← [18. Politique de snapshots et de sauvegardes](18-politique-snapshots-sauvegardes.md) · [Sommaire](README.md) · [Partie 6 — Automatisation](20-auto01-ansible.md) →
