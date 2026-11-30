---
title: "Windows Client Can Browse but Not Upload to One Folder: Permission Denied"
description: "Self-hosted Nextcloud with Windows desktop client: browse works but upload to one folder returns permission denied. Step-by-step checks and a verification test."
seo_title: "Fix Nextcloud Upload Permission Denied in a Single Folder"
seo_description: "Self-hosted Nextcloud with Windows desktop client: browse works but upload to one folder returns permission denied. Step-by-step checks and a verification test."
keywords:
  - "nextcloud upload permission denied"
date: 2026-11-30T11:01:09+08:00
publishDate: 2026-11-30T11:01:09+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You are running a self-hosted Nextcloud server and the Windows desktop client can browse your files, but uploading a new file into one specific folder fails with a permission denied error.

## Check the folder's sharing and permissions

Right-click the target folder in the Nextcloud web interface and choose Details, then the Sharing tab. Confirm your account is listed with upload and create permissions, not just read. If the folder was shared with you, ask the owner to verify the share settings. A share that allows viewing but not editing produces exactly this symptom: browsing works, uploading is rejected.

## Check server-side file ownership

On the server, inspect the folder inside the user's data directory. Run ls -ld on the folder and compare the owner and group with the Nextcloud web server user (often www-data). If the folder is owned by root or another account, the server process cannot write there. Correct ownership with chown -R www-data:www-data on that folder only, then retry.

## Check storage quota and read-only state

In the web interface, open Settings and check the account's storage quota. A full quota rejects new files with a permission-style error. Also confirm the folder is not marked read-only by an external storage mount or group folder policy.

## Verification test

Create a small text file and upload it into the target folder through the web interface first. If it succeeds there but fails in the Windows client, disconnect and reconnect the client account to refresh its cached permissions. Then upload the same file through the client. Success confirms the fix; a repeat of **nextcloud upload permission denied** means the server-side ownership or share rule still blocks writes.

## Rollback note

If you changed ownership or share settings and the problem worsens, restore the previous owner or share permissions before continuing. Record the original values first so recovery is straightforward.

If the error persists after these checks,

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

[Ask for help](/#consult) with the folder path and the exact error text.
