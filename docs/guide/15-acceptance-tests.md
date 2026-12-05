# Part 5 — Operations

Acceptance tests, day-to-day procedures, known problems and improvement ideas.

# 15. Acceptance tests (recette)

Run this list after a rebuild. Fill the "Result" column and keep a screenshot of each proof — the [screenshot gallery](../screenshots/README.md) holds the captures from the current build. Track B: run the network tests of [11B](02-track-b-cisco.md#11b-tests) first; tests 3–5 then refer to the router ACLs instead of OPNsense.

| # | Area | Test | Expected | Result |
|---|---|---|---|---|
| 1 | Network | CLT01 gets an address | 10.2.0.10–.60, DHCP server 10.2.0.70 (relay) | |
| 2 | Network | CLT01 pings servers by name | srv-ad, fs01, lnx01 answer | |
| 3 | Security | CLT01 → 10.2.0.97 / 10.2.0.1 GUI | blocked (logged in Live View) | |
| 4 | Security | CLT01 → SIEM01 :1514 / :443 | True / False | |
| 5 | Admin | Host PC opens OPNsense, Wazuh, OMV | all three load | |
| 6 | AD | `dcdiag /q` on SRV-AD | no output | |
| 7 | Time | `w32tm /query /status` on SRV-AD | source pool.ntp.org, stratum 2–4 | |
| 8 | DNS | `nslookup 10.2.0.72 10.2.0.70` | lnx01.lab.local | |
| 9 | Policy | `net accounts` | 12 / 5 / 5 / 15 / 15 | |
| 10 | Policy | reset a password to 9 characters | refused | |
| 11 | Policy | 5 wrong passwords on test.recette | 6th attempt: error 1909, account locked | |
| 12 | GPO | logon as Compta / Direction / Info | drives P F · P D F V T · P I | |
| 13 | GPO | wallpaper | applied | |
| 14 | GPO | cmd as business user / Informatique | blocked / allowed (`gpresult /r`) | |
| 15 | Hours | business logon outside Mon–Fri 08–17 | refused (Windows and GLPI) | |
| 16 | AGDLP | emma.laurent → Direction | accès refusé | |
| 17 | AGDLP | alice.martin → Comptabilite, create a file | read OK, write refused | |
| 18 | GLPI | login AD account (maxime.roux) | OK, profiles Technician + Self-Service | |
| 19 | SSH | `ssh tech1@10.2.0.72` / without key / from CLT01 | OK / Permission denied (publickey) / blocked | |
| 20 | Backup | last job of SRV-AD, FS01; LNX01 log | Réussite · "sauvegarde OK" | |
| 21 | Restore | deleted test file restored | file back with ACLs | |
| 22 | SIEM | agents list | all active, version ≤ manager (4.14.11) | |
| 23 | SIEM | lockout test | rule 60115 on SRV-AD | |
| 24 | SIEM | fast ping from CLT01 to 10.2.0.97 | rule 87702, srcip 10.2.0.10 | |
| 25 | DMZ | PROXY01 → 10.2.0.70:445 and 10.2.0.72:22 | BLOCKED | |
| 26 | DMZ | https://192.168.10.136 from the host | GLPI login page through Nginx | |
| 27 | DMZ | `curl -kI https://localhost` on PROXY01 | Server: nginx (no version) | |
| 28 | PKI | `pkiview.msc` on CA01 | every line OK (CA certificate, AIA, CDP, delta CRL) | |
| 29 | PKI | `certlm.msc` on SRV-AD → Personnel | certificate from LAB-ROOT-CA, template Kerberos Authentication | |
| 30 | PKI | GLPI LDAP directory → Tester | port 636, 5 steps green | |
| 31 | PKI | https://192.168.10.136 · https://10.2.0.97 · https://10.2.0.102 from the host | padlock, no warning | |
| 32 | PKI | `net stop certsvc && net start certsvc` on CA01 | Wazuh rule 100200 (agent CA01) | |
| 33 | Automation | `ansible linux -m ping` on AUTO01 | 4 × `pong` (siem01, proxy01, lnx01, auto01) | |
| 34 | Automation | `ansible-playbook update.yml`, then a second time | second run: `changed=0 failed=0` on every host | |
| 35 | Automation | `head -1 group_vars/servers/vault.yml` · `ansible linux -b -m command -a whoami` | `$ANSIBLE_VAULT;1.1;AES256` · 4 × `root`, no password asked | |
| 36 | Automation | `ssh -o PubkeyAuthentication=no nicolas@10.2.0.102` and `…@10.2.0.114` from the host PC | `Permission denied (publickey)` | |
| 37 | Automation | Wazuh agents list after `ansible-playbook wazuh-agents.yml` | Linux agents managed by Ansible at 4.14.11 (= manager); a second run changes nothing | |
| 38 | Automation | `ansible-lint` in the project | `Passed … Profile 'production' was required, and it passed` | |
| 39 | Time | `ansible linux -m command -a "chronyc -n sources"` | `^* 10.2.0.70` on the 4 Linux hosts | |
| 40 | Time | `ansible-playbook chrony.yml` a second time · `timedatectl` | `changed=0` · Europe/Paris everywhere | |
| 41 | Host firewall | `ansible linux -b -m command -a "ufw status numbered"` | active on the 4 hosts, rules = `host_vars/` | |
| 42 | Host firewall | `Test-NetConnection 10.2.0.102 -Port 55000` then `-Port 443` from the host PC | False (ping True) · True | |
| 43 | Host firewall | GLPI https://192.168.10.136 · Wazuh agents · `ansible-playbook ufw.yml` again | page loads · running agents active · `changed=0` | |
| 44 | Attack surface | `ansible lnx01.lab.local,siem01.lab.local -b -m command -a "ss -tulnH"` | LNX01: only 22 and 80 outside · SIEM01: `127.0.0.1:55000` | |
| 45 | CI | GitHub → **Actions** after a change in `ansible/` · badge in `ansible/README.md` | run ✅ green, no annotation · badge "passing" | |
| 46 | SIEM | `sudo /var/ossec/bin/agent_upgrade -l` on SIEM01 · Endpoints | `All agents are updated.` · 8 agents on v4.14.11 | |

---

← [14. PKI — certificate authority, LDAPS and trusted certificates](14-pki-adcs.md) · [Contents](README.md) · [16. Operating procedures](16-operating-procedures.md) →
