---
title: "Nextcloud Shared Folder Missing on Windows: Restore the Sync Root"
description: "Diagnose why a Nextcloud shared folder disappears from the Windows client, confirm the cause in logs, and restore the sync root with a rollback plan."
seo_title: "Nextcloud Shared Folder Missing on Windows: Restore Sync Root"
seo_description: "Diagnose why a Nextcloud shared folder disappears from the Windows client, confirm the cause in logs, and restore the sync root with a rollback plan."
keywords:
  - "nextcloud shared folder missing"
date: "2026-11-17T12:00:54+08:00"
publishDate: "2026-11-17T12:00:54+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

A shared folder that vanishes from the Windows client is usually not deleted on the server. In most cases the client has dropped the folder from its local sync root because the share was unshared, renamed, or the local database entry no longer matches the server's folder ID. The folder then disappears from File Explorer while the files still exist on the server.

This guide treats **nextcloud shared folder missing** as a state problem, not a permissions problem. You will confirm whether the share still exists server-side, check what the client recorded locally, and restore the folder without creating duplicate trees or conflict copies.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Folder gone from Explorer, still visible in the Nextcloud web UI | Client dropped the sync root entry after a share change | Client log for `Removing folder` or `etag` mismatch |
| Folder visible in web UI under a different name or path | Share was renamed or moved by the owner | Web UI share list and activity log |
| Folder missing in both web UI and Explorer | Share was revoked or the account lost access | Server share list for the user |
| Folder present but empty, or only some subfolders | Selective sync excluded it, or a partial sync stopped | Client settings, selective sync tree |
| Folder reappears after restart, then disappears again | Local database and server folder ID disagree | `sync.log` around the removal timestamp |
| Tray icon shows an error badge, folder absent | Sync aborted before the folder was registered | Client status dialog and error list |

## Confirm the share still exists on the server

Before touching the Windows client, establish the server-side truth. Log in to the Nextcloud web UI as the affected user and open the Files app. If the folder is absent there, the client is behaving correctly and the problem is a share or permission change. Ask the share owner to confirm the share is still active, and check the Activity app for a recent unshare, rename, or move event.

If you have server access, list shares for the user from the Nextcloud server host:

```bash
sudo -u www-data php /var/www/nextcloud/occ sharing:list --user alice
```

Look for the folder name and its numeric file ID. Note that ID; you will compare it against the client log later. On Nextcloud versions where the command is unavailable, query the share table directly:

```bash
sudo -u www-data php /var/www/nextcloud/occ db:convert-filecache-bigint --dry-run
sudo mysql nextcloud -e "SELECT id, share_type, share_with, file_source, file_target FROM oc_share WHERE share_with='alice';"
```

The `file_target` column shows the path the client should expect. If it differs from what the user sees in Explorer, the client is holding a stale path.

## Inspect the Windows client state

The desktop client keeps its configuration and logs under the user profile. Open the client settings from the tray icon, then check the account's folder list. If the shared folder is listed but unchecked, selective sync is the cause and no repair is needed beyond re-enabling it.

If the folder is not listed at all, read the log. On Windows the default location is:

```text
%APPDATA%\Nextcloud\nextcloud.log
```

Search for the folder name and for removal events:

```powershell
Select-String -Path "$env:APPDATA\Nextcloud\nextcloud.log" -Pattern "Removing|etag|folder" | Select-Object -Last 40
```

A line such as `Removing folder` followed by the share path indicates the client deliberately dropped the entry. An `etag` mismatch or a `404` on the folder ID points to a server-side change the client has not reconciled. If the log shows repeated connection errors instead, work through the offline checks in [Nextcloud Client Offline on Windows: A Controlled Diagnosis](/guides/nextcloud-file-sync-help-nextcloud-client-offline-windows-1794659617-10/) before continuing.

## Reproduce the disappearance in a controlled way

Reproduction tells you whether the folder is removed on every sync cycle or only after a specific action. Close the client from the tray, then start it from a terminal so you can watch output:

```powershell
& "C:\Program Files\Nextcloud\nextcloud.exe" --logdebug
```

Watch the console while the client performs its first sync. If the folder is added and then removed within the same cycle, the local database entry is being rejected. If it never appears, the server is not advertising it to this account.

To isolate selective sync, open Settings, select the account, and expand the folder tree. A greyed or unchecked shared folder confirms the exclusion. Re-check it, apply, and observe whether the folder returns. If it returns and then disappears again after a restart, the local database is the likely fault.

## Safe repair steps

1. Back up the client configuration before changing anything. Copy `%APPDATA%\Nextcloud` to a dated folder outside the sync root.
2. Confirm the server share is active and note the expected `file_target` path.
3. In the client, remove the affected account only if the folder list is corrupted. Use Settings, Account, Remove account. Do not delete local files when prompted.
4. Re-add the account and select the same local sync root. The client will rebuild its database and re-register the shared folder.
5. If the folder still does not appear, check selective sync again after the account is re-added.

If the client is stuck in a waiting state rather than removing the folder, the queue is the better place to look. See [Nextcloud Client Waiting for Sync: Check the Local Queue Before You Restart](/guides/nextcloud-file-sync-help-nextcloud-client-waiting-for-sync-1794659593-5/) for the queue inspection steps.

## Verification pass condition

The repair is complete when all of the following hold after a full sync cycle and one client restart:

- The shared folder appears in the client's folder list and is checked.
- The folder exists in File Explorer under the configured sync root.
- A test file created in the web UI appears locally within one sync interval.
- The client log shows no `Removing folder` entry for that path after the restart.
- No new conflict files appear in the folder.

If conflict copies appear during verification, resolve them using [Nextcloud Conflict Files: Why They Appear and How to Resolve Them](/guides/nextcloud-file-sync-help-nextcloud-conflict-files-1794652102-2/) before declaring the repair finished.

## Rollback procedure

If the re-added account produces duplicate folders or unexpected deletions, stop the client, restore the backed-up `%APPDATA%\Nextcloud` folder, and restart. The client will return to its previous database state. Do not delete local files during rollback; move them to a staging folder first so you can compare against the server copy.

For environments with multiple accounts, group policies, or a shared sync root across users, the interaction between client databases is harder to reason about from a single machine. The [diagnostic kit](/diagnostic-kit/) covers the collection steps for those setups. If you need help interpreting the logs after a rollback, you can [request a review](/#consult).

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

## FAQ

### Why does the shared folder disappear only on one Windows machine?

Because the client database is per machine. A stale entry on one device does not affect others. Compare the `file_target` on the server with the folder list on the affected client; the mismatch is usually local.

### Can I restore the folder by copying it back into the sync root manually?

No. Copying files into the sync root without a matching client database entry can create duplicates or conflict files. Re-add the account or re-enable selective sync instead.

### The folder is visible in the web UI but the client says it is not shared. What now?

Check the share type and the user's group membership on the server. A share granted to a group the user has left will still appear in some views but will not be advertised to the client.

### Does removing and re-adding the account delete my local files?

Only if you confirm deletion in the prompt. Decline the delete option, keep the local files, and let the client reconcile them after the account is re-added.
