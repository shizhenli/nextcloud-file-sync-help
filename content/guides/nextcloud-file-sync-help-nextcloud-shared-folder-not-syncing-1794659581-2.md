---
title: "Shared Folder Stuck at 'Waiting for Sync' on Windows: Fix It"
description: "Diagnose a Nextcloud shared folder stuck at 'Waiting for Sync' on Windows: check the local queue, permissions, and logs, then repair and verify safely."
seo_title: "Shared Folder Not Syncing on Windows: Clear the Stuck Queue"
seo_description: "Diagnose a Nextcloud shared folder stuck at 'Waiting for Sync' on Windows: check the local queue, permissions, and logs, then repair and verify safely."
keywords:
  - "nextcloud shared folder not syncing"
date: "2026-11-15T18:40:26+08:00"
publishDate: "2026-11-15T18:40:26+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

A shared folder that sits at "Waiting for Sync" in the Windows client is usually not a server outage. In most cases the client has queued the folder but cannot start the job because of a stale local sync database entry, a permission or share-type mismatch, or a blocked file inside the folder. The status text stays generic, so the fix depends on reading the client's own state before touching anything.

This guide treats **nextcloud shared folder not syncing** as a queue-and-permission problem first, and a network problem last. Work through the triage table, then the diagnostics, then the repair. Do not reinstall the client as a first step; it rarely clears a stuck shared-folder job and it destroys the evidence you need.

## Quick triage: match the signal to the likely cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Folder shows "Waiting for Sync" indefinitely, other folders sync fine | Stale entry in the local sync database for that folder ID | Client log for repeated `PropagateDirectory` or `ETag` errors on that path |
| Folder shows "Waiting for Sync" and a red badge appears | A single blocked file (locked, too large, or name-invalid) holds the whole job | Activity list in the client, sorted by error |
| Folder is shared with you as read-only and never uploads | Share permissions do not include write; the client queues uploads it cannot perform | Nextcloud web UI share details for that folder |
| Folder syncs on one PC but not another | Local path conflict, excluded by a sync exclusion rule, or virtual files placeholder issue | Client Settings > General > Edit ignored files, and the local folder path |
| Status flips between "Waiting for Sync" and "Offline" | Server unreachable or TLS/proxy interception | Tray menu status and the connection tab in Settings |
| Folder was renamed or moved on the server | Client still tracks the old remote path | Server-side activity log for the folder |

## Read the client state before changing anything

The Windows client keeps its state in a per-user configuration directory. Open it from Explorer:

```
%APPDATA%\Nextcloud\
```

Inside you will find `nextcloud.cfg` (account and folder configuration) and a `sync.log` file, plus a `logs` folder on newer builds. The log is the only reliable source for why a job is queued. Open it in a text editor and search for the folder name or its remote path.

```powershell
# Show the last 200 lines mentioning the shared folder
Select-String -Path "$env:APPDATA\Nextcloud\sync.log" -Pattern "SharedFolderName" |
  Select-Object -Last 200

# Look for the recurring error classes
Select-String -Path "$env:APPDATA\Nextcloud\sync.log" -Pattern "ETag|403|423|507|PropagateDirectory|CSync" |
  Select-Object -Last 80
```

Interpretation matters more than volume. A repeating `403` on a shared folder points at share permissions. A `423` (locked) points at a file held open by another application or a server-side lock. A `507` (insufficient storage) points at quota. Repeated `ETag` mismatches on the same directory usually mean the local database and the server disagree about the folder's current state, which is the classic stuck-queue signature.

Also confirm what the client thinks the folder is. In `nextcloud.cfg`, each folder has a `localPath`, a `targetPath`, and a `journalPath`. If `targetPath` no longer matches the share's real remote path, the job will queue and never resolve.

## Reproduce the failure in a controlled way

Before repairing, make the fault repeatable so you can prove the fix worked.

1. In the client, open the Activity list and clear it.
2. Create a small text file inside the shared folder locally, for example `sync-test.txt` with one line of text.
3. Watch the Activity list for 60 seconds and note the exact message and timestamp.
4. Compare that timestamp against `sync.log` to identify the specific operation that fails.

If the test file syncs but existing files do not, the problem is with specific items, not the folder. If nothing syncs, including the new file, the folder-level job is stuck. That distinction decides whether you repair the folder entry or the individual files.

