---
title: "Nextcloud Sync Stuck at 99 Percent on Windows: Diagnose the Waiting for Sync Step"
description: "Practical steps to diagnose a Nextcloud Windows desktop client stuck at 99 percent, showing 'waiting for sync' while local files remain unsent."
seo_title: "Nextcloud Sync Stuck at 99 Percent on Windows: Diagnose the Waiting for Sync Step"
seo_description: "Practical steps to diagnose a Nextcloud Windows desktop client stuck at 99 percent, showing 'waiting for sync' while local files remain unsent."
keywords:
  - "nextcloud sync stuck at 99 percent"
date: 2026-12-03T11:01:11+08:00
publishDate: 2026-12-03T11:01:11+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You are running a self-hosted Nextcloud server with the Windows desktop client, and the status stays at waiting for sync while local files remain unsent, often after the progress bar reaches 99 percent.

## Check the Client Status and Log

Open the Nextcloud client window. If it says waiting for sync, click the three-dot menu and choose View recent activity. Look for a file that is repeatedly retried. Then open the client log from the same menu. Search for the last file name mentioned. If the log shows a checksum or chunk error for one file, that file is blocking the queue. If the log shows repeated connection timeouts, the issue is network or server reachability, not the file.

## Check the Server Side

Log in to your Nextcloud web interface as an administrator. Go to Settings > Logging and filter for the same file name. If you see a 423 Locked or 507 Insufficient Storage entry, the server is refusing the final chunk. Free space or release the lock, then restart the client.

## Verification Test

Create a small test file in the same local folder and watch the client. If the test file uploads while the original remains stuck, the original file is corrupt or too large for the current chunk settings. If nothing uploads, the client is not reaching the server. In that case, a **nextcloud sync stuck at 99 percent** state usually clears after you pause and resume sync from the client menu.

## Rollback and Recovery

Before deleting anything, copy the stuck file to a backup folder outside the sync tree. If the client remains stuck after a restart, remove the file from the sync folder, let the queue clear, then copy it back in smaller parts. If these checks do not resolve it, [ask for help](/#consult) with the log excerpt.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")
