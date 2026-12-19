---
title: "Nextcloud Not Syncing: Diagnose Status, Permissions, and Conflicts"
description: "Trace a stalled Nextcloud sync from client status and server logs to permissions and conflict files, with safe repair steps and a clear verification pass."
seo_title: "Nextcloud Not Syncing? Diagnose Status, Permissions, Conflicts"
seo_description: "Trace a stalled Nextcloud sync from client status and server logs to permissions and conflict files, with safe repair steps and a clear verification pass."
keywords:
  - "nextcloud not syncing"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

When **nextcloud not syncing** is the symptom, the client usually shows a green check or a spinner while nothing moves. In most cases the cause is not the network at all: it is a single blocked item in the local sync queue, a permission or quota rejection on the server, or a conflict copy the client refuses to overwrite. Work through status, permissions, and conflicts in that order before touching any configuration.

## Quick triage: match the signal to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Tray icon shows "Waiting for sync" indefinitely | One file locked, too large, or rejected by the server | Client activity log and the last file listed in the queue |
| Progress bar stuck at 99 percent | Final chunk upload failing or a rename/checksum mismatch | Server log for the same filename and timestamp |
| Sync error 503 in the client | Server in maintenance mode, overloaded, or behind a proxy returning 503 | `occ status` and the reverse proxy error log |
| Red error on a folder, other folders fine | Server-side permission, quota, or file-locking rejection | `occ files:scan` output and the folder's permissions |
| Conflict files appearing repeatedly | Two clients editing the same file, or clock skew | File modification times on both ends and client system clock |
| Sync stops after an update | Client/server version mismatch or changed endpoint | Client version against `occ status` version |

## Step 1: Confirm what the client is actually doing

Do not restart the client first. A restart clears the visible state and hides the item that was blocking the queue.

On Windows, open the tray icon, select the account, and click the activity indicator to expand the recent activity list. Note the exact filename and the error text on the last entry. On macOS the same list is under the menu bar icon. On Linux, run the client from a terminal so its output is visible:

```bash
nextcloud --logdebug --logwindow
```

On Windows the client log lives under the user profile:

```text
%APPDATA%\Nextcloud\nextcloud.log
%LOCALAPPDATA%\Nextcloud\sync.log
```

On macOS and Linux:

```text
~/Library/Logs/Nextcloud/nextcloud.log
~/.config/Nextcloud/nextcloud.log
```

Search the log for the filename you saw in the activity list. A `503` or `423` response points at the server; a `403` points at permissions; a local `EACCES` or `EBUSY` points at a locked file or antivirus scanner. If the queue is simply idle with no error, the problem is upstream of the client — see [Nextcloud Client Waiting for Sync: Check the Local Queue Before You Restart](/guides/nextcloud-file-sync-help-nextcloud-client-waiting-for-sync-1794659593-5/).

## Step 2: Check server status and the 503 case

A sync error 503 is almost always the server telling you it cannot serve requests right now. On the server, run:

```bash
sudo -u www-data php /var/www/nextcloud/occ status
sudo -u www-data php /var/www/nextcloud/occ maintenance:mode
```

If maintenance mode is on, the client will keep retrying and appear stuck. Turn it off only after confirming the upgrade or repair finished. If status is clean, check the web server and PHP-FPM logs for the timestamp of the client error:

```bash
sudo tail -n 200 /var/log/nginx/error.log
sudo journalctl -u php8.2-fpm --since "30 minutes ago"
```

A 503 from the proxy while Nextcloud itself is healthy usually means a timeout, a full disk, or a PHP worker pool that is saturated. Check free space with `df -h` and confirm the data directory is writable by the web user. If the server became unreachable after an upgrade, follow [Nextcloud Server Not Reachable After an Update: A Step-by-Step Diagnosis](/guides/nextcloud-file-sync-help-nextcloud-server-not-reachable-1794652124-6/) before changing client settings.

## Step 3: Rule out permissions, quota, and file locking

