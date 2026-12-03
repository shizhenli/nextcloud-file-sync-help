---
title: "Nextcloud Sync Stuck at 99 Percent: Resolve the 'Waiting for Sync' State on Windows"
description: "Troubleshoot a self-hosted Nextcloud Windows desktop client that stays at 'waiting for sync' with local files unsent. Step-by-step checks and verification."
seo_title: "Nextcloud Sync Stuck at 99 Percent: Fix 'Waiting for Sync' on Windows"
seo_description: "Troubleshoot a self-hosted Nextcloud Windows desktop client that stays at 'waiting for sync' with local files unsent. Step-by-step checks and verification."
keywords:
  - "nextcloud sync stuck at 99 percent"
date: 2026-11-21T14:43:13+08:00
lastmod: 2026-11-29T21:11:29+08:00
publishDate: 2026-11-21T14:43:13+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You are running a self-hosted Nextcloud server with the Windows desktop client, and the status remains at waiting for sync while local files sit unsent. Work from the log evidence rather than assuming the queue needs a lock release.

## Check the client's sync status and logs

Open the Nextcloud desktop client and click the status icon. If it shows waiting for sync, note the last activity timestamp and the last filename. Open the log (Settings > Logs or the debug archive) and search around that time for `423`, `507`, `locked`, `quota`, and repeated retry messages.

- **HTTP 423 / locked:** treat as a lock signal, not proof that a particular file is safe to unlock. Confirm which app or account owns the lock and whether the file is still in use.
- **HTTP 507 / insufficient storage:** check the account quota and the server data volume separately. The client log alone does not tell you which limit was reached.
- **No matching error, only repeated retries:** suspect connectivity, a paused engine, or a local journal problem; do not unlock a server file.

## Verify lock, storage, and quota separately

Do not use `Settings > Administration > File locking` as a generic unlock screen, and do not release a lock just because you recognize the filename. If a server-side lock is confirmed, use a method supported by your exact Nextcloud server version, installed apps, and account permissions; check the official file-locking documentation first. If you cannot verify the owner and scope, stop and collect the evidence instead of releasing it.

For 507 or quota symptoms, compare the account's used space and quota in the web UI with free space on the server data volume. Free space or raise the correct quota only through the administration path that applies to your setup. This separates a quota problem from a full disk or a locked file.

## Reset the client's sync state safely

Before making changes, back up the local sync folder and export the client log. In the client, remove the account and re-add it without deleting local files; this forces a fresh sync state. If the log shows a damaged local database or CSync error, close the client, locate the hidden `.sync_*.db` file in the **root of the affected sync folder** (not `%APPDATA%\Nextcloud`), and rename it to `.sync_*.db.old`; then restart the client. Keep the old file as the rollback point and do not delete local files.

## Verification test

Create an independent small file such as `sync-test.txt` inside the sync folder; leave the blocked original in place. Watch the client activity and the web interface for at least two minutes. Confirm the test file appears in the server web interface with the expected size, and confirm the outside copy of the original still exists for comparison; do not move or replace the original. If the upload fails, record the exact timestamp, filename, HTTP status (`423`, `507`, or other), the last log lines, client version, server version, account quota, and free space on both sides. Keep the backup copy until a full sync completes. For the complete 99% queue diagnosis, see [Nextcloud Sync Stuck at 99 Percent: What 'Waiting for Sync' Really Means on Windows](/guides/nextcloud-file-sync-help-nextcloud-sync-stuck-at-99-percent-1794666749-9/). Official references: [desktop troubleshooting](https://docs.nextcloud.com/server/latest/admin_manual/desktop/troubleshooting.html) and [file locking](https://docs.nextcloud.com/server/stable/admin_manual/configuration_files/files_locking_transactional.html).

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

[Ask for help](/#consult).
