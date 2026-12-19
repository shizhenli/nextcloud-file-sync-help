---
title: "Nextcloud Large File Upload Fails at 99% on Windows: Chunk and Timeout Fix"
description: "Diagnose why a large upload stalls at 99% on Windows, isolate chunk size, proxy and timeout causes, then repair and verify the sync safely."
seo_title: "Nextcloud Large File Upload Fails Near Completion: Windows Fix"
seo_description: "Diagnose why a large upload stalls at 99% on Windows, isolate chunk size, proxy and timeout causes, then repair and verify the sync safely."
keywords:
  - "nextcloud large file upload fails"
date: "2026-11-18T08:01:03+08:00"
publishDate: "2026-11-18T08:01:03+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

A large file that climbs to 99% and then fails on Windows is almost always a chunked-upload problem, not a disk or permission problem. The client sends the file in pieces, and the final assembly request is the one that times out, gets rejected by a proxy, or is refused because the server's chunk size and the client's chunk size disagree. When **Nextcloud large file upload fails** at the last percent, the useful question is which of those three stages broke.

## Quick triage: match the signal to the stage

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Progress reaches 99% then resets to 0 or shows a red error | Final assembly request timed out or was cut by a proxy | Reverse proxy `client_max_body_size` and read timeout |
| Fails at a consistent size, e.g. every file over 500 MB | Chunk size mismatch between client and server | `chunk_size` in `config.php` vs client advanced settings |
| Fails at a random point, different each attempt | Network drop, VPN, or unstable Wi-Fi | Client log around the failure timestamp |
| Small files upload fine, large ones fail | Upload limits or disk quota on the server | PHP `upload_max_filesize`, `post_max_size`, quota |
| Fails only on one machine | Local antivirus scanning the temp chunk folder | Client log path and AV exclusions |
| Fails only over VPN or remote office | MTU or proxy buffering | Test on the local network first |

## Where the evidence lives

Before changing anything, collect three things: the client log, the server log, and the exact file size that fails. The client log on Windows is under `%APPDATA%\Nextcloud\logs\` (or `%LOCALAPPDATA%\Nextcloud\logs\` on newer builds). The server log is `nextcloud.log` in the data directory, typically `/var/www/nextcloud/data/nextcloud.log` on Linux installs.

Open the client log and search for the filename. A failed final assembly usually shows a `PUT` to a path ending in `/uploads/<id>/.file` returning 408, 413, 502, or 504. That status code tells you which layer to fix:

- **408 / 504** — timeout. The proxy or PHP gave up waiting for the last chunk.
- **413** — body too large. A proxy or PHP limit rejected the request.
- **502** — the backend died or the proxy lost the connection mid-request.
- **423** — file locked, often by antivirus or a second sync client.

On the server, check the same timestamp:

```bash
# Tail the Nextcloud log and filter for the upload
sudo tail -f /var/www/nextcloud/data/nextcloud.log | grep -i "upload\|chunk\|413\|504"

# Check PHP limits actually in effect
php -i | grep -E "upload_max_filesize|post_max_size|max_execution_time|memory_limit"

