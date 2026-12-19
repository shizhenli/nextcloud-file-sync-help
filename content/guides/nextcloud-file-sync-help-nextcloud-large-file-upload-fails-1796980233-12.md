---
title: "Large File Upload Stalls Near the End on Windows: A Focused Diagnosis"
description: "Troubleshoot a self-hosted Nextcloud Windows desktop client when a large upload stalls or restarts near the end. Follow specific checks, a verification test, and a rollback note."
seo_title: "Large File Upload Stalls Near the End on Windows: A Focused Diagnosis"
seo_description: "Troubleshoot a self-hosted Nextcloud Windows desktop client when a large upload stalls or restarts near the end. Follow specific checks, a verification test, and a rollback note."
keywords:
  - "nextcloud large file upload fails"
date: 2026-12-19T09:01:21+08:00
publishDate: 2026-12-19T09:01:21+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You are syncing a large file from your Windows desktop client to your self-hosted Nextcloud, and the upload stalls or restarts just before completion. This is a focused diagnosis for that exact stop-before-completion behavior.

## Check the client log for the last chunk

Open the Nextcloud client, go to Settings, then Logs. Enable debug logging if needed, reproduce the stall, and look at the final lines. If you see repeated chunk uploads or a timeout near the end, the transfer is failing during the final assembly step. If you see a server error code such as 413 or 504, note it: 413 points to a request size limit, 504 to a gateway timeout.

## Verify server upload limits

On the server, check php.ini for upload_max_filesize and post_max_size. Both must exceed your file size. Also check your reverse proxy settings for client_max_body_size or equivalent. If the limit is lower than the file, the upload will stop near the end when the final request is rejected. Raise the limit, restart PHP and the proxy, then retry.

## Confirm disk space and permissions

On the server, confirm the data directory has free space greater than the file size. Check that the web server user owns the files and temporary upload directory. A full disk or wrong ownership causes the final write to fail silently.

## Verification test

Create a test file slightly smaller than your problem file. Upload it through the desktop client. If it completes, the limit or space issue is resolved. If it still stalls, compare the client log timestamp with the server log to see which side drops the connection.

## Rollback note

If you changed php.ini or proxy limits, keep a copy of the original values. Revert them if other services break, then adjust more conservatively.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

If the stall persists after these checks, this **nextcloud large file upload fails** pattern may need server-side inspection. [Ask for help](/#consult) with your client and server logs.
