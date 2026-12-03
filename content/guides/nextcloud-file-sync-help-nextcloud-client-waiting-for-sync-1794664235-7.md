---
title: "Nextcloud Client Waiting for Sync: A Controlled Diagnosis for Windows"
description: "Troubleshoot a self-hosted Nextcloud Windows desktop client that stays at 'waiting for sync' while local files remain unsent. Follow these checks and a verification test."
seo_title: "Nextcloud Windows Client Waiting for Sync: Logs and Account Check"
seo_description: "Troubleshoot a self-hosted Nextcloud Windows desktop client that stays at 'waiting for sync' while local files remain unsent. Follow these checks and a verification test."
keywords:
  - "nextcloud client waiting for sync"
date: 2026-11-21T14:43:13+08:00
publishDate: 2026-11-21T14:43:13+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

You are running a self-hosted Nextcloud server and the Windows desktop client is stuck at 'waiting for sync' while your local files remain unsent.

## Check the client status and logs

Open the Nextcloud desktop client window. Look at the status line: if it says 'waiting for sync' without a progress bar or file count, the client is not actively transferring. Open the log window with F12 (or Ctrl+L), then click Save if you need a file; in current clients, Settings > General > Create Debug Archive also produces a support archive. If you are inspecting the filesystem directly, the configuration is `%APPDATA%\Nextcloud\nextcloud.cfg` and the default log directory is `%APPDATA%\Nextcloud\logs`; do not assume a single `Nextcloud.log` path. Search for recent lines containing 'sync' or 'error'. If you see repeated connection timeouts or 'CSync failed' messages, the client cannot reach the server. If the log shows no activity at all, the sync engine may be paused.

## Verify server reachability and account state

In a browser on the same machine, open your Nextcloud server URL. If the page loads, the server is reachable. If it times out, check your network or server status first. Then, in the client, right-click the account and choose 'Pause sync' then 'Resume sync'. If the status changes to 'syncing' or shows a file count, the pause was the cause. If it stays at **nextcloud client waiting for sync**, proceed to the verification test.

## Verification test

Create a small test file in your local sync folder. Watch the client status for 30 seconds. If the file appears on the server (check via the web interface), sync is working. If the file remains local and the status does not change, the sync engine is still blocked.

## Rollback and recovery

If the test file does not sync, remove only the test file. Before removing the account, back up the entire local sync folder and record its path. Removing an account removes the connection; whether the local folder is kept can depend on the client dialog/version, so do not select a "start clean" or delete-local-data option. Re-add the account with the existing folder only after confirming the backup and the server copy; if the client starts a fresh local folder, stop and restore the backup. If the problem persists, [ask for help](/#consult) with your log excerpt and the exact account-dialog choices.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")
