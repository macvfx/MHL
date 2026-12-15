# Media Trust Tools

Three macOS apps for media you cannot afford to lose: **CopyTrust** copies it, **Drop Verify**
checks what you were handed, and **Folder Copy Compare** tells you whether a copy worked. They share
one engine and one release.

## Download

- **Latest:** [3.0.9 Build 88](https://github.com/macvfx/MHL/releases/latest) — the release each
  app's update check offers. Notes: [RELEASE-NOTES-3.0.9-b88.md](releases/RELEASE-NOTES-3.0.9-b88.md).
- **Pre-release:** **CopyTrust 3.0.18 Build 135**, and **Drop Verify and Folder Copy Compare 3.0.14
  Build 122**, on the [releases page](https://github.com/macvfx/MHL/releases). Install from there;
  update checks do not offer pre-releases. New in CopyTrust 3.0.18: charts in the History Report
  (footage, cards, copy speed per drive, verification, file size; click a bar for its sessions), an
  index that makes the report open quickly, and receipts that record how each card and drive was
  connected: [RELEASE-NOTES-3.0.18-b135.md](releases/RELEASE-NOTES-3.0.18-b135.md). New in CopyTrust 3.0.16: Tools → History Report…, a report
  of past copies from the receipts — a Full report with names and, optionally, where each card was
  copied from and to, or a Trends report with no names to share:
  [RELEASE-NOTES-3.0.16-b132.md](releases/RELEASE-NOTES-3.0.16-b132.md). New in CopyTrust 3.0.15: a file name starting with `~` is
  copied, a copy with missing files names them and says how many of how many, and the receipt records
  drives a card was not written to and the exclusions in force. Notes:
  [RELEASE-NOTES-3.0.15-b126.md](releases/RELEASE-NOTES-3.0.15-b126.md); build 127 brings What's New
  and Help up to 3.0.15: [RELEASE-NOTES-3.0.15-b127.md](releases/RELEASE-NOTES-3.0.15-b127.md); build 129
  reminds you to pick a P5 archive plan without its own previews or metadata:
  [RELEASE-NOTES-3.0.15-b129.md](releases/RELEASE-NOTES-3.0.15-b129.md). Build 124: a line under the
  destinations says what Start will do in both copy modes:
  [RELEASE-NOTES-3.0.14-b124.md](releases/RELEASE-NOTES-3.0.14-b124.md). Build 123: the review
  before a copy opens only when something needs a look, the setup panels line up, and Reveal on a
  destination opens the delivery folder:
  [RELEASE-NOTES-3.0.14-b123.md](releases/RELEASE-NOTES-3.0.14-b123.md).
  Build 122 added camera cards added by themselves in Card mode, suggested destinations, an icon
  view and simpler copy screens:
  [RELEASE-NOTES-3.0.14-b122.md](releases/RELEASE-NOTES-3.0.14-b122.md); before that,
  [RELEASE-NOTES-3.0.13-b108.md](releases/RELEASE-NOTES-3.0.13-b108.md). Everything since 3.0.9:
  [CHANGES-3.0.9-b88-TO-3.0.11-b100.md](releases/CHANGES-3.0.9-b88-TO-3.0.11-b100.md) and the notes
  that follow it.

Each app is its own `.dmg` with a `.sha256.txt`; one more `.dmg` holds all three. Universal (Apple
silicon and Intel), signed and notarized.

> **These are betas.** Test on media you can afford to lose, and keep a separate, verified backup
> made by something else, such as Archiware P5. Free software, with no guarantees.

## CopyTrust

Copies camera cards and folders to several destinations at once, verifies every copy, and leaves
the evidence. Queue the cards, walk away, come back to verified results.

- **Copy** to every destination at once, or in series as a relay chain; several cards in one run
  with auto-advance and per-card naming; queued sessions; resumable after a stop
- **Verify** Quick (count and size), Full (xxHash64 after the copy) or Inline (hashed as it copies),
  with Copied and Verified progress shown side by side
- **Prove it** with MHL v1.1 hash lists (readable by OffShoot, Silverstack, ShotPut Pro, YoYotta),
  session receipts, logs and a copy map; re-verify any MHL, classic or ASC MHL v2.0
- **Review before it starts** — the whole job, one card per destination, with warnings that matter
  (no destination for proxies, a P5 archive that would never run, a drive without room)
- **After the copy** — contact sheet PDF, EXIF CSV, HTML tree and proxies (H.264 or HEVC, with a
  Final Cut layout), all in the background
- **Archiware P5** — archive a verified destination with searchable hashes, metadata and previews,
  over HTTP or HTTPS
- **Presets and enforced naming** for facilities: one preset carries naming, settings and
  destinations, and can be locked on managed Macs

Docs: [Quick Start](copytrust/CopyTrust_QuickStart.md) ·
[First Run](copytrust/CopyTrust_FirstRun.md) ·
[Operator Field Guide](copytrust/COPYTRUST_OPERATOR_FIELD_GUIDE.md) ·
[User Guide](copytrust/CopyTrust_UserGuide.md) ·
[Workflow Guide](copytrust/CopyTrust_WorkflowGuide.md) ·
[Enforced Naming](copytrust/CopyTrust_EnforcedNamingWorkflow.md) ·
[Why and How](copytrust/CopyTrust_WhyAndHow.md)

## Drop Verify

Drop a folder and get trust artifacts for it: no copy, no session, no setup. For media you were
handed rather than media you copied.

- **MHL** for every file in the folder, sidecars and databases included
- **Contact sheet PDF**, **EXIF CSV**, **HTML tree** and **proxies**, only the ones you choose
- Artifacts written into the folder, to an export folder, or both
- Camera Card exclusions are confirmed before a run, so nothing is left out unseen

Docs: [README](drop-verify/DROP_VERIFY_README.md) ·
[User Guide](drop-verify/DROP_VERIFY_USER_GUIDE.md) ·
[Troubleshooting](drop-verify/DROP_VERIFY_TROUBLESHOOTING.md)

## Folder Copy Compare

Drop two folders and get an honest answer to "did the copy work?", whichever tool made it:
CopyTrust, P5 Sync, the Finder, `rsync` or anything else.

- **Compare** by name, size and date, or by content hash (xxHash64 or SHA-256): missing, extra,
  different and identical files, with **Copy All Missing** and **Refresh**
- **Subfolder Check** lines up the top-level folders with counts and sizes, and spots P5 stub files
- Makes and verifies MHL files from either side

Docs: [README](folder-copy-compare/FOLDER_COPY_COMPARE_README.md) ·
[User Guide](folder-copy-compare/FOLDER_COPY_COMPARE_USER_GUIDE.md)

## Release notes

Every release, newest first: [releases/README.md](releases/README.md). Each version's notes and
test notes are in [`releases/`](releases/).

## Also in this repository

- **MHL Verify** — open, compare and re-verify any MHL file: [mhl-verify/](mhl-verify/MHL_VERIFY_README.md)
- **Project Folder Creator** (beta, not for work that matters) — numbered project folders from one
  template across storage: [project-folder-creator/](project-folder-creator/ProjectFolderCreator_QuickStart.md)
- **mhl-tool** — create and verify MHL files from the command line; its own releases on the releases page
- Background: [What Is MHL and Why Use It?](docs/WHAT_IS_MHL_AND_WHY_USE_IT.md)

## License

Free to use for your own business or work, including on client jobs. You may not sell,
redistribute or sublicense the software. The terms are the
[PolyForm Internal Use License 1.0.0](LICENSE). Versions released before 2.9.8 build 47 were
published under Apache-2.0 and keep that license for anyone who already has them.
