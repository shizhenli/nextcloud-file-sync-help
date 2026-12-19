---
title: "Nextcloud Client Waiting for Sync: Inspect the Local Queue First"
description: "Diagnose a Nextcloud client stuck on waiting for sync by reading the local queue, journal, and logs before restarting the desktop client."
seo_title: "Nextcloud Client Waiting for Sync: Read the Local Queue Logs"
seo_description: "Diagnose a Nextcloud client stuck on waiting for sync by reading the local queue, journal, and logs before restarting the desktop client."
keywords:
  - "nextcloud client waiting for sync"
date: "2026-11-16T10:00:53+08:00"
publishDate: "2026-11-16T10:00:53+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

When the Nextcloud desktop client sits on "Waiting for sync" and the activity list never advances, the most common cause is a stalled local queue item rather than a server outage. The client has already accepted your files into its local database, but one entry is blocking the worker: a locked file, a permission error, a conflict copy, or a journal entry that cannot be committed. Restarting the client clears the symptom briefly and then returns to the same state, because the blocking entry is still in the queue.

The goal of this guide is to make you read that queue before you touch the restart button. **Nextcloud client waiting for sync** is a queue problem first and a network problem second, and the evidence is on disk.

## Quick triage: match the signal to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Status says "Waiting for sync" but no file names appear in the activity list | Client is between sync runs, or the folder is paused | Tray menu: confirm the account is not paused and the folder is not set to "Pause sync" |
| One specific file stays at the top of the activity list indefinitely | File locked by another process, or upload rejected by server | Open the client log and search for that filename |
| Sync restarts, runs briefly, then returns to "Waiting for sync" | Journal entry fails to commit, or a conflict file is queued | Inspect the sync journal database and look for `.sync-conflict` files |
| Client shows "Waiting for sync" while the server is unreachable | Network, proxy, or certificate failure before the queue is even read | Check the connection status and the last error in the log |
| Only one folder is stuck, others sync normally | Folder-level exclusion, permission change, or a large file near the size limit | Compare folder settings and check for files over the server's upload limit |

## Read the local queue before restarting anything

The desktop client keeps its state in a per-account folder. On Windows this is under `%APPDATA%\Nextcloud\`, on macOS `~/Library/Application Support/Nextcloud/`, and on Linux `~/.config/Nextcloud/`. Inside, each account has a folder named after the server URL, and inside that is the sync journal database (`sync.db` on recent clients) plus the log file.

Start by reading the log, because it records the last queue operation and the exact error. The log path is shown in the client settings under the Logging tab, and you can open the containing folder from there. Search for the filename that is stuck, or for the words `error`, `conflict`, and `locked`.

```bash
# Linux example: tail the client log for the last queue errors
tail -n 200 ~/.config/Nextcloud/nextcloud.log | grep -Ei "error|conflict|locked|queue"

# Windows PowerShell: same idea against the default log location
Get-Content "$env:APPDATA\Nextcloud\nextcloud.log" -Tail 200 |
  Select-String -Pattern "error|conflict|locked|queue"
