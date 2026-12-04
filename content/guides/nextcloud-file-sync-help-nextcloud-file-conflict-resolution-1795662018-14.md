---
title: "Nextcloud File Conflict Resolution: When Two-Way Sync Creates Conflict Copies Instead of Merging"
description: "Resolve Nextcloud conflict files on Windows when both sides have edits. Check sync status, timestamps, and permissions, then verify with a test file and recover safely."
seo_title: "Nextcloud File Conflict Resolution: When Two-Way Sync Creates Conflict Copies Instead of Merging"
seo_description: "Resolve Nextcloud conflict files on Windows when both sides have edits. Check sync status, timestamps, and permissions, then verify with a test file and recover safely."
keywords:
  - "nextcloud file conflict resolution"
date: 2026-12-04T11:01:07+08:00
publishDate: 2026-12-04T11:01:07+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You are running a self-hosted Nextcloud with the Windows desktop client, and at the two-way sync step the client keeps creating conflict copies instead of merging your intended version.

## Confirm the conflict is real

Open the local sync folder and look for files ending in `conflicted copy`. In the Nextcloud client, open the activity log and note the exact time each conflict appeared. If the server and local file both show different modification times within the same sync cycle, the client is correctly refusing to guess. That is expected behavior, not a bug.

## Check the three usual causes

First, compare the local file's modified time with the server's version in the web interface. A clock skew of more than a few minutes between the Windows machine and the server forces conflict creation. Second, confirm the file is not open or locked by another program on Windows; a locked file cannot be merged. Third, check that your account has write permission on the parent folder on the server. Read-only or inherited restricted permissions cause the client to preserve both copies.

## Run a verification test

Create a small text file in a test folder, let it sync, then edit it on the server and separately on Windows within the same minute. Watch the client. If a conflict copy appears, the sync engine is behaving as designed; if it merges silently, your original file may have had a stale lock. Repeat once with the client paused, edit both sides, then resume. This isolates timing from permissions.

## Recover and roll back

Before deleting any conflict copy, rename it with a `.bak` suffix and keep it for 24 hours. Restore the version you intend to keep from the server's version history, then let the client resync. For a controlled **nextcloud file conflict resolution**, document which side wins before resuming sync.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

If conflicts persist after these checks, [ask for help](/#consult).
