# Drop Verify

Current app version: **v3.0.13 (Build 108 beta)**. Drop Verify is released together with CopyTrust and Folder Copy Compare, which carry the same build. Build 60 changes its exclusion defaults (below). Version history is in the release notes.

`Drop Verify` is a lightweight macOS app target for one-folder trust reporting and directory summaries.

Drop a folder onto the app, choose the outputs you want, and it will generate only those selected artifacts:

- `MHL (Media Hash List)`
- `Contact sheet PDF`
- `EXIF camera metadata CSV`
- `HTML directory tree` (optional project index or recursive tree output)

It is designed as a simpler sibling to `CopyTrust`, for situations where you want trust artifacts and metadata reports without the full multi-destination ingest workflow.

The MHL option is what triggers file hashing. If MHL is disabled, CSV/contact-sheet report runs can skip hashes, and HTML-tree-only runs skip media scanning, hashing, and metadata extraction entirely.

Drop Verify can also use:
- `ExifTool` for richer unsupported and sparse-video metadata
- `ffmpeg` for real MXF and MPEG-2 family contact-sheet thumbnails
- `REDline` for real R3D contact-sheet thumbnails

## External Codec Setup

Recommended operator setup:

- Open `Drop Verify > Settings… > External Codecs`
- Enable `ExifTool metadata extraction`
- Use `Auto-Detect` or `Browse…` to select `exiftool`
- Enable `External thumbnail codecs`
- Enable `MXF`, `M2V`, `M2T`, `M2TS`, `VOB`, and/or `R3D`
- Use:
  - `ffmpeg` for MXF and MPEG-2 family thumbnails
  - `REDline` for R3D thumbnails

### HTML directory output

Drop Verify generates collapsible HTML directory listings natively. The external `tree` command is no longer required.

Setup:
1. Open `Settings > Outputs` and enable `HTML directory tree`
2. Choose mode: `Project summary index`, `One HTML per top-level folder`, or `Entire project`

`Project summary index` creates a lightweight top-level index. Recursive modes use native file enumeration to build self-contained HTML files with collapsible `<details>` elements for directories.

Current expected results:
- `MXF` = ExifTool metadata + ffmpeg thumbnails
- `M2V`, `M2T`, `M2TS`, `VOB` = ExifTool metadata + ffmpeg thumbnails
- `R3D` = ExifTool metadata + REDline thumbnails
- `WMV` and similar sparse/no-preview formats = better metadata, full filename display, and clearer no-preview reasons
- if an external thumbnail tool fails, Drop Verify falls back to placeholders and logs the attempt

## What It Scans

- Every regular file for MHL/hash output, including camera XML sidecars, databases, support files, and thumbnail folders
- Media files for contact-sheet, metadata CSV, and proxy processing
- Recursive folder scan
- Hidden files excluded by default
- User-configurable exclusion patterns
- Camera Card exclusion patterns are optional and disabled by default: `MISC`, `THMBNL`, `BACKUP`, `CLIPINF`, `.THM`, `.LRV`, `.SCR`, `.db`, and `.Db`
- Checked exclusions are skipped; unchecked exclusions remain included

Tree-only exception: if `HTML directory tree` is the only selected output, Drop Verify does not build a hash/media inventory. It generates the requested folder index/tree directly with native file enumeration. No external `tree` command is required.

## Outputs

By default, Drop Verify writes artifacts into an ordinary dropped folder inside:

- `Receipts/`

**The MHL manifest is the exception, and belongs at the top of the folder it describes.** A
manifest's paths are relative to its own location, so one written into `Receipts/` while describing
the folder above it resolves every path one level too deep — which is what happened until 2.7.7
build 2. It is now written to the dropped folder itself, beside the files it covers, which is what
MHL's own convention expects and what every reader assumes. For a package root it goes beside the
package, with each path carrying the package's folder name.

The rest — receipts, logs, contact sheet, CSV, HTML tree, proxy evidence — is in `Receipts/`.
This is the same folder CopyTrust writes into, shared since 2.7.7 — a folder both apps had
touched used to carry `Drop Verify_Receipts` and `CopyTrust_Receipts` side by side, neither name
saying what was inside. The files are already named by the app that wrote them (`dropverify_…`,
`receipt_…`, `ingest_…`). A folder that already holds one of the older names keeps using it.

Package exception: when the analyzed root is a macOS package such as
`Show Library.fcpbundle`, the receipt folder is created beside the package.
Drop Verify does not modify package contents. MHL, PDF, CSV, HTML, manifests,
retry, history, and Reveal Receipts use the sibling folder.

Disabled outputs are not generated. For example:
- MHL on = hashes for every included regular file + MHL + session manifest
- CSV only = media index + metadata CSV, no file hashes
- Contact sheet only = media index + thumbnails/metadata, no file hashes
- HTML tree only = folder tree/index, no media scan and no hashes

