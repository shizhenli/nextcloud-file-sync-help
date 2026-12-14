---
title: "Nextcloud Two-Way Sync Test: Why Conflict Files Appear Instead of Merging"
description: "Both sides edited a file and Nextcloud created conflict copies instead of merging. Run a controlled two-way sync test, interpret the results, and recover safely."
seo_title: "Nextcloud Two-Way Sync Test: Why Conflict Files Appear Instead of Merging"
seo_description: "Both sides edited a file and Nextcloud created conflict copies instead of merging. Run a controlled two-way sync test, interpret the results, and recover safely."
keywords:
  - "nextcloud two way sync test"
date: 2026-12-14T09:01:18+08:00
publishDate: 2026-12-14T09:01:18+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You edited a file on your Windows PC and another user edited the same file on the server, and now the desktop client has produced conflict copies instead of the single merged version you expected.

## Check the conflict state before changing anything
Open the local sync folder and look for files ending in `conflicted copy`. In the Nextcloud desktop client, open the activity window and confirm the conflict entry lists both the local and server paths. If the server file timestamp is newer than your local edit, the client is correctly protecting both versions; it will not merge automatically. Do not delete either copy yet.

## Run a controlled **nextcloud two way sync test**
Create a small test folder inside the sync root. Add `test.txt` with the word `base` and let it sync fully. Edit it on the server to `server edit` and save. Then, before the client polls, edit the same local file to `local edit` and save. Watch the activity window. Expected result: the client uploads the local change and downloads a conflict copy of the server version. If instead it silently overwrites one side, your client version or server conflict policy is misconfigured.

## Interpret and recover
If the test produces a conflict copy as expected, the behavior is normal. Choose the intended version, copy its content over the other file, and delete the conflict copy. If you need the original back, restore it from the server's file versions before making further edits.

If the test overwrites without a conflict copy, stop editing shared files and

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

[Ask for help](/#consult) with your client version and activity log.
