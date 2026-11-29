# 18. Politique de snapshots et de sauvegardes

| | Snapshot (VMware) | Sauvegarde |
|---|---|---|
| Où | même SSD que la VM | NAS01 (RAID 1) — un autre équipement |
| But | retour arrière d'une VM en quelques secondes | reconstruire après une perte ou une suppression |
| Si le SSD meurt | perdu | toujours disponible |
| Règle | avant chaque changement risqué ; 1–2 par VM ; supprimer les anciens | chaque nuit ; restauration testée |

- Prenez les snapshots avec les VM éteintes (plus petits, plus rapides). Noms : `LAB-COMPLET-AAAA-MM-JJ`, `AVANT-<changement>`.
- Copiez de temps en temps les dossiers des VM sur un disque externe — la seule copie qui survit au portable.
- Réexportez la configuration OPNsense après chaque modification.
- Déplacer le lab sur un autre PC : copiez les dossiers des VM éteintes, ouvrez chaque `.vmx`, répondez « Je l'ai déplacée » (garde les MAC), recréez les réglages de VMnet1, l'IP de l'hôte et la route ; CLT01 chiffrée a besoin de son mot de passe de VM.

---

← [17. Problèmes connus et solutions](17-problemes-connus.md) · [Sommaire](README.md) · [19. Pistes d'amélioration](19-pistes-amelioration.md) →