Artifact filenames follow the pattern `dropverify_<type>_<folderName>_<date-time>.<ext>`:
- `Drop Verify - 2026-06-07 at 15.19.19 - LiveCam.mhl` (MHL keeps its industry-style name)
- `LiveCam_2026-06-07-151919_dropverify_contactsheet.pdf`
- `LiveCam_2026-06-07-151919_dropverify_exif.csv`
- `LiveCam_2026-06-07-151919_dropverify_tree.html`

  Older `dropverify_<type>_<subject>_<stamp>` / `tree_…` names are still recognized.

**Split large contact sheets:** a folder over the configured limit (Off, or every 250 / 500 / 1,000 files) is written as numbered part PDFs (`…_part1of3.pdf`), each with a "Part x of y — files a–b" header line. Same thumbnails, EXIF, header and footer — only how many PDFs carry them. The extra export folder receives every part.

It can also mirror a run's evidence — artifacts, session manifest and session log — to a separate export folder if enabled in Settings. The destination is fixed when the run starts, and a cancelled or failed run still leaves its log there (3.0.6 build 81).

**Read-only media:** If the dropped folder is on read-only media (e.g. a locked SD card, encrypted external drive, or write-protected volume), Drop Verify detects this automatically and prompts you to choose an export folder. If an export folder is already configured, artifacts are written there without prompting.

## Settings

Drop Verify includes settings for:

- `MHL (Media Hash List)`
- `Contact sheet PDF (thumbnails and camera data)` — row or grid layout
- `EXIF camera metadata CSV (Spreadsheet)`
- `HTML directory tree` — lightweight project index or collapsible HTML view of folder structure
- `ExifTool metadata extraction` for unsupported/professional formats and sparse video formats such as MXF, R3D, MPEG-2 family files, and WMV
- `External thumbnail codecs` (currently branch-tested for MXF and MPEG-2 family via ffmpeg and R3D via REDline)
- contact sheet layout style (Row or Grid 3×4)
- hide unsupported format placeholders from contact sheet (MXF, R3D, M2V, etc. omitted from PDF; still in CSV and MHL)
- export generated artifacts to an extra export folder
- exclude hidden files
- manage exclusion patterns, including optional Camera Card patterns
- open locally written artifacts after completion
- operator name

At least one output must be selected. If all outputs are off, Drop Verify stops before scanning and asks you to choose an artifact output.

## Exclusions

Drop Verify applies only the exclusion checkboxes that are enabled in `Settings > Exclusions`. From build 60 the built-in generated-artifact rows (`Receipts`, `Drop Verify_Receipts`, `CopyTrust_Receipts`, any `.mhl`, `contactsheet_`, `dropverify_`) are offered but **unchecked**, as in CopyTrust, so a verify never skips a file you did not ask it to skip; only the System group (`.DS_Store`, `Thumbs.db`) is on. Consequence: a later verify of the same folder hashes Drop Verify's own earlier output unless you tick those rows. A saved list keeps what it had.

The Camera Card group is available for operators who intentionally want to skip common camera-side metadata or proxy folders/files. These patterns are disabled by default and are not silently forced on. If `THMBNL` is unchecked, matching folders remain in the MHL inventory; if it is checked, the complete folder is skipped. Because that can remove original card structure, Drop Verify shows a mandatory pre-run confirmation naming every active Camera Card pattern, plus persistent Settings/Run Status warnings and a session-log warning. Cancelling creates no hashes or MHL. Existing saved settings are migrated additively without changing earlier checkbox choices.

## Session Logs

Drop Verify writes per-session logs to:

- the app's Application Support folder
- sandboxed builds use a containerized path such as `~/Library/Containers/com.dropverify.app/Data/Library/Application Support/Drop Verify/logs/{SESSION_TAG}/session_{SESSION_TAG}.log`

Logs capture the full timeline: folder path, scan results, file counts, artifact URLs, errors, and completion status. Use the in-app `Reveal Logs` button to open the current run's log folder.

If the app cannot create or write the session log, Drop Verify shows a non-fatal warning in the `Run Status` card instead of failing the whole run. The `Reveal Logs` button appears in the `Artifacts` area whenever a log directory is available.

## External Codec Status

When the optional external tools are enabled:

- MXF metadata is populated through ExifTool when enabled
- MXF contact sheets use ffmpeg for real thumbnails when enabled
- `m2v`, `m2t`, `m2ts`, and `vob` contact sheets use ffmpeg for real thumbnails when enabled
- R3D metadata is populated through ExifTool when enabled
- R3D contact sheets use REDline for real thumbnails when enabled
- sparse/no-preview formats such as `wmv` can still show better metadata through ExifTool fallback
- Drop Verify shows live preview progress during longer external-codec runs
- Drop Verify session logs include per-file preview-step logging
- generated MHL files preserve source folder name and full source path in the top info block
- generated MHL files no longer hash pre-existing `.mhl` receipts as media entries
- If ffmpeg fails, Drop Verify falls back to the existing placeholder behavior and logs the attempt details
- If REDline fails, Drop Verify falls back to the existing placeholder behavior and logs the attempt details
- When external codec tools are not installed, Drop Verify falls back to placeholder-only previews for unsupported formats

## Documentation

- [Drop Verify User Guide](DROP_VERIFY_USER_GUIDE.md)
- [Media Trust Tools Release Notes](../releases/README.md)
