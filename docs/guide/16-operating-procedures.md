# 16. Operating procedures

## 16.1 New employee (arrival)

1. GLPI ticket (Demande, category Utilisateur).
2. `dsa.msc` → service OU → **Nouveau → Utilisateur** (prenom.nom, temporary password, ✓ "doit changer le mot de passe").
3. Add to the service global group (GG_…) — never give folder permissions directly.
4. Business service: set logon hours Mon–Fri 08–17.
5. Test on CLT01: logon, drives, wallpaper; GLPI login (AD source).
6. Close the ticket.

## 16.2 Change of department (access change)

1. Ticket with the manager's approval.
2. Remove from old GG, add to new GG.
3. Move the account to the new service OU (GPO targeting and CMD policy follow the OU).
4. User logs off/on (Kerberos token refreshed); check access with **Accès effectif** on FS01.

## 16.3 Departure

1. Ticket. Disable the account (do not delete yet).
2. Remove from GG groups, reset the password.
3. Move to a disabled-accounts OU; archive personal data; delete after the retention period.
4. GLPI: the account can no longer authenticate (AD refuses it); deactivate it in GLPI as well.

## 16.4 Restore

| Need | Procedure |
|---|---|
| A deleted file on FS01 | `wbadmin.msc` → **Récupérer → Fichiers et dossiers** ([chapter 10.5](10-backups-restore.md#105-checks-and-restore-test)) |
| Share definitions / ACLs | import `D:\CONFIG\partages.reg` · `icacls D:\ /restore D:\CONFIG\acl-partages.txt` |
| GLPI | reinstall packages, extract `glpi-files_*.tar.gz` at `/`, `gunzip -c glpi-db_*.sql.gz \| sudo mariadb glpi`, restart Apache (`glpicrypt.key` comes with `/etc/glpi`) |
| OPNsense | fresh install → **System → Configuration → Backups → Restore** → XML + password |
| Wazuh | certificates and passwords from `wazuh-install-files.tar` |
| A whole VM after a bad change | VMware snapshot → **Revenir à l'instantané** |
| The DC | Windows Server Backup bare-metal / system state recovery (one-DC lab: a snapshot rollback is also acceptable) |
| Ansible (AUTO01) | new AUTO01 (chapter 20.2–20.4), copy the [`ansible/`](../../ansible/README.md) folder, restore `~/.vault_pass` from the password manager, recreate the two `vault.yml` (chapter 20.6) |
| The CA | new server with the same name, AD CS role, then `certutil -restore` from `\\nas01\Sauvegardes\CA01` (key .p12 + database) and import `CertSvc-config.reg` ([chapter 14.13](14-pki-adcs.md#1413-back-up-the-ca)) |

## 16.5 GLPI ticket

Create (type, category, source, requester, urgency) → assign → follow-ups / tasks with duration → solution → approval or closure → knowledge-base article if the problem can come back.

## 16.6 Certificates

| Task | When / how |
|---|---|
| CRL validity | the full CRL is valid 1 week: start CA01 at least once a week (it republishes on its own), or run `certutil -crl` after a long shutdown |
| Domain controller certificate | renewed automatically by the auto-enrollment GPO |
| Web certificates (GLPI, OPNsense, Wazuh) | valid 1 year: new CSR on the device + `certreq` on CA01 about 6 weeks before expiry |
| Revoke a certificate | `certsrv.msc` → **Certificats délivrés** → right-click → **Révoquer**, then publish a new CRL |
| CA backup | after any change on the CA: `certutil -backup` + copy to the NAS ([chapter 14.13](14-pki-adcs.md#1413-back-up-the-ca)) |

## 16.7 Routine updates with Ansible

From AUTO01, in `~/ansible-lab` ([chapter 20](20-auto01-ansible.md)):

| Task | Command | When |
|---|---|---|
| Check that every server answers | `ansible linux -m ping` | before any run |
| Update every Linux server (Wazuh packages stay held) | `ansible-playbook update.yml` | weekly, or after a security advisory |
| Reboot one server that reports "needs a reboot" and wait for it | `ansible linux -b -m ansible.builtin.reboot -l <host>` | after the update, one server at a time |
| Upgrade the Linux Wazuh agents | set `wazuh_agent_version` in `wazuh-agents.yml`, then `ansible-playbook wazuh-agents.yml` | only **after** the manager (16.8) |
| Try a change without applying it | `ansible-playbook <playbook>.yml --check --diff` | before every new or modified playbook |
| Edit a secret | `EDITOR=nano ansible-vault edit group_vars/<group>/vault.yml` | after a sudo password change |
| Re-apply time and host firewall (corrects any manual drift) | `ansible-playbook chrony.yml` · `ansible-playbook ufw.yml` | after a rebuild, or monthly |
| Open a new port on a server | add a line to `host_vars/<host>.yml`, then `ansible-playbook ufw.yml -l <host> --check --diff`, then without `--check` | on request, one host at a time |

> 📝 **Note** — Reboot SIEM01 last and never during a Wazuh upgrade. Windows servers keep Windows Update; NAS01 is updated from the OMV interface.

## 16.8 Upgrade Wazuh central components

Patch upgrade (example: 4.14.9 → 4.14.11), all-in-one server. Order: **indexer → manager → Filebeat → dashboard → agents**. Take a snapshot of SIEM01 first (VM off).

> ⚠️ **Watch out** — `curl -u admin` asks for the **Wazuh web admin** password (password manager), not the Linux password of `nicolas`. Paste one command at a time: when several lines are pasted together, the next line is taken as the password and the answer is `Unauthorized`.

```bash
sudo -i
IDX=127.0.0.1
# 1. Unhold, enable the repository, back up the configuration
apt-mark unhold wazuh-manager wazuh-indexer wazuh-dashboard filebeat
sed -i "s/^#deb /deb /" /etc/apt/sources.list.d/wazuh.list && apt update
mkdir -p /root/backup-wazuh-4.14.9
cp -a /etc/wazuh-indexer /etc/wazuh-dashboard /etc/filebeat /var/ossec/etc /root/backup-wazuh-4.14.9/
# 2. Stop the writers, back up the security index, freeze shard allocation
systemctl stop filebeat wazuh-dashboard
/usr/share/wazuh-indexer/bin/indexer-security-init.sh --options "-backup /etc/wazuh-indexer/opensearch-security -icl -nhnv"
curl -k -u admin -X PUT "https://$IDX:9200/_cluster/settings" -H 'Content-Type: application/json' \
  -d '{"persistent":{"cluster.routing.allocation.enable":"primaries"}}'
curl -k -u admin -X POST "https://$IDX:9200/_flush"
# 3. Indexer (keep the local jvm.options: 2g heap)
systemctl stop wazuh-manager wazuh-indexer
apt-get install wazuh-indexer=4.14.11-1
systemctl daemon-reload && systemctl start wazuh-indexer
/usr/share/wazuh-indexer/bin/indexer-security-init.sh
curl -k -u admin -X PUT "https://$IDX:9200/_cluster/settings" -H 'Content-Type: application/json' \
  -d '{"persistent":{"cluster.routing.allocation.enable":"all"}}'
curl -k -u admin "https://$IDX:9200/_cluster/health?pretty"     # "status" : "green"
# 4. Manager
apt-get install wazuh-manager=4.14.11-1
# 5. Filebeat: module and template of the new version
curl -s https://packages.wazuh.com/4.x/filebeat/wazuh-filebeat-0.5.tar.gz | tar -xvz -C /usr/share/filebeat/module
curl -so /etc/filebeat/wazuh-template.json https://raw.githubusercontent.com/wazuh/wazuh/v4.14.11/extensions/elasticsearch/7.x/wazuh-template.json
chmod go+r /etc/filebeat/wazuh-template.json
systemctl start filebeat
filebeat setup --pipelines
filebeat setup --index-management -E output.logstash.enabled=false
filebeat test output                                            # talk to server... OK
# 6. Dashboard (keep the local opensearch_dashboards.yml: it points to the lab-dashboard certificate)
apt-get install wazuh-dashboard=4.14.11-1
systemctl restart wazuh-dashboard
# 7. Close again
sed -i "s/^deb /#deb /" /etc/apt/sources.list.d/wazuh.list && apt update
apt-mark hold wazuh-manager wazuh-indexer wazuh-dashboard filebeat
```

When `apt` asks about a modified configuration file (`jvm.options`, `opensearch_dashboards.yml`), keep the installed version (**N**).

Then the agents: Linux from AUTO01 with `ansible-playbook wazuh-agents.yml`; the others (Windows, NAS01) from the manager with `sudo /var/ossec/bin/agent_upgrade -l`, then `-a <id> <id> …` (IDs separated by spaces, agents active) — [chapter 20.11](20-auto01-ansible.md#2011-attack-surface-ci-and-agent-versions-v14).

> ✅ **Check** — **Server management → Settings → API Connections**: version v4.14.11, *Up to date*. Agents list: Linux agents at 4.14.11; older agents stay connected (agent ≤ manager is supported).

![Wazuh 4.14.11](../screenshots/wazuh-4.14.11.png)

---

← [Part 5 — Operations](15-acceptance-tests.md) · [Contents](README.md) · [17. Known problems and fixes](17-known-problems.md) →
