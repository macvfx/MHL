# Media Trust Tools

Five macOS apps and a CLI tool for media integrity and project preparation — create, copy,
verify, and prove it.

**Download:** [the latest release](https://github.com/macvfx/MHL/releases/latest) carries three apps at one build, 3.0.8 build 87: CopyTrust, Drop Verify and Folder Copy Compare. Each is its own `.dmg` with its own `.sha256.txt`, and one more `.dmg` holds all three. Project Folder Creator 0.7.0 and mhl-tool 2.9.8 are separate releases on the [releases page](https://github.com/macvfx/MHL/releases).
Earlier releases are hidden; their notes are in the release notes below.
**Beta:** **3.0.8 Build 87 — CopyTrust, Drop Verify and Folder Copy Compare, released together.** New in 3.0.8: MXF and other formats macOS cannot decode get their camera, lens, serial, resolution and timecode with ExifTool off; sound files get a metadata row; CopyTrust has a Tools menu with the after-copy checks, MHL Verify, Drop Verify and Folder Copy Compare hand-offs, Inspect Media File and a comparison of every ffmpeg on the Mac (P5's cannot read PNG); destination sort no longer renames files already in place; Drop Verify checks a folder opened from another app. Release notes: [RELEASE-NOTES-3.0.8-b87.md](RELEASE-NOTES-3.0.8-b87.md).

Earlier: **3.0.7 Build 82 — CopyTrust, Drop Verify and Folder Copy Compare, released together.** New in 3.0.7: a P5 archive job submitted by CopyTrust now carries the full path of the archived folder in its description, so P5's job monitor and P5 Archive Overview can show what was archived; Drop Verify and Folder Copy Compare are unchanged. Release notes: [RELEASE-NOTES-3.0.7-b82.md](RELEASE-NOTES-3.0.7-b82.md). From 3.0.6: in CopyTrust, external evidence is investigation-ready: with the evidence mirror on, a dated `Receipts/YEAR-MM-DD/Session_<ID>/` folder is created before copying with an immutable session plan and an initial copy map, and logs, receipts, manifests, MHLs and P5 evidence are mirrored as the run progresses; the export destination is frozen when the session begins, a card added mid-session is recorded as an amendment, a P5 archive only gets a completion record when it is observed to finish, and **Export Sanitized Logs…** makes a shareable copy. In Drop Verify, where a run exports is likewise fixed when the run starts, the session log is exported with the artifacts, a cancelled or failed run still leaves its log and partial manifest in the export folder, and read-only media puts the manifest with the rest. Release notes: [RELEASE-NOTES-3.0.6-b81.md](RELEASE-NOTES-3.0.6-b81.md).

Earlier: **3.0.5 Build 79 — CopyTrust, Drop Verify and Folder Copy Compare, released together.** In CopyTrust, a Folder-mode copy with EXIF CSV on and a large batch of video files no longer flashes "Artifacts stalled — retry" while the CSV is still being written.

Earlier: **3.0.5 Build 78 — CopyTrust, Drop Verify and Folder Copy Compare, released together.** In CopyTrust, the ingest receipt now records the source's file count and size exactly as measured before the copy started, next to what was actually copied — a plain-text `Scanned` line above the existing `Copied` line, and `scannedSourceFiles` / `scannedSourceBytes` in the JSON — so a shortfall is visible without checking the session log. The receipt also now names the copy mode the job ran in, Card or Folder. The launch panel is back to its five quick-start steps alone, with no per-version highlights mixed in. The version moves to 3.0.5 so a Mac already on 3.0.4 sees this as an update. Release notes: [RELEASE-NOTES-3.0.5-b78.md](RELEASE-NOTES-3.0.5-b78.md).

Earlier: **3.0.4 Build 75 — CopyTrust, Drop Verify and Folder Copy Compare, released together.** In CopyTrust, starting a queued copy was silently dropping a configured proxies-only delivery destination before the delivery step ran, with nothing in the log to say so — fixed, along with a relay chain's Proxies review only ever reporting its last stop. A relay chain's later stops now name the drive they are actually copying from, and a destination still waiting on a card's size no longer reads as unsure about its own size. Release notes: [RELEASE-NOTES-3.0.4-b75.md](RELEASE-NOTES-3.0.4-b75.md).

Earlier: **3.0.3 Build 70 — CopyTrust, Drop Verify and Folder Copy Compare, released together.** In CopyTrust, Eject no longer fails with a bare "OSStatus error -36" when a disk image's volume had already unmounted on its own; Eject now shows a spinner immediately and an ejected volume drops out of the list on its own instead of lingering; Show in Finder on a volume that is already gone no longer opens something unrelated. Folder Copy Compare carries the build 68 Favourites rework. The version moves to 3.0.3 so a Mac already on 3.0.2 sees this as an update. Release notes: [RELEASE-NOTES-3.0.3-b70.md](RELEASE-NOTES-3.0.3-b70.md).

Earlier: **3.0.2 Build 67 — CopyTrust, Drop Verify and Folder Copy Compare, released together.** In CopyTrust, **Declare Off Site…** moves into the **Preset** menu: the "Working away from the facility?" line no longer sits under the window on every card when the preset's drives are mounted. It includes everything in build 66.

Earlier: **3.0.2 Build 66 — CopyTrust, Drop Verify and Folder Copy Compare, released together.** In CopyTrust the **Card, Drive and Network** labels above Volumes are now filters, right-clicking a volume offers **Get Info** (grouped under Volume, Space and Connection) and Eject sits away from Dest, a card added after a run's copies have finished joins the run instead of waiting, the copy progress screen no longer leaves a blank band, the Camera Card exclusions warning can **turn them off and copy**, and a blocked Start says **why**, with a **Why?** popup. The Session Summary keeps its title and buttons in view, a volume that says Not responding is asked again until it clears, and the Dest panel has New Folder (build 65). It includes everything in build 64.

Earlier: **3.0.2 Build 64 — CopyTrust, Drop Verify and Folder Copy Compare, released together.** The Dest button in Volumes, the batch destination picker and Drop Verify's artifact-folder picker now have a **New Folder** button in the Finder panel, so a destination folder can be made on the spot. Source panels do not. It includes everything in build 63.

Earlier: **3.0.2 Build 63 — CopyTrust, Drop Verify and Folder Copy Compare, released together.** For laptops, CopyTrust now shows a **power chip** (plug and charge, or battery and time left, orange or red when the queue will not fit) and logs the power source. Every drive row shows how it is connected, a drive on a slow USB 2 port is flagged, and In series suggests the fastest drive as Stop 1. A cancelled copy at Quick verification now **resumes** instead of starting again, and Cancel Copy asks first. Release notes: [RELEASE-NOTES-3.0.2-b63.md](RELEASE-NOTES-3.0.2-b63.md).

Earlier: **3.0.1 Build 60 — CopyTrust, Drop Verify and Folder Copy Compare, released together.** In Folder mode CopyTrust says *Folder 1 of 2*, and a folder dropped under an enforced naming preset offers *Switch to Folder Mode*; hidden files are no longer skipped by default. Drop Verify's exclusions now start as CopyTrust's do. Folder Copy Compare gains **Favourites** with a quiet recheck and a history of results. Release notes: [RELEASE-NOTES-3.0.1-b60.md](RELEASE-NOTES-3.0.1-b60.md).

Earlier: **CopyTrust 3.0.1 Build 59** — the in-app Help is corrected: it now says that Card mode starts with no exclusion on and Folder mode with only system metadata, and describes Build a Preset and Unload. No behaviour change. Release notes: [RELEASE-NOTES-3.0.1-b59.md](RELEASE-NOTES-3.0.1-b59.md).

Earlier: **CopyTrust 3.0.1 Build 58** — **Preset ▸ Build a Preset…** steps through an ordinary preset (no naming convention), **Preset ▸ Unload** lets go of a loaded preset, almost nothing is excluded by default (Folder mode keeps only system metadata), and a clean copy is no longer marked "check before ejecting". Release notes: [RELEASE-NOTES-3.0.1-b58.md](RELEASE-NOTES-3.0.1-b58.md).

Earlier: **CopyTrust 3.0.1 Build 54** — no Eject beside a volume that is copying, and a quiet spell during a copy is no longer shown as an orange warning. Release notes: [RELEASE-NOTES-3.0.1-b54.md](RELEASE-NOTES-3.0.1-b54.md).

> **3.0.8 is a beta.** Test it on media you can afford to lose, and keep a separate, verified
> backup made by something else — Archiware P5 or equivalent. This is free software from GitHub
> and it comes with no guarantees.

**Pre-release:** Project Folder Creator **0.7.0 Build 25** — a beta, on its own pre-release, and not to be
used on work that matters. It opens a project handed over from CopyTrust's *Create project folders…*
(**Template…**). See [its section below](#project-folder-creator-beta).

CopyTrust, Drop Verify and Folder Copy Compare are built from one project and share one version.
MHL Verify 2.6.0.

What each app does is below. What changed in each version is in
[RELEASE_NOTES.md](RELEASE_NOTES.md).

## CopyTrust

Multi-source, multi-destination copy tool designed for camera card ingest but capable of copying any folders and files. Queue multiple cards, walk away, come back to verified results.

**Copying**

- **One Copy switch, one Start button** — with two or more destinations choose `Simultaneously` (every destination at once) or `In series` (an ordered `A -> B -> C` relay chain), then press `Start`
- **Several cards in one run** — cards copy one at a time with **auto-advance** and per-card subfolder naming; every card in the run is listed with its own progress and status
- **Queued sessions** for walk-away staging across different card and destination setups
- **Relay chains** show `Stop 1`, `Stop 2` in order; a queued leg can be pulled back into the workspace with `Edit` to reorder it
- **Resumable ingest** for cancelled or partial runs, when the saved manifest still matches the same source, destinations, and rendered subfolder
- **Pre-copy review** of the whole job — direct, fan-out, relay, or active-plus-queued — with one card per destination showing its verification, sorting, proxy and P5 choices
- Per-destination preflight (free space, write permissions, reachability), and a guarded safe-to-eject flow after transfer: refused while a volume is in use, and it says why when it asks first
- **Space planned across the queue** — a card that does not fit a drive is skipped for that drive whole, never partly written, and recorded in a **copy map** (CSV and JSON); **Copy to N missing** tops it up later
- **Cards added during a copy** join the running copy once named and reviewed; one progress covers the whole run (bytes, speed, time left)
- **Working off site** — card, to drive, to facility: **Load project list…**, **End Off Site** and **Create project folders…**, with the card's history carried in the files

**Verification and evidence**

- Verification levels: **Quick** existence and size, **Full** post-copy xxHash64, or **Inline** hashing during the copy
- **MHL v1.1** hash lists for Full and Inline — compatible with OffShoot, Silverstack, ShotPut Pro, YoYotta
- MHL import verification — drop any `.mhl` to re-verify destination files; reads classic MHL v1.x **and ASC MHL v2.0**
- Session receipts (JSON + TXT), per-ingest logs, optional export to a separate folder, and relay-chain summaries at session close. Every file in a delivery's `Receipts` folder follows one name, `<delivered folder>_<kind>_<stamp>`
- Relay chains write an immutable, password-free workflow plan with ordered step and dependency IDs, exported beside every leg's receipts
- The operator is recorded in every session manifest, defaulting to the macOS account
- Verify panel: Deep Compare Files, Compare Browser, Copy Missing, Retry MHL Export

**Setup**

- **Volumes** pool for fast source and destination setup: every mounted volume listed and marked Source or Destination, with **Eject All** for the volumes that are safe to eject
- **Destination sets** for one-click restore of saved destination groups
- **Presets** — save every Card and Folder setting under one name and load it back in one action; read-only shared presets deploy to a whole facility via `/Users/Shared/CopyTrust/Presets`
- Built-in Help with `Quick Start`, `Advanced Start`, and `Several Cards at Once`

**Away from the Mac**

- **Remote notifications** — a push (Pushover) or a JSON webhook when a run finishes, a copy fails or a drive needs you; counts and fixed sentences only, never a name or a path
- **Live progress (3.0)** — optional, off until you turn it on: numbers and fixed words only, sent every few seconds to a CopyTrust Monitor on your network, so someone elsewhere can see what is running, when it should finish and whether anyone is needed. CopyTrust Monitor is a separate menu-bar app in private testing

**After the copy**

- **Contact sheet PDF** (row or grid) and **EXIF metadata CSV**, generated as independent background artifacts — ExifTool for richer metadata, ffmpeg for MXF and MPEG-2 family thumbnails, REDline for R3D. Quick mode never invents hashes or an MHL
- **HTML directory tree** — `Project summary index`, `One HTML per top-level folder`, or `Entire project`, all generated natively
- **Final Cut Relink Aliases** — Finder aliases named like the originals so Final Cut relinks every proxy at once, also written on a proxies-only drive, where each delivery is counted by name and size
- **Proxy media** — optional H.264 High or HEVC Main 10 MOV at 12.5%, 25%, or 50%, with an optional `Final Cut Proxy Media/YYYY-MM-DD` layout and exact-basename relinking. Display rotation and the source's own colour characteristics carry into the encode, and each run writes JSON/TXT/LOG evidence. Real encode tests cover MOV and MXF; broader formats depend on the packaged ffmpeg decoder
- **Archiware P5 archive (testing)** — after Full or Inline verification, submit a verified destination to a P5 server with searchable xxHash64, frame size and other bounded media metadata. `Archive to P5` and `Create proxies` are chosen per destination, and P5 preflight evaluates a whole relay chain
- **Deferred P5 handoff** — a password-free request JSON preserves paths, hashes, metadata, target hints and job state when P5 is offline or automatic archive is off

Docs: [Why and How](copytrust/CopyTrust_WhyAndHow.md) ([PDF](copytrust/CopyTrust_WhyAndHow.pdf)) — the short case for it, a page per topic, [First Run](copytrust/CopyTrust_FirstRun.md) ([PDF](copytrust/CopyTrust_FirstRun.pdf)) — one page, fan-out to every destination, [Operator Field Guide](copytrust/COPYTRUST_OPERATOR_FIELD_GUIDE.md) (short — features + 2-minute field test), [User Guide](copytrust/CopyTrust_UserGuide.md) (full), [Workflow Guide](copytrust/CopyTrust_WorkflowGuide.md) (relay strategy), [Enforced Naming Daily Workflow](copytrust/CopyTrust_EnforcedNamingWorkflow.md), [Illustrated Workflow Guide](copytrust/CopyTrust_Illustrated_Workflow_Guide.md) ([PDF](copytrust/CopyTrust_Illustrated_Workflow_Guide.pdf)), [P5 Restore & Verify](copytrust/CopyTrust_P5_Restore_and_Verify_Workflow.md), [Workflow QA Matrix](copytrust/COPYTRUST_WORKFLOW_QA_MATRIX.md), and [Quick Start](copytrust/CopyTrust_QuickStart.md).

The illustrated guide images are stored in
[`assets/copytrust_workflows/`](assets/copytrust_workflows/), so they render
directly on GitHub as well as in a local checkout.


## Drop Verify

- MHL output hashes every included regular file, including camera XML sidecars, databases, support files and thumbnail folders; contact-sheet, metadata CSV and proxy processing remains media-focused
- Active Camera Card exclusions trigger a mandatory pre-run confirmation naming patterns that can omit files or complete folders from the MHL

Single-folder drag-and-drop verification. Drop a folder and generate trust artifacts — no copy, no session, no setup.

- Media-focused recursive scan with configurable exclusion patterns when media artifacts are selected
- Generates selected outputs only: **MHL**, **contact sheet PDF** (row or grid), **EXIF metadata CSV**, and optional native **HTML directory tree/index**
- MHL output is what triggers hashing and session manifest creation; CSV/contact-sheet-only modes can run without hashes, and HTML-tree-only mode skips media analysis entirely
- **Proxy media** — edit-friendly HEVC/H.264 copies with per-clip progress and their own evidence, using the same codecs, sizes and Final Cut layout as CopyTrust. Only verified files get a proxy, and proxies stay beside the media rather than going to the export folder
- Writes artifacts into the folder and/or mirrors them to an export folder
- For package roots such as `.fcpbundle`, writes its `Receipts` folder beside
  the package; ordinary folders retain their existing internal receipt layout.
  Since 2.7.7 that folder is shared with CopyTrust rather than a separate
  `Drop Verify_Receipts`
- Built-in **Help > Drop Verify Help** with setup guides for external codecs, HTML tree, and output options
- **Remote notifications** (3.0.1): Pushover or a JSON webhook when a folder has been processed or Drop Verify stops, off until you turn it on

## MHL Verify

Standalone MHL reader and verifier. Load any `.mhl` file, review it, and verify whether the media files still match.

- **Side-by-side compare** — `Side A` and `Side B` are picked separately, so the two MHL files can live on different volumes; each side shows its volume, file count and total size before you compare
- **A verdict on every comparison** — match, timing-differs-only, different-layout, or differs. A **Destination Sort**ed copy is paired with its pre-sort source by name, size and hash and reported as `Moved`
- **Verify** — re-hashes every file listed in the MHL and reports matched / mismatched / missing with digests
- Reads classic MHL v1.x **and ASC MHL v2.0** (Silverstack 9+ default, incl. `ascmhl/` folder layouts)
- Re-check copies, archive restores, and handoff deliveries
- Works with MHLs from Drop Verify, CopyTrust, OffShoot, Silverstack, YoYotta, ShotPut Pro, or any MHL-capable tool
- Requires macOS 14+ as of 2.5.1 (2.4.1 remains for macOS 13, but cannot read ASC MHL v2.0)

See [MHL_VERIFY_README.md](mhl-verify/MHL_VERIFY_README.md), [MHL_VERIFY_USER_GUIDE.md](mhl-verify/MHL_VERIFY_USER_GUIDE.md), and [MHL_VERIFY_CHANGELOG.md](mhl-verify/MHL_VERIFY_CHANGELOG.md).

## Folder Copy Compare

The original tool that started the suite — a simple "did the copy work?" sanity check. Drop two folders and get an honest answer.

Use after copying with CopyTrust, Archiware P5 Sync, a Finder copy, `rsync`, Hedge, ShotPut Pro, or any other tool.

- **Compare mode** — Quick Scan (name, size, date) or Full Scan (xxHash64 / SHA-256 content hashing); per-file comparison: missing, extra, different, identical; **Copy All Missing** to sync differences, then **Refresh** to re-verify; MHL v1.1 generation and verification (reads MHL v1.x and ASC MHL v2.0 as of v2.5.1) from either compared folder
- **Subfolder Check mode** — fast structural sanity check: aligns immediate subfolders side-by-side with file counts, total sizes, and Archiware P5 stub file detection (`.p5a` / `.p5c`); colour-coded match indicators (exact / close / different / one-side-only); click any matched row to drill down using the active Quick / Full Scan setting
- **Date Only** quick-scan status plus per-file **Hash Check** for same-size, different-date pairs without forcing a full rescan
- Folder selections persist across a mode switch, and cancelling a scan is non-destructive
- Standalone app — no ingest session, no receipts, no artifacts

## Project Folder Creator (beta)

Creates one numbered project from a reusable main folder template, across Edit, Archive, Cloud or
custom storage — the step before the first card is copied. Each destination gets its own copy
rules from the same template: Edit may receive the whole thing while Archive receives only
`1n {project}` and its descendants.

> **Not a release.** This is a development build, published so the workflow can be read and
> discussed. It has not been through acceptance on real facility storage. Do not use it on work
> that matters.

- **One template, a different projection on each storage** — a per-destination tree of what that
  storage receives, showing what every folder, file and package name becomes
- **Project tokens** — `{project}`, `{project_name}` and `{project_full}` render into the project
  folder and into any selected folder or `.fcpbundle` name; a template already using a facility's
  own `year-xxx` shorthand needs no renaming to be used
- **Per-destination layout** — `Projects/2026` directly, or `Projects` with a year folder, set per
  destination or taken from the layouts CopyTrust already enforces
- **The projects already on that storage**, with the next free number offered, and an existing
  number refused before anything is written
- **A read-only plan** — every final path, every folder the run will create, free-space warnings,
  and a refusal by name for anything it will not do
- **Staged, verified, then committed** — each destination is copied to a hidden staging folder
  beside its final path, every planned path is verified, the staged tree is checked for anything
  the plan did not ask for, and only then committed by a same-volume rename. Nothing is ever
  overwritten or merged
- **Storage that is not really mounted is refused** — the same mount-table rule as 2.8.1, and here
  a mistake is a whole project structure written to the boot disk
- **Receipts, always** — JSON and text, written to this Mac on every run with nothing to
  configure, and to a chosen folder as well when one is set
- **Profiles** — the whole set-up under a name, template included, exported as one folder and
  imported on another Mac that then needs nothing else. Destinations can be taken from a CopyTrust
  preset rather than typed a second time
- **Retry Incomplete** — replans only the destinations that failed and reverifies those already
  committed, and the new receipt still answers for the complete requested set

Not complete: CopyTrust handoff, per-destination live progress, cancellation during one large
copy, and acceptance on real Edit, Archive and Cloud storage.

Start with the [Quick Start](project-folder-creator/ProjectFolderCreator_QuickStart.md)
([PDF](project-folder-creator/ProjectFolderCreator_QuickStart.pdf)) — one page from an empty window to a created project.
The [User Guide](project-folder-creator/ProjectFolderCreator_UserGuide.md)
([PDF](project-folder-creator/ProjectFolderCreator_UserGuide.pdf)) is the full document.

## mhl-tool (CLI)

Command-line tool for creating MHL v1.1 manifests and verifying both classic MHL v1.x and ASC MHL v2.0 manifests (v2.7.7). Same MHL engine as CopyTrust and Drop Verify, built for the terminal.

- `mhl-tool create <folder>` — hash files and write an MHL manifest **into that folder**, beside the files it describes, where every reader resolves its paths from (`--output` to put it elsewhere)
- `mhl-tool verify <folder>` — verify files against MHL(s); finds the manifest in the folder, and still in a `Receipts`, `*_Receipts` or `ascmhl` subfolder, so manifests from earlier versions keep verifying
- Media-only (default) or `--all-files` mode
- JSON output for scripting, quiet mode for CI
- Reads MHLs from any tool (OffShoot, Silverstack, ShotPut Pro, YoYotta), including ASC MHL v2.0 hashlists — the Silverstack 9+ default
- Signed, notarized `.pkg` installer for distribution

## Keyboard Shortcuts

### Folder Copy Compare
- `⌘K` — Compare Folders
- `⌘R` — Refresh Comparison
- `⌘⇧N` — Reset both folders

## Repository layout

Documentation is grouped per product. Each folder holds that app's guides; the
root keeps only what spans all of them.

| Folder | Contents |
|---|---|
| `copytrust/` | CopyTrust guides, field guide, QA matrix, workflow PDFs |
| `drop-verify/` | Drop Verify README, user guide, troubleshooting |
| `mhl-verify/` | MHL Verify README, user guide, changelog, Pique attribution |
| `folder-copy-compare/` | Folder Copy Compare README and user guide |
| `project-folder-creator/` | Project Folder Creator quick start and user guide |
| `docs/` | Cross-product docs, plus `docs/releases/` for superseded release notes |
| `workflows/`, `assets/`, `examples/` | Diagrams, images, and sample configuration profiles |
| `MHL_VERIFY_CODE/` | Deliberate source snapshot of MHL Verify, kept as a worked Quick Look example |

## More Documentation

- Drop Verify: [README](drop-verify/DROP_VERIFY_README.md), [User Guide](drop-verify/DROP_VERIFY_USER_GUIDE.md),
  [Troubleshooting](drop-verify/DROP_VERIFY_TROUBLESHOOTING.md), and
  [Drop Verify / MHL Verify Workflow](docs/DROP_VERIFY_AND_MHL_VERIFY_WORKFLOW.md)
- Folder Copy Compare: [README](folder-copy-compare/FOLDER_COPY_COMPARE_README.md) and
  [User Guide](folder-copy-compare/FOLDER_COPY_COMPARE_USER_GUIDE.md)
- Project Folder Creator: [Quick Start](project-folder-creator/ProjectFolderCreator_QuickStart.md)
  ([PDF](project-folder-creator/ProjectFolderCreator_QuickStart.pdf)) and [User Guide](project-folder-creator/ProjectFolderCreator_UserGuide.md)
  ([PDF](project-folder-creator/ProjectFolderCreator_UserGuide.pdf))
- Testing and operations: [CopyTrust 2.6 Beta Test Notes](docs/releases/TEST_NOTES_v2.6.0.md)
  and [CopyTrust Sentry Observability](docs/SENTRY_OBSERVABILITY.md)
- Background: [What Is MHL and Why Use It?](docs/WHAT_IS_MHL_AND_WHY_USE_IT.md)
- Release history: [Media Trust Tools Release Notes](RELEASE_NOTES.md) and
  [MHL Verify Changelog](mhl-verify/MHL_VERIFY_CHANGELOG.md)

## License

Free to use for your own business or work, including on client jobs. You may not sell,
redistribute or sublicense the software. The terms are the
[PolyForm Internal Use License 1.0.0](LICENSE). Versions released before 2.9.8 build 47 were
published under Apache-2.0 and keep that license for anyone who already has them.
