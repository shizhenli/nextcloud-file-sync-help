---
title: "Nextcloud Client Stuck on 'Waiting for Sync': Clear the Stalled File Queue"
description: "Self-hosted Nextcloud with Windows desktop client stuck at 'waiting for sync' and local files unsent? Follow these targeted checks to clear the stalled queue and verify sync resumes."
seo_title: "Nextcloud Not Syncing: Fix a Stuck 'Waiting for Sync' Queue"
seo_description: "Self-hosted Nextcloud with Windows desktop client stuck at 'waiting for sync' and local files unsent? Follow these targeted checks to clear the stalled queue and verify sync resumes."
keywords:
  - "nextcloud not syncing"
date: 2026-11-29T09:00:59+08:00
lastmod: 2026-11-29T21:11:29+08:00
publishDate: 2026-11-29T09:00:59+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You are running a self-hosted Nextcloud with the Windows desktop client, and it stays at waiting for sync while local files remain unsent.

## Check the client's sync activity and queue

Open the Nextcloud desktop client and click the activity icon. Look at the sync status line. If it says waiting for sync with no active transfers, the client is not processing the queue. Next, open the server's web interface and confirm the target folder exists and is writable. A missing or read-only folder can leave the client waiting indefinitely. Also check the client's log for repeated connection errors or permission denials; those entries tell you whether the block is network, authentication, or filesystem related.

## Back up a copy without touching the original

Leave the original file in place. Copy the suspected file to a backup outside the sync root and confirm the copy is readable. Use the activity list and log to identify the exact pending item; do not pause and move, isolate, or replace the original. Keep the backup for comparison and recovery until a full sync and the test below finish. If the queue moves after you inspect the log, use the independent test to confirm that sync is healthy.

## Verification test

Create a small, independent new file such as `sync-test.txt` inside the sync folder; do not use the blocked original as the test. Watch the client status for two minutes. If the test file uploads and the status returns to up to date, sync is working. If the client remains at waiting for sync, the problem is broader than one file, and this is the point to treat it as a persistent **nextcloud not syncing** issue rather than a temporary stall.

## Rollback and recovery

If the client still stalls, disconnect the account in the desktop client, then reconnect it; this rebuilds the local sync database without touching server data. Keep the outside backup copy until the client shows up to date, but leave the original in the sync folder throughout.

## Related focused guides

- [Folder-specific sync stall](/guides/nextcloud-file-sync-help-nextcloud-folder-not-syncing-windows-1794666773-13/)
- [Shared-folder permissions and locks](/guides/nextcloud-file-sync-help-nextcloud-shared-folder-not-syncing-1794666736-7/)
- [99 percent/final-file stall](/guides/nextcloud-file-sync-help-nextcloud-sync-stuck-at-99-percent-1794666749-9/)

For further diagnosis, include the exact status line, the last pending filename, and the latest client log entry in your request.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

[Ask for help](/#consult).
