---
title: "Nextcloud Client Stuck on 'Waiting for Sync': Clear the Stalled File Queue"
description: "Self-hosted Nextcloud with Windows desktop client stuck at 'waiting for sync' and local files unsent? Follow these targeted checks to clear the stalled queue and verify sync resumes."
seo_title: "Nextcloud Not Syncing: Fix a Stuck 'Waiting for Sync' Queue"
seo_description: "Self-hosted Nextcloud with Windows desktop client stuck at 'waiting for sync' and local files unsent? Follow these targeted checks to clear the stalled queue and verify sync resumes."
keywords:
  - "nextcloud not syncing"
date: 2026-11-29T09:00:59+08:00
publishDate: 2026-11-29T09:00:59+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You are running a self-hosted Nextcloud with the Windows desktop client, and it stays at waiting for sync while local files remain unsent.

## Check the client's sync activity and queue

Open the Nextcloud desktop client and click the activity icon. Look at the sync status line. If it says waiting for sync with no active transfers, the client is not processing the queue. Next, open the server's web interface and confirm the target folder exists and is writable. A missing or read-only folder can leave the client waiting indefinitely. Also check the client's log for repeated connection errors or permission denials; those entries tell you whether the block is network, authentication, or filesystem related.

## Isolate the stalled item

In the client, open the sync queue details. If a single file or folder is listed as pending, move that item out of the sync folder temporarily. This removes the blocking entry without deleting data. Then pause and resume sync from the client menu. If the status changes from waiting to actively syncing, the removed item was the cause. If it stays at waiting, continue to the verification test.

## Verification test

Create a small new text file inside the sync folder. Watch the client status for two minutes. If the file uploads and the status returns to up to date, sync is working. If the client remains at waiting for sync, the problem is broader than one file, and this is the point to treat it as a persistent **nextcloud not syncing** issue rather than a temporary stall.

## Rollback and recovery

If you moved files out of the sync folder, move them back only after sync is confirmed working. If the client still stalls, disconnect the account in the desktop client, then reconnect it; this rebuilds the local sync database without touching server data. Keep a copy of any moved files until the client shows up to date. ## Related focused guides

- [Folder-specific sync stall](/guides/nextcloud-file-sync-help-nextcloud-folder-not-syncing-windows-1794666773-13/)
- [Shared-folder permissions and locks](/guides/nextcloud-file-sync-help-nextcloud-shared-folder-not-syncing-1794666736-7/)
- [99 percent/final-file stall](/guides/nextcloud-file-sync-help-nextcloud-sync-stuck-at-99-percent-1794666749-9/)

For further diagnosis,

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

[Ask for help](/#consult).
