---
title: "Windows Client Can Browse but Not Upload: Resolving a Folder Permission Error"
description: "Self-hosted Nextcloud on Windows shows permission denied when uploading to one folder. Check server permissions, client cache, and verify with a test file."
seo_title: "Nextcloud Upload Failed Permission Denied on Windows: Folder Fix"
seo_description: "Self-hosted Nextcloud on Windows shows permission denied when uploading to one folder. Check server permissions, client cache, and verify with a test file."
keywords:
  - "nextcloud upload failed permission denied"
date: 2026-12-05T09:01:14+08:00
publishDate: 2026-12-05T09:01:14+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You are uploading a new file into a target folder on your self-hosted Nextcloud Windows desktop client, but the server returns permission denied even though browsing works fine.

## Confirm the folder, not the account

First, rule out a client glitch. In the Nextcloud web interface, open the same target folder and try uploading a small text file there. If the web upload also fails with permission denied, the problem is server-side folder permissions, not the Windows client. If the web upload succeeds, the client is caching stale permissions.

## Check server-side permissions

On the server, inspect the target folder's ownership and mode. The web server user (often www-data) must own or have write access to the folder. Run `ls -ld /path/to/nextcloud/data/username/files/TargetFolder` and confirm the owner and group include the web server user with write permission. If the folder was created by root or another user, correct it with `chown -R www-data:www-data` on that folder only. Also check that the parent folder grants traverse permission.

## Clear the Windows client state

If the web upload worked, close the Nextcloud client, rename its local sync database folder (typically under %LOCALAPPDATA%\Nextcloud) to force a rebuild, then restart and retry. This clears cached permission denials without touching your files.

## Verification test

Create a new file named test-permission.txt in the target folder from the Windows client. A successful sync with no error confirms the fix. If the client still reports **nextcloud upload failed permission denied**, compare the server log entry for that request to identify the exact path being rejected.

## Rollback note

If you changed ownership recursively, revert only the affected folder to its previous owner using your recorded original values. Keep a note of the original owner before any chown command.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

If the error persists after these checks, [ask for help](/#consult) with the server log line and folder path.
