---
title: "Desktop Client Can't Reach Server After Update: A Focused Fix"
description: "Self-hosted Nextcloud desktop client can't reach the server after an update while the web interface still loads. Follow these focused checks to restore sync."
seo_title: "Nextcloud Server Not Reachable After Update: Desktop Client Fix"
seo_description: "Self-hosted Nextcloud desktop client can't reach the server after an update while the web interface still loads. Follow these focused checks to restore sync."
keywords:
  - "nextcloud server not reachable after update"
date: 2026-12-17T11:01:10+08:00
publishDate: 2026-12-17T11:01:10+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You updated your self-hosted Nextcloud server, and now the Windows desktop client reports the server is unreachable even though the web interface still loads in your browser.

## Check the Client's Server Address

Open the desktop client settings and confirm the server address. After an update, a reverse proxy or port change can break the old URL. Test the exact address the client uses in your browser. If the web interface loads at `https://cloud.example.com` but the client points to an IP or old port, correct the address and retry. If the browser also fails at that address, the issue is server-side, not the client.

## Verify TLS and Certificate Trust

An update may replace the TLS certificate. In the client, check for a certificate warning. Open the server URL in your browser and inspect the certificate. If it is expired, self-signed, or issued for a different hostname, the client will refuse the connection. Reinstall the updated certificate or fix the hostname mismatch, then restart the client.

## Confirm the Sync Endpoint Responds

Visit `https://your-server/status.php` in your browser. A healthy server returns JSON with `installed` set to true. If this page errors or times out, the web server or PHP service did not restart correctly after the update. Restart the web server and PHP-FPM, then reload the page.

## Verification Test

In the desktop client, remove and re-add the account using the corrected address. A successful connection shows the folder list and resumes sync. If it still fails, the client log will show the exact HTTP or TLS error.

## Rollback Note

If the update introduced the failure, restore your pre-update server snapshot or backup before further changes. Keep the client configuration unchanged until the server responds at `/status.php`.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

If these checks do not resolve the **nextcloud server not reachable after update**, [Ask for help](/#consult) with your client log and `/status.php` output.
