---
title: "Nextcloud Upload Permission Denied: Resolving a Folder-Specific Upload Rejection on Windows"
description: "Self-hosted Nextcloud with Windows desktop client can browse but cannot upload into a specific folder, receiving a permission denied error. Follow these steps to diagnose and restore upload access."
seo_title: "Nextcloud Upload Permission Denied: Fix Folder Upload Rejection"
seo_description: "Self-hosted Nextcloud with Windows desktop client can browse but cannot upload into a specific folder, receiving a permission denied error. Follow these steps to diagnose and restore upload access."
keywords:
  - "nextcloud upload permission denied"
date: 2026-12-12T11:01:06+08:00
publishDate: 2026-12-12T11:01:06+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You are using the Nextcloud Windows desktop client to upload a new file into a target folder on your self-hosted server, but the client can browse the folder yet the upload fails with a permission denied error.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

## Check Folder Permissions in Nextcloud

Open the Nextcloud web interface and navigate to the target folder. Click the share icon or the three-dot menu and select Details. Look for the permissions section. If you see "Can edit" is unchecked or the folder is read-only, that explains the rejection. Also verify that the folder is not shared with you as read-only by another user. If it is a shared folder, ask the owner to grant upload permission.

## Verify Server-Side File System Permissions

On the server, check the ownership and permissions of the target folder. The web server user (often www-data) must have write access. Run `ls -ld /path/to/nextcloud/data/username/files/TargetFolder`. The permissions should include write for the owner or group that the web server uses. If not, adjust with `chown` and `chmod` as appropriate, but note the original values first so you can roll back if needed.

## Test Upload from Web Interface

Try uploading a small test file directly through the Nextcloud web interface into the same folder. If the web upload succeeds but the desktop client fails, the issue may be client-side caching. If both fail, the problem is server-side permissions or quota. This verification test isolates the cause.

## Clear Client Cache and Retry

On Windows, quit the Nextcloud client, then delete the local sync database (typically in `%LOCALAPPDATA%\Nextcloud\sync.db`). Restart the client and attempt the upload again. If the error persists, check the client log for the exact **nextcloud upload permission denied** message and compare it with server logs.

## Rollback and Recovery

If you changed file system permissions, revert them to the original values if the issue is not resolved. Always keep a backup of configuration before making changes. For further assistance, [ask for help](/#consult).
