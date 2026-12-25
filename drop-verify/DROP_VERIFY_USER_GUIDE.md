# Drop Verify User Guide

Current app version: **v3.1.6 (Build 164 beta)**. Drop Verify is released together with CopyTrust and Folder Copy Compare, which carry the same build. Build 60 changes its exclusion defaults (see Exclusions). Version history is in the release notes.

## External Codec Setup

The tested unsupported-format setup is:

- `ExifTool` for MXF and R3D metadata
- `ffmpeg` for MXF contact-sheet thumbnails
- `REDline` for R3D contact-sheet thumbnails

Recommended setup:
- Open `Drop Verify > Settings… > External Codecs`
- Turn on `Enable ExifTool metadata extraction`
- Use `Auto-Detect` or `Browse…` for `exiftool`
- Turn on `Enable external thumbnail codecs`
- Enable the `MXF` and `R3D` format toggles you want to test
- Use `Auto-Detect` or `Browse…` for:
  - `ffmpeg` when testing MXF
  - `REDline` when testing R3D

Expected branch behavior:
- ExifTool enriches MXF and R3D metadata in the contact sheet and CSV when enabled.
- HTML directory tree output is generated natively and does not require the external `tree` command.
- ffmpeg provides MXF thumbnails when enabled and valid.
- *New in 2.9.5:* if proxies or contact sheets are selected and ffmpeg is missing, Drop Verify says so before hashing starts; **Continue Without** carries on, **Cancel** stops. Verification and the MHL are not affected.
- *New in 2.9.5:* **Settings > Appearance** chooses Always Dark (default) or Follow System.
- REDline provides R3D thumbnails when enabled and valid.
- If ffmpeg or REDline fails, Drop Verify falls back to the placeholder behavior and logs the attempt.

## What Drop Verify Does

Drop Verify is a one-folder analysis tool.

You drag a folder into the app, choose the artifacts you want, and Drop Verify does only the work required for those selected outputs:

- `MHL (Media Hash List)`
- `Contact sheet PDF`
- `EXIF camera metadata CSV`
- `HTML directory tree` (optional project index or recursive tree output)
- `Proxy media` (optional edit-friendly MOV copies of the video files)

The MHL is the hash-producing trust artifact. If MHL is disabled, Drop Verify can still create CSV, contact sheet, or HTML tree/index outputs without hashing files.

### Package-safe receipt placement

If the analyzed root is a macOS package such as a Final Cut Pro
`Show Library.fcpbundle`, Drop Verify writes `Receipts` beside the
package. It does not modify the package contents. MHL, contact sheets, CSV,
HTML tree, manifests, retries, and Reveal Receipts all use the sibling folder.
Ordinary folders continue to receive `Receipts` inside the folder.

Since 2.7.7 that folder is shared with CopyTrust rather than a separate
`Drop Verify_Receipts` beside `CopyTrust_Receipts`; the placement rule above is unchanged, only
the name. A folder already holding one of the older names keeps using it.

The **MHL manifest** does not go in that folder. It is written to the dropped folder itself, beside
the files it describes, because its paths are relative to that folder — until 2.7.7 build 2 it went
into the receipts folder and every path resolved one level too deep. Beside a package it sits with
the receipts folder rather than inside the package, and each path carries the package's own folder
name so it still resolves.

## Basic Workflow

### 1. Open Drop Verify
- Launch the `Drop Verify` app target.

### 2. Review settings
- Open `Drop Verify > Settings…`. Since 2.8.2 its tabs — Outputs, Exclusions, External Codecs
  and About — are listed down the left side, and the version and build sit beside Done.
- Choose which artifacts should be written in the dropped folder:
  - `MHL (Media Hash List)`
  - `Contact sheet PDF (thumbnails and camera data)`
  - `EXIF camera metadata CSV (Spreadsheet)`
  - `HTML directory tree` (generated natively; no external `tree` command required)
  - `Generate proxy media after verify` (optional; off by default)
- Choose **Contact sheet layout**: Row (detailed metadata) or Grid (3×4 poster, 12 items per page).
- Optionally enable **Hide unsupported format placeholders** to omit files that cannot generate thumbnails (MXF, R3D, M2V, etc.) from the contact sheet PDF. These files still appear in the EXIF CSV and MHL.
- Optionally set **Split large contact sheets** (v2.5.4): **Off — single PDF** (default), or every **250 / 500 / 1,000** files. Folders over the limit are written as numbered PDFs (`…_part1of3.pdf`, `…_part2of3.pdf`, …), each with a "Part x of y — files a–b" line in the header.
- Optionally enable **ExifTool metadata extraction** and **external thumbnail codecs** for MXF and R3D (see External Codec Setup above).
- Optionally enable export to an extra export folder.
- Leave `Exclude hidden files` enabled unless you explicitly need hidden content scanned.
- In `Settings > Exclusions`, leave generated-artifact exclusions enabled unless you want prior receipt/MHL/report outputs included in a later scan. Camera Card exclusions are optional and are used only when checked.

