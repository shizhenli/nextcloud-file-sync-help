---
title: "Nextcloud Conflicted Copies: Resolve Them Without Losing Data"
description: "Resolve Nextcloud conflicted copies safely: identify which file is newer, repair the conflict, verify two-way sync, and roll back if the merge is wrong."
seo_title: "Nextcloud Conflicted Copies: Safe Resolution and Verification"
seo_description: "Resolve Nextcloud conflicted copies safely: identify which file is newer, repair the conflict, verify two-way sync, and roll back if the merge is wrong."
keywords:
  - "How to Resolve Nextcloud Conflicted Copies Safely"
date: "2026-11-14T19:21:33+08:00"
publishDate: "2026-11-14T19:21:33+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

A conflicted copy appears when the local file and the server version were both modified before synchronizing finished, so the desktop client keeps both and renames one. The most common root cause is not a broken client: it is two devices editing the same file inside the same sync interval, often with one device offline or paused. The renamed file is a preservation mechanism, not an error, and the safe path is to compare both versions before deleting anything. If you need a repeatable process to **How to Resolve Nextcloud Conflicted Copies Safely**, start with the triage table below.

## Quick triage: what the conflict signal tells you

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| File named `Report (conflicted copy 2024-06-11 143022).docx` | Two edits landed before the sync cycle completed | Compare modification times and open both files |
| Conflict appears repeatedly for the same file | One device is offline or stuck in a paused state | Check the tray status and the local sync queue |
| Conflict only on shared folders | Two accounts or two people editing the same path | Check the share permissions and the activity log |
| Conflict plus a red error badge | Upload failed, so the server never received the local edit | Check the client log for upload errors |
| Conflict after a client reinstall | Local database rebuilt and re-downloaded stale state | Confirm the sync root and account before resolving |

## Where conflicted copies come from

The Nextcloud desktop client tracks a local database of file states. When it detects that the local copy changed and the server copy also changed since the last successful sync, it cannot decide which one wins. Instead of discarding data, it keeps the local version under a new name and downloads the server version under the original name. That is why you end up with two files and no error message beyond the rename.

Three conditions usually combine to produce this:

1. The file was edited on two devices within one sync interval.
2. One device was offline, suspended, or the client was paused while the other device uploaded.
3. The sync root was moved, restored from backup, or the client database was reset, so the client lost track of the last known state.

If conflicts appear on files nobody is editing, look at the sync queue first. A client stuck in a waiting state can hold a stale local state for hours and then reconcile it all at once. The guide on [Nextcloud Client Waiting for Sync: Check the Local Queue Before You Restart](/guides/nextcloud-file-sync-help-nextcloud-client-waiting-for-sync-1794659593-5/) covers that diagnosis in detail.

## Diagnostic steps before you touch either file

Work on a copy of the folder if the data matters. The goal is to establish which version is authoritative before any deletion.

### 1. Confirm the client state

On Windows, open the Nextcloud tray icon and read the status line. On Linux, check the client window. A green check means the queue is empty; a spinner or "Waiting for sync" means the client has not finished reconciling, and resolving a conflict now may simply recreate it.

### 2. Inspect the local sync database and logs

The client log records the conflict decision. Default locations:

- Windows: `%APPDATA%\Nextcloud\nextcloud.log`
- Linux: `~/.config/Nextcloud/nextcloud.log`
- macOS: `~/Library/Logs/Nextcloud/nextcloud.log`

The sync database lives next to the config:

- Windows: `%APPDATA%\Nextcloud\sync.log` and the account database under `%LOCALAPPDATA%\Nextcloud\`
- Linux: `~/.local/share/Nextcloud/`

Search the log for the conflicted filename:

```bash
# Linux / macOS
grep -i "conflicted copy" ~/.config/Nextcloud/nextcloud.log | tail -n 40