A folder that rejects new files while other folders sync normally is a server-side permission or quota problem, not a client problem. Confirm the account quota and the folder's ownership:

```bash
sudo -u www-data php /var/www/nextcloud/occ user:info username
sudo -u www-data php /var/www/nextcloud/occ files:scan --path="/username/files/Shared Folder"
```

If the scan reports files it cannot read, fix ownership and mode on the data directory so the web user can read and write, then rescan. Check that the folder is not marked read-only in the sharing dialog and that the account has not exceeded its quota. File locking is the other common blocker: a stale lock left by a crashed upload will hold a file in a busy state. Inspect and clear stale locks only when no sync is running:

```bash
sudo -u www-data php /var/www/nextcloud/occ files:scan --unscanned
sudo -u www-data php /var/www/nextcloud/occ maintenance:repair
```

On Windows clients, exclude the Nextcloud sync folder from real-time antivirus scanning. A scanner holding a file open produces exactly the "waiting for sync" state with no server-side error.

## Step 4: Resolve conflicts instead of deleting them

Conflict files appear when the same file changed on two clients before either could upload. The client keeps both copies and appends a suffix such as `(conflicted copy 2024-05-01 101500)`. Do not delete the copy blindly; compare modification times and content first, keep the version you want, and rename it to the original filename. Then let the client upload the result.

Repeated conflicts on the same file usually mean two machines are editing it, or one machine's clock is wrong. Check the system clock on each client and confirm only one device has the file open. For a full walkthrough of the naming pattern and safe merge order, see [Nextcloud Conflict Files: Why They Appear and How to Resolve Them](/guides/nextcloud-file-sync-help-nextcloud-conflict-files-1794652102-2/).

## Safe repair, verification, and rollback

Before any repair, back up. On the server, snapshot or copy the data directory and database; on the client, copy the local sync folder or at minimum the files named in the error log. Record the client version and the `occ status` output so you can compare after the change.

Repair in this order, stopping as soon as sync resumes:

1. Clear the blocking item — unlock the file, fix ownership, or free quota.
2. Rescan the affected path with `occ files:scan`.
3. Restart only the client process, not the whole machine.
4. If the queue is still stuck, remove and re-add the account in the client, pointing at the existing local folder so it does not re-download everything.

Verification pass condition: create a small test file in the sync folder, confirm it appears on the server within one sync cycle, edit it from the web interface, and confirm the change returns to the client with no conflict copy and no new error in the log. Sync is only fixed when a two-way round trip completes cleanly.

Rollback: if the repair makes things worse, restore the server data directory and database from your snapshot, then restore the client folder from your copy. Re-add the account and let it reconcile. Keep the old log files — they show what the client was attempting when it failed.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

## FAQ

### Why does Nextcloud sync get stuck at 99 percent?

The final step of an upload is a rename or checksum confirmation. If the server rejects it — usually a permission, quota, or locking issue — the client retries and the bar stays at 99 percent. Check the server log for the filename at that timestamp rather than restarting the client.

### What does sync error 503 mean in the Nextcloud client?

It means the server returned "Service Unavailable." Common causes are maintenance mode, a saturated PHP worker pool, a full disk, or a reverse proxy timing out. Run `occ status` and `occ maintenance:mode` on the server, then check the web server error log.

### Can I delete conflict files to make sync finish?

You can, but you lose one version of the file. Compare both copies first, keep the correct one, rename it to the original name, and let the client upload it. Deleting a conflict file while the client is mid-sync can leave the queue in an inconsistent state.

### Why does one folder fail while the rest sync fine?

Because the block is scoped to that path: a read-only share, a quota limit, a stale file lock, or a local antivirus scanner holding a file open. Rescan the specific path with `occ files:scan --path` and check the folder's permissions before changing global settings.

If the environment has multiple clients, proxies, or a clustered backend, the [diagnostic kit](/diagnostic-kit/) collects the logs and status output needed to isolate the failing layer. For hands-on help with a persistent case, you can [book a consultation](/#consult).
