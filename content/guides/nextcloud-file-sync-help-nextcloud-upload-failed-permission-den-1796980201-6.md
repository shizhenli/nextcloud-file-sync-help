---
title: "Upload Rejected in One Folder? Fix Windows Client Permission Denied"
description: "Self-hosted Nextcloud Windows client can browse but uploads to a specific folder fail with permission denied. Check server permissions, test with a new file, and recover safely."
seo_title: "Windows Client Upload Rejected in One Folder: Permission Denied Fix"
seo_description: "Self-hosted Nextcloud Windows client can browse but uploads to a specific folder fail with permission denied. Check server permissions, test with a new file, and recover safely."
keywords:
  - "nextcloud upload failed permission denied"
date: 2026-12-16T11:01:08+08:00
publishDate: 2026-12-16T11:01:08+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You can browse your self-hosted Nextcloud from the Windows desktop client, but when you try to upload a new file into one target folder, the server rejects it with a permission denied error.

## Check the folder's server-side permissions

Open the target folder in the Nextcloud web interface using the same account. Look at the share settings and the folder's permissions. Confirm your account has create and write permission. If the folder is shared with you, the share may be read-only or missing create permission. If it is your own folder, check the Nextcloud admin settings for any group restriction or external storage rule that removes write access. A common result is that the web interface shows an upload button but the server returns 403 for that path, which confirms a permission rule rather than a client fault.

## Test with a minimal upload

Create a small plain text file on the Windows desktop and upload it directly into the target folder through the web interface first. If the web upload also fails with permission denied, the problem is server-side. If the web upload succeeds but the desktop client fails, remove the local sync connection for that folder and re-add it, then retry. This separates a stale client permission cache from a true server restriction.

## Recover safely

Before changing share or folder permissions, note the current settings so you can restore them. If you adjust permissions and the upload still fails, revert your change and review the server log for the exact denial reason. Do not delete the local file; keep it until the upload succeeds.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

If the **nextcloud upload failed permission denied** error persists after these checks, [Ask for help](/#consult) with the folder path and the server log line.
