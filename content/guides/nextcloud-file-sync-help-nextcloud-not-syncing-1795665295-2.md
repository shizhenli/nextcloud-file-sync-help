---
title: "Windows Client Stuck on 'Waiting for Sync'? Clear the Upload Backlog"
description: "Self-hosted Nextcloud with Windows desktop client stuck at 'waiting for sync'? Follow these technician steps to diagnose and restore syncing."
seo_title: "Nextcloud Not Syncing: Fix Windows Client Stuck on Waiting for Sync"
seo_description: "Self-hosted Nextcloud with Windows desktop client stuck at 'waiting for sync'? Follow these technician steps to diagnose and restore syncing."
keywords:
  - "nextcloud not syncing"
date: 2026-12-10T09:00:34+08:00
publishDate: 2026-12-10T09:00:34+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You are running a self-hosted Nextcloud server and the Windows desktop client remains at 'waiting for sync' while local files sit unsent. This is a common **nextcloud not syncing** symptom, and it usually points to a stalled upload queue rather than a server outage. Here is how to diagnose it without guessing.

## Check the client's sync status and queue

Open the Nextcloud desktop client from the system tray and click the status icon. If it says 'waiting for sync', look at the activity list. A single file with a red error icon or a paused sync will block the entire queue. Note the filename and the error message. If the queue is empty but the status persists, the client may be waiting on a server response.

## Verify server reachability and permissions

On the server, confirm the Nextcloud service is running and the data directory has free space. On the Windows machine, open a browser and log in to your Nextcloud URL. If the web interface loads, the server is reachable. Next, check that your user account has write permission to the target folder. A read-only share will cause the client to wait indefinitely.

## Test with a small file

Create a new text file on your desktop and place it in a synced folder. Watch the client activity. If the file uploads within a minute, the queue was temporarily blocked. If it stays pending, restart the client and retry. This isolates whether the issue is file-specific or client-wide.

## Rollback and recovery

If a recent client update caused the stall, reinstall the previous stable version from the Nextcloud download archive. Before doing so, back up your local sync folder to avoid data loss. After reinstalling, re-add your account and let the client rescan.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

If these steps do not resolve the waiting state, [ask for help](/#consult) with your client logs and server error output.
