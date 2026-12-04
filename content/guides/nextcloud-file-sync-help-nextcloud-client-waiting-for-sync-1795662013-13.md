---
title: "Nextcloud Client Waiting for Sync: Check the Sync Queue Before You Restart"
description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at waiting for sync while local files remain unsent. Check activity, server reachability, and permissions, then verify with a test file."
seo_title: "Fix Nextcloud Client Waiting for Sync on Windows"
seo_description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at waiting for sync while local files remain unsent. Check activity, server reachability, and permissions, then verify with a test file."
keywords:
  - "nextcloud client waiting for sync"
date: 2026-12-04T09:01:16+08:00
publishDate: 2026-12-04T09:01:16+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

Your Windows desktop client has been sitting at waiting for sync for several minutes, and the files you dropped into a local folder still have not left the PC.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

## Confirm the queue is genuinely idle

Open the client window and click the activity icon. A healthy queue shows items moving from pending to uploading, even slowly. If every entry says waiting and the progress column never changes, the client is not uploading. Note the exact folder and file count shown; you will compare against this after the fix.

## Check server reachability from the same machine

Open a browser on that PC and load your Nextcloud web address. If the login page appears, the server is reachable and the problem is local to the client. If it times out, stop here: the client cannot sync until the web interface loads, so fix network or server access first. Do not restart the client repeatedly while the server is unreachable.

## Inspect the sync folder for blocking conditions

Right-click the sync icon, choose settings, and review the folder list. Confirm the folder holding your unsent files is listed and not paused. Then open that folder in File Explorer and check whether any file is open in another program or marked read-only. A single locked or permission-denied file can hold the whole queue at the **nextcloud client waiting for sync** stage, so close editors and retry.

## Run a verification test

Create a small new text file inside the synced folder and save it. Watch the activity list for two minutes. If the test file uploads and your original files begin moving, the queue is recovering. If nothing moves, pause and resume the folder once, then recheck.

## Recovery note

If you changed folder settings during these checks, revert them before contacting support, and keep a local copy of unsent files until they appear on the server. For a guided review, [ask for help](/#consult).
