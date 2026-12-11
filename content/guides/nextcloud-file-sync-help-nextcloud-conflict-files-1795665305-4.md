---
title: "Nextcloud Conflict Files: Why Both Sides Keep Winning and How to Regain a Predictable Two-Way Sync"
description: "Troubleshoot repeated nextcloud conflict files on a self-hosted Windows desktop client: check clocks, file locks, and sync state, then verify a clean two-way sync and recover safely."
seo_title: "Nextcloud Conflict Files: Diagnose Repeated Conflict Copies on Windows"
seo_description: "Troubleshoot repeated nextcloud conflict files on a self-hosted Windows desktop client: check clocks, file locks, and sync state, then verify a clean two-way sync and recover safely."
keywords:
  - "nextcloud conflict files"
date: 2026-12-11T09:01:18+08:00
publishDate: 2026-12-11T09:01:18+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You edited a file on your Windows PC while a colleague changed the same file on the server, and instead of one merged version you now see conflict copies piling up. This usually means the client cannot decide which side is newer, so it preserves both edits as **nextcloud conflict files** rather than overwriting data.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

## Check the basics first

Open the Nextcloud desktop client and confirm the account status is green, not paused or erroring. Right-click the tray icon, choose Settings, and note the sync folder path. Then compare the Windows clock with the server time: run `w32tm /query /status` in Command Prompt and check the offset. A difference over a few minutes makes timestamps unreliable, so the client treats both versions as simultaneous edits. Also confirm the file is not open in another program that holds a lock, and that the folder is not inside a second sync tool such as OneDrive.

## Interpret the result

If the clock offset is large, correct it with `w32tm /resync` and restart the client. If the status shows an error for that file, open the activity list and read the exact message; permission or lock errors must be cleared before conflict handling behaves normally. If neither applies, pause sync, move the conflict copies to a separate folder for safekeeping, keep the version you intend to win, and resume sync.

## Verification test

Create a small text file in the sync folder, let it upload fully, edit it once on the server, then edit it once locally after the server change has synced down. A single merged file should appear with no new conflict copy.

## Recovery note

Before deleting anything, copy conflict files to a backup folder outside the sync tree, since they contain the losing edits. If the pattern returns, [ask for help](/#consult) with the client log and file timestamps.
