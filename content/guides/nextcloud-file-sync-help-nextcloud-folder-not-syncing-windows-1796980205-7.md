---
title: "Nextcloud Folder Not Syncing on Windows: When the Client Stays at 'Waiting for Sync'"
description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at 'waiting for sync' with local files unsent. Check sync status, permissions, and run a verification test."
seo_title: "Fix Nextcloud Folder Not Syncing Windows: Stuck at Waiting for Sync"
seo_description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at 'waiting for sync' with local files unsent. Check sync status, permissions, and run a verification test."
keywords:
  - "nextcloud folder not syncing windows"
date: 2026-12-17T09:01:19+08:00
publishDate: 2026-12-17T09:01:19+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You are running a self-hosted Nextcloud server with the Windows desktop client, and the client stays at 'waiting for sync' while local files remain unsent.

## Check the sync status and recent activity

Open the Nextcloud desktop client and click the activity icon. Look at the status line: if it says 'waiting for sync' with no progress, note whether any file is listed as 'syncing' or 'error'. A true wait state usually means the client is idle, not blocked. Next, open the server's web interface and confirm the target folder exists and is writable by your user. If the folder is missing or read-only, the client cannot proceed.

## Inspect local permissions and file locks

Right-click the local sync folder, choose Properties, and verify your Windows account has full control. Then check for files open in another program (e.g., Word or Excel) that may hold a lock. Close them and watch the client for 30 seconds. If the status changes to 'syncing', a lock was the cause.

## Run a verification test

Create a small new text file inside the local sync folder. Watch the client activity window. If the file appears on the server within one minute, sync is working and the earlier wait was transient. If it does not, the client is not processing the queue.

## Rollback and recovery

If you changed permissions or closed files and sync still stalls, pause sync, then resume it from the client menu. This resets the queue without deleting data. Do not remove the local folder unless you have a backup.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

If the **nextcloud folder not syncing windows** issue persists after these checks, gather the client log and [Ask for help](/#consult) for a controlled diagnosis.
