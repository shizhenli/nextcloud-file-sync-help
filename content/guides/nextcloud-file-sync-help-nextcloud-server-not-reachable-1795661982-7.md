---
title: "Windows Client Can't Reach Nextcloud Server After Update: Fix It Now"
description: "Self-hosted Nextcloud Windows client can't reach the server after an update? Follow these steps to diagnose and restore sync without losing data."
seo_title: "Windows Client Can't Reach Nextcloud Server After Update: Fix It Now"
seo_description: "Self-hosted Nextcloud Windows client can't reach the server after an update? Follow these steps to diagnose and restore sync without losing data."
keywords:
  - "nextcloud server not reachable"
date: 2026-12-01T09:01:14+08:00
publishDate: 2026-12-01T09:01:14+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You updated your self-hosted Nextcloud server, and now the Windows desktop client shows the server is unreachable, even though the web interface still loads. This guide helps you diagnose and fix that specific issue.

## Check the Client's Connection Status

Open the Nextcloud desktop client and click the error message. Look at the status details. If it says "server not reachable" but the web interface works in your browser, the problem is likely the client's stored connection settings or a service that didn't restart properly after the update.

## Verify Server Services and Ports

On the server, confirm that the web server (Apache/Nginx) and PHP-FPM are running. Run `systemctl status apache2` (or `nginx`) and `systemctl status php*-fpm`. If either is inactive, start it and enable it. Also check that the port used by the client (usually 443) is open and not blocked by a firewall change from the update.

## Test the Client's Connection Manually

On the Windows machine, open Command Prompt and run `curl -I https://your-server/status.php`. A successful response returns HTTP 200 and a JSON body with "installed":true. If curl fails but the browser works, the client may be using a proxy or outdated certificate. Clear the client's cached credentials: go to Settings > Account > Remove Account, then re-add it. This forces a fresh connection.

## Rollback or Recovery Note

If the update introduced a breaking change (e.g., new PHP version or stricter TLS), consider rolling back to the previous server snapshot or backup. Always back up your database and config before retrying the update.

## Verification Test

After re-adding the account, the client should show a green checkmark and begin syncing. If it still reports **nextcloud server not reachable**, gather the client log (Settings > Logs) and server error logs for further analysis.

If these steps don't resolve the issue, [ask for help](/#consult) from our support team.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")
