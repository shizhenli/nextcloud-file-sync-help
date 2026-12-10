---
title: "Nextcloud Sync Stuck on Windows: Clear the 'Waiting for Sync' Queue"
description: "A practical, step-by-step guide to diagnose and resolve a Nextcloud desktop client stuck at 'waiting for sync' on Windows, including checks, verification, and recovery."
seo_title: "Nextcloud Sync Stuck on Windows: Clear the 'Waiting for Sync' Queue"
seo_description: "A practical, step-by-step guide to diagnose and resolve a Nextcloud desktop client stuck at 'waiting for sync' on Windows, including checks, verification, and recovery."
keywords:
  - "nextcloud sync stuck"
date: 2026-12-10T11:00:47+08:00
publishDate: 2026-12-10T11:00:47+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You're running a self-hosted Nextcloud and the Windows desktop client sits at 'waiting for sync' while local files remain unsent. This article walks through a controlled diagnosis to restore normal syncing.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

## Check the Client Status and Logs

Open the Nextcloud client window and click the status indicator. If it shows 'waiting for sync' with no progress, the client is likely blocked by a pending operation or a connection issue. Next, open the log file (Settings > Logs) and look for recent errors. A repeated 'connection refused' or 'timeout' points to a network or server problem; a 'file locked' or 'permission denied' message points to a local conflict.

## Verify Server Reachability and Credentials

In a browser on the same machine, open your Nextcloud URL. If the page loads, the server is reachable. Then check the client's account settings: ensure the server address is correct and the password or app token is valid. An expired token often leaves the client waiting without a clear error. Re-enter credentials if needed.

## Inspect the Sync Folder for Conflicts

A single conflicted or locked file can stall the entire queue. In the sync folder, look for files ending in '.conflict' or with a lock icon. Move any conflict files out of the folder temporarily. Also, ensure no file is open in another program that might lock it.

## Verification Test

Create a small test file in the sync folder. Watch the client status: it should change from 'waiting for sync' to 'syncing' and then 'up to date' within a minute. If it does, the queue is clear. If not, restart the client and repeat the log check.

## Rollback and Recovery

If changes were made to credentials or folder settings, note them before reverting. To recover from a stalled state, pause syncing, close the client, rename the sync database folder (typically in %APPDATA%\Nextcloud), and restart. The client will rebuild its index; this may take time but preserves local files. For persistent **nextcloud sync stuck** issues, [ask for help](/#consult).
