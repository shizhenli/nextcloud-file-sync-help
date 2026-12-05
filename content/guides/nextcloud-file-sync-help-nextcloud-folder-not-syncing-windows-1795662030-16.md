---
title: "Nextcloud Folder Not Syncing on Windows: Fix the 'Waiting for Sync' Stall"
description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at 'waiting for sync' with local files unsent. Follow checks, a verification test, and recovery steps."
seo_title: "Nextcloud Folder Not Syncing on Windows: Fix the 'Waiting for Sync' Stall"
seo_description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at 'waiting for sync' with local files unsent. Follow checks, a verification test, and recovery steps."
keywords:
  - "nextcloud folder not syncing windows"
date: 2026-12-05T11:01:07+08:00
publishDate: 2026-12-05T11:01:07+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You're running a self-hosted Nextcloud with the Windows desktop client, and the status sits at 'waiting for sync' while local files remain unsent. Let's walk through a controlled check.

## Check the client's sync status and logs

Open the Nextcloud client and look at the activity list. If it shows 'waiting for sync' with no progress, note whether any file is listed as pending. Then open the client's log file (Settings > Logs) and search for recent errors such as 'connection refused', 'timeout', or 'permission denied'. If you see repeated connection errors, the client cannot reach your server; if you see permission errors, the local folder or server share is blocking access. A clean log with only 'waiting' entries suggests the sync engine is idle, not failing.

## Verify server reachability and folder permissions

In a browser on the same PC, open your Nextcloud URL and log in. If the web interface loads, the server is reachable. Next, right-click the local sync folder, choose Properties > Security, and confirm your Windows user has read and write permissions. On the server, check that the target folder is not read-only and that your account has upload rights. If the client log shows a specific file stuck, move that file out of the folder temporarily.

## Run a verification test

Create a small text file inside the sync folder. Watch the client status for two minutes. If it changes to 'syncing' and then 'up to date', the path is clear. If it stays at 'waiting for sync', restart the client from the tray icon and repeat. This isolates whether the stall is persistent.

## Rollback and recovery

If a recent client update caused the stall, reinstall the previous client version from your package archive. Before making changes, back up the local sync folder. If the issue persists after these checks, this **nextcloud folder not syncing windows** behavior may need deeper review;

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

[Ask for help](/#consult) with your logs attached.
