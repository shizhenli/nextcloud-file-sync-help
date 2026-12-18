---
title: "Nextcloud Client Offline on Windows: A Step-by-Step Diagnosis"
description: "Troubleshoot a Nextcloud desktop client that stays offline on Windows even though the browser works. Follow these checks to restore sync."
seo_title: "Nextcloud Client Offline on Windows: Fix Tray Icon Offline"
seo_description: "Troubleshoot a Nextcloud desktop client that stays offline on Windows even though the browser works. Follow these checks to restore sync."
keywords:
  - "nextcloud client offline windows"
date: 2026-12-18T09:01:17+08:00
publishDate: 2026-12-18T09:01:17+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You're using a self-hosted Nextcloud server, and the Windows desktop client tray icon remains offline even though the browser can reach the server fine. This guide walks you through a controlled diagnosis to get the client back online.

## Check the Client's Connection Status

Right-click the tray icon and select Settings. Under the General tab, look at the account status. If it says "Offline" or shows a red icon, the client cannot reach the server. Click the status to see the error message. A common message is "Connection refused" or "SSL handshake failed." Note the exact wording; it tells you whether the issue is network, certificate, or authentication.

## Verify Server URL and Certificate

In Settings, go to the account and confirm the server address is correct (e.g., https://cloud.example.com). If you use a self-signed certificate, the client may reject it. Check the Log tab for certificate errors. To test, open the server URL in Internet Explorer (not Edge) on the same machine; if IE shows a certificate warning, the client will likely fail too. Import the certificate into Windows Trusted Root if needed.

## Test with a Direct Connection

Temporarily disable any VPN or proxy, then restart the client. If the status turns green, the proxy or VPN was blocking the client. Re-enable them one at a time and configure exceptions for the Nextcloud client. Also, check Windows Firewall: ensure nextcloud.exe is allowed for both private and public networks.

## Verification Test

After making changes, right-click the tray icon and choose Quit, then relaunch the client. Wait 30 seconds. The tray icon should turn green and show "Up to date." Create a small test file in your sync folder; it should upload within a minute.

## Rollback Note

If a recent client update caused the issue, uninstall the client, download the previous stable version from the Nextcloud website, and reinstall. Your sync data remains intact.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

If the client still shows **nextcloud client offline windows** after these steps, [Ask for help](/#consult) for a deeper review of logs and server configuration.
