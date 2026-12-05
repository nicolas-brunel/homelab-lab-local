# 18. Politique de snapshots et de sauvegardes

| | Snapshot (VMware) | Sauvegarde |
|---|---|---|
| Où | même SSD que la VM | NAS01 (RAID 1) — un autre équipement |
| But | retour arrière d'une VM en quelques secondes | reconstruire après une perte ou une suppression |
| Si le SSD meurt | perdu | toujours disponible |
| Règle | avant chaque changement risqué ; 1–2 par VM ; supprimer les anciens | chaque nuit ; restauration testée |

- Prenez les snapshots avec les VM éteintes (plus petits, plus rapides). Noms : `LAB-COMPLET-AAAA-MM-JJ`, `AVANT-<changement>`.
- Copiez de temps en temps les dossiers des VM sur un disque externe — la seule copie qui survit au portable.
- **Après un gel de l'hôte ou un arrêt forcé**, vérifiez chaque VM qui tournait avant de lui faire confiance : Linux — démarrage jusqu'à l'invite (un `fsck` manuel peut être nécessaire), puis `dpkg -V | grep missing` ; SIEM01 — `wazuh-control status`, `grep "wazuh-db:" ossec.log` pour « malformed », santé de l'indexeur. Si des fichiers système sont perdus, revenez au dernier snapshot plutôt que de réparer morceau par morceau (v1.4 : NAS01 restauré, SIEM01 réparé).
- **Surveillez la RAM** : au plus ≈5 VM à la fois sur ce portable. Deux gels en décembre 2026 sont survenus avec 7 VM allumées.
- Réexportez la configuration OPNsense après chaque modification.
- Déplacer le lab sur un autre PC : copiez les dossiers des VM éteintes, ouvrez chaque `.vmx`, répondez « Je l'ai déplacée » (garde les MAC), recréez les réglages de VMnet1, l'IP de l'hôte et la route ; CLT01 chiffrée a besoin de son mot de passe de VM.
- Déplacer les VM sur un autre disque (fait dans la v1.2, `C:\VMs` → `D:\VMs` sur un second NVMe) : éteignez toutes les VM, copiez les dossiers (Explorateur ou `robocopy C:\VMs D:\VMs /E`), retirez les VM de la bibliothèque (**pas** du disque), ouvrez chaque `.vmx` depuis `D:`, répondez « Je l'ai déplacée », démarrez et vérifiez chaque VM, puis supprimez l'ancienne copie. Une VM à virtualisation imbriquée (GNS3) peut refuser de démarrer après le déplacement : décochez *Virtualize Intel VT-x/EPT or AMD-V/RVI* dans ses réglages de processeur.
- Le projet Ansible est du code : il vit dans Git (et dans ce dépôt), donc AUTO01 peut être reconstruit ; seul `~/.vault_pass` doit venir du gestionnaire de mots de passe.

---

← [17. Problèmes connus et solutions](17-problemes-connus.md) · [Sommaire](README.md) · [19. Pistes d'amélioration](19-pistes-amelioration.md) →