### 3. Drop a folder
- Drag one folder onto the main Drop Verify window.
- Or click `Choose Folder`.

Drop Verify scans recursively. When MHL output is enabled, every included regular file is
hashed and documented — camera XML sidecars, databases, support files and thumbnail folders
are part of the trust record alongside picture and sound. Media classification is used only
for contact-sheet, metadata CSV and proxy work.

Exception: if the only enabled output is `HTML directory tree`, Drop Verify skips media scanning, hashing, and metadata extraction, then generates the requested folder tree/index directly.

### 4. Wait for artifact generation
The app runs only the stages needed for the selected outputs:

- inventory all included regular files when MHL output is selected
- scan media files when CSV, contact sheet, or proxy output is selected
- hash every included regular file when MHL output is selected
- extract image/video metadata when CSV or contact sheet output needs it
- write CSV when enabled
- render contact sheet PDF when enabled
- generate HTML directory tree/index when enabled
- write/export selected artifacts

Use the **Cancel** button in the header bar to stop at any time without quitting the app. When a hashing run is cancelled, a partial session manifest is saved recording which files were verified before the cancellation. A **Reveal Manifest** button appears in the status card to open it. Runs that do not produce hashes do not write a session manifest.

**Read-only media:** If the dropped folder is on read-only media (locked SD card, encrypted drive, write-protected volume), Drop Verify detects this before scanning and prompts you to choose an export folder. If an export folder is already configured in Settings, artifacts are written there automatically — the export folder is revealed in Finder when done, and artifact rows show an "Exported" badge with clickable links to the exported files.

### 5. Review artifacts
If local output is enabled, artifacts are written into:

- `Receipts/` — receipts, logs, contact sheet, CSV, HTML tree, proxy evidence
- the dropped folder itself — **the MHL manifest only**, because its paths are relative to that
  folder and a manifest one level below them resolves nothing

You can open individual artifacts from the app after generation.

**Per-artifact status and retry (v2.5.5).** The Contact Sheet, Metadata CSV, and
Project Tree HTML each generate independently and show their own status
(generating → done / nothing to do / failed). If one fails, the others still
complete — click that row's **Retry** to regenerate just that artifact, or
**Rebuild All** to regenerate the whole set. Retry reuses the folder scan and
hashes already computed, so it does not re-read or re-hash the media, and it
re-exports to your export folder when one is configured. The MHL is part of the
hash/verify pass and has no separate Retry.

**Read-only sources on retry.** If the dropped folder is read-only (a locked
camera card or a folder with no write permission), a retry never fails for lack
of a place to write: it uses your configured **export folder** if one is set,
otherwise it falls back to a default writable location (`/Users/Shared`, or
`/private/tmp` if that is unavailable). The chosen location is shown in the run
status and written to the session log, and the artifact row's link opens the
file there.

> Rebuilding the **contact sheet** still needs the source media to be readable
> to make thumbnails. If the card has been physically ejected, re-insert it
> before retrying the contact sheet; the CSV and tree do not need the media
> re-read.

## What Each Artifact Is For

### MHL (Media Hash List)
- Industry-standard manifest of file hashes
- Useful for later verification and handoff records
- Enabling MHL is what makes Drop Verify hash every included regular file and write a session manifest

### Contact sheet PDF
- Quick visual summary of media found in the dropped folder
- Includes thumbnails and camera/media metadata
- Two layout styles: **Row** (one clip per row with detailed metadata) or **Grid** (3×4 poster, 12 items per page with single thumbnail + caption per item)
- In the stable release, professional and legacy formats (MXF, R3D, BRAW, ARRIRAW, CinemaDNG, M2V, M2T, M2TS, VOB) appear with "No Preview" placeholders and the file type name unless hidden.
- When external codecs are configured, MXF can show real ffmpeg thumbnails and R3D can show real REDline thumbnails while still using ExifTool-backed metadata.
- REDline validation recognizes working installs, R3D contact-sheet thumbnails render at a practical size, and crowded unsupported-format metadata blocks are trimmed in the PDF.
- Header shows a summary when files could not be previewed (e.g. "2 files without preview (MXF: 1, R3D: 1)")
- Footer shows "Drop Verify" branding (CopyTrust contact sheets show "CopyTrust")
- **Split large contact sheets** (v2.5.4): when a split limit is set and the folder exceeds it, output is multiple numbered PDFs instead of one very large one. Each part's header identifies its part number and file range; the extra export folder receives every part. The header's total-size figure is the size of the scanned media, not of the PDF itself.

