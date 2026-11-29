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

## Isolate a stalled item without losing the original

Do not move or remove the original file from a sync folder that is still actively syncing. First copy the suspected file to a backup outside the sync root and confirm the copy is readable. Then use the activity list and log to identify the exact pending item; pause sync before any move. Keep the outside backup until a full sync and verification finish. If the queue moves after the item is isolated, the item was the blocker; if it does not, continue with the test below.

## Verification test

Create a small, independent new file such as `sync-test.txt` inside the sync folder; do not use the blocked original as the test. Watch the client status for two minutes. If the test file uploads and the status returns to up to date, sync is working. If the client remains at waiting for sync, the problem is broader than one file, and this is the point to treat it as a persistent **nextcloud not syncing** issue rather than a temporary stall.

## Rollback and recovery

If you moved a copy out of the sync folder, restore it only after sync is confirmed working. If the client still stalls, disconnect the account in the desktop client, then reconnect it; this rebuilds the local sync database without touching server data. Keep a copy of any moved files until the client shows up to date.

## Related focused guides

- [Folder-specific sync stall](/guides/nextcloud-file-sync-help-nextcloud-folder-not-syncing-windows-1794666773-13/)
- [Shared-folder permissions and locks](/guides/nextcloud-file-sync-help-nextcloud-shared-folder-not-syncing-1794666736-7/)
- [99 percent/final-file stall](/guides/nextcloud-file-sync-help-nextcloud-sync-stuck-at-99-percent-1794666749-9/)

For further diagnosis, include the exact status line, the last pending filename, and the latest client log entry in your request.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

[Ask for help](/#consult).
