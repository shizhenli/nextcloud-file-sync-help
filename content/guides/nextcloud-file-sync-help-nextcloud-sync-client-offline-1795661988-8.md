---
title: "Nextcloud Sync Client Offline on Windows: Fix the Tray Icon That Stays Offline"
description: "Troubleshoot a Windows Nextcloud desktop client that stays offline even though the browser works. Check proxy, SSL, and account status, then verify the fix."
seo_title: "Nextcloud Sync Client Offline on Windows: Fix the Tray Icon That Stays Offline"
seo_description: "Troubleshoot a Windows Nextcloud desktop client that stays offline even though the browser works. Check proxy, SSL, and account status, then verify the fix."
keywords:
  - "nextcloud sync client offline"
date: 2026-12-01T11:01:09+08:00
publishDate: 2026-12-01T11:01:09+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You are running a self-hosted Nextcloud server, and the Windows desktop client tray icon stays offline even though the same server loads fine in your browser. This article walks through a controlled diagnosis for that exact symptom, so you can restore the expected outcome: the client stays offline on Windows only when the cause is confirmed.

## Check the client's own connection status

Right-click the tray icon and open Settings, then the account tab. Look at the status line. If it says offline, click the account and choose to reconnect. Watch for an immediate error message. A message about certificates or proxy settings points to a client-side trust issue, not a server outage.

## Verify proxy and SSL settings

Open the client's network settings. If your environment uses a proxy, confirm the address and port match what the browser uses. Next, test the server URL directly in the browser using the exact address configured in the client. If the browser loads it but the client does not, the client is likely rejecting the certificate. Check whether the server certificate chain is complete and whether the client is set to trust the system certificate store.

## Run a verification test

After correcting proxy or certificate settings, restart the client from the tray menu. Wait up to one minute. The icon should change from offline to a syncing state, and the account tab should show a connected status. If it remains offline, note the exact error text before changing anything else.

## Rollback and recovery

If a settings change makes things worse, revert the proxy or certificate option to its previous value and restart the client. Keep a note of the original configuration so you can restore it. Do not delete the local sync database unless support advises it, because that can trigger a full resync.

If the client still reports **nextcloud sync client offline** after these checks, gather the client log and

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

[Ask for help](/#consult) with the exact error text.
