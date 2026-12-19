---
title: "Nextcloud Two-Way Sync Test: Conflict Files Appear Instead of Merging"
description: "Run a controlled two-way sync test, read the conflict evidence, and repair the client or server cause without losing either version of a file."
seo_title: "Nextcloud Two-Way Sync Test: Diagnose Conflict Files"
seo_description: "Run a controlled two-way sync test, read the conflict evidence, and repair the client or server cause without losing either version of a file."
keywords:
  - "nextcloud two way sync test"
date: "2026-11-15T18:40:26+08:00"
publishDate: "2026-11-15T18:40:26+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

When you edit the same file on two devices and the client produces a `conflicted copy` instead of merging, the sync engine is working as designed: it detected two divergent versions and refused to guess. The most common root cause is not a broken client but a timing gap — one side changed the file before the other side's change had been downloaded and indexed, so the client never saw a common base to merge against.

A **nextcloud two way sync test** is the fastest way to separate a genuine client or server fault from ordinary edit collisions. This guide shows how to build a repeatable test, read the evidence it produces, and repair the underlying cause.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

## Quick triage: what the symptom is telling you

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Conflict file appears on both devices within seconds | Genuine simultaneous edit; no common base | Compare file modification timestamps on both sides |
| Conflict file appears only on one device | That device was offline or paused during the other edit | Client activity log and sync status in the tray menu |
| Conflict file names include a device name and date | Client detected divergent local and remote versions | `sync-exclude.lst` and the conflict naming pattern |
| Conflicts recur on the same file every sync cycle | Clock skew or a file being written by a background process | System time on both devices and open file handles |
| Conflict file appears but content is identical | Metadata-only change (permissions, mtime) treated as a change | Compare checksums, not timestamps |
| No conflict file, but one version silently missing | Sync paused, selective sync exclusion, or a failed upload | Client log for `503`/`423` responses and the local queue |

## Build a controlled two-way sync test

Use a dedicated test folder so you never risk production data. Create `SyncTest` in the Nextcloud web interface, then let it sync to two clients — for example a Windows desktop and a second machine or a mobile client.

1. Confirm both clients show a green check and no pending queue before you start. If one is stuck, resolve that first; a client in a waiting state will always produce misleading results. See [Nextcloud Client Waiting for Sync: Check the Local Queue Before You Restart](/guides/nextcloud-file-sync-help-nextcloud-client-waiting-for-sync-1794659593-5/) for the queue check.
2. Create `SyncTest/base.txt` with a single line of text on device A. Wait until device B shows the file locally.
3. **Sequential test:** edit `base.txt` on device A, wait for the green check on both sides, then edit on device B. No conflict should appear. If one does, the problem is not concurrency — it is a stale index or clock issue.
4. **Concurrent test:** edit `base.txt` on device A and device B within the same few seconds, before either client finishes its cycle. A conflict file is the expected outcome here.
5. Record the exact filenames produced, the timestamps, and which device kept the original name.

On the desktop client, the activity log is the primary evidence source. On Windows it lives under `%LOCALAPPDATA%\Nextcloud\`; on Linux under `~/.local/share/Nextcloud/`; on macOS under `~/Library/Application Support/Nextcloud/`. The main log is `sync.log` (or `nextcloud.log` in older builds).

```bash
# Linux/macOS: watch the client log while you reproduce the conflict
tail -f ~/.local/share/Nextcloud/sync.log | grep -Ei 'conflict|rename|etag|error'

# Windows PowerShell
tail -f "$env:LOCALAPPDATA\Nextcloud\sync.log" -Wait | Select-String -Pattern 'conflict|rename|etag|error'

