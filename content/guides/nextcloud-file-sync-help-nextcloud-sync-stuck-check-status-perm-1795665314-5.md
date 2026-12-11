---
title: "Windows Client Waiting for Sync: Diagnose Status, Permissions, and Conflicts"
description: "Self-hosted Nextcloud on Windows stuck at 'waiting for sync'? Follow these checks for status, permissions, and conflicts to restore syncing."
seo_title: "Nextcloud Sync Stuck: Check Status, Permissions, and Conflicts"
seo_description: "Self-hosted Nextcloud on Windows stuck at 'waiting for sync'? Follow these checks for status, permissions, and conflicts to restore syncing."
keywords:
  - "Nextcloud Sync Stuck: Check Status, Permissions, and Conflicts"
date: 2026-12-11T11:01:07+08:00
publishDate: 2026-12-11T11:01:07+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

Your Windows desktop client shows 'waiting for sync' while local files remain unsent, and you want to restore normal syncing.

## Check the client status

Open the Nextcloud client window and look at the status line. If it says 'waiting for sync' but no activity indicator moves, the client is paused or blocked. Click the three-dot menu and confirm 'Pause sync' is not active. Then open the activity log; if the last entry is older than a few minutes, the sync engine is stalled. Restart the client from the tray icon and watch whether the status changes to 'syncing'. If it returns to 'waiting for sync' immediately, continue below.

## Verify permissions on the server

On the server, check that your user has write access to the target folder. In the Nextcloud web interface, open the folder and look for the sharing icon; if it shows read-only, the client cannot upload. On Windows, right-click the local sync folder, choose Properties, and confirm your user has full control. A folder owned by another Windows account will block uploads even when the server allows them.

## Look for conflict files

In the local sync folder, search for files ending in 'conflicted copy'. These appear when the same file changed in two places. The client may wait while it tries to resolve them. Move conflict files to a separate folder outside sync, then let the client settle. This is the core of **Nextcloud Sync Stuck: Check Status, Permissions, and Conflicts**.

## Verification test

Create a small text file in the sync folder. Watch the client status for two minutes. If it changes to 'syncing' and the file appears on the server, syncing is restored. If not, note the exact status message.

## Rollback note

Before changing permissions, record the original settings. If sync worsens, restore them and restart the client.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

If the client still waits, [ask for help](/#consult) with your activity log.
