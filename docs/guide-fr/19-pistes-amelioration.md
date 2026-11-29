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
| Désactiver partout SSH root et les mots de passe ; clés uniquement | durcissement cohérent |
| PC fixe avec 64 Go de RAM, ou mini PC sous Proxmox | faire tourner tout le lab en permanence ; vraies sauvegardes de VM |

Voir aussi le [ROADMAP.md](../../ROADMAP.md) du dépôt (en anglais).

---

← [18. Politique de snapshots et de sauvegardes](18-politique-snapshots-sauvegardes.md) · [Sommaire](README.md) · [Annexe A — Configurations Cisco complètes](annexe-a-configs-cisco.md) →
