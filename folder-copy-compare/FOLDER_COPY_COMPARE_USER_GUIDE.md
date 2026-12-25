# Folder Copy Compare User Guide

Current version: **v3.1.6 (Build 164 beta)**, released together with CopyTrust and Drop Verify, which carry the same build. Changes since 2.8.2: dropping folders on the Dock icon, and (build 60) Favourites with a quiet recheck and history.
Version history is in the release notes.

This guide covers the standalone **Folder Copy Compare** app — the original tool in the suite and the simplest way to answer: *did the copy work?*

## When to Use This App

Use Folder Copy Compare after you have already copied files with **any** tool:

- CopyTrust camera card ingest
- Archiware P5 Sync or P5 Archive restores
- A plain Finder copy or `cp -r`
- rsync, Hedge, ShotPut Pro, YoYotta, or any other copy tool
- Network transfers, NAS migrations, or external drive shuffles

No setup, no session, no artifacts — just drop two folders and compare.

## Two Modes

Folder Copy Compare has two modes, selectable from the **Compare | Subfolder Check** control at the top of the window:

- **Compare** — the original full file-by-file comparison. Drop two folders, scan, compare. See all differences down to individual files. Optionally add a **Reference** folder to compare across three locations. Save comparisons as named profiles using the bookmark button.
- **Subfolder Check** — a fast structural sanity check. Drop two folders, get a side-by-side view of their immediate subfolders with match indicators and stub file warnings. Click any row to drill down into a comparison of just that subfolder pair (Quick or Full Scan), then repair missing files or clean up P5 stubs in place.

Use Compare when you want a complete answer. Use Subfolder Check when you want a quick overview first — especially useful after Archiware P5 restores or any operation that works folder-by-folder.

**Drop folders on the Dock icon.** You do not need the window in front. Drop one or two folders on Folder Copy Compare's Dock icon (or on the app in Finder, or use **Open With** on a folder). The first folder fills the empty Source side and the next the Target side, in whichever mode is showing, and the window comes forward. Two folders dropped together become Source then Target. If both sides are already loaded, dropping one folder asks which to replace, and dropping two asks before replacing both. Files are ignored, a folder already loaded on the other side is not compared with itself, and anything beyond two folders is left out; the app says when it did any of this. It loads the folders as a drop on the drop zones does: in Compare mode you still click **Compare Folders**, and Subfolder Check starts its scan.

**Switching modes does not clear your drop zones.** Folders loaded in Compare mode are carried over when you switch to Subfolder Check, and vice versa. You can switch freely without re-dropping.

## Getting Started

### Compare mode

1. Launch `Folder Copy Compare`.
2. Make sure the mode is set to **Compare** (left segment, default).
3. Drop a **source** folder onto the left side.
4. Drop a **target** folder onto the right side.
5. Choose **Quick Scan** or **Full Scan**.
6. Click **Compare Folders**.

### Subfolder Check mode

1. Launch `Folder Copy Compare`.
2. Select **Subfolder Check** in the segment control.
3. Drop a **source** folder onto the left side.
4. Drop a **target** folder onto the right side.
5. A Phase 1 scan runs automatically — no button needed.
6. Review the subfolder table. Click any matched row to drill down.

**Tip:** If you already dropped folders in Compare mode, switching to Subfolder Check carries those folders over automatically and starts a Phase 1 scan immediately — no need to re-drop.

### Reference compare

1. In **Compare** mode, drop a source and target folder.
2. Click **Compare against a reference location** below the drop zones.
3. Drop a third folder onto the purple **Reference** zone.
4. Click **Compare All**.
5. Review the merged results table showing status across all three locations.

### Favourites: saving, rechecking and history

Saved comparisons are called **Favourites** (they were Saved Profiles, with a bookmark icon; existing ones carry over unchanged).

