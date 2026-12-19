---
title: "Nextcloud Folder Not Syncing on Windows: Clear a Stuck 'Waiting for Sync'"
description: "Diagnose why a Nextcloud folder stays on 'Waiting for Sync' in Windows, check the local queue and logs, then repair safely with a rollback plan."
seo_title: "Nextcloud Folder Not Syncing Windows: Stuck Waiting for Sync Fix"
seo_description: "Diagnose why a Nextcloud folder stays on 'Waiting for Sync' in Windows, check the local queue and logs, then repair safely with a rollback plan."
keywords:
  - "nextcloud folder not syncing windows"
date: "2026-11-17T08:01:53+08:00"
publishDate: "2026-11-17T08:01:53+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

When **nextcloud folder not syncing windows** shows a folder parked on "Waiting for Sync" while other folders finish normally, the cause is almost always local rather than server-side: the client has queued an operation it cannot complete, usually a locked file, a permission or path problem, or a stale entry in its sync database. The steps below cover triage, diagnosis, and a repair you can reverse.

## Quick triage: match the signal to the cause

Before touching settings, identify which failure mode you have. The first check column is deliberately cheap — do it before anything else.

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| One folder stuck on "Waiting for Sync", others green | A locked or open file in that folder | Close editors, then check the activity list for the specific filename |
| Whole account stuck, tray icon shows pause or error | Client paused, or credentials expired | Tray icon menu and the account status in Settings |
| Sync runs, then reverts to "Waiting for Sync" repeatedly | Permission denied on the local folder or a parent path | Nextcloud client log for `403` or `Permission denied` |
| Folder shows a red or yellow overlay badge | Conflict or ignored-file marker | Look for `(conflicted copy)` files and `.sync-exclude` entries |
| Nothing syncs and no activity is logged at all | Client not running, or sync root on a disconnected drive | Task Manager and the local folder path |
| Sync stalls only on very large files | Chunked upload timeout or antivirus scanning | Log timestamps around the stall |

## Confirm the client state before changing anything

Open the Nextcloud desktop client from the system tray and read the account line. "Waiting for Sync" with a spinning indicator means the client is running and has work queued. A grey or paused icon means it is not attempting anything, which is a different problem — see [Nextcloud Client Offline on Windows: A Controlled Diagnosis](/guides/nextcloud-file-sync-help-nextcloud-client-offline-windows-1794659617-10/) if the icon never turns active.

Next, open the Activity tab and sort by time. Note the exact filename at the top of the queue. A single file that never clears is the strongest signal you will get: the client retries it, fails, and holds the folder in a waiting state while it does so.

Check whether the file is open. Word, Excel, Outlook attachments, and PDF readers hold locks that block the client from reading the file. Close the application entirely, including background processes, and watch whether the queue advances within a minute or two.

## Read the client log for the real error

The log is the only place the actual failure reason appears. On Windows the default location is:

```
%APPDATA%\Nextcloud\nextcloud.log
```

If logging is set to a low level, raise it first: open Settings, go to the General tab, and enable logging at debug level, then reproduce the stall. Tail the file from PowerShell:

```powershell
Get-Content "$env:APPDATA\Nextcloud\nextcloud.log" -Tail 80 -Wait
```

Look for lines containing the stuck filename and read the status code that follows it:

- `403` or `Permission denied` — the server rejects the write, or the local folder is read-only. Check the folder's Windows security tab and the share permissions on the server.
- `423 Locked` — the file is open elsewhere, or a WebDAV lock was left behind by a crashed client.
- `507 Insufficient Storage` — quota exhausted on the account.
- `Connection reset` or timeouts repeating on one file — network path or antivirus interference, common with large files.
- `CSync` errors about a path — the local path is too long, contains characters Windows rejects, or the folder is a reparse point or junction.

If the log shows the client repeatedly scanning without an error, the local sync database is likely inconsistent. That is the case the repair section addresses.

## Check the sync root and excluded paths

Open Settings, then the account's folder list, and confirm the folder in question is actually included. A folder can appear in Explorer while being excluded from sync if it was added to the ignore list. The ignore patterns live in the client's exclude file:

```
%APPDATA%\Nextcloud\sync-exclude.lst
```

