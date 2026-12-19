---
title: "Nextcloud Conflict Files: Why Duplicate Copies Appear and How to Merge Them"
description: "Trace why Nextcloud creates conflict files, confirm the cause from logs and timestamps, then merge or roll back safely with a verified sync check."
seo_title: "Nextcloud Conflict Files: Diagnose and Merge Duplicate Copies"
seo_description: "Trace why Nextcloud creates conflict files, confirm the cause from logs and timestamps, then merge or roll back safely with a verified sync check."
keywords:
  - "nextcloud conflict files"
date: "2026-11-14T19:21:33+08:00"
publishDate: "2026-11-14T19:21:33+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

Two files with the same name and a `conflicted copy` suffix appear in a synced folder, and the original looks unchanged. The most common root cause is that the same file was modified on two clients while one of them was offline, so the server received two versions with no shared parent revision and kept both instead of overwriting either one.

Nextcloud does not merge document contents. It preserves both versions and leaves the decision to you. Understanding **nextcloud conflict files** means understanding the sync journal, the modification timestamps, and the order in which the server accepted each upload.

## Quick triage: match the symptom to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Conflict file appears after a laptop was offline for hours | Two divergent edits, one queued locally | Compare `Last modified` on both files and the client sync log |
| Conflict file appears on every client at once | Server-side write from a second device or WebDAV script | Check server access log for the same path from two IPs |
| Conflict file keeps reappearing after deletion | The losing client still holds a stale local copy | Confirm the client is fully synced before deleting the duplicate |
| Conflict file with a numeric suffix (`conflicted copy 2`) | Repeated collisions on the same path | Count the copies and check whether a sync loop is running |
| Conflict only in a shared folder | Two users edited the same file concurrently | Ask collaborators for their edit times; check share permissions |
| Conflict file is zero bytes | Upload interrupted mid-write | Check client log for `Connection closed` or timeout entries |

## How Nextcloud decides to create a conflict file

