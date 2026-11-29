---
title: "How to Resolve Nextcloud Conflicted Copies Safely"
description: "Resolve Nextcloud conflicted copies without losing either version: back up both files, compare them, merge manually, and retest with a controlled sync file."
seo_title: "How to Resolve Nextcloud Conflicted Copies Safely"
seo_description: "Resolve Nextcloud conflicted copies without losing either version: back up both files, compare them, merge manually, and retest with a controlled sync file."
keywords:
  - "How to Resolve Nextcloud Conflicted Copies Safely"
date: 2026-11-14T19:21:33+08:00
publishDate: 2026-11-14T19:21:33+08:00
draft: false
categories:
  - "File Sync"
category_slug: "file-sync"
---

A Nextcloud conflict copy means two versions of the same file changed before the client could merge them. The safe response is not to delete the copy that looks older. Preserve both versions, compare the actual content, merge the intended result, and prove the fix with a test file before returning to normal work.

## 1. Stop and back up both versions

Pause the Windows Nextcloud client, or disconnect the affected folder from sync, before touching either file.

Create a dated backup folder outside the sync tree, for example:

```text
D:\Nextcloud-conflict-backup\2026-11-14\
```

Copy both the original file and the `(conflicted copy ...)` file into that folder. Keep the original names or add `original` and `conflict` suffixes. Do not delete either copy yet.

If the files are important, record their sizes and modified times, and open both to confirm they are readable. A backup that cannot be opened is not a usable backup.

## 2. Compare the two versions

Compare more than the filenames:

- Open both files side by side.
- Check the modified date and time on each copy.
- Compare paragraph, row, or page counts.
- Search for the specific edit you remember making.
- For documents, use the editor's compare or track-changes view if available.

A newer timestamp is a clue, not proof that its content is complete. The conflict copy may contain only one paragraph, while the original may contain the rest of the document.

## 3. Merge manually

Create a new working copy from the version that contains the most useful complete content.

Then add the missing sections from the other version by hand. Do not use “keep newest” as the only merge rule when both files contain different edits.

Save the merged file under a temporary name first:

```text
report-merged-draft.docx
```

Open it again and check:

- headings and formatting;
- tables, formulas, or embedded images;
- the specific text from both versions;
- page count and file size against both backups.

## 4. Put the merged file back into place

Rename the old original to a dated backup name, then rename the merged draft to the original filename. Keep both backups until the sync test passes.

Resume the Nextcloud client and let it finish uploading. Do not edit the file again while the client is still processing it.

## 5. Retest with a controlled file

Create a small test file in the same folder:

```text
sync-conflict-test.txt
```

Let it sync to the server, then edit it only on the Windows client and wait for the upload to finish. Next, edit the server copy once and let the client download that change. The expected result is one updated file, not a new conflict copy.

Also restart the Nextcloud client and repeat the test once. A fix that only survives one sync cycle is not yet proven.

## 6. If conflict copies return

Check these in order:

1. The Windows folder is not read-only and the sync account can write to the server folder.
2. The server folder is not locked by another user or process.
3. The PC and server clocks are reasonably close.
4. Both sides are not editing the same file at the same time out of habit.
5. The client is fully up to date and is not paused.

If the same test file creates another conflict copy after these checks, keep the backups and collect the client log and the exact sync timestamps before changing server settings.

For a client that is stuck before it reaches the conflict stage, use the separate [Waiting for Sync troubleshooting guide](/guides/nextcloud-file-sync-help-nextcloud-sync-stuck-1794652098-1/).

![Network server cabling representing the Nextcloud storage backend](/images/service-detail-960.webp "Nextcloud two-way sync verification")

[Ask for help](/#consult).
