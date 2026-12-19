---
title: "Nextcloud Server Not Reachable: Diagnose the Server Side After an Update"
description: "Trace a Nextcloud server not reachable error after an update: triage signals, PHP and web server logs, safe repair, and a rollback path."
seo_title: "Nextcloud Server Not Reachable After Update: Server-Side Diagnosis"
seo_description: "Trace a Nextcloud server not reachable error after an update: triage signals, PHP and web server logs, safe repair, and a rollback path."
keywords:
  - "nextcloud server not reachable"
date: "2026-11-15T18:40:26+08:00"
publishDate: "2026-11-15T18:40:26+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

A **nextcloud server not reachable** error after an update usually means the web tier is up but the application cannot answer: PHP fatal errors, a failed database migration, or a reverse proxy pointing at a dead upstream. The client is only reporting what the server returned, so the first job is to confirm whether the failure is at the network layer, the web server, or the Nextcloud application itself.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

## Quick triage: match the signal to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Browser shows 502 or 504, client says server not reachable | Reverse proxy cannot reach PHP-FPM or Apache | `systemctl status php*-fpm` and proxy error log |
| Browser shows 500 with a blank page | PHP fatal error or missing extension after upgrade | Nextcloud `nextcloud.log` and PHP error log |
| Browser shows maintenance mode page | Upgrade did not finish or `maintenance` flag left set | `occ status` and `config/config.php` |
| Connection refused on port 443 | Web server not running or firewall rule changed | `ss -lntp` and `ufw status` |
| Login page loads, then "Internal Server Error" | Database migration incomplete or schema mismatch | `occ upgrade` output and database log |
| Client reports unreachable but browser works | Client trust, certificate, or proxy setting on the workstation | Client log and `curl -I` from that machine |

## Confirm the failure layer before changing anything

Work from the outside in. Run these checks on the server itself first, then repeat the HTTP check from a client machine.

```bash
# 1. Is the web tier listening?
ss -lntp | grep -E ':(80|443)\b'

# 2. Does the app answer locally, bypassing the proxy?
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1/status.php

# 3. Does it answer through the public hostname?
curl -sS -I https://cloud.example.com/status.php

# 4. What does Nextcloud itself think?
sudo -u www-data php /var/www/nextcloud/occ status
```

A healthy `/status.php` returns JSON with `"installed":true` and `"maintenance":false`. If step 2 returns 200 but step 3 returns 502, the problem is the reverse proxy or TLS terminator, not Nextcloud. If step 2 fails, the application or PHP-FPM is the fault domain.

### Read the logs in the right order

Start with the Nextcloud application log, then the PHP error log, then the web server log. The first error in time is usually the real one; later entries are consequences.

```bash
# Nextcloud application log (path depends on your install)
tail -n 100 /var/www/nextcloud/data/nextcloud.log | jq -r '.time + " " + .level + " " + .message' 2>/dev/null || tail -n 100 /var/www/nextcloud/data/nextcloud.log

# PHP-FPM and PHP errors
journalctl -u php8.2-fpm --since '2 hours ago' --no-pager | tail -n 80
tail -n 80 /var/log/php8.2-fpm.log

# Web server and proxy
journalctl -u nginx --since '2 hours ago' --no-pager | tail -n 80
tail -n 80 /var/log/nginx/error.log
```

Typical post-update entries worth acting on: `Class "OC\..." not found` (incomplete file copy or opcache serving stale bytecode), `SQLSTATE` errors (migration did not complete), and `Failed to open stream` (permissions or a missing app directory).

### Check maintenance mode and the upgrade state

If the upgrade was interrupted, Nextcloud stays in maintenance mode and every request returns the maintenance page or a 503. Check the flag directly:

```bash
sudo -u www-data php /var/www/nextcloud/occ maintenance:mode --off
sudo -u www-data php /var/www/nextcloud/occ upgrade
```

Run `occ upgrade` only after confirming the code version matches the database version. If `occ` itself fails to boot, the code tree is inconsistent and you should restore rather than force it.

