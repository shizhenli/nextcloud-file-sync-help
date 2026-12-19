---
title: "Nextcloud Upload Permission Denied: Repair a Folder That Rejects Files"
description: "Trace a Nextcloud upload permission denied error from client logs to server ownership and ACLs, then repair it safely with a rollback plan."
seo_title: "Nextcloud Upload Permission Denied: Folder Repair Steps"
seo_description: "Trace a Nextcloud upload permission denied error from client logs to server ownership and ACLs, then repair it safely with a rollback plan."
keywords:
  - "nextcloud upload permission denied"
date: "2026-11-15T18:40:26+08:00"
publishDate: "2026-11-15T18:40:26+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

When the desktop client reports **nextcloud upload permission denied** for a single folder while other folders sync normally, the cause is almost always a server-side write restriction on that directory — wrong ownership, a missing group write bit, an ACL entry, or a read-only share. The client is only reporting what the WebDAV endpoint returned, so the fix lives on the server or in the share settings, not in the client.

This guide covers how to confirm where the refusal originates, how to reproduce it outside the client, and how to repair the folder without breaking the rest of the tree. If the error appears across every folder at once, treat it as a connection or authentication problem first and work through [Nextcloud Server Not Reachable After an Update: A Step-by-Step Diagnosis](/guides/nextcloud-file-sync-help-nextcloud-server-not-reachable-1794652124-6/) before touching permissions.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| One folder fails, siblings sync fine | Ownership or mode on that directory | `ls -ld` on the folder and its parent |
| Error appears only for one user | Share permissions or group membership | Share settings in the Nextcloud UI |
| Upload fails for new files but edits to existing files succeed | Directory write bit missing, file bits intact | `stat` the directory, not the file |
| Error after a server migration or restore | UID/GID mismatch between old and new host | Compare `occ files:scan` output with `ls -ln` |
| Error only on files above a size threshold | Quota, PHP limits, or reverse proxy body limit | Nextcloud log and `php.ini` values |
| Error on a folder inside an external storage mount | Mount options or backend filesystem permissions | External storage config and mount flags |

## Confirm the failure is server-side

Before changing anything, get the exact HTTP status. The desktop client log records it, and a manual WebDAV request reproduces it without the sync engine in the way.

On Windows, the client log sits at `%APPDATA%\Nextcloud\nextcloud.log`. On Linux it is usually `~/.config/Nextcloud/nextcloud.log`, and on macOS `~/Library/Logs/Nextcloud/nextcloud.log`. Search for the failing filename:

```bash
grep -i "permission denied" ~/.config/Nextcloud/nextcloud.log | tail -20
```

You are looking for a `423 Locked`, `403 Forbidden`, or `507 Insufficient Storage` response alongside the path. A `403` on `PUT` is the classic permission refusal. Then reproduce it directly:

```bash
curl -u 'alice:app-password' -X PUT \
  --data-binary @testfile.txt \
  -H 'Content-Type: text/plain' \
  https://cloud.example.com/remote.php/dav/files/alice/Projects/testfile.txt \
  -o /dev/null -w '%{http_code}\n'
```

Use an app password rather than the account password. If curl returns `403`, the server is refusing the write and the client is behaving correctly. If curl returns `201` but the client still fails, the problem is local — check the sync root path and whether the client is running with a different account, then review [Nextcloud Client Waiting for Sync: Check the Local Queue Before You Restart](/guides/nextcloud-file-sync-help-nextcloud-client-waiting-for-sync-1794659593-5/).

## Inspect ownership, mode, and ACLs on the server

Log in to the Nextcloud host and locate the data directory. The default is `/var/www/nextcloud/data`, but confirm it in `config/config.php` under `datadirectory`. Then inspect the failing folder and its parent:

```bash
sudo -u www-data ls -ld /var/www/nextcloud/data/alice/files/Projects
sudo -u www-data ls -ld /var/www/nextcloud/data/alice/files
sudo -u www-data getfacl /var/www/nextcloud/data/alice/files/Projects
```

What you want to see: the directory owned by the web server user (`www-data`, `apache`, or `nginx` depending on distribution), mode `0750` or `0770`, and no ACL entry that denies write to the owner or group. A directory owned by `root` with mode `0755` will accept reads and reject writes — exactly the symptom described.

If the folder lives on external storage, the same check applies to the mount path, and you should also confirm the mount is not read-only:

```bash
findmnt -T /mnt/external/Projects -o TARGET,SOURCE,FSTYPE,OPTIONS
```

An `ro` flag in the options column explains the refusal without any Nextcloud misconfiguration.

## Check share and group permissions in Nextcloud