# Windows PowerShell
Select-String -Path "$env:APPDATA\Nextcloud\nextcloud.log" -Pattern "conflicted copy" | Select-Object -Last 40
```

Look for the two timestamps the client compared. If the local modification time is older than the server time, the server version is usually the newer edit.

### 3. Compare the two files

Open both files side by side. For text files, a diff is faster than reading:

```bash
diff -u "Report.docx" "Report (conflicted copy 2024-06-11 143022).docx" | head -n 80
```

For binary formats, check the modification time and the file size, then open both in the native application. Do not rely on the filename timestamp alone; it reflects when the client wrote the copy, not when the content was edited.

### 4. Check the server side

The web interface shows the current server version and its modification time. Open the file's details panel and compare. If the server version matches one of the local files, you already know which copy is redundant. The activity log also shows who uploaded what and when, which matters for shared folders.

## Safe repair procedure

1. **Pause sync.** Use the tray menu to pause the client so it does not reconcile while you work.
2. **Back up both files.** Copy the original and the conflicted copy to a folder outside the sync root, for example `C:\NextcloudConflictBackup\`. Keep the timestamps.
3. **Decide the authoritative version.** If the local edit is newer and complete, keep the local content. If the server version contains changes you need, keep that. If both contain unique edits, merge them manually in the native application and save the result under the original filename.
4. **Replace the original file.** Write the chosen or merged content to the original filename. Do not rename the conflicted copy back over the original; that can trigger another conflict.
5. **Delete the conflicted copy** only after the merged file is saved and verified.
6. **Resume sync** and wait for the queue to empty.

### Verification pass condition

The repair is complete when all of the following are true:

- The tray status shows a green check and the queue is empty.
- The conflicted copy no longer exists in the sync root or on the server.
- The file opens correctly on a second device after a full sync cycle.
- The server modification time matches your saved file.
- No new conflicted copy appears after a forced rescan.

If a new conflict appears immediately, the client is still holding stale state. Stop and check the queue rather than deleting files again.

### Rollback

If the merged file is wrong, restore both backups from `C:\NextcloudConflictBackup\` into the sync root while sync is paused, then resume. The client will treat the restored files as local changes and upload them. If the client database itself is corrupt, a controlled reset is safer than repeated manual edits; see [Nextcloud Desktop Client Offline on Windows: A Controlled Reset to Restore Sync](/guides/nextcloud-file-sync-help-nextcloud-desktop-client-reset-1794659637-15/) for the reset sequence and what to preserve first.

## Preventing repeat conflicts

- Keep one device online at a time when editing the same file, or wait for the green check before switching devices.
- Avoid editing files inside the sync root while the client is paused for long periods.
- Do not restore the sync folder from a backup without first removing the client's local database.
- For shared folders, agree on who edits which file; conflicts on shared paths are usually coordination problems, not client faults.
- If conflicts cluster around large files, check upload completion first; a failed upload near completion can leave the server version stale. The guide on [Nextcloud Large File Upload Fails Near Completion on Windows: A Step-by-Step Fix](/guides/nextcloud-file-sync-help-nextcloud-large-file-upload-fails-1794659629-13/) covers that case.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

## FAQ

### Why does Nextcloud create a conflicted copy instead of overwriting?

Because overwriting would destroy one of the two edits. The client cannot know which version you want, so it preserves both and lets you decide. The renamed file is the local version; the original filename holds the server version.

### Can I delete the conflicted copy immediately?

Only after you have compared both files and saved the version you want under the original filename. Deleting first removes your only copy of one set of edits.

### Why do conflicted copies keep coming back after I resolve them?

Usually because the client has not finished syncing, or because a second device still holds the older state and re-uploads it. Confirm the queue is empty on every device before treating the conflict as resolved.

### Do conflicted copies affect file permissions or sharing?

The copy inherits the folder's permissions, but shares are attached to the original file path. After resolving, re-check the share on the original filename to confirm it still points to the file you kept.

## When to escalate

If conflicts recur across many files, or appear on a client that never edits those files, the problem is likely in the sync state rather than user behavior. Collect the client log, the sync database, and the server activity log for the affected paths. For complex environments with multiple clients and shared folders, the [diagnostic kit](/diagnostic-kit/) provides a structured collection checklist. If you need help interpreting the logs or planning a safe reset, you can [request a consultation](/#consult).

For background on how the client names and stores these files, see [Nextcloud Conflict Files: Why They Appear and How to Resolve Them](/guides/nextcloud-file-sync-help-nextcloud-conflict-files-1794652102-2/).
