---
title: "Nextcloud Client Offline on Windows: Diagnose the Tray Icon"
description: "Troubleshoot a Windows Nextcloud desktop client that stays offline while the browser works. Check proxy, TLS, and connection settings, then verify sync and recover safely."
seo_title: "Fix Nextcloud Client Offline on Windows (Tray Icon Stays Offline)"
seo_description: "Troubleshoot a Windows Nextcloud desktop client that stays offline while the browser works. Check proxy, TLS, and connection settings, then verify sync and recover safely."
keywords:
  - "nextcloud client offline windows"
date: 2026-12-06T11:01:08+08:00
publishDate: 2026-12-06T11:01:08+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You're on a self-hosted Nextcloud, the browser opens your server fine, but the Windows tray icon stays offline and you want a controlled diagnosis before changing anything.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

## Check the client's own connection status

Right-click the tray icon and open Settings, then the General tab. Look at the account status line. If it says offline or disconnected, click the account and choose the option to reconnect. Watch for an immediate error message: a TLS or certificate warning points to a trust problem, while a timeout points to a network path problem. Note the exact wording before dismissing it.

## Compare browser and client network paths

Open the server URL in your browser and confirm it loads over the same scheme you configured in the client (https, not http). In Windows Settings, open Network & Internet, then Proxy, and check whether a proxy is enabled. If the browser uses a system proxy but the client is set to direct connection, the client can fail while the browser succeeds. In the client's Settings, open the Network tab and match the proxy mode to what the browser uses, or set it to no proxy if none is required. Also confirm the server certificate is trusted by Windows: an untrusted certificate makes the client stay offline even when the browser shows a warning you clicked through.

## Verification test

After saving changes, quit the client completely from the tray menu and start it again. The status should change from offline to connected within a minute, and a small test file placed in your sync folder should appear on the server. If the icon remains offline, this is a **nextcloud client offline windows** condition that needs log review rather than more toggling.

## Rollback and recovery

If a proxy or certificate change makes things worse, revert to the previous Network settings and restart the client. Do not delete your local sync folder; it holds unsynced changes. If the status still will not change, [ask for help](/#consult) with the exact error text and client logs.
