---
title: "Nextcloud Sync Stuck at 99 Percent: What 'Waiting for Sync' Really Means on Windows"
description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at 'waiting for sync' with unsent local files. Step-by-step checks, verification, and recovery."
seo_title: "Nextcloud Sync Stuck at 99 Percent? Fix 'Waiting for Sync' on Windows"
seo_description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at 'waiting for sync' with unsent local files. Step-by-step checks, verification, and recovery."
keywords:
  - "nextcloud sync stuck at 99 percent"
date: 2026-11-25T08:01:01+08:00
lastmod: 2026-11-29T21:11:29+08:00
publishDate: 2026-11-25T08:01:01+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

## Check the client and server state

You're running a self-hosted Nextcloud server and the Windows desktop client sits at 'waiting for sync' while local files remain unsent. First open the client's activity window and note the exact status line, file count, and last file name. If the status stays at waiting for more than two minutes with no change, treat it as a stall rather than normal queuing.

Check the server connection from the same PC: open the Nextcloud web interface, confirm the account is connected, and check the target folder is present. A timeout or certificate warning points to the server or network, not the local file.

## Protect the original before diagnosis

Do not remove the stuck original file from a sync folder that is actively syncing. First copy it to a backup location **outside the sync root** and confirm the copy opens. Record its name, size, path, and the time it stopped moving. Leave the original in place; the outside copy is only for comparison and recovery, not for replacing or isolating the live file.

## Locate the blocking item from activity and logs

Open the client's activity list and log (Settings > General > Logs or the debug archive). Look for the last repeated filename and for HTTP status codes such as 423 (locked) or 507 (insufficient storage). Do not delete or unlock a file merely because its name looks familiar; use the log evidence to decide whether the issue is a local lock, a server-side lock, storage, quota, or a network retry.

## Verify with a separate small test file

Create a new, independent small file such as `sync-test.txt` in the sync root; do not use the blocked original as the test. Watch the client activity and the web interface for at least two minutes. Confirm the test file appears in the server web interface with the expected size. If it uploads, the queue is moving; leave the original where it is and keep the outside backup for comparison. If it does not, record the exact log timestamp and status code before changing anything else.

## If the stall returns

Leave the original in place; do not restore it from the outside copy. If the stall returns, keep the backup for comparison, export the client log/debug archive, and record the last filename, HTTP status, client version, and server quota/storage state. Then use the broader [client queue diagnosis](/guides/nextcloud-file-sync-help-nextcloud-not-syncing-1795661921-1/) or the [folder-specific guide](/guides/nextcloud-file-sync-help-nextcloud-folder-not-syncing-windows-1794666773-13/) before attempting another reset.

## Related guides

- [Nextcloud Client Stuck on Waiting for Sync: Clear the Stalled File Queue](/guides/nextcloud-file-sync-help-nextcloud-not-syncing-1795661921-1/)
- [Nextcloud Folder Not Syncing on Windows: Fix the Stuck 'Waiting for Sync' Status](/guides/nextcloud-file-sync-help-nextcloud-folder-not-syncing-windows-1794666773-13/)

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

[Ask for help](/#consult).
