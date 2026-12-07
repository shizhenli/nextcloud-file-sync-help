---
title: "Nextcloud Two-Way Sync Not Working: Resolve Conflict Files Before Diagnosis"
description: "Troubleshoot Nextcloud two-way sync creating conflict files instead of merging. Step-by-step checks for Windows desktop client, verification test, and recovery."
seo_title: "Nextcloud Two-Way Sync Not Working: Fix Conflict Files"
seo_description: "Troubleshoot Nextcloud two-way sync creating conflict files instead of merging. Step-by-step checks for Windows desktop client, verification test, and recovery."
keywords:
  - "nextcloud two way sync not working"
date: 2026-12-07T09:01:19+08:00
publishDate: 2026-12-07T09:01:19+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You edited a file on your PC and on the Nextcloud web interface, and now the desktop client keeps creating conflict copies instead of merging your intended version—leaving two-way sync effectively broken.

## Check the client's conflict handling setting

Open the Nextcloud desktop client, go to Settings > General, and confirm the conflict resolution option. If it is set to always create conflict files, the client will never merge. Change it to the default that asks or auto-resolves where possible. Then right-click the sync folder and choose Force sync now. Interpretation: if new edits stop producing conflict copies, the setting was the cause. If conflicts persist, continue.

## Verify file timestamps and server clock

Compare the modified time of the local file with the server's version in the web interface. A mismatch larger than a few minutes means the client cannot determine the newer edit. On Windows, run w32tm /resync in an elevated command prompt to correct the system clock. On the server, confirm NTP is active. Interpretation: aligned timestamps should let the client pick one version instead of duplicating.

## Run a controlled verification test

Create a small text file in the sync folder, let it upload, then edit it once locally and once on the server within the same minute. Watch the client status. Expected result: one merged file with no conflict copy. If a conflict file still appears, the underlying issue is **nextcloud two way sync not working** at the conflict-detection layer, often due to file locking or a stale sync database.

## Rollback and recovery

Before deleting any conflict file, copy it to a backup folder outside the sync tree. If the wrong version was kept, restore from the Nextcloud web interface's version history or from your backup, then re-enable sync. For persistent cases, reset the client's sync database from Settings > Advanced, but back up local files first.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

If these checks do not restore normal merging, [ask for help](/#consult) with your client logs and a sample conflict filename.