Server filesystem permissions are only half the picture. Nextcloud enforces its own layer. Open the folder in the web UI, select the share icon, and confirm the share is not set to read-only. For group shares, verify the user is still a member of the group that holds write access. From the command line:

```bash
sudo -u www-data php /var/www/nextcloud/occ group:list --output=json | grep -A5 Projects
sudo -u www-data php /var/www/nextcloud/occ files:scan --path="/alice/files/Projects"
```

The scan rebuilds the file cache for that path. If the cache holds a stale read-only flag from a previous share configuration, the scan clears it. Run the scan only after you have corrected the underlying permission, otherwise you are just refreshing bad data.

## Safe repair sequence

Repair in the smallest scope that fixes the problem. Broad recursive changes on a live data directory are how people create the next outage.

1. **Record the current state.** Save `ls -ld`, `getfacl`, and the share configuration to a text file before editing anything.
2. **Fix ownership only on the affected subtree.** Use `chown -R www-data:www-data` on the specific folder, not on the whole data directory.
3. **Set the directory mode.** `chmod 0750` on the folder is a reasonable default; avoid `0777`.
4. **Remove only the offending ACL entry.** If `getfacl` shows a deny entry, delete that entry with `setfacl -x` rather than clearing all ACLs.
5. **Rescan the path** with `occ files:scan` as shown above.
6. **Re-test with curl** using the same command from the diagnostic section.

### Verification pass condition

The repair is complete when all three of these hold: the curl `PUT` returns `201` or `204`, the desktop client log shows no new `403` entries for that path after a forced resync, and a test file placed in the folder appears in the web UI within one sync cycle. Do not declare success on the curl result alone — the client cache can lag.

### Backup and rollback

Before any ownership or ACL change, take a metadata snapshot so you can restore exactly:

```bash
sudo getfacl -R /var/www/nextcloud/data/alice/files/Projects > /root/projects-acl-backup.txt
sudo find /var/www/nextcloud/data/alice/files/Projects -printf '%u:%g %m %p\n' > /root/projects-owner-backup.txt
```

If the repair makes things worse — for example, the web UI can no longer read the folder — restore ownership from the backup file and reapply the ACLs with `setfacl --restore=/root/projects-acl-backup.txt`. For a full data directory, take a filesystem snapshot or a `rsync` copy to a separate volume first; a database dump alone will not restore file ownership.

## When the folder is on external storage or a shared mount

External storage adds a second permission layer. The Nextcloud web server user must have write access to the mount point itself, and the backend must allow the operation. NFS mounts with `root_squash` frequently cause this exact error because the web server user is mapped to `nobody` on the server side. Check the export options on the NFS host and confirm the client mount uses the correct UID mapping. SMB mounts need the credentials in the mount options to have write rights on the share, not just read.

If the folder is a group folder or a federated share, the permission model is different again, and the fix is in the group folder configuration rather than the filesystem. In those environments, the diagnostic path branches quickly; the [diagnostic kit](/diagnostic-kit/) walks through the checks in order for mixed storage setups.

## FAQ

### Why does Nextcloud say permission denied when the folder is writable in the file manager?

The file manager shows your local user's view. Nextcloud writes as the web server user, which is a different account. A folder you can write to as `alice` on the host may be unwritable by `www-data`. Always check with `sudo -u www-data ls -ld` rather than your own shell.

### Does a read-only share produce the same error as a filesystem permission problem?

Yes, both surface as a `403` on `PUT`, and the client message is identical. The difference is where you fix it: share permissions are changed in the Nextcloud UI, filesystem permissions on the host. Check the share settings first because it is faster and reversible.

### Can I fix this by running chmod 777 on the data directory?

It will often make the error disappear, and it will also make every file on the server readable and writable by any local account. Do not do it. Fix ownership and use `0750` for directories and `0640` for files, then rescan.

### The error started after I restored a backup. What should I check first?

Restores commonly reintroduce the old UID/GID mapping. Compare `ls -ln` on the restored folder with the current `www-data` UID, and check whether the restore preserved numeric ownership. If the numbers do not match, a targeted `chown` on the restored subtree is the correct fix.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

If the folder still refuses writes after ownership, mode, ACL, and share checks all pass, the remaining variables are usually storage backend behaviour and client cache state. Related guides cover [Nextcloud Conflict Files: Why They Appear and How to Resolve Them](/guides/nextcloud-file-sync-help-nextcloud-conflict-files-1794652102-2/) and large-file failures near completion, which share some of the same server-side limits. For environments with multiple storage backends or clustered setups, a structured review through [consultation](/#consult) is a reasonable next step before making further changes to a production data directory.