### Opening a folder from another app

*New in 3.0.8.* A folder opened with Drop Verify from outside (CopyTrust's **Tools ▸ Check Folder in
Drop Verify**, Finder's Open With, or a folder dropped on the Dock icon) is checked as if it had
been dropped on the window. Before, Drop Verify launched and did nothing with it. If a folder is
already being checked, Drop Verify asks before stopping it.

### EXIF camera metadata CSV
- Spreadsheet-friendly export of file path and metadata fields
- Intended for reporting, sorting, and review in Numbers, Excel, or Google Sheets
- When ExifTool is configured, CSV output also includes richer ExifTool-backed fields such as start timecode, audio sample rate, audio bit depth, and firmware/application version where available for MXF and R3D
- The current testing build can also populate fields such as `VideoFormat`, `ReelNumber`, `CameraSerialNumber`, `StorageModel`, and `StorageSerialNumber` where ExifTool provides them.
- *New in 2.9.8:* camera make, model, lens, serial, firmware and start timecode also come from the camera's sidecar file (Sony, Canon) and ffprobe, not only AVFoundation and ExifTool. The file is named `<folder>_metadata_<stamp>.csv`, and five columns say where each row's values came from: `DateNote`, `DateBasis`, `DateTakenWallClock`, `MetadataSources` and `MetadataNote`. **Read the CSV by column name, not position.** The contact sheet shows the lens, the serial, the date's clock and which tools supplied it.
- *New in 3.0.8:* audio files (WAV, AIFF, CAF, FLAC, MP3, M4A, and sound-library files with no extension, recognised from their first bytes) get a row with `MediaKind` `audio`: channels, sample rate, bit depth, codec, duration and bitrate. What AVFoundation, ExifTool and ffprobe leave blank is read with macOS's built-in `afinfo`, credited in `MetadataSources`. Audio files are not put on the contact sheet.
- CSV can be generated without MHL. In that mode Drop Verify indexes media and reads metadata, but does not hash files.

### HTML directory tree
- HTML view of the folder's directory structure
- Opens in any web browser — self-contained, no external dependencies
- **Project summary index** generates a lightweight top-level project index directly in Drop Verify.
- **One HTML per top-level folder** generates an index plus one recursive HTML tree for each immediate subfolder. This is the recommended recursive mode for very large projects and network shares.
- **Entire project** generates one recursive HTML tree for the whole dropped folder. Use it only when a single complete tree file is required.
- Recursive modes use native file enumeration and render collapsible `<details>` elements for directories. No HTML tree mode requires the external `tree` command.
- For very large project folders or slow network shares, use **Project summary index** or **One HTML per top-level folder** rather than **Entire project** unless a single complete tree file is required.
- If HTML directory tree is the only enabled output, Drop Verify skips media hashing and metadata analysis entirely. This is the fastest way to create a project folder summary.

### Proxy media

*New in 2.7.2.* Edit-friendly MOV copies of the video files in the dropped folder — for
cutting, review, or sending on while the originals stay where they are. The same feature,
codecs and settings as CopyTrust's Proxy Media.

- Enable **Generate proxy media after verify** in Settings, then choose the **Codec**
  (HEVC / H.264) and **Frame size** (12.5%, 25%, 50%).
- **Create Final Cut Proxy Media dated folder** writes to
  `Final Cut Proxy Media/YYYY-MM-DD/…/OriginalFileName.mov`, keeping the original basename
  that Final Cut Pro requires for relinking. Otherwise output goes to
  `Drop Verify_Proxies/…/OriginalFileName.mov`.
- *New in 2.9.3:* a **Final Cut Relink Aliases** folder is written beside the proxies —
  Finder aliases named exactly like the originals, each opening its proxy. Final Cut's
  Locate All matches by filename and will not match `clip.mov` to `clip.MP4`, so in Final Cut
  choose **Relink Files > Proxy Media**, click **All**, then **Locate All**, and pick that
  folder to relink every proxy at once. Final Cut keeps the proxies' own paths, so the folder
  can be deleted afterwards. Nothing is written inside a `.fcpbundle`.
- Progress is reported per clip — *"Proxy 3 of 8 — clip.mov — 42% · 1.85× · ~2m 10s
  remaining"* — so a long encode never looks like a hang.
- Each run writes evidence to `Receipts/`, named `<folder>_proxy-receipt_<stamp>` (before 2.9.8 it was in a `Proxy Media` subfolder): a JSON receipt, a
  readable summary, and an encode log, recording operator, codec, scale, the ffmpeg and
  ffprobe used, and per-clip original-vs-proxy validation.

Three things worth knowing:

- **Only files that passed verification get a proxy.** Enabling proxies therefore hashes
  the media even when MHL is off — otherwise a proxy would imply trust that nothing had
  established.
- **Proxies are never copied to the export folder.** They are footage, not evidence, and
  belong beside the media they were made from. The proxy *receipt* is evidence and does
  travel.
- **A clip that fails to encode is reported and skipped.** It never costs the proxies that
  succeeded and never changes the verified result.

Encoding is much slower than the other artifacts, which is why it is off by default.

## Exclusions

Drop Verify excludes:

- hidden files by default
- the **System** group by default (`.DS_Store`, `Thumbs.db`, and from 3.0.19 Synology's `@eaDir` folders, which hold thumbnail files named like the real clips)
- anything else only if you tick it: from build 60 the Receipts & Manifests rows (`Receipts`, `Drop Verify_Receipts`, `CopyTrust_Receipts`, any `.mhl`, `contactsheet_`, `dropverify_`) start **unchecked**, like CopyTrust's
- built-in or custom patterns enabled in Drop Verify Settings

**Note.** With those rows unchecked, verifying the same folder a second time hashes Drop Verify's own earlier `Receipts` folder and `.mhl`, and a manifest another tool wrote is hashed too. Tick the Receipts & Manifests rows if you want a re-verify to ignore Drop Verify's own output. A saved list keeps what it had, so this changes fresh installs and resets only.

Use the `Exclusions` tab in Settings to add or remove patterns. Every visible checkbox is respected: checked patterns are skipped, unchecked patterns remain included.

The Camera Card group includes optional patterns for common card-side folders and sidecar/proxy files: `MISC`, `THMBNL`, `BACKUP`, `CLIPINF`, `.THM`, `.LRV`, `.SCR`, `.db`, and `.Db`. These are disabled by default. If `THMBNL` is unchecked, the folder and its files enter the MHL inventory; if it is checked, the complete folder is skipped. Drop Verify therefore presents a mandatory warning naming every active Camera Card exclusion before work starts. The warning cannot be suppressed. Cancelling it creates no hashes or MHL, and continuing is recorded in Run Status, Settings and the session log.

## Folders That Cannot Be Read

From 3.1.6, if Drop Verify cannot open a folder inside the one you dropped, the run ends with **Finished with a
problem** and names the folder. Nothing in it is in the MHL. Before, it was left out without a word. The manifest
says `completed_with_errors`, Recent Projects marks the run **Partial**, and the log gives the reason.

Fix the access in **Finder ▸ Get Info ▸ Sharing & Permissions**, or try another reader or cable, and drop the
folder again. To leave the folder out on purpose, add it in **Settings ▸ Exclusions**. If the dropped folder itself
cannot be opened, the run stops with an error.

## Expected Artifact Filenames

From 2.9.8 build 43, Drop Verify names every file in `Receipts` by the same rule as CopyTrust,
`<folderName>_<kind>_<stamp>.<ext>`, flat in the one folder, with one stamp for the run. (Earlier
builds used a subject-first pattern with `_dropverify_` in the name. Files made by an earlier build keep
the names they were given, and are still read.) The full list is in CopyTrust's receipts notes, available on request.

| Artifact | Filename example |
|----------|-----------------|
| MHL | `Drop Verify - 2026-06-07 at 15.19.19 - LiveCam.mhl` |
| Contact Sheet | `LiveCam_contactsheet_2026-06-07-151919.pdf` |
| EXIF CSV | `LiveCam_metadata_2026-06-07-151919.csv` |
| HTML Tree / Index | `LiveCam_tree_2026-06-07-151919.html` (and `LiveCam-<folder>_tree_…html` per top-level folder) |
| Session Manifest | `LiveCam_manifest_2026-06-07-151919.json` |
| Proxy receipt | `LiveCam_proxy-receipt_2026-06-07-151919.json` (and `.txt`, `.log`) |

When "One HTML per top-level folder" mode is selected, each immediate subfolder produces its own HTML tree file and the generated subject-first index links to those files. The index file is shown as the clickable HTML artifact in the Artifacts card. Legacy pre-Build-5 filenames are still recognized.

## Output Locations

### Write in dropped folder
When enabled, Drop Verify writes selected outputs into the dropped folder under:

- `Receipts/`

### Extra export folder
When enabled, the app also copies a run's evidence to a separate export folder you choose in Settings. Each run gets its own folder:

- `Receipts/{folderName}_{yyyy-MM-dd-HHmmss}/` — the timestamp is when the run started

It holds the MHL, contact sheet, metadata CSV, HTML tree, proxy receipts, the session manifest and the session log (`session_{ID}.log`). Proxies themselves are not copied.

From 3.0.6 build 81:

- **Where a run exports is fixed when the run starts.** Turning the export off, or choosing another folder, while a run is in progress applies to the next run, not the one under way.
- **The folder is created before hashing starts**, with the session log in it, and the log is refreshed when the run ends.
- **A cancelled or failed run still exports** its session log, and the partial manifest when a hashing run was cancelled.
- **Read-only media** writes the session manifest into the same run folder as the artifacts.
- **Retry and Rebuild** export into the folder the run itself used.

### Session manifest
When MHL/hash output is enabled, Drop Verify writes a session manifest:

- `Receipts/{folderName}_manifest_{timestamp}.json`

The manifest records every verified file with path, size, and xxHash64 hash. On cancellation during a hashing run, it captures which files were verified before the cancel (`"status": "cancelled"`). The JSON uses `filesVerified` / `bytesVerified` keys (distinct from CopyTrust's `filesCopied` / `bytesCopied`).

If MHL is disabled, Drop Verify skips file hashing and does not write a session manifest. The session log records `Manifest skipped - MHL/hash output is disabled.`

## Session Logs

Drop Verify writes per-session log files to:

- the app's Application Support folder
- sandboxed builds use a containerized path such as `~/Library/Containers/com.dropverify.app/Data/Library/Application Support/Drop Verify/logs/{SESSION_TAG}/session_{SESSION_TAG}.log`

Each log captures the full timeline of a run: session start, folder path, scan results, file counts, artifact paths, errors, cancellation, and completion. Use the in-app `Reveal Logs` button to open the current run's log folder when troubleshooting.

If Drop Verify cannot create or write the session log, the run can still finish normally. In that case the app shows a non-fatal warning in the `Run Status` card so logging problems are visible without being confused with artifact-generation failures. The `Reveal Logs` button lives in the `Artifacts` section whenever a log directory is available.

For stuck or ambiguous runs, see [Drop Verify Troubleshooting](DROP_VERIFY_TROUBLESHOOTING.md). It includes the process, child-command, sample, `lsof`, log-tail, and artifact-check commands used to distinguish a still-running job from a stuck optional artifact.

## Remote Notifications

Drop Verify can send a push to your phone or a chat channel when a folder has been processed, or when it stops before finishing. It is off until you switch it on in **Settings > Notifications**.

- **Service.** Pushover (an application token from pushover.net/apps and your user key) or a JSON webhook. A webhook URL must be `https`, or `http` to a machine on your own network.
- **When a folder has been processed.** "Drop Verify: finished", or "finished with problems" when an output (contact sheet, CSV, HTML tree, proxies) failed. The message gives the number of files processed and, if any, the number of outputs that failed.
- **Only if it took at least N seconds.** A small folder does not send a push seconds after you drop it. The default is 30 seconds; set 0 to always send.
- **When Drop Verify stops before finishing.** Sent on an error, whatever the duration. Cancelling a run yourself sends nothing.

A message carries a fixed sentence and counts, with the optional station name you choose. It never contains a folder, project or file name, or a path. The token, user key and webhook URL are kept in the Keychain, separate from CopyTrust's, so setting one app up does not change the other. **Save and send test** sends a sample "finished" message and says whether the service accepted it.

The JSON webhook receives `app` ("Drop Verify"), `event` (`runFinished` or `runFailed`), `title`, `message`, `priority`, `issues`, `files_processed` when known, `station`, a random `sender_id` and a unique `event_id`.

Drop Verify does not send live progress to a CopyTrust Monitor Hub; that is CopyTrust only.

## In-App Help

Use the **Help > Drop Verify Help** menu to open a built-in help sheet covering quick start, artifact descriptions, HTML tree setup, external codec configuration, output options, and remote notifications. The Help menu also includes a link to **code.matx.ca**.

## Notes

- Drop Verify MHLs document every included regular file; contact sheets, metadata CSVs, and proxies remain media-focused.
- Tree-only runs are folder-focused and do not require media files or hashes.
- Hidden files are excluded by default.
- Exclusion checkboxes are operator-controlled; Camera Card patterns are disabled by default and require a visible pre-run confirmation when enabled.
- The app is intended for post-copy verification/reporting, not multi-destination ingest.
