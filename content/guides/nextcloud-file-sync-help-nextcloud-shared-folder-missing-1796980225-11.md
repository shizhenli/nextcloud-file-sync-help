---
title: "Shared Folder Missing from Windows Client: Diagnose the Account and Permission Gap"
description: "A shared folder absent from the Windows desktop client is usually an account-scope or permission issue. Follow these checks to confirm the cause and restore the folder."
seo_title: "Nextcloud Shared Folder Missing on Windows Client: Account and Permission Diagnosis"
seo_description: "A shared folder absent from the Windows desktop client is usually an account-scope or permission issue. Follow these checks to confirm the cause and restore the folder."
keywords:
  - "nextcloud shared folder missing"
date: 2026-12-18T11:01:07+08:00
publishDate: 2026-12-18T11:01:07+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

A folder another account shared with you is missing from your Windows desktop client tree, even though you expect it to sync.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

## Confirm the share exists on the server

Open Nextcloud in a browser and sign in as the account that should receive the share. Go to Files, then Shared with you. If the folder is not listed there, the share was not created, was removed, or was sent to a different account. Ask the owner to re-share it and confirm the exact recipient username. If it is listed in the browser but absent in the client, continue below.

## Check the client account scope

The Windows client syncs only the folders selected for the account it is signed in with. Right-click the Nextcloud tray icon, choose Settings, and open the account's folder selection. Confirm the shared folder is ticked. If it is unticked, select it and apply. Also verify the client is signed in as the same user who sees the share in the browser; a second account on the same PC will not show another user's shares.

## Verify permissions and re-sync

In the browser, open the shared folder's details and confirm you have at least read permission. A share with no permissions can be hidden from the client. Then, in the client settings, pause sync, remove the local folder entry only if it is empty, and resume. Watch the activity log for a permission-denied or 404 entry, which confirms a server-side share problem rather than a client fault.

## Verification test

Create a small text file inside the shared folder in the browser. Within a minute it should appear in the client's local folder. If it does, the **nextcloud shared folder missing** issue is resolved. If not, note the activity log error before changing anything else.

## Rollback note

If you removed a local folder entry during diagnosis, re-add it from the client's folder selection rather than deleting local data. For persistent permission errors, [Ask for help](/#consult) with the activity log excerpt.
