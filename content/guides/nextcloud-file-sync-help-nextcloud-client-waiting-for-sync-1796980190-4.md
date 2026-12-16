---
title: "Nextcloud Client Waiting for Sync: A Practical Fix for Self-Hosted Windows"
description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at 'waiting for sync' with local files unsent. Step-by-step checks, verification, and rollback."
seo_title: "Nextcloud Client Waiting for Sync: Fix Stuck Windows Desktop Sync"
seo_description: "Troubleshoot a self-hosted Nextcloud Windows client stuck at 'waiting for sync' with local files unsent. Step-by-step checks, verification, and rollback."
keywords:
  - "nextcloud client waiting for sync"
date: 2026-12-16T09:01:17+08:00
publishDate: 2026-12-16T09:01:17+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

## Understand the Symptom

Your self-hosted Nextcloud Windows desktop client stays at waiting for sync, and local files remain unsent, so you need a controlled diagnosis before changing anything. This article addresses that specific stuck state.

## Check the Client and Server State

Open the client window and look at the status line. If it says waiting for sync while the activity list shows no active uploads, the client is not receiving a sync instruction. Next, confirm the server is reachable: open your Nextcloud web URL in a browser and sign in. If the page loads, the server is up; if not, fix connectivity first. Then check the client's log from Settings > Logs. Look for repeated connection errors or a paused sync. A paused sync or repeated timeout points to a client-server handshake problem, not a file conflict.

## Check Folder and Permission Basics

Right-click the sync folder and confirm it is not read-only. In the client's account settings, verify the local folder maps to the correct remote folder. If the remote folder was renamed or moved, the client can wait indefinitely. Also confirm the Windows user has write access to the local folder.

## Verification Test

Create a small test file in the sync folder. Watch the client activity for two minutes. If the file uploads and the status changes, sync is restored. If it remains at **nextcloud client waiting for sync**, the handshake is still blocked.

## Rollback and Recovery

Before changing settings, note your current sync folder path and account URL. If a change makes things worse, remove and re-add the account using the same local folder; this preserves files. Do not delete the local folder.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

If these checks do not restore sync, [Ask for help](/#consult) with your log excerpt and server version.
