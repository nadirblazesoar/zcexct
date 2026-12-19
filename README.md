> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

<h1 align="center">Hedge - File Integrity and Backup Verification for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-44cc11?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Hedge: file integrity, snapshot verification, hash corruption detection, and restore points</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Hedge on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://bozkurt2002.github.io/hedge/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Hedge

Hedge is a Windows desktop app that verifies backup snapshots, detects corruption through hash comparison, and manages restore points for local and external drives.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit, 21H2) | Windows 11 (64-bit, 23H2) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz |
| RAM | 4 GB | 8 GB |
| Network | Local drive access | Gigabit LAN or USB 3.0 |
| Storage | 500 MB free for app and logs | SSD with 10 GB free for hash databases |
| Snapshot source | NTFS, exFAT, or ReFS volume | NTFS with USN journal enabled |

## Recipes

### Recipe 1: Verify a completed backup snapshot

Confirm that a snapshot written to an external drive matches its source hashes.

1. Open Hedge, then select the snapshot under **Snapshots** in the left pane.
2. Click **Verify Now** on the toolbar to open the verification dialog.
3. Select **Full hash comparison**, then choose the source volume from the dropdown.
4. Click **Run** and wait for the summary badge to turn green.

**Gotcha:** Verification reads every file, so a 2 TB snapshot on a USB 3.0 drive can take several hours. Schedule it overnight.

### Recipe 2: Schedule weekly snapshot verification

Set up a recurring check so silent corruption gets caught between manual runs.

1. In Hedge, open **Schedules** and click **New Schedule**.
2. Name the task, set the trigger to **Weekly**, and choose a night and time.
3. Under **Action**, select **Verify snapshot** and choose the target snapshot.
4. Turn on **Run missed schedule on next launch**, then click **Save**.

**Gotcha:** If the target drive is unplugged when the trigger fires, the run is skipped unless the missed-schedule toggle is on.

### Recipe 3: Run a hash scan to detect corruption

Scan a folder tree on a live drive for hash mismatches against its stored baseline.

1. Open **Integrity** and click **New Scan**.
2. Under **Scan roots**, add the folders you want to baseline.
3. Select **SHA-256** as the hash algorithm and click **Build Baseline**.
4. When the baseline finishes, click **Compare** to flag mismatched files.
**Gotcha:** The baseline must be built before files change; scanning first and baselining later flags your own edits as corruption.

### Recipe 4: Create a restore point before a risky operation

Capture a known-good state so you can roll back if a migration or cleanup goes wrong.

1. Open **Restore Points** and click **Create Restore Point**.
2. Select the volume and confirm the snapshot destination.
3. Add a label like "pre-migration" and click **Create**.
4. Wait for the progress bar to finish and confirm the entry appears in the list.

**Gotcha:** Restore points consume space on the destination drive; set a retention policy so old points are pruned automatically.
​
### Recipe 5: Restore files from a verified restore point

Recover one or more files from a point that passed verification.

1. In **Restore Points**, select the point and click **Browse Contents**.
2. Tick the files or folders you need, then click **Restore Selected**.
3. Pick an output folder under **Restore to** and choose **Overwrite** or **Keep both**.
4. Click **Start Restore** and review the completion log.

**Gotcha:** A restore point marked "unverified" may contain corrupted blocks. Run Recipe 1 on it before restoring.

### Recipe 6: Export a verification report

Produce a traceable record of a verification run for auditing or support.

1. Open the **History** tab and select the verification run you want.
2. Click **Export** and choose **CSV** or **HTML** from the dropdown.
3. Set the destination folder and include the hash manifest if prompted.
4. Click **Save** and open the file to confirm the run ID and timestamp.

**Gotcha:** CSV exports truncate large path lists at 32,000 characters per cell. Use HTML for very deep folder trees.

## FAQ

### How does Hedge decide a file is corrupted?

Hedge compares the stored hash from a baseline or snapshot manifest against a freshly computed hash of the current file. Any mismatch in size or digest marks the file as corrupted or modified.

### Can Hedge verify snapshots while the source drive is in use?

Yes, Hedge reads source files in shared mode, but files being actively written during verification can appear mismatched. Pause writes on the source volume for the cleanest results.

### Where does Hedge store hash databases and restore point metadata?

Hedge keeps hash databases and restore point metadata in its app data folder by default, and lets you relocate both to an external drive from **Settings > Storage**.

### What happens if a scheduled verification fails mid-run?

A failed run is logged with the partial results, and the snapshot is flagged as **Incomplete** in the Snapshots list. Re-run verification manually after checking drive connections.

## Notes

Hedge is a product of Hedge. Windows, NTFS, exFAT, and ReFS are trademarks of Microsoft Corporation. File system behavior may differ across Windows builds; confirm hash algorithm support for your drive format before relying on automated verification.

<!-- m:7545f7e7b5 -->



---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
