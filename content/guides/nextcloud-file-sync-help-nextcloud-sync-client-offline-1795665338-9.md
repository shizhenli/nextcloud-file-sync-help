---
title: "Nextcloud Sync Client Offline on Windows: A Step-by-Step Fix"
description: "Troubleshoot a Windows Nextcloud desktop client that stays offline despite a working network connection. Follow these checks to restore sync."
seo_title: "Fix Nextcloud Sync Client Offline on Windows | Nextcloud File Sync Help"
seo_description: "Troubleshoot a Windows Nextcloud desktop client that stays offline despite a working network connection. Follow these checks to restore sync."
keywords:
  - "nextcloud sync client offline"
date: 2026-12-13T11:01:07+08:00
publishDate: 2026-12-13T11:01:07+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You're running a self-hosted Nextcloud and the Windows desktop client shows an offline tray icon, even though the browser connects fine.

## Check the Client's Connection Status

Right-click the tray icon and choose Settings. On the Account tab, look at the status line. If it says offline, click the three-dot menu and select Check connection. A green check means the client can reach the server; a red X means it cannot. If red, verify the server URL in the account settings matches exactly what you use in the browser, including https:// and any port. A mismatch is a common cause of a persistent offline state.

## Verify Proxy and Firewall Settings

Open the client's Network settings. If your network uses a proxy, confirm the proxy address and port are correct. If no proxy is required, ensure the client is set to No proxy. Then check Windows Firewall: allow the Nextcloud client through for both private and public networks. After any change, restart the client from the tray menu.

## Run a Verification Test

Create a small test file in your local sync folder. Watch the tray icon: it should change from offline to syncing within a few seconds, and the file should appear in the browser. If the icon stays offline, the client is still not reaching the server.

## Rollback and Recovery

If a recent client update caused the issue, uninstall the current version and reinstall the previous stable release from the Nextcloud download archive. Your local sync folder and account settings are preserved during reinstall.

If the **nextcloud sync client offline** state persists after these checks, the problem may require server-side log inspection.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

[Ask for help](/#consult) for a guided diagnosis.