```

If the log shows a repeated filename, that is your blocking entry. If the log shows connection errors instead, the queue is not the problem and you should work through the network path first. For a client that reports offline rather than waiting, the diagnosis differs; see [Nextcloud Sync Client Offline on Windows: A Step-by-Step Diagnosis](/guides/nextcloud-file-sync-help-nextcloud-sync-client-offline-1794652128-7/).

Next, check the journal database for the entry that will not commit. Close the client first so the database is not locked, then open it read-only with any SQLite browser. The table you want is `journal`, and the columns of interest are the file path, the last sync result, and any error text. A row that repeats after every sync attempt is the blocker.

```sql
-- Read-only inspection of the sync journal
SELECT path, lastSyncResult, errorString
FROM journal
WHERE errorString IS NOT NULL AND errorString <> ''
ORDER BY lastSyncResult DESC;
```

Do not edit rows in this database by hand. Read it, note the path, and fix the underlying file or permission problem instead.

## Reproduce the stall in a controlled way

A stuck queue is easier to fix when you can make it happen on demand. Pick the file named in the log, then:

1. Pause sync from the tray menu.
2. Rename the file slightly, for example add a `-test` suffix.
3. Resume sync and watch the activity list.

If the renamed file syncs and the original name stalls again, the problem is tied to that path: a lock, a permission, or a server-side rejection. If both stall, the problem is broader, such as a full local disk, a read-only parent folder, or a journal that needs rebuilding. On Windows, check whether another program holds the file open using Resource Monitor's Disk tab and the associated handles search.

For a folder that never leaves the waiting state regardless of file, the folder-level checks in [Nextcloud Folder Not Syncing on Windows: Resolve a Stuck 'Waiting for Sync' State](/guides/nextcloud-file-sync-help-nextcloud-folder-not-syncing-windows-1794659609-8/) cover exclusions and permission inheritance.

## Safe repair, verification, and rollback

Before changing anything, back up the client state. Close the client completely, then copy the account folder (the one containing `sync.db` and the log) to a safe location. This is your rollback point and it costs a few seconds.

Then apply the smallest fix that matches your evidence:

- **Locked file:** close the program holding the handle, or exclude that file from sync until it is released.
- **Permission error:** correct the NTFS or POSIX permissions on the parent folder so the client user can read and write.
- **Conflict copy queued:** resolve the conflict by choosing one version and removing the other, following [Nextcloud Conflict Files: Why They Appear and How to Resolve Them](/guides/nextcloud-file-sync-help-nextcloud-conflict-files-1794652102-2/).
- **Oversized file:** move the file out of the synced folder or raise the server limit, as described in [Nextcloud Large File Upload Fails Near Completion on Windows: A Step-by-Step Fix](/guides/nextcloud-file-sync-help-nextcloud-large-file-upload-fails-1794659629-13/).
- **Journal will not commit:** as a last resort, remove the account from the client and re-add it, which rebuilds the journal from the server. This is safe for data because the server copy is authoritative, but it re-downloads metadata and takes time on large folders.

**Verification pass condition:** after the fix, the activity list shows the file completing, the status returns to "Up to date" or the green check, and a second sync cycle produces no new errors in the log. Confirm by creating a small test file in the synced folder and watching it appear on the server within one sync interval.

**Rollback:** if the client behaves worse after your change, close it, restore the backed-up account folder over the current one, and reopen. You are back to the pre-change state with the original queue intact.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

## When the queue is clean but sync still waits

If the journal has no error rows and the log shows no repeated filename, the client may be waiting on the server rather than on local work. Check the server's status page and the client's connection indicator. A server that became unreachable after an upgrade will hold the client in a waiting state; the client-side checks in [Nextcloud Server Not Reachable After an Update: A Step-by-Step Diagnosis](/guides/nextcloud-file-sync-help-nextcloud-server-not-reachable-1794652124-6/) walk through that path. For environments with proxies, TLS inspection, or multiple accounts, the [diagnostic kit](/diagnostic-kit/) collects the log, journal, and network state in one pass so you are not guessing. If you have already done the checks above and the stall persists, you can [request a review of your setup](/#consult) with the collected evidence.

## FAQ

### Why does the Nextcloud client say waiting for sync after I restart it?

Because the blocking queue entry survives the restart. The client reloads the same journal and hits the same locked file, permission error, or conflict copy. Restarting only helps when the stall was caused by a transient network drop; if the log names a file, restarting will not clear it.

### How do I find which file is blocking the Nextcloud sync queue?

Open the client log and search for the last repeated filename near an `error` or `conflict` line. Cross-check it against the `journal` table in `sync.db`, filtering for rows with a non-empty error string. The path that appears in both places is the blocker.

### Is it safe to delete the Nextcloud sync journal database?

Not as a first step. Deleting `sync.db` forces a full rescan and can trigger conflict copies if local and server states have diverged. Back up the account folder first, and prefer removing and re-adding the account, which rebuilds the journal in a controlled way.

### Why is only one folder stuck on waiting for sync?

Folder-level causes are exclusions, inherited permissions, or a file that exceeds the server's upload limit. Check the folder's sync settings in the client and confirm the folder is not excluded, then look for large files inside it that the server rejects.