The desktop client keeps a sync journal per folder. On Windows it lives under `%LOCALAPPDATA%\Nextcloud\sync journal\`, with one database per synced folder. Each entry records the file's ETag and modification time as last confirmed with the server.

When the client uploads a file, it sends the parent ETag it believes is current. If the server's ETag has moved on, the server rejects the conditional write and the client downloads the newer server version. Because the local file also changed, the client renames the local copy to `<name> (conflicted copy <date> <time>).<ext>` and uploads it alongside the server version. Nothing is lost, but nothing is merged either.

The same outcome occurs when two clients upload within the same sync interval, or when a script writes to the file over WebDAV while a desktop client has unsynced local edits.

## Diagnostic steps before you touch any file

Work through these in order. Do not delete anything until you have identified which copy is newer and which client produced it.

1. **Record both timestamps.** In File Explorer, right-click each file, open Properties, and note `Modified` and `Created`. The conflict copy's timestamp reflects when the client renamed it, not when the content was written, so treat it as a hint only.
2. **Open the client log.** In the Nextcloud tray icon, open Settings, then the Log tab, or read the file directly:

```
%LOCALAPPDATA%\Nextcloud\nextcloud.log
```

On Linux the equivalent path is `~/.config/Nextcloud/nextcloud.log`. Search for the filename:

```bash
grep -i "report.docx" ~/.config/Nextcloud/nextcloud.log | tail -40
```

Look for lines containing `conflict`, `ETag mismatch`, or `412 Precondition Failed`. A `412` confirms the server rejected a stale conditional upload, which is the normal conflict path.

3. **Check the server side.** On the Nextcloud admin interface, open the affected user's activity stream, or query the server log for the same path. Two entries from different IP addresses within a few minutes of each other point to concurrent edits rather than a client bug.
4. **Confirm the client is idle.** Open the tray icon and check that no folder shows a spinning indicator. If a folder is stuck, resolve that first — the steps in [Nextcloud Client Waiting for Sync: Check the Local Queue Before You Restart](/guides/nextcloud-file-sync-help-nextcloud-client-waiting-for-sync-1794659593-5/) cover the queue inspection.
5. **Reproduce deliberately if needed.** Create a test file, disconnect the network, edit it locally, edit the same file from the web interface, then reconnect. A conflict copy should appear within one sync cycle. If it does not, the problem is not conflict handling and you should look at sync state instead.

If the client shows no activity at all while you run these checks, work through [Nextcloud Client Offline on Windows: A Controlled Diagnosis](/guides/nextcloud-file-sync-help-nextcloud-client-offline-windows-1794659617-10/) before continuing.

## Safe repair: merge, keep one, or roll back

### Step 1: Back up both versions

Copy the original and the conflict file to a folder outside the sync tree, for example `C:\NextcloudConflictBackup\<date>\`. Do not rename them inside the synced folder; a rename is itself a sync event and can generate a second conflict.

### Step 2: Decide which content wins

Open both files side by side and compare. If the changes are in different sections, merge them manually into one document. If one version is clearly stale, keep the newer one.

### Step 3: Apply the merge

1. Edit the file you intend to keep, in place, inside the synced folder.
2. Save and close it.
3. Wait for the tray icon to show the green check and no pending uploads.
4. Only then delete the conflict copy.

Deleting the conflict copy before the kept file has uploaded is the most common reason a conflict returns. The client still holds the old local state and re-creates the duplicate on the next cycle.

### Step 4: Verification pass condition

Consider the repair complete only when all of the following hold:

- The tray icon shows a green check with no spinning folders.
- The conflict copy is gone from every synced client, not just the one you worked on.
- The kept file's modification time matches on the server (check via the web interface) and on at least one other client.
- The client log shows no new `conflict` or `412` entries for that path after the deletion.
- A second client, after a full sync, shows exactly one copy of the file.

If a conflict copy reappears after these checks pass, stop deleting and inspect the sync journal — a stale entry is the likely cause.

### Rollback procedure

If the merge produced a file that is wrong or truncated:

1. Close the Nextcloud client from the tray icon.
2. Restore the original and the conflict copy from `C:\NextcloudConflictBackup\<date>\` into the synced folder, overwriting the merged file.
3. Restart the client and let it settle.
4. If the client refuses to upload the restored files, use the reset steps in [Nextcloud Desktop Client Offline on Windows: A Controlled Reset to Restore Sync](/guides/nextcloud-file-sync-help-nextcloud-desktop-client-reset-1794659637-15/), which rebuild the local sync state without touching server data.

Server-side versioning is a second safety net. In the web interface, open the file's Versions panel and restore a prior revision if the local backup is unavailable.

## Preventing repeat conflicts

- **Stagger offline work.** If two people edit the same file on laptops that sync only at the end of the day, conflicts are expected. Agree on who owns the file, or move it to a shared document that supports live co-editing.
- **Avoid editing inside the sync folder while offline for long periods.** If you must, sync before you start and immediately after you finish.
- **Check for scripts writing to synced paths.** A backup job or export script that writes over WebDAV while a desktop client is active will produce conflicts on a schedule. Move script output outside the sync tree.
- **Keep the sync journal healthy.** Do not delete `%LOCALAPPDATA%\Nextcloud\sync journal\` while the client is running; that forces a full rescan and can surface old conflicts.
- **Watch shared folders.** Concurrent edits in a shared folder are the most common source. If a shared folder is not appearing at all on a client, see [Nextcloud Shared Folder Missing from Windows Client: A Controlled Diagnosis](/guides/nextcloud-file-sync-help-nextcloud-shared-folder-missing-1794659625-12/) before assuming a conflict problem.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

## FAQ

### Why does Nextcloud create a conflict file instead of merging changes?

Nextcloud syncs whole files, not document internals. It has no way to reconcile two divergent edits to the same binary or text file without risking data loss, so it keeps both versions and lets you decide. Merging is a manual step unless the file type is handled by a co-editing app.

### Can I delete the conflict file and keep the original?

Yes, but only after confirming the original contains the content you want and has finished uploading. Check the tray icon for a green check, then delete the conflict copy. If you delete first, the client may re-upload the stale local version and recreate the duplicate.

### Why do conflict files keep coming back after I remove them?

A client that has not completed a sync still holds the old local state. It re-detects the divergence on the next cycle and renames the file again. Confirm every client is fully synced, then delete the copy on one machine and wait for that deletion to propagate before touching the others.

### Where are conflict files stored on the server?

They sit in the same folder as the original, with the same naming pattern. They are ordinary files and appear in the web interface, in version history, and in any backup that covers the data directory. Nothing is hidden or quarantined.

## When to escalate

If conflicts recur on a schedule with no human editing involved, or if the sync journal shows repeated `412` responses for files nobody touched, the environment needs a closer look — multiple clients, a misconfigured script, or a proxy rewriting requests can all produce this pattern. The [diagnostic kit](/diagnostic-kit/) collects the client log, sync journal state, and server access entries in one pass so the cause can be isolated without guesswork. For environments where the pattern persists after the checks above, you can [arrange a review](/#consult) and bring the collected output.
