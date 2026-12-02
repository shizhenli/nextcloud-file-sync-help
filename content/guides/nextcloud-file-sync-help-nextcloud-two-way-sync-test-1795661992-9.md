---
title: "Nextcloud Two-Way Sync Test: Why Conflict Files Appear and How to Verify Merge Behavior"
description: "Both sides edited the same file and Nextcloud created conflict copies instead of merging. Run a controlled two-way sync test to confirm behavior and recover the intended version."
seo_title: "Nextcloud Two-Way Sync Test: Fix Conflict Files Not Merging"
seo_description: "Both sides edited the same file and Nextcloud created conflict copies instead of merging. Run a controlled two-way sync test to confirm behavior and recover the intended version."
keywords:
  - "nextcloud two way sync test"
date: 2026-12-02T09:01:15+08:00
publishDate: 2026-12-02T09:01:15+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You edited a file on your Windows PC while a colleague edited the same file on the server, and now Nextcloud has dropped conflict copies beside the original instead of keeping the version you expected.

## Confirm what the client actually did

Open the sync folder and look for files ending in `conflicted copy`. If they exist, the client detected overlapping edits and preserved both versions rather than merging. Next, open the Activity view in the desktop client and check the timestamps: the conflict is created when the second side uploads after the first has already changed the file. If the timestamps are seconds apart, the edits genuinely overlapped. If they are hours apart, the client was offline or paused during the first edit, which still counts as a conflict.

## Run a controlled two-way sync test

Create a small test folder and a plain text file inside it. Let it sync fully. Edit the file on the server through the web interface and save. Wait for the client to show the green check. Then edit the same file locally and save. Watch the Activity view. A correct **nextcloud two way sync test** should produce a conflict copy only when both edits happen before either side syncs; if you edit locally after the server change has synced, the client should upload your version without a conflict. If it still conflicts, check that the folder is not shared with a second sync client or a group folder writing to the same path.

## Verify and recover

Compare the conflict copy with the original using a diff tool or by opening both. Copy the intended text into the main file, save, and let it sync. Then delete the conflict copy so it does not return. If you need to undo, restore the previous version from the server's Versions panel before deleting anything.

If conflicts keep appearing without overlapping edits,

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

[Ask for help](/#consult).
