---
title: "Nextcloud Server Not Reachable After Update: A Step-by-Step Diagnosis"
description: "Fix Nextcloud desktop client showing server not reachable after an update while web interface still loads. Step-by-step checks for self-hosted Windows setups."
seo_title: "Nextcloud Server Not Reachable After Update: Fix Desktop Client"
seo_description: "Fix Nextcloud desktop client showing server not reachable after an update while web interface still loads. Step-by-step checks for self-hosted Windows setups."
keywords:
  - "nextcloud server not reachable"
date: 2026-12-13T09:01:17+08:00
publishDate: 2026-12-13T09:01:17+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You updated your self-hosted Nextcloud server, and now the Windows desktop client reports the server is unreachable, even though the web interface still loads in your browser.

## Check the Client's Connection Status

Open the Nextcloud desktop client and click the account icon. If it shows a red status or "server not reachable," the client cannot complete its handshake. First, confirm the server URL in the client settings matches exactly what you use in the browser, including https:// and any port. A trailing slash or http instead of https can cause this after an update changes redirects.

## Test Network and Certificate Trust

On the Windows machine, open Command Prompt and run: curl -I https://your-server-address. A successful response returns HTTP 200 or 302. If you see SSL certificate errors, the update may have renewed the certificate, and the client does not trust it. Import the new certificate into Windows Trusted Root or reinstall the client. If curl times out, check that the server's firewall still allows port 443 and that the Nextcloud service is running.

## Verify with a Direct Sync Test

Create a small text file in your local Nextcloud folder. Watch the client status. If it stays "server not reachable," the issue is client-side trust or URL. If it syncs, the problem was temporary during the update. To confirm, restart the client and check the log for connection errors.

## Rollback and Recovery

If the update introduced a breaking change, restore your server from the pre-update backup. Then reapply the update after checking the release notes for client compatibility. This is a **nextcloud server not reachable** scenario that often resolves with a certificate refresh or URL correction.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

If these steps do not restore sync, [ask for help](/#consult) with your client log and server version.
