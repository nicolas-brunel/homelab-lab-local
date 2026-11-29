# 7. CLT01 — client workstation

| Field | Value |
|---|---|
| VM | 08 - CLT01 · Windows 11 Pro (Home cannot join a domain) · 2 vCPU · 3–4 GB · 64 GB · segment LAN10 |
| TPM | VMware requires encryption: "Seuls les fichiers nécessaires à la prise en charge d'un TPM sont chiffrés" — keep that password |
| Local account | Pro: at the account screen Shift + F10 → `start ms-cxh:localonly` |
| Network | automatic (DHCP) |

1. Install VMware Tools, reboot, then `ipconfig /all`.
2. Rename `CLT01` and join `lab.local` in one go (`sysdm.cpl`) → reboot.
3. On SRV-AD move CLT01 from Computers to ORDINATEURS.

> ✅ **Check** — `ipconfig`: 10.2.0.10–.60 · mask 255.255.255.192 · gateway 10.2.0.1 · **Serveur DHCP 10.2.0.70** (proves the relay) · DNS 10.2.0.70 · suffix lab.local. Lease visible in **DHCP → Baux d'adresses**.

![CLT01 ipconfig](../screenshots/01-clt01-ipconfig.png)

## Tests from CLT01

| Test | Expected |
|---|---|
| `ping srv-ad.lab.local` · `ping 1.1.1.1` | replies (users → servers and Internet allowed) |
| https://10.2.0.1 in Edge | does not load (firewall blocked) |
| `Test-NetConnection 10.2.0.102 -Port 1514` / `443` | True / False (narrow SIEM exception) |
| emma.laurent → `\\FS01` | COMMUN, COMPTABILITE OK; DIRECTION "accès refusé" |
| alice.martin → `\\FS01\COMPTABILITE` | opens; creating a file refused (read-only) |
| Drives after logon | Direction P D F V T · Compta P F · Commercial P V · Technique P T · Info P I |
| Wallpaper | applied after logoff/logon (a restart may be needed the first time) |
| cmd as emma.laurent / maxime.roux | blocked / allowed; `gpresult /r` shows the GPO list |
| Logon outside hours (business account) | refused |

![Firewall block](../screenshots/03-firewall-block.png)

---

← [6. GPOs and logon hours](06-gpo-logon-hours.md) · [Contents](README.md) · [8. LNX01 — GLPI server](08-lnx01-glpi.md) →
