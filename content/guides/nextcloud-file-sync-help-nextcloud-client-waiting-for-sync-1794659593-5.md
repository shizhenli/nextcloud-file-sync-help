---
title: "Nextcloud Client Waiting for Sync: Check the Local Queue Before You Restart"
description: "Troubleshoot a Windows Nextcloud desktop client stuck at waiting for sync by checking the local queue, server reachability, and file locks, then verify with a test file."
seo_title: "Nextcloud Waiting for Sync: Check the Local Queue First"
seo_description: "Troubleshoot a Windows Nextcloud desktop client stuck at waiting for sync by checking the local queue, server reachability, and file locks, then verify with a test file."
keywords:
  - "nextcloud client waiting for sync"
date: 2026-11-16T10:00:53+08:00
publishDate: 2026-11-16T10:00:53+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

## Troubleshooting

Your Windows Nextcloud desktop client has been sitting at waiting for sync for several minutes, and files you saved locally are still not appearing on the server. Before you restart anything, confirm whether the client is genuinely idle or simply blocked by one local item. Open the client window and look at the activity list. If it shows a single file with a clock icon and no progress, the queue is waiting on that item, not on the server. Right-click the tray icon and choose to open the main window, then select the activity tab to see the exact filename. If the list is empty but the status still reads waiting, the client may be paused; check the pause toggle in the settings menu and resume if needed. Next, confirm the server is reachable by opening your Nextcloud URL in a browser on the same machine. A login page means the connection is fine; a timeout means the client cannot proceed until the network or server recovers. If the queue names a file, leave the original in place. Copy it to a backup outside the sync folder and keep that copy while you diagnose; do not move, rename, or delete the original. A file locked by another program, such as an open spreadsheet, can still hold the queue even when the copy exists. This is the common cause of a **nextcloud client waiting for sync** state that never clears. To verify, create an independent small file named `sync-test.txt` in the sync folder, wait thirty seconds, and check whether that test file appears in the web interface. If it does, sync is working; keep the backup copy until a full sync completes. If the queue still stalls, note the original filename and error text before changing settings; do not restore or replace the original from the backup. For a guided review, [ask for help](/#consult).

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")
