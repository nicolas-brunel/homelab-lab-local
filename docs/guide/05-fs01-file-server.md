# 5. FS01 — file server

## 5.1 VM, name, IP, domain

| Field | Value |
|---|---|
| VM | 05 - FS01 · Windows Server 2025 Datacenter Evaluation (expérience de bureau) · 2 vCPU · 3–4 GB · segment SRV20 |
| Disks | 60 GB system + 40 GB data added at creation (same bus type) |
| Name / IP | FS01 · 10.2.0.71/27 · gw 10.2.0.65 · DNS 10.2.0.70 |

1. VMware Tools → rename `FS01` → reboot → static IP.
2. Test `nslookup lab.local` (→ 10.2.0.70), then `sysdm.cpl` → **Modifier → Domaine** `lab.local` with `LAB\Administrateur` → reboot.
3. Log on as `LAB\Administrateur` (local admin: `.\Administrateur`).
4. On SRV-AD, move the computer object FS01 into OU SERVEURS.

## 5.2 Open file sharing in the Windows firewall

Windows Server 2025 keeps the File and Printer Sharing rules disabled: FS01 answers neither ping nor SMB. PowerShell as admin (language-independent group ID):

```powershell
Get-NetConnectionProfile                         # NetworkCategory: DomainAuthenticated
Enable-NetFirewallRule -Group "@FirewallAPI.dll,-28502"
```

> ✅ **Check** — From CLT01 or SRV-AD: `Test-NetConnection 10.2.0.71 -Port 445` → `TcpTestSucceeded True`.

## 5.3 Data disk

1. **Gestion des disques** → initialise the 40 GB disk GPT.
2. If the CD-ROM holds D:, move it to E: (right-click → **Modifier la lettre de lecteur**).
3. **Nouveau volume simple** → letter D, NTFS, name DATA.
4. Create `D:\PARTAGES\` with COMMUN, DIRECTION, COMPTABILITE, COMMERCIAL, TECHNIQUE, INFORMATIQUE.

## 5.4 NTFS permissions and shares

For each folder: **Sécurité → Avancé → Désactiver l'héritage → Convertir**, remove *Utilisateurs*, keep *Système / Administrateurs / CREATEUR PROPRIETAIRE*, add the DL group(s). Then **Partage avancé → Partager ce dossier → Autorisations**: remove *Tout le monde*, add the same DL group(s).

| Share | DL group | NTFS | Share permission |
|---|---|---|---|
| COMMUN | DL_FS_COMMUN_RW | Modification | Modifier + Lecture |
| DIRECTION | DL_FS_DIRECTION_RW | Modification | Modifier + Lecture |
| COMPTABILITE | DL_FS_COMPTABILITE_RW / _R | Modification / Lecture et exécution | Modifier / Lecture |
| COMMERCIAL | DL_FS_COMMERCIAL_RW / _R | Modification / Lecture et exécution | Modifier / Lecture |
| TECHNIQUE | DL_FS_TECHNIQUE_RW / _R | Modification / Lecture et exécution | Modifier / Lecture |
| INFORMATIQUE | DL_FS_INFORMATIQUE_RW | Modification | Modifier + Lecture |

> ⚠️ **Watch out** — RW = **Modification**, never **Contrôle total** (users could change permissions). Over the network the most restrictive of share and NTFS applies. Check that **Emplacements** = lab.local when adding groups.

> 💡 **Why** — `LAB\Administrateur` gets "accès refusé" on `\\FS01\Commun`: correct, it is in no DL group. Admins work locally or through `\\FS01\D$\PARTAGES`.

![Access denied by design](../screenshots/16-access-denied.png)

## 5.5 Wallpaper folder

1. In `D:\PARTAGES\COMMUN` create `FondEcran`, copy an image as `novatech.jpg` (show extensions to avoid `novatech.jpg.jpg`).
2. FondEcran → disable inheritance (**Convertir**) → DL_FS_COMMUN_RW: read only (untick **Modification**, **Écriture**).

---

← [4. Active Directory structure (AGDLP)](04-ad-structure-agdlp.md) · [Contents](README.md) · [6. GPOs and logon hours](06-gpo-logon-hours.md) →
