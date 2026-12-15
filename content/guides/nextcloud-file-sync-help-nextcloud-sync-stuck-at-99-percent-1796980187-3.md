---
title: "Nextcloud Sync Stuck at 99 Percent: Resolve the Waiting for Sync State on Windows"
description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at 'waiting for sync' with unsent files. Step-by-step checks, verification, and recovery."
seo_title: "Fix Nextcloud Sync Stuck at 99 Percent on Windows"
seo_description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at 'waiting for sync' with unsent files. Step-by-step checks, verification, and recovery."
keywords:
  - "nextcloud sync stuck at 99 percent"
date: 2026-12-15T11:01:07+08:00
publishDate: 2026-12-15T11:01:07+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You're running a self-hosted Nextcloud server and the Windows desktop client has been sitting at 'waiting for sync' for a while, with local files still unsent.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

## Check the client's current activity
Open the desktop client window and look at the status line. If it says 'waiting for sync' without a progress bar, the client is not actively uploading. Click the three-dot menu and choose 'Open folder' to confirm the local folder path. Then check the server's web interface for the same folder: if the files are absent, the client has not sent them. If the client shows a paused state, resume it. If it shows an error icon, note the message before continuing.

## Inspect the sync log for the last file
In the client settings, open the log file location. Search for the most recent filename mentioned. If the log repeats the same file without a completion line, that file is blocking the queue. This is a common cause of a **nextcloud sync stuck at 99 percent** state. Move that file out of the sync folder temporarily, then let the client retry. If the log shows a permission or conflict error, resolve that specific file first.

## Verify the fix
Create a small test text file in the sync folder. Watch the client status: it should change from 'waiting for sync' to 'syncing' and then 'up to date' within a minute. Confirm the test file appears in the server web interface. If it does, the queue is clear.

## Rollback and recovery
If the client remains stuck after removing the blocking file, pause syncing, rename the local sync folder, and set up a fresh sync to a new empty folder. Do not delete the original folder until the new sync completes, so you can restore any unsent files manually.

If these steps do not restore normal syncing, [Ask for help](/#consult) with your log excerpt.
