---
title: "Conflict Copies Instead of Merging: Diagnose a Stuck Two-Way Sync on Windows"
description: "Fix a Windows Nextcloud client stuck at conflict creation when both sides have edits. Check sync status, permissions, and conflict files, then verify with a controlled test."
seo_title: "Conflict Copies Instead of Merging: Diagnose a Stuck Two-Way Sync on Windows"
seo_description: "Fix a Windows Nextcloud client stuck at conflict creation when both sides have edits. Check sync status, permissions, and conflict files, then verify with a controlled test."
keywords:
  - "Nextcloud Sync Stuck: Check Status, Permissions, and Conflicts"
date: 2026-12-12T09:01:55+08:00
publishDate: 2026-12-12T09:01:55+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You edited a file on your Windows PC and on the Nextcloud web interface, and now the desktop client keeps creating conflict copies instead of merging your intended version. This is a common two-way sync failure, and you can diagnose it methodically.

## Check the client status and recent activity

Open the Nextcloud desktop client and look at the status icon. A yellow or red indicator means sync is paused or erroring, not merely slow. Open the activity log and filter for the affected file. If you see repeated "conflict" entries with timestamps from the last few minutes, the client is looping rather than resolving. Note the exact filenames of the conflict copies; they usually include the machine name and date.

## Verify permissions on both sides

On the server, confirm your account has write access to the parent folder, not just read. On Windows, right-click the local sync folder, choose Properties, and check that your user has full control. A read-only parent folder causes the client to preserve both versions as conflicts because it cannot safely replace either file.

## Inspect and resolve the conflict files

Open each conflict copy and compare it with the original. Decide which version is intended, then move the other copy out of the sync folder. Do not delete the original until you have confirmed the intended content is present. This is your rollback point: keep a copy of both versions outside the sync folder until sync settles.

## Run a verification test

Create a small text file in the sync folder, let it upload, then edit it once on the server. Wait for the client to show a green check. If no new conflict copy appears, the loop is resolved. If it does, revisit permissions before changing anything else. For a guided review of your setup, see

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

[Ask for help](/#consult).

Following these steps for **Nextcloud Sync Stuck: Check Status, Permissions, and Conflicts** restores the expected behavior: two-way sync creates conflict files only when genuinely needed, not in a loop.