# Check the web server body limit (nginx example)
sudo nginx -T 2>/dev/null | grep -E "client_max_body_size|proxy_read_timeout|fastcgi_read_timeout"
```

If the client log shows the failure but the server log shows nothing at all, the request never reached Nextcloud. That points at the proxy, a firewall, or the network path, not at Nextcloud itself.

## Reproduce it deliberately

Do not debug with the file you actually need to send. Create a test file of a known size and watch one variable at a time:

```powershell
# Create a 1 GB test file on Windows
fsutil file createnew C:\Temp\upload-test-1gb.bin 1073741824
```

Drop it into a synced folder and watch the client. If it fails at the same percentage every time, the cause is a size or timeout limit. If it fails at a different point each run, the cause is the network or a local process. Repeat once with the client paused and antivirus temporarily disabled to rule out local interference, then re-enable it.

## Repair steps, in order of likelihood

**1. Align the chunk size.** The server's `config.php` may set `chunk_size` in bytes. The client has its own chunk setting under Settings → Advanced. If the server expects 10 MB chunks and the client sends 100 MB, the final assembly can fail. Set the client chunk size to match the server value, or leave both at default and test again. Back up `config.php` before editing:

```bash
sudo cp /var/www/nextcloud/config/config.php /var/www/nextcloud/config/config.php.bak
```

**2. Raise the proxy and PHP limits.** For nginx, set `client_max_body_size 0;` (unlimited, since Nextcloud chunks the body) and increase `proxy_read_timeout` and `fastcgi_read_timeout` to at least 600 seconds. For Apache, check `LimitRequestBody`. For PHP, raise `upload_max_filesize`, `post_max_size`, and `max_execution_time` in `php.ini`, then restart PHP-FPM and the web server.

**3. Check disk space and quota.** A full data partition fails the final assembly because the server cannot write the assembled file. Confirm free space on the data directory and the user's quota in the admin panel.

**4. Exclude the client temp folder from antivirus.** The client writes chunks to a temporary folder before assembly. Real-time scanning can lock the file at the last step. Add the Nextcloud client data directory to your antivirus exclusions.

**5. Test without the proxy.** If the failure disappears when you reach Nextcloud directly on the LAN, the proxy is the cause. Fix its timeouts and body limits rather than the client.

If the upload still fails after these steps, the problem may be a broader sync state issue. Check [Nextcloud Client Waiting for Sync: Check the Local Queue Before You Restart](/guides/nextcloud-file-sync-help-nextcloud-client-waiting-for-sync-1794659593-5/) and [Nextcloud Folder Not Syncing on Windows: Resolve a Stuck 'Waiting for Sync' State](/guides/nextcloud-file-sync-help-nextcloud-folder-not-syncing-windows-1794659609-8/) before escalating. For environments with multiple proxies, VPNs, or load balancers, the [diagnostic kit](/diagnostic-kit/) walks through the full request path.

## Verification pass condition

The repair is complete when a 1 GB test file uploads to 100%, appears on the server with the correct size, and the client log shows no 408, 413, 502, or 504 entries for that upload. Confirm the file opens from the web interface and that a second sync cycle does not re-upload it. If the file appears but the client keeps retrying, the assembly succeeded and the metadata sync failed — treat that as a separate queue issue.

## Backup and rollback

Before editing `config.php`, `php.ini`, or proxy configs, copy each file to a `.bak` name with a date. After the change, restart the relevant service and test. If the client or server fails to start, restore the `.bak` file, restart the service, and confirm the original behavior returns. Keep the test file out of production folders so a failed attempt does not leave a partial file in a shared directory.

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

## FAQ

### Why does the upload fail at 99% instead of partway through?

The client sends the file in chunks and only assembles them at the end. The 99% mark is the final assembly request, which is the longest single request and the one most likely to hit a proxy timeout or body limit. Earlier chunks are small and finish quickly, so they rarely fail.

### Does changing the chunk size on the client fix it?

Sometimes. If the server's `chunk_size` and the client's chunk setting disagree, the final assembly can be rejected. Matching them, or resetting both to default, is a safe first test. It will not fix a proxy timeout or a full disk.

### Can antivirus cause a large upload to fail on Windows?

Yes. Real-time scanning can lock the client's temporary chunk folder during assembly, producing a 423 or a generic failure. Excluding the Nextcloud client data directory from scanning is a standard check. Re-enable scanning after the test.

### Should I raise PHP limits or the proxy limit first?

Check the client log status code. A 413 points at a body limit, so check the proxy and PHP `post_max_size` first. A 408 or 504 points at a timeout, so raise the proxy read timeout and `max_execution_time` first. Changing both at once makes it harder to know which one fixed it.

If the failure persists across several machines and the logs show nothing reaching the server, the network path needs a closer look. You can [request a review of your setup](/#consult) with the logs and test results attached.
