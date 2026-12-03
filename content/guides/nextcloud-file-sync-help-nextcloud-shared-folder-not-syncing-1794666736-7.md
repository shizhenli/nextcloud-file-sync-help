---
title: "Nextcloud Shared Folder Not Syncing: Diagnose a Stuck 'Waiting for Sync' Status"
description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at 'waiting for sync' when a shared folder's local files remain unsent. Step-by-step checks and a verification test."
seo_title: "Fix Nextcloud Shared Folder Not Syncing on Windows"
seo_description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at 'waiting for sync' when a shared folder's local files remain unsent. Step-by-step checks and a verification test."
keywords:
  - "nextcloud shared folder not syncing"
date: 2026-11-24T11:01:02+08:00
lastmod: 2026-11-29T20:59:59+08:00
publishDate: 2026-11-24T11:01:02+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You are running a self-hosted Nextcloud server with the Windows desktop client, and a shared folder remains stuck at 'waiting for sync' while your local files stay unsent.

## Check the client's sync status and logs

Open the desktop client and click the shared folder. If the status still reads 'waiting for sync' after a minute, open the client's log (Settings > General > Logs) and look for repeated entries about the shared folder. A stream of waiting or polling messages without an upload attempt does not by itself prove the share is read-only; use the web-side test below to separate permissions, locks, storage, and quota.

## Distinguish web permission, lock, storage, and quota

Log into Nextcloud as the share recipient and try to create a small file in the shared folder through the web interface. Capture the actual error or HTTP status instead of treating every failure as read-only or locked.

- **403 / permission denied:** the share may lack create/edit permission, the recipient's group may have changed, or the share may be read-only. Ask the owner to verify the share permissions and group membership.
- **423 / locked:** a file or folder lock is blocking the write. Do not unlock it just because you recognize the name; identify the owning client/account and whether the file is still in use.
- **507 / insufficient storage or quota:** the account quota or server data volume is full. Check the account quota and server free space separately, then free space or raise the applicable quota.

The web test confirms only that the **web account** can write to that folder with its current share permissions. It does not prove the desktop client can reach the server, read its local journal, or upload the local file.

## Desktop-client test

Create a small, independent file in the same shared folder **on your PC** and watch the client activity for two minutes. Confirm it appears in the web interface and that the client returns to up to date. This test confirms the desktop client can read the local folder, connect to the server, and upload a new item. If the web test succeeds but this desktop test fails, focus on the client connection, local file locks, or sync journal rather than the share permissions.

## Rollback and recovery

Before removing and re-adding the share, copy any unsent local files to a separate folder outside the sync root. If the rescan does not resolve the stall, restore those copies and pause sync to avoid data loss. For the broader client queue diagnosis, see [Nextcloud Client Stuck on Waiting for Sync: Clear the Stalled File Queue](/guides/nextcloud-file-sync-help-nextcloud-not-syncing-1795661921-1/). For guided diagnosis, [ask for help](/#consult).

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")
