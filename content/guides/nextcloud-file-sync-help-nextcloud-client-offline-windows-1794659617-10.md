---
title: "Nextcloud Client Offline on Windows: Isolate the Cause in 20 Minutes"
description: "Diagnose why the Nextcloud desktop client shows offline on Windows, read the right logs, and repair or roll back the sync state without losing local files."
seo_title: "Nextcloud Client Offline on Windows: Triage, Logs, Safe Repair"
seo_description: "Diagnose why the Nextcloud desktop client shows offline on Windows, read the right logs, and repair or roll back the sync state without losing local files."
keywords:
  - "nextcloud client offline windows"
date: "2026-11-17T10:00:55+08:00"
publishDate: "2026-11-17T10:00:55+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

When the Nextcloud desktop client on Windows shows **nextcloud client offline** in the tray, the usual cause is not a broken server. In most cases the client has lost its local connection state: a stale network binding, a paused sync folder, a proxy or TLS change, or a credential the client can no longer use. The fix is to prove which of those is true before you touch the sync database.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Tray icon grey or "Offline", no error dialog | Client paused or network state stale after sleep/VPN change | Right-click tray icon, confirm sync is not paused; toggle network adapter |
| Offline only on one network (office vs. home) | Proxy, captive portal, or DNS on that network | `curl -I https://your-server/status.php` from the same machine |
| Offline after a server upgrade | Server unreachable or TLS certificate changed | Browser check of the server URL, then client log for HTTP 5xx or TLS errors |
| Offline with "credentials rejected" or repeated login prompt | Expired app password or token revoked | Account settings in the client, then server-side app password list |
| Offline while other apps have internet | Windows proxy, firewall rule, or client binary blocked | Windows Defender Firewall outbound rules for `nextcloud.exe` |
| Offline and folder shows "Waiting for sync" | Local queue stuck, not a connectivity fault | Client log tail and `.sync_*.db` journal state |

## Confirm the fault is client-side, not server-side

Work from the outside in. Open a browser on the same Windows machine and load `https://your-server/status.php`. A healthy instance returns JSON with `"installed":true` and `"maintenance":false`. If that fails, stop here and treat it as a server or network problem rather than a client problem.

Then test from the command line, which bypasses browser proxy settings and cached DNS:

```powershell
# 1. DNS and TLS reachability
curl.exe -I https://your-server/status.php

# 2. Check the client's own log location
$log = "$env:APPDATA\Nextcloud\nextcloud.log"
Get-Content $log -Tail 80

# 3. Confirm the sync folder and database exist
Get-ChildItem "$env:APPDATA\Nextcloud" -Filter "*.db"
Get-ChildItem "$env:LOCALAPPDATA\Nextcloud" -ErrorAction SilentlyContinue
```

The client log lives at `%APPDATA%\Nextcloud\nextcloud.log` on current Windows builds. Older installs used `%LOCALAPPDATA%\Nextcloud\nextcloud.log`; check both. Read the last 80 lines and look for the first error, not the last one. A TLS handshake failure, a `401`, or a `Connection refused` near the top of the sequence tells you more than a cascade of retries below it.

If the log shows repeated connection attempts with no HTTP status, the client never reached the server. If it shows `401` or `403`, the problem is credentials or permissions. If it shows `5xx`, the server is the fault. If it shows nothing at all after the last successful sync, the client may be paused or the sync folder may be disabled.

## Reproduce the offline state deliberately

A controlled reproduction separates a transient glitch from a persistent fault. Disconnect the network adapter, wait for the tray icon to go offline, reconnect, and watch whether it recovers within two minutes. If it recovers, the client is fine and the original offline state was a stale network binding. If it stays offline after reconnect, the client's connection state is stuck and needs a reset.

Next, check the sync folder state. Open the client settings, go to the account tab, and confirm the folder is not set to "Paused" and that no folder is marked as unavailable. A paused folder shows offline in the tray even when the network is healthy. This is the most common false alarm and the cheapest to rule out.

For a deeper look at the local queue, see [Nextcloud Client Waiting for Sync: Check the Local Queue Before You Restart](/guides/nextcloud-file-sync-help-nextcloud-client-waiting-for-sync-1794659593-5/). If the folder is stuck rather than offline, [Nextcloud Folder Not Syncing on Windows: Resolve a Stuck 'Waiting for Sync' State](/guides/nextcloud-file-sync-help-nextcloud-folder-not-syncing-windows-1794659609-8/) covers the queue repair in detail.

