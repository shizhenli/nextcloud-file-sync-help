---
title: "Nextcloud Shared Folder Not Syncing: Fix a Client Stuck at 'Waiting for Sync'"
description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at 'waiting for sync' when a shared folder's local files remain unsent, with checks, a verification test, and recovery steps."
seo_title: "Nextcloud Shared Folder Not Syncing: Fix 'Waiting for Sync'"
seo_description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at 'waiting for sync' when a shared folder's local files remain unsent, with checks, a verification test, and recovery steps."
keywords:
  - "nextcloud shared folder not syncing"
date: 2026-12-14T11:01:07+08:00
publishDate: 2026-12-14T11:01:07+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You're running a self-hosted Nextcloud server with the Windows desktop client, and a shared folder shows 'waiting for sync' while local files in it remain unsent.

## Check the client's sync status and activity

Open the desktop client window and look at the shared folder's status line. If it reads 'waiting for sync' with no progress, click the folder and open the activity log. A healthy client shows queued uploads moving to 'syncing' within seconds. If the log shows no entries at all, the client is idle rather than blocked. If it repeats a permission or conflict error, note the exact message before continuing.

## Confirm server-side sharing and permissions

In the Nextcloud web interface, open the shared folder and check that your account has write permission. A share marked read-only will leave local changes queued indefinitely. Also confirm the folder still exists on the server; a deleted or renamed parent share causes silent stalls. If permissions look wrong, ask the share owner to adjust them, then pause and resume sync from the client tray menu.

## Verify with a small test file

Create a tiny text file inside the shared folder locally. Watch the activity log for two minutes. If it uploads, the queue is healthy and the original stall was transient. If it stays queued, the problem is specific to that share, not the whole client.

## Rollback and recovery

Before changing anything further, copy the unsent local files to a safe location outside the sync folder. If you must reset, remove the folder from sync in the client, keep the local copy, then re-add it. This avoids data loss if the queue clears unexpectedly.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

If the folder still sits at 'waiting for sync', this is a known **nextcloud shared folder not syncing** pattern that often needs server-log review. [Ask for help](/#consult) with your client log and the share's permission details.