1. Set up a comparison (with or without a reference folder).
2. Click the **star** button next to the mode picker. With folders loaded, the drawer opens with a **Current comparison** card at the top showing the Source, Target and Reference on screen (in Subfolder Check, that mode's pair), a name already filled in, and **Add to Favourites**. If a comparison has finished, its result is saved with the favourite, so the new row does not say *Not checked yet*. If those folders are already a favourite, the card says so. (The **save** button beside the mode picker still adds the comparison, in Compare mode.) A red dot on the star means a favourite has drifted.
3. The list is below the card. Each row shows **Source**, **Target** and **Reference** on lines of their own (the folder and the one above it; hover for the full path), then the result and when it was found, so nothing is cut short in the narrower drawer (3.0.2 build 68).
4. **Recheck** (the circular arrow on a row) scans both folders quietly, with the pair's own Quick or Full mode, and records what it found: *Identical*, or a count of what is different or only on one side. It does not open the pair, and it can be cancelled. **Recheck All** does every favourite in turn.
5. Click **History** on a row to see the last 25 checks for that pair: date, mode and result. History holds counts only, no file names or paths. **Clear history** empties it for that pair.
6. **Load** opens the pair in the main window, as before, for the full table and for a reference (three-way) folder. A quiet recheck compares source and target only.
7. To watch for drift: click the **eye icon** on a favourite. You'll receive a macOS notification when files change. A recheck that runs clears the drift flag; one that could not run (a folder not mounted) says why and leaves it.

A date-only difference (same size, different modification date, usual in Quick mode between file systems) is shown but does not make a pair count as different.

### Switching between Compare and Subfolder Check, and the window size

Switching between **Compare** and **Subfolder Check** keeps what each mode already found when the two folders are the same, so going to Subfolder Check and back does not throw away a finished comparison (before 3.0.2 build 68 both were cleared on every switch). A mode's results are cleared only when the folders it is about to show are different. Changing the scan mode still clears them. Subfolder Check needs its own scan the first time, because it reads one level deep.

The title is one line and the drop zones are more compact, so the mode picker, the panels, the buttons and the results fit together. The smallest window is 760 by 700 points. Where the row of buttons (Reset, Cancel Scan, Rescan Source, Rescan Target, Refresh Comparison, Compare Folders) does not fit, the secondary ones become icons with tooltips and **Compare Folders** keeps its label.

## Scan Modes

- **Quick Scan** compares by file count, size, and date only — no hashing. Fast but cannot detect content changes where the file size and date are the same. Progress shows "Discovering files… N found" during enumeration, then "Scanning X% — N of M files" during processing.
- **Full Scan** hashes every file for content-level comparison. Use xxHash64 (default) for speed and MHL support. Progress shows "Discovering files… N found" during enumeration, then "Hashing X% — N of M files" during processing.

The active scan mode applies everywhere: Compare mode, Subfolder Check drill-downs, and per-file Hash Check all use the same setting.

## Settings

Open **Folder Copy Compare > Settings** (`⌘,`). Since 2.8.2 its tabs are listed down the left
side, with an **About** tab last and the version and build at the bottom. It configures:

- **Exclusions** — file and folder patterns to skip during scanning (grouped by category: Coding, File Storage, System, Media Files, Camera Card). Every visible checkbox is respected: checked patterns are skipped and unchecked patterns remain included. The **System** group is enabled by default and excludes OS-generated directories (`.Spotlight-V100`, `.fseventsd`, `.Trashes`, `@eaDir`, `System Volume Information`, etc.). Camera Card patterns such as `MISC`, `THMBNL`, `.THM`, and `.LRV` are optional and are not silently forced on. All pattern matching is case-insensitive.
- **Scan Options** — hidden files, symlink handling, hash algorithm, concurrency, and metadata cache. **Skip hidden files and folders** is enabled by default, excluding dot-prefixed items (e.g. `.git`, `.ssh`) from scans.

Scanner tests cover this behavior: enabled file/folder-name matches are skipped, unchecked patterns such as `.tmp` and `THMBNL` remain included, and hidden files are controlled only by the hidden-file toggle.

### Hash Algorithm

In **Settings > Scan Options > Hash Algorithm**, choose the algorithm used by Full Scan:

| Algorithm | Speed | MHL Support | Notes |
|-----------|-------|-------------|-------|
| **xxHash64** (default) | ~9.6 GB/s on Apple Silicon | Yes | Non-cryptographic and optimized for integrity checking. |
| **SHA-256** | ~200 MB/s | No | Slower cryptographic hash for workflows that require it. |

Switching algorithms invalidates cached hashes, so the next scan re-hashes all files.

## Comparison Results

After the scan completes, click **Compare Folders** to see:

| Status | Colour | Meaning |
|--------|--------|---------|
| **Missing in target** | Red | File exists in source but not in target |
| **Extra in target** | Blue | File exists in target but not in source |
| **Different content** | Orange | File exists in both places but content hashes differ |
| **Date Only Difference** | Yellow | File exists in both places, sizes match, but modification dates differ (Quick Scan only) |
| **Identical** | Green | File matches exactly |
| **Symlink** | Grey | Symbolic link — shown for reference, not included in difference counts |

A folder that cannot be read shows as **Different content**, with the reason in its details (3.1.6; before, it was
left out and the two sides could compare as identical). What it holds is unknown, so it is not offered for copying.
Files inside it on the readable side show as missing or extra. Give yourself access in **Finder ▸ Get Info**, then
use **Refresh Comparison**.

Use the per-file **Copy** button or **Copy All Missing** to sync differences. **Copy All Missing** copies files in smallest-to-largest order so the file counter starts moving immediately. Use **Refresh Comparison** to re-scan both folders and update results.

### Broken Symlink Recovery

Broken symlinks are common after archive restores, NAS migrations, and Final Cut Pro library moves. FCC now includes a guided recovery workflow that helps you identify those links, search likely replacement storage, and relink only after review.

Use **Recover Symlinks...** in the results toolbar when the current comparison contains one or more broken symbolic links.

1. Click **Recover Symlinks...**.
2. Choose one or more recovery roots to search. These can be restored media folders, archive targets, NAS shares, or any other location where the original files may now live.
3. FCC scans those roots recursively and groups the results by broken link path.
4. Review the ranked candidates:
   - **High** = exact filename match plus strong parent-path suffix match
   - **Medium** = exact filename match
   - **Low** = weaker extension-only resemblance
5. Use **Reveal Candidate** if you want to inspect a candidate in Finder first.
6. Click **Relink** on one row, or review several rows and use **Apply Selected**.
7. FCC rewrites only the broken symlink entry itself, then refreshes the active comparison so you can confirm the row clears.

> **Where this came from.** The recovery workflow started life as a standalone bash
> script that catalogued a folder, listed broken links, and suggested replacements by
> filename. Those scripts are published separately at
> [macvfx/SymlinkCheck](https://github.com/macvfx/SymlinkCheck) and remain useful when
> you want a quick, dependency-free check on a machine without FCC installed, or CSVs to
> work through by hand. FCC adds the part the script could not: confidence ranking and a
> reviewed relink.

### Recovery guardrails

- FCC does **not** mass-relink silently.
- FCC does **not** auto-apply low-confidence matches.
- FCC only relinks rows you explicitly approve.
- If a link cannot be rewritten, the row is left unchanged and the error is recorded in the recovery report/export fields.

### Recovery reporting

After running the recovery workflow, broken-symlink exports include:

- broken link path
- recorded target path
- selected candidate path
- confidence label
- recovery status
- recovery error, if any

### "Date Only Difference" — understanding filesystem-copy date differences

When a file is copied between filesystems (Finder copy, rsync, Archiware P5 restore, or any other tool), the modification date is often reset to the current time rather than preserved. A Quick Scan embeds the modification timestamp in its comparison hash, so two copies of the same file on different filesystems hash differently even though the content is byte-for-byte identical.

**Date Only Difference** surfaces this pattern as its own status instead of lumping it into **Different content**. An operator can immediately see that these pairs have matching sizes — a strong indicator of a harmless artefact — rather than investigating them as genuine data integrity issues.

Date Only Difference only appears in Quick Scan results. A Full Scan hashes content directly, so a Full Scan result of Identical means the files are provably identical, and Different means the content genuinely differs regardless of dates.

### Per-file Hash Check

If you want to confirm that a Date Only Difference pair is actually identical without running a full rescan, click the checkmark (✓) in the **Actions column** on that row.

- Source and target are hashed concurrently using the algorithm selected in Settings (xxHash64 or SHA-256).
- A spinner appears in the row while hashing. The result appears in the file detail panel:
  - **Identical** (green shield): content confirmed identical. The date difference is harmless.
  - **Different** (red shield): hashes differ — the files are genuinely different and warrant investigation.
  - **Failed** (grey): one or both files could not be read.
- The Hash Check button only appears on Date Only Difference rows. Rows that already carry full-scan hashes are already content-verified and do not need an additional check.

### Check All Hashes (Date Only Difference group)

To verify the entire Date Only Difference group without clicking each row individually, use **Check All (N)** — the link that appears below the Date Only Difference filter in the sidebar.

- Hashing runs **sequentially** — one file pair at a time — so disk I/O stays focused. Results appear row by row as each pair completes.
- Progress is shown inline as "N of M checked" with a spinner while running.
- A **Cancel** button stops the sequence after the current pair finishes. Partial results are preserved — the button reappears for the remaining unchecked items.

### Clean Windows Files

When a folder was previously used on Windows, it may contain system artifacts that are meaningless on macOS: `$RECYCLE.BIN` entries, `Desktop.ini`, `Thumbs.db`, `ehthumbs.db`, or `AUTORUN.INF`.

When any of these appear in the comparison, a **Clean Windows Files (N)** button appears in the compare toolbar.

- A confirmation dialog is shown before any files are moved.
- Files are sent to the **macOS Trash** (not permanently deleted — they can be recovered from Trash if needed).
- The comparison list refreshes automatically after cleanup. The button is hidden when no artifacts are present.

## MHL Menu

After a comparison completes, the **MHL** menu (shield icon) appears in the results bar, to the left of **Export Report**. It contains:

### Generate MHL

Available after a Full Scan with `xxHash64`. Choose one of:

- **Generate MHL — Source**: write an MHL into the source folder root
- **Generate MHL — Target**: write an MHL into the target folder root

The generated file is an **MHL v1.1** manifest with xxHash64 digests, file sizes, modification dates, and tool metadata.

MHL generation always rescans the folder before writing, so the manifest reflects the current state of the folder on disk — including any files copied since the last comparison.

If something cannot be read, the MHL is written without it and the message says **MHL Is Incomplete** and names it.

MHL generation is not available when using `SHA-256`, because MHL v1.1 requires xxHash64 digests.

### Verify MHL

Click **Verify MHL...** and select an existing `.mhl` file.

The app determines which scanned folder to verify based on the manifest location and reports:

- **Matched**: file hash matches the MHL entry
- **Mismatched**: file exists but does not match
- **Missing**: file listed in the MHL was not found

This is useful for verifying copies made by other tools or re-checking a previously generated manifest.

Both manifest generations are supported (v2.5.1): classic **MHL v1.x** (CopyTrust, Drop Verify, OffShoot, ShotPut Pro, YoYotta) and **ASC MHL v2.0** — the default output of Pomfort Silverstack 9+. For ASC MHL files stored in an `ascmhl/` subfolder, paths resolve against that folder's parent automatically.

## Subfolder Check Mode

### What it does

Subfolder Check examines the **immediate subfolders** of the source and target folder, aligns them by name, and gives you a quick side-by-side view of whether each pair looks right — before you spend time doing a full hash scan.

For each subfolder it shows:

| Column | What it means |
|--------|---------------|
| **Folder name** | The subfolder name. Shown on both sides if it exists on both; flagged as one-side-only if missing. |
| **Source / Target — Files** | Recursive file count inside that subfolder (not counting hidden files). |
| **Source / Target — Size** | Total size of all files in that subfolder. |
| **Source / Target — Stubs** | Count of `.p5a` and `.p5c` files — Archiware P5 archive stubs. If shown in orange, files in that folder may not be fully restored. |
| **Match** | Green = exact, Yellow = close, Red = different, Grey = exists only on one side. |

A summary bar above the table shows overall counts: Matched / Close / Different / One-side-only / Has-stubs.

### Match thresholds

Thresholds are intentionally loose to allow for legitimate differences (metadata files, receipts, logs added by a copy tool):

- **File count:** exact = Match; within ±5% = Close; beyond ±5% = Different.
- **Size:** exact = Match; within 2% or within 10 MB = Close; beyond = Different.
- A folder on either side that cannot be read makes the pair **Can’t read**, whatever the counts say.
- Both must be exact for a pair to show as Match. If either is only Close, the pair shows as Close.

### Archiware P5 stub files

When Archiware P5 archives a file to tape, it can replace the file on disk with a low-size **stub** — a placeholder that indicates the file is stored on tape but is not currently accessible. Stubs have `.p5a` (archive stub) or `.p5c` (cache stub) extensions.

Subfolder Check counts these separately and shows an orange warning badge when any are found. A high stub count means a folder has not been fully restored from the archive. Use this to catch cases where a P5 restore job completed with errors or was interrupted — the restored folder will have the right subfolder structure but some or all files will still be stubs rather than the real content.

A `Clean` action appears beside any side that contains stubs. `Clean` does not send files to Trash. Instead, it moves only `.p5a` and `.p5c` files into a same-storage cleanup root named `_P5 Stub Cleanup`, then places each cleanup run into its own timestamped session folder. The moved files keep their relative paths inside that session folder so they can be reviewed or restored later if needed.

While the move is in progress a spinner and "Moving stubs…" label appear in the summary bar. A confirmation alert appears when the operation finishes.

The `_P5 Stub Cleanup` folder itself appears in the overview after a clean run. The `Clean` button is intentionally not shown for that folder — stubs already moved there do not need to be cleaned again.

### Drill-down: compare one subfolder pair on demand

Clicking a row where both sides exist launches a **Phase 2 drill-down** — a comparison of just that subfolder pair.

- Phase 2 uses the file list captured during Phase 1 (no re-enumeration), so no extra disk scan is needed. On a fast local drive the comparison starts within a second.
- Results appear in the standard comparison view (missing, extra, different, date only, identical) with a **← Subfolder Overview** back button in the toolbar.
- The result is cached per scan mode. Navigating back and clicking the same row again is instant (unless you switch scan mode, which forces a fresh result).
- **Drill-down respects the active scan mode.** Quick Scan produces a near-instant size-and-date comparison using the metadata already captured in Phase 1 — no hashing required. Full Scan hashes every file for content accuracy. Use Quick Scan for a fast sanity check; switch to Full Scan when you need a verified answer.
- Switching scan mode (Quick ↔ Full) and clicking the same row again always runs a fresh comparison — the cache key encodes the mode.
- Only rows where both sides exist can be drilled into. One-side-only rows have no counterpart to compare against.

From the drill-down results you can:

- use per-file **Copy** for one missing item
- use **Copy All Missing** to repair all missing files in that subfolder pair
- click **Hash Check** on any Date Only row to verify content without a full rescan
- run **Recover Symlinks...** when the drill-down contains broken links and relink them without leaving Subfolder Check
- return to the overview after repair and see refreshed counts without manually resetting the mode

### What Subfolder Check does not do

- It only looks at **immediate subfolders** — one level deep. Files sitting directly in the root folder are not shown in the table.
- MHL generation is not available in Subfolder Check mode.
- Cleanup only moves `.p5a` and `.p5c` stub files. It does not delete non-stub files and does not permanently remove anything.

### Typical Subfolder Check workflow (Quick Scan triage)

```text
Drop source and target (e.g. a P5 restore job folder and its origin)
  -> Subfolder Check mode auto-scans (fast, no hashing)
  -> Review table for any red rows, missing subfolders, or stub warnings
  -> Click a suspicious row to drill down (Quick Scan — near-instant)
  -> Review missing, different, date-only, and identical file counts
  -> For any Date Only Difference rows, click Hash Check (shield) to confirm content
  -> Use Copy / Copy All Missing to repair missing files in that subfolder pair
  -> Use Clean on any side with P5 stubs to move them into _P5 Stub Cleanup
  -> Switch to Full Scan and re-drill if you need content-level verification
```

## Typical Workflows

### Basic compare and sync

```text
Drop source and target
  -> Full Scan (xxHash64)
  -> Compare Folders
  -> Copy All Missing
  -> Refresh Comparison
```

### Compare, copy, and generate MHL proof

This is the recommended workflow when you need to sync missing files and then prove integrity of the result. You do not need to manually refresh before generating the MHL — the app rescans the folder automatically.

```text
Drop source and target
  -> Full Scan (xxHash64)
  -> Compare Folders
  -> Copy All Missing
  -> MHL > Generate MHL — Target
  -> MHL > Verify MHL (select the MHL just created)
```

### Generate proof-of-integrity manifest

```text
Drop folder as source
  -> Full Scan (xxHash64)
  -> Compare Folders
  -> MHL > Generate MHL — Source
```

### Verify against existing MHL

```text
Drop folder as source
  -> Full Scan (xxHash64)
  -> Compare Folders
  -> MHL > Verify MHL
```

## Check for Updates

Folder Copy Compare checks GitHub Releases automatically at launch, at most once every 24 hours. The check is silent — no alert appears unless a newer release is found.

To check manually at any time, choose **Folder Copy Compare > Check for Updates…** from the menu bar.

- When a newer release is available, an alert shows the current and latest version numbers, release notes, and a **Download** button that opens the GitHub release page in your browser.
- When already up to date, the alert confirms the current version matches the latest release.
- No analytics or file download — only the version tag is fetched from GitHub.

## Help Menu

The **Help** menu contains three built-in workflow guides that open as independent reference windows:

- **Getting Started** — drop folders, scan modes, compare, copy, refresh, cancel behaviour.
- **Subfolder Check** — full guide to Subfolder Check mode: match indicators, P5 stubs, drill-down, Date Only, repair, and typical workflow.
- **MHL & Export Workflow** — MHL generation, the recommended copy-then-MHL order of operations, verification, and export.

## Keyboard Shortcuts

- `⌘K` — Compare Folders
- `⌘R` — Refresh Comparison
- `⌘⇧N` — Reset both folders
- `⌘,` — Settings