## Safe repair sequence

Repair in ascending order of risk. Stop after each step and re-check the tray icon.

1. **Resume sync.** Right-click the tray icon and confirm "Pause sync" is not checked. If it is, click it to resume.
2. **Restart the client process.** Close the client from the tray, then end any remaining `nextcloud.exe` process in Task Manager. Relaunch from the Start menu.
3. **Reset the network binding.** Disable and re-enable the active network adapter, or reconnect the VPN. This clears stale socket state without touching sync data.
4. **Re-authenticate.** In client settings, remove the account and add it again using the same server URL. This issues a fresh token and clears a revoked credential. Do not delete the local sync folder.
5. **Clear the proxy override.** If the client has a manual proxy configured and the network no longer uses it, switch to "No proxy" or "Use system proxy" and restart.

Do not delete `.sync_*.db` files as a first step. They hold the sync journal; removing them forces a full rescan and can produce conflict files if local and remote states have diverged. If you must reset the journal, back it up first.

## Verification pass condition

The repair is complete when all of these are true at the same time:

- The tray icon shows a green check or the sync status, not "Offline".
- The client log shows a successful `PROPFIND` or sync cycle after the last error.
- A test file created in the local sync folder appears on the server within two minutes.
- A test file created on the server appears locally within two minutes.

If the icon recovers but files do not move, the fault is in the queue, not the connection. Treat it as a sync-stuck case and follow the queue guide rather than repeating the network steps.

## Backup and rollback

Before any repair that touches client state, copy the client configuration and sync database:

```powershell
$stamp = Get-Date -Format "yyyyMMdd-HHmmss"
$backup = "$env:USERPROFILE\NextcloudBackup-$stamp"
New-Item -ItemType Directory -Path $backup | Out-Null
Copy-Item "$env:APPDATA\Nextcloud\*" -Destination $backup -Recurse -Force
Write-Output "Backup written to $backup"
```

To roll back, close the client, restore the backed-up files into `%APPDATA%\Nextcloud`, and relaunch. If a re-authentication step caused the problem, removing the account and re-adding it with the original credentials restores the prior state. Keep the backup until a full two-way sync has completed without errors.

If the environment includes a proxy, VPN, or managed firewall that you do not control, the client-side steps may not be enough. The [diagnostic kit](/diagnostic-kit/) covers the log collection and network capture needed for those cases. For a structured review of a persistent fault, you can [book a consultation](/#consult).

## FAQ

### Why does the Nextcloud client show offline when the browser works?

The browser and the client use different network paths. The browser may use a system proxy or cached session that the client does not. Test with `curl.exe -I https://your-server/status.php` from the same machine; if that fails while the browser works, the client is hitting a proxy, DNS, or firewall rule the browser bypasses.

### Does reinstalling the Nextcloud client fix the offline state?

Rarely, and it is the wrong first move. Reinstalling replaces the binary but leaves `%APPDATA%\Nextcloud` intact, so a stale credential or stuck journal survives. Fix the connection state first; reinstall only if the binary itself is corrupt or blocked by security software.

### Can I delete the sync database to force the client back online?

You can, but back it up first. Deleting `.sync_*.db` forces a full rescan and can create conflict files if local and remote copies differ. Use it as a last resort after the resume, restart, and re-authentication steps have failed.

### Why does the client go offline after every sleep or VPN disconnect?

The client holds a socket to the server and does not always rebind when the network changes. Disabling and re-enabling the adapter, or restarting the client process, clears the stale binding. If it happens on every wake, check for a proxy or VPN client that resets routes on resume.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

For the full sequence from first check to final verification, see [Nextcloud Sync Client Offline on Windows: A Step-by-Step Diagnosis](/guides/nextcloud-file-sync-help-nextcloud-sync-client-offline-1794652128-7/). If you have already tried a reset and the client still drops offline, [Nextcloud Desktop Client Offline on Windows: A Controlled Reset to Restore Sync](/guides/nextcloud-file-sync-help-nextcloud-desktop-client-reset-1794659637-15/) walks through the controlled reset in order.
