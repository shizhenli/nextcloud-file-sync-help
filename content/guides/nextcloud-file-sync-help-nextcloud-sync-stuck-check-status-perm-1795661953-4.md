---
title: "Waiting for Sync Won't Clear? Check Status, Permissions, and Conflicts"
description: "Self-hosted Nextcloud Windows client stuck at 'waiting for sync' with local files unsent? Follow these checks on status, permissions, and conflicts to diagnose and recover."
seo_title: "Waiting for Sync Won't Clear? Check Status, Permissions, and Conflicts"
seo_description: "Self-hosted Nextcloud Windows client stuck at 'waiting for sync' with local files unsent? Follow these checks on status, permissions, and conflicts to diagnose and recover."
keywords:
  - "Nextcloud Sync Stuck: Check Status, Permissions, and Conflicts"
date: 2026-11-30T09:01:09+08:00
publishDate: 2026-11-30T09:01:09+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

Your Windows desktop client has been sitting at "waiting for sync" for a while, and the files you just saved locally still haven't left your machine.

## Check the client status first

Open the Nextcloud client window and read the status line. If it says "waiting for sync" with no activity, click the three-dot menu and choose to view the sync log. Look for the last completed action. If the log stops at a folder name or a permission error, that folder is the blocker. A healthy client shows recent timestamps; a stuck one repeats the same line.

## Verify permissions on the server

On the server, confirm your user has write access to the target folder. In the Nextcloud web interface, open the folder and check that the share or group permission includes create and update. If the folder is shared with you as read-only, the client will wait indefinitely. Ask the owner to grant edit rights, then in the client pause and resume sync.

## Look for conflict files

In the local sync folder, search for files ending in "conflicted copy." A conflict can hold the queue. Rename or remove the duplicate after comparing contents, then let the client retry.

## Verification test

Create a small test file in the sync root. If it uploads within a minute and the status returns to "up to date," the queue is clear. If it stays at waiting for sync, note the folder shown in the log and repeat the permission check there.

## Rollback note

Before deleting any conflict file, copy it to a safe folder outside the sync tree. If a removal causes data loss, restore that copy and re-add it.

For a controlled diagnosis of your setup, [ask for help](/#consult). This is the practical path for **Nextcloud Sync Stuck: Check Status, Permissions, and Conflicts**.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")