## Safe repair sequence

Repair in the least invasive order. Stop after each step and re-test `/status.php`.

1. **Restart the PHP and web services.** A stale opcache after an upgrade is common. `systemctl restart php8.2-fpm nginx` clears it.
2. **Fix ownership and permissions.** The web user must own the code and data directories. `chown -R www-data:www-data /var/www/nextcloud` and keep `config/config.php` at mode 640.
3. **Complete the upgrade.** Run `occ upgrade` as the web user, then `occ maintenance:mode --off`.
4. **Clear caches.** `occ maintenance:repair` and, if needed, remove stale files under `data/updater-*` only after a backup.
5. **Verify the reverse proxy upstream.** Confirm the proxy config points at the port PHP-FPM or Apache actually listens on, and that `trusted_proxies` in `config/config.php` includes the proxy address.

### Verification pass condition

Treat the repair as complete only when all of these hold:

- `curl -sS http://127.0.0.1/status.php` returns HTTP 200 with `"maintenance":false`.
- `curl -sS -I https://cloud.example.com/status.php` returns HTTP 200 from an external machine.
- `occ status` reports `installed: true` and the expected version.
- A browser login succeeds and the Files app lists content.
- The desktop client reconnects and shows a green status without a manual restart.

If the client still reports unreachable while the browser works, move to the workstation checks in [Nextcloud Server Not Reachable After Update: Client-Side Checks for Windows](/guides/nextcloud-file-sync-help-nextcloud-server-not-reachable-after-u-1794659613-9/).

### Backup and rollback

Before any repair that touches the database or code tree, take a consistent backup:

```bash
# Database dump (adjust for your engine)
mysqldump --single-transaction -u root -p nextcloud > /root/nextcloud-db-$(date +%F).sql

# Code and config snapshot
tar -czf /root/nextcloud-code-$(date +%F).tar.gz /var/www/nextcloud/config /var/www/nextcloud/apps
```

Rollback means restoring the code tree to the previous release, restoring the database dump, then running `occ maintenance:mode --off`. Do not mix a new code tree with an old database; the schema mismatch will produce the same unreachable error you started with. Keep the previous release archive on disk until the verification pass condition is met.

## When the failure is only on one workstation

If the server answers correctly from other machines, the problem is local. Check the client log, the system proxy, and the certificate chain on that host. A controlled reset of the client profile resolves most of these cases; see [Nextcloud Desktop Client Offline on Windows: A Controlled Reset to Restore Sync](/guides/nextcloud-file-sync-help-nextcloud-desktop-client-reset-1794659637-15/). If the client connects but items stall afterward, the queue and permission checks in [Nextcloud Sync Stuck: Check Status, Permissions, and Conflicts](/guides/nextcloud-file-sync-help/) are the next stop.

For environments with load balancers, clustered databases, or multiple PHP nodes, the layer-by-layer checks above are necessary but rarely sufficient. The [diagnostic kit](/diagnostic-kit/) covers the multi-node case, and you can [request a consultation](/#consult) if you need a second pair of eyes on a production instance.

## FAQ

### Why does the client say the server is not reachable when the browser works?

The client uses its own network stack and trust store. A missing intermediate certificate, a system proxy the browser bypasses, or a firewall rule scoped to the client's subnet will block the client while the browser succeeds. Test with `curl -I` from the affected workstation to confirm.

### Can I skip `occ upgrade` and just clear maintenance mode?

No. Clearing maintenance mode without completing the migration leaves the database schema behind the code, which produces 500 errors on most pages. Run `occ upgrade` first; if it fails, restore from backup.

### How do I know whether the reverse proxy or Nextcloud is at fault?

Request `/status.php` directly against the local web port. A 200 locally with a 502 through the proxy isolates the fault to the proxy layer. A failure on both points at PHP-FPM or the application.

### Is it safe to restart services during business hours?

A PHP-FPM or web server restart drops in-flight requests for a few seconds. Schedule it in a low-traffic window if possible, and confirm no upgrade or background job is running with `occ status` before restarting.