For a broader check of client status, permissions, and conflict handling, see [Nextcloud Sync Stuck: Check Status, Permissions, and Conflicts](/guides/nextcloud-file-sync-help/). If the folder is absent from the client entirely rather than stuck, that is a different fault and is covered in [Nextcloud Shared Folder Missing from Windows Client: A Controlled Diagnosis](/guides/nextcloud-file-sync-help-nextcloud-shared-folder-missing-1794659625-12/).

## Safe repair sequence

Work in this order and stop as soon as the folder syncs. Each step is reversible.

**1. Clear the blocked item.** If the log names a specific file, close the application holding it, check the file name for characters Windows rejects (`\ / : * ? " < > |`), and confirm the file is under the server's upload size limit. Then remove the file from the local folder or rename it, and let the client retry.

**2. Confirm share permissions on the server.** In the Nextcloud web UI, open the folder, select the share, and check whether your account has write permission. A read-only share will queue uploads forever if the local folder contains changes. Either request write access or remove the local changes you intended to push.

**3. Check ignored-file rules.** In the client, open Settings > General > Edit ignored files. A pattern that matches the shared folder's contents will silently exclude files and can leave the folder looking idle. Remove any rule that targets that path.

**4. Reset the folder's sync state, not the whole account.** Close the client from the tray. Back up the configuration directory first:

```powershell
Copy-Item -Path "$env:APPDATA\Nextcloud" -Destination "$env:USERPROFILE\Nextcloud-backup-$(Get-Date -Format yyyyMMdd-HHmm)" -Recurse
```

Then, in the client, remove the shared folder from the account (Settings > Account > folder list > Remove folder sync connection) without deleting local files, and re-add it pointing at the same local path. This forces a fresh journal for that folder while leaving other folders untouched.

**5. If the folder still queues, check the server side.** Confirm the server is reachable and the share still exists. If the client also reports offline, follow [Nextcloud Client Offline on Windows: A Controlled Diagnosis](/guides/nextcloud-file-sync-help-nextcloud-client-offline-windows-1794659617-10/) before continuing, because a network fault will mask every other fix.

## Verification pass condition

The repair is complete only when all of the following are true:

- The shared folder status reads "Up to date" in the client, not "Waiting for Sync".
- The test file created earlier appears in the Nextcloud web UI within one sync cycle.
- A change made in the web UI appears in the local folder within one sync cycle.
- `sync.log` shows no new `403`, `423`, or `507` entries for that folder after the test.

If any condition fails, restore the configuration backup, reopen the client, and re-read the log. Do not stack further changes on top of an unverified state.

## Rollback

If the re-added folder behaves worse, close the client, delete the newly created folder entry, and restore the backed-up configuration directory over `%APPDATA%\Nextcloud`. Restart the client. Local files are untouched by this procedure, so no data is lost; only the sync journal is replaced.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

## FAQ

### Why does only the shared folder stay at "Waiting for Sync" while my own folders sync?

Because the queue is per folder. A shared folder has its own journal and its own permission set, so a stale journal entry or a read-only share affects only that folder. Check the log for that folder's path specifically rather than the whole log.

### Can I fix this by deleting the local folder and letting it re-download?

Only if you have no unsynced local changes. Deleting the local folder removes the journal along with the files, and any changes that never reached the server are lost. Back up the folder first, or use the remove-and-re-add step above, which keeps local files in place.

### Does a read-only share ever show "Waiting for Sync"?

Yes. If the local copy contains new or modified files, the client queues uploads it is not permitted to perform. The status stays queued rather than failing loudly. Confirm the share permissions in the web UI before assuming a client fault.

### When should I escalate instead of repairing locally?

If the log shows server-side errors that persist after a fresh journal, or if multiple users report the same shared folder stuck, the problem is likely on the server or in the storage backend. In complex environments with proxies, load balancers, or external storage, use the [diagnostic kit](/diagnostic-kit/) to collect client and server evidence before changing configuration. If you need help interpreting the results, you can [request a consultation](/#consult).

For conflict-related symptoms that appear after a repair, see [Nextcloud Conflict Files: Why They Appear and How to Resolve Them](/guides/nextcloud-file-sync-help-nextcloud-conflict-files-1794652102-2/).