# Server side: confirm what the server actually received
sudo -u www-data php /var/www/nextcloud/occ files:scan --path="/admin/files/SyncTest"
```

On the server, the relevant log is usually `/var/www/nextcloud/data/nextcloud.log`. Look for the file's `etag` changing twice within a short window — that is the signature of two writes racing each other.

## Reading the conflict evidence correctly

The conflict filename pattern is the key diagnostic. A name like `base (conflicted copy 2024-05-14 103212).txt` or `base (conflicted copy from DESKTOP-ABC123 on 2024-05-14).txt` tells you the client detected two versions and preserved both. That is a successful safety behaviour, not a sync failure.

Three signals distinguish a real fault from a normal collision:

- **Timing.** If the conflict appears when edits were minutes apart, the second client had not yet downloaded the first change. Check whether the client was paused, offline, or throttled.
- **Clock skew.** Compare system time on both devices. A device whose clock is far ahead can make its edit look newer than it is, forcing a conflict. Enable automatic time sync on both machines.
- **Repeated conflicts on one file.** A background process — an editor autosave, a backup agent, or a cloud-synced folder nested inside the Nextcloud folder — is rewriting the file. Check open handles with `lsof` on Linux or Resource Monitor on Windows.

If conflicts appear across many files at once, the cause is usually a client that was offline for a long period and is now reconciling a large backlog. That is covered in [Nextcloud Conflict Files: Why They Appear and How to Resolve Them](/guides/nextcloud-file-sync-help-nextcloud-conflict-files-1794652102-2/).

## Safe repair steps

Work through these in order and stop as soon as the test passes.

1. **Resolve existing conflicts manually.** Open both versions, decide which content to keep, and merge by hand if needed. Delete the conflict file only after you have confirmed the surviving file contains everything.
2. **Clear the stale index.** Pause sync, then remove the local database so the client rebuilds it: `%LOCALAPPDATA%\Nextcloud\sync.db` on Windows, `~/.local/share/Nextcloud/sync.db` on Linux. Restart the client and let it re-index. Do not delete the synced files themselves.
3. **Fix clock skew.** Enable NTP on both devices and confirm the offset is under a second.
4. **Exclude noisy paths.** If a nested backup or editor temp folder is causing churn, add it to `sync-exclude.lst` in the client config directory rather than fighting the conflicts.
5. **Check server-side locking.** A `423 Locked` response in the log means another session holds the file. Confirm no other client or WebDAV mount is writing to the same path.

**Verification pass condition:** repeat the sequential test from step 3 above. Both devices must show a green check, `base.txt` must contain the latest edit on both sides, and no new `conflicted copy` file may appear in `SyncTest` for two full sync cycles. Only then is the repair confirmed.

**Backup and rollback:** before clearing any database or editing config, copy the client config directory (`%LOCALAPPDATA%\Nextcloud\` or the Linux/macOS equivalent) to a dated backup folder. On the server, take a snapshot or run `occ maintenance:mode --on` and back up the `SyncTest` directory. If the rebuild makes things worse, restore the config directory, restart the client, and re-run the test. Never restore a database over a folder that has since synced new changes without reconciling first.

## When the test still fails

If a clean sequential test still produces conflicts, the problem is environmental: a proxy rewriting requests, a load balancer with inconsistent backends, or a server whose storage returns unstable etags. Those cases need request-level tracing rather than client-side changes. The [diagnostic kit](/diagnostic-kit/) covers the capture steps for complex environments, and if you need a second pair of eyes on a stubborn deployment you can [book a consultation](/#consult).

For clients that drop offline mid-test, see [Nextcloud Sync Client Offline on Windows: A Step-by-Step Diagnosis](/guides/nextcloud-file-sync-help-nextcloud-sync-client-offline-1794652128-7/).

## FAQ

### Why does a conflict file appear when I only edited on one device?

Usually the other device had a pending local change that had not finished uploading, or its index was stale. The client saw two versions with no common base and preserved both. Check the activity log on the device that did not make the edit.

### Can I make Nextcloud merge changes automatically instead of creating conflict files?

No. The desktop client does not perform automatic text merging. It preserves both versions and leaves the merge decision to you. Some server-side apps offer version merging, but the sync client itself will always create a conflict copy when it detects divergence.

### How do I stop conflict files from piling up in a shared folder?

Agree on edit ownership for shared files, avoid editing the same document simultaneously, and exclude temp or autosave directories from sync. Repeated conflicts on one file almost always point to a background process rewriting it.

### Is it safe to delete the conflicted copy file?

Only after you have compared it with the surviving file and confirmed nothing unique is lost. If you are unsure, move it out of the synced folder instead of deleting it, so it stops syncing but remains recoverable.
