---
title: "Nextcloud Conflict Files: Why Both Sides Keep Diverging"
description: "Diagnose why the Nextcloud Windows client keeps creating conflict copies instead of merging edits, with checks, interpretation, and a verification test."
seo_title: "Fix Nextcloud Conflict Files in Windows Two-Way Sync"
seo_description: "Diagnose why the Nextcloud Windows client keeps creating conflict copies instead of merging edits, with checks, interpretation, and a verification test."
keywords:
  - "nextcloud conflict files"
date: 2026-11-29T11:00:57+08:00
publishDate: 2026-11-29T11:00:57+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You edited the same document on your Windows PC and on another device, and now the client keeps producing conflict copies instead of the version you intended.

## Confirm the conflict is real, not a stale copy

Open the sync log from the client tray menu and locate the entry for the affected file. A genuine conflict shows two distinct local and remote modification times after the last successful sync. If both timestamps predate the last sync, the conflict file is stale and can be ignored. Also check the server's file details page: the conflict copy should appear there with a name containing "conflicted copy". If it does not, the client is failing before upload, and you should check available disk space and the sync exclusion list.

## Check clock and lock behavior

On the Windows machine, confirm the system clock is within a minute of the server time. A skewed clock makes the client misjudge which edit is newer, so it preserves both as **nextcloud conflict files**. Next, verify the file is not open in an editor that holds a lock; close it, wait for the client to finish, then reopen. If the server runs file locking, clear stale locks from the admin settings before retrying.

## Verification test

Create a small test text file in a synced folder. Edit it on the PC, let sync finish, then edit the same file on another device and let sync finish. The client should merge or keep one version without a conflict copy. If a copy still appears, the two-way sync is creating conflicts by design because both sides changed between sync cycles.

## Recovery note

Before deleting any conflict copy, open both versions and copy the paragraphs you need into the intended file. Keep the conflict copy until the next successful sync, then remove it. If the pattern repeats,

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

[Ask for help](/#consult) with the sync log excerpt.
