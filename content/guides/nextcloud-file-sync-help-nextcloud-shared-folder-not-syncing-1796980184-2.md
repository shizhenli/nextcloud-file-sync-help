---
title: "Shared Folder Missing from the Windows Desktop Client Tree"
description: "A folder shared with you is missing from the Nextcloud Windows desktop client tree. Follow these checks to confirm permissions, re-accept the share, and restore the folder."
seo_title: "Shared Folder Absent in Nextcloud Windows Client: Fix It"
seo_description: "A folder shared with you is missing from the Nextcloud Windows desktop client tree. Follow these checks to confirm permissions, re-accept the share, and restore the folder."
keywords:
  - "nextcloud shared folder not syncing"
date: 2026-12-15T09:01:17+08:00
publishDate: 2026-12-15T09:01:17+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

A folder shared by another account is absent from your Nextcloud Windows desktop client tree, even though you expected it to appear alongside your own folders.

## Confirm the share exists on the server

Open Nextcloud in a browser and sign in as the receiving account. Go to Files, then Shared with you. If the folder is not listed there, the share was never created or was removed; ask the owner to share it again. If it is listed, note the exact name and the owner's account.

## Check the client's account and sync scope

In the desktop client, open Settings, then the account, then the folder list. Confirm you are signed into the same account that received the share. Check whether the shared folder appears but is deselected; if so, enable it. If it is absent entirely, the client has not received the share metadata.

## Re-accept the share

In the browser, open Shared with you, select the folder, and use the accept option if pending. Then in the client, pause sync, remove the account, and add it again. This forces a fresh folder tree download without deleting local files.

## Verification test

Create a small test file inside the shared folder in the browser. Watch the client folder list for the folder to appear and the file to sync down. If the folder remains missing, this is a **nextcloud shared folder not syncing** condition that needs server-side share inspection.

## Rollback note

Before removing the account, note any local-only files in your sync root. Re-adding the account recreates the tree; move local-only files aside first so they are not mistaken for deletions.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

If the folder still does not appear, [Ask for help](/#consult) with the share name, owner, and client log excerpt.
