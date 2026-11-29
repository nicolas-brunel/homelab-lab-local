# 7. CLT01 — poste client

| Champ | Valeur |
|---|---|
| VM | 08 - CLT01 · Windows 11 Pro (la version Famille ne peut pas rejoindre un domaine) · 2 vCPU · 3–4 Go · 64 Go · segment LAN10 |
| TPM | VMware impose le chiffrement : « Seuls les fichiers nécessaires à la prise en charge d'un TPM sont chiffrés » — conservez ce mot de passe |
| Compte local | Pro : à l'écran du compte, Maj + F10 → `start ms-cxh:localonly` |
| Réseau | automatique (DHCP) |

1. Installez les VMware Tools, redémarrez, puis `ipconfig /all`.
2. Renommez en `CLT01` et rejoignez `lab.local` en une seule fois (`sysdm.cpl`) → redémarrage.
3. Sur SRV-AD, déplacez CLT01 de Computers vers ORDINATEURS.

> ✅ **Vérification** — `ipconfig` : 10.2.0.10–.60 · masque 255.255.255.192 · passerelle 10.2.0.1 · **Serveur DHCP 10.2.0.70** (prouve le relais) · DNS 10.2.0.70 · suffixe lab.local. Bail visible dans **DHCP → Baux d'adresses**.

![ipconfig de CLT01](../screenshots/01-clt01-ipconfig.png)

## Tests depuis CLT01

| Test | Attendu |
|---|---|
| `ping srv-ad.lab.local` · `ping 1.1.1.1` | réponses (utilisateurs → serveurs et Internet autorisés) |
| https://10.2.0.1 dans Edge | ne charge pas (bloqué par le pare-feu) |
| `Test-NetConnection 10.2.0.102 -Port 1514` / `443` | True / False (exception SIEM étroite) |
| emma.laurent → `\\FS01` | COMMUN, COMPTABILITE OK ; DIRECTION « accès refusé » |
| alice.martin → `\\FS01\COMPTABILITE` | s'ouvre ; création de fichier refusée (lecture seule) |
| Lecteurs après connexion | Direction P D F V T · Compta P F · Commercial P V · Technique P T · Info P I |
| Fond d'écran | appliqué après déconnexion/reconnexion (un redémarrage peut être nécessaire la première fois) |
| cmd en emma.laurent / maxime.roux | bloqué / autorisé ; `gpresult /r` affiche la liste des GPO |
| Connexion hors horaires (compte métier) | refusée |

![Blocage par le pare-feu](../screenshots/03-firewall-block.png)

---

← [6. GPO et horaires de connexion](06-gpo-horaires.md) · [Sommaire](README.md) · [8. LNX01 — serveur GLPI](08-lnx01-glpi.md) →