Open it in a text editor and check for a pattern that matches your folder name or extension. Also confirm the sync root is a real local path such as `C:\Users\you\Nextcloud`, not a mapped network drive or a OneDrive-redirected folder. Sync roots on network shares and on paths managed by another sync engine produce exactly this waiting state.

For shared folders specifically, the cause is often the share itself rather than the client. The guide on [shared folder not syncing on Windows](/guides/nextcloud-file-sync-help-nextcloud-shared-folder-not-syncing-1794659581-2/) covers the share-side checks.

## Safe repair sequence

Work through these in order and stop as soon as the folder clears. Each step is reversible.

1. **Pause and resume.** Tray icon, Pause sync, wait ten seconds, Resume. This clears a stalled queue without touching data.
2. **Close the blocking file.** Confirm no application holds the file, then resume.
3. **Rename the problem file locally.** Move it out of the sync folder to your Desktop. If the folder clears, the file itself is the trigger — usually a lock, an invalid character, or a path over 260 characters.
4. **Remove and re-add the folder from sync.** In Settings, uncheck the folder, let the client settle, then re-check it. This forces a fresh scan without deleting local files.
5. **Reset the sync database.** Only if steps 1–4 fail. Close the client completely, back up the database folder, then delete it so the client rebuilds from the server:

```powershell
# Stop the client first, then:
$db = "$env:LOCALAPPDATA\Nextcloud"
Copy-Item $db "$db.backup-$(Get-Date -Format yyyyMMdd-HHmm)" -Recurse
Remove-Item "$db\sync-*.db*" -Force
```

Restart the client and let it complete a full scan. Do not delete the whole `Nextcloud` folder under `%LOCALAPPDATA%` — that removes the database for every account.

### Verification pass condition

The repair is complete when all of the following hold: the folder shows a green check in Explorer, the Activity tab is empty of pending items for that folder, a test file created locally appears on the server within one sync cycle, and a file changed on the server appears locally. If any of those four fail, the cause is not the local queue and you should return to the log.

### Backup and rollback

Before step 5, confirm you have the database copy created above and that the folder's contents exist on the server. If the rebuilt client starts downloading files you had deleted locally, stop it, close the client, restore the backup folder over `%LOCALAPPDATA%\Nextcloud`, and restart. Restoring the database returns the client to its prior state; it does not affect server data.

If the folder contains conflict markers after the rebuild, resolve them before resuming normal work — see [Nextcloud Conflict Files: Why They Appear and How to Resolve Them](/guides/nextcloud-file-sync-help-nextcloud-conflict-files-1794652102-2/).

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

## When the local checks are exhausted

If the log shows server-side errors, quota problems, or repeated authentication failures across multiple machines, the issue is upstream. Start with [Nextcloud Sync Stuck: Check Status, Permissions, and Conflicts](/guides/nextcloud-file-sync-help/) for the status and permission model, and use the [diagnostic kit](/diagnostic-kit/) when you need to capture logs and configuration from several clients at once. For environments where the server itself is involved, a short [consultation](/#consult) is a faster route than guessing at server configuration.

## FAQ

### Why does only one folder stay on "Waiting for Sync" while the rest finish?

Because the queue is per-folder and one operation in that folder is failing repeatedly. The client will not mark the folder complete while a file inside it cannot be read, written, or uploaded. Find the top item in the Activity list and read the log line for that filename.

### Does "Waiting for Sync" mean my files are lost?

No. The client has not deleted anything; it is holding an operation it cannot finish. Local files remain on disk and server files remain on the server. Avoid deleting the local folder to "reset" it, because that removes the only copy of any unsynced local changes.

### Can antivirus or Windows Defender cause this?

Yes, particularly with large files and with folders under active scanning. Real-time scanning can hold a file handle long enough for the upload to time out, after which the client retries and the folder appears stuck. Add the sync root to the antivirus exclusion list and test again.

### Is it safe to delete the sync database?

It is safe if you back it up first and the client is fully closed. The database holds sync state, not your files. The client rebuilds it by comparing the local folder with the server, which is why the backup matters: it lets you return to the previous state if the rebuild behaves unexpectedly.
