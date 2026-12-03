---
title: "Shared Folder Absent from Windows Client: A Controlled Diagnosis"
description: "A shared folder is missing from your Nextcloud Windows client. Follow these checks to confirm whether the share is accepted, visible, and selected for sync."
seo_title: "Nextcloud Shared Folder Not Syncing on Windows: Fix Missing Folder"
seo_description: "A shared folder is missing from your Nextcloud Windows client. Follow these checks to confirm whether the share is accepted, visible, and selected for sync."
keywords:
  - "nextcloud shared folder not syncing"
date: 2026-12-03T09:01:13+08:00
publishDate: 2026-12-03T09:01:13+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You have a folder shared with you in Nextcloud, but it never appears in the Windows desktop client tree.

## Confirm the share is accepted on the server
Open the Nextcloud web interface as the receiving account and go to Files > Shares > Shared with you. If the folder is listed there, the share exists. If it is absent, the owner must re-share it. If it appears but you never accepted it, accept it now. Then right-click the client tray icon and choose Check for changes.

## Check the client's folder selection
In the desktop client, open Settings > Account > Folders. The shared folder should appear in the list. If it is unchecked, select it and confirm. If it is not listed at all, the client has not received the share metadata; quit the client fully from the tray, reopen it, and wait for the initial sync to finish.

## Verify permissions and server logs
Ask the owner to confirm your permissions include read access. On the server, check the Nextcloud log for share-related errors around the time the folder was created. A permission error there explains why the client never offers the folder.

## Verification test
Create a small test file inside the shared folder through the web interface. Watch the client's activity window for that filename. If it appears locally, sync is restored. If it does not, note the exact client status message before changing anything else.

## Rollback note
If you changed folder selections or re-accepted the share, you can revert by deselecting the folder in Settings > Account > Folders; no local data is deleted. If the folder still does not appear, this is a **nextcloud shared folder not syncing** case that needs log-level inspection.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

[Ask for help](/#consult) with the client log and the server share entry.
