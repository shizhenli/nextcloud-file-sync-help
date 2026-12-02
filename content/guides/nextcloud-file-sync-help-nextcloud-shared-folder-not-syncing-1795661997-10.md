---
title: "Nextcloud Shared Folder Not Syncing: Clear the 'Waiting for Sync' Stall on Windows"
description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at 'waiting for sync' when a shared folder's local files won't upload. Step-by-step checks and a verification test."
seo_title: "Fix Nextcloud Shared Folder Not Syncing: Windows Client Stuck Waiting"
seo_description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at 'waiting for sync' when a shared folder's local files won't upload. Step-by-step checks and a verification test."
keywords:
  - "nextcloud shared folder not syncing"
date: 2026-12-02T11:01:04+08:00
publishDate: 2026-12-02T11:01:04+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You're on a self-hosted Nextcloud server with the Windows desktop client, and a shared folder sits at 'waiting for sync' while your local files never leave the machine.

## Check the shared folder's sync status and permissions

Open the client, select the shared folder, and look at the status line. If it says 'waiting for sync' with no progress, the client is not receiving a sync instruction. Right-click the folder and choose 'Open folder in browser' to confirm the server sees it. On the server, open the folder's sharing settings and verify your account has edit or upload permission, not read-only. A shared folder with read-only access will never upload local changes, and the client may stall silently.

## Confirm the folder is not excluded or paused

In the client settings, check the 'General' tab for 'Pause sync' and turn it off if active. Then open the folder's sync settings and confirm it is not listed under excluded folders. Also check that the local path is not inside another synced folder, which can cause the client to wait indefinitely.

## Verification test

Create a small text file inside the shared folder on your PC. Watch the client status for two minutes. If it changes to 'syncing' and then 'up to date', the stall is cleared. If it stays at 'waiting for sync', the server-side share permissions or the client's sync database need attention.

## Rollback and recovery

Before changing share permissions on the server, note the current settings. If a permission change makes things worse, restore the previous values. If the client database is suspect, remove the folder from sync and re-add it; local files remain on disk.

If the stall persists, this **nextcloud shared folder not syncing** issue may need server logs reviewed.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

[Ask for help](/#consult) with your client log and server share settings.
