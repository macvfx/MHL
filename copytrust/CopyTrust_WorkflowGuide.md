# CopyTrust Workflow Guide

Date: 2026-12-24
Release status: **CopyTrust 3.1.6 build 164** (beta), the Latest release. What changed in each release is in the release notes.
Sections that name a version (for example *2.7.8.1*) say when a behaviour began.
This is the workflow-strategy companion to the
[full CopyTrust User Guide](CopyTrust_UserGuide.md) and the
[Illustrated Workflow Guide](CopyTrust_Illustrated_Workflow_Guide.md). Use it
for button states, direct-copy strategy, P5 archive handoff, mixed queues,
relay chains, and session lifecycle guidance.

The illustrated guide now includes a workflow atlas for:

- direct `A → B`;
- fan-out `A → B` and `A → C`;
- relay `A → B`, then verified `B → C`;
- `A → B`, then archive verified B to P5;
- fan-out to B/C with only the designated Archive Master sent to P5;
- naming, verification, sorting, artifacts, proxies, and P5 stage order;
- offline P5 request, later submission, restore, and MHL/xxHash64 verification.
- the pre-copy topology review and durable workflow-plan/log evidence.

## Pre-Copy Workflow Review

Before a new session starts, CopyTrust presents the whole job rather than only
the current destination row. The top diagram distinguishes:

- one source to one destination;
- multiple sources and/or multiple destinations;
- an ordered source-to-relay chain;
- one active source/destination followed by queued work.

Since 3.0.14 build 123 the review opens only when it has something to say: a
warning, a folder on the source that cannot be read, a destination folder that already
holds some of the files, a P5 or proxies notice, active exclusions, folders to create,
or a drive that will be skipped for space. An all-clear copy starts at once.
`Settings > Post-Copy > Always show the pre-copy review` brings it back for every
copy on this Mac.

Every destination has its own card showing source context, queue/relay step,
verification, sorting and artifacts, plus explicit **Proxies** and **P5
Archive** states. Review all cards before continuing. A P5 or proxy choice on a
later relay stop is included; it is not mistaken for an unselected workflow.

## Current Button Names and When Each Appears

| Control | When it appears |
|--------|----------------|
| `Start` | Source and destination loaded, no copy running — always the primary blue button, and always this label. Runs whatever the `Copy` switch says. |
| `Copy: Simultaneously \| In series` | Two orange icons in the Destinations header (since build 123), whenever two or more destinations are loaded. Disabled during a copy. |
| `Add Selected…` | Under Destinations while drives are offered (none ticked): asks for the folder on each ticked drive (`Copy Here`). Under Sources, `Add Selected` appears only when automatic card adding is off. |
| Folder and drive buttons | In each panel header: the folder opens the Finder chooser, the drive a popover of mounted volumes. |
| `Start Queue` | Queue section header: when workspace is empty and queue has items. Bottom bar: when workspace has content and queue has items (secondary style) |
| `Queue Current Session` | Source and destination loaded, not in queue manager mode |
| `Queue This Batch` | Source and destination loaded while a copy is running, not in queue manager mode |
| `Return to Queue` | A queued session is loaded but copy has not started |
| `Copy Missing Files` | In the pre-copy review, in place of `Start Copy`, when the destination folder already holds some of your files and none differ (3.1.5). See [Topping up a folder](#topping-up-a-folder-that-is-already-there). |
| `Review & Verify` | A copy has run (use mid-session to inspect without ending) |
| `Review Summary…` | All sources are done and no copy is running |
| `End Session` | After any completed run (in the action bar). After a cancel (in the simplified cancel bar). |
| `Resume` | Post-cancel action bar (retry the copy). Also in progress sheet after cancel. |
| `Resume Queue` | Post-cancel action bar when queued batches remain |
| `Reset Session` | Visible when session has content and no copy is running; wipes everything. Hidden in cancel state. |
| `Card / Folder` | Segmented copy-mode picker (orange tint); hidden during active copy and in cancel state |
| `Preset` | Preset menu, beside the mode picker; save / load / update saved settings bundles |
| `Done` | Progress sheet after cancel, alongside Resume |
| `+ Add` (queue header) | Queue manager mode — during active copy |
| `Clear Done` | Queue manager mode — completed/failed items exist |
| `Progress` (icon only) | Bottom bar during active copy — opens the full progress sheet |
| `Cancel Copy` | Bottom bar during active copy |
| `Hide` | Progress sheet during active copy (prominent filled button) |

## Copy Modes (Card / Folder)

CopyTrust offers two copy modes accessible via a segmented control in the bottom bar (orange tint to contrast with blue action buttons). The mode is Card or Folder; **Preset** means a saved settings bundle (see [Presets](#presets)).

| Mode | Best for | Key defaults |
|--------|----------|-------------|
| **Card** | Camera card ingest | `{alias}_{date}` naming, inline verification, contact sheet on, sort on, auto-advance on, preserve original names on. **Camera Card exclusions start disabled** — they can remove a whole structural folder, so they are opted into, and any you enable are named in a warning before the copy |
| **Folder** | Folder backup / archive | `{alias}` naming, quick verification, contact sheet off, sort off, auto-advance off, preserve original names on. Exclusion groups are Receipts & Manifests, Proxies, System and Camera Card; only System is on |

Each mode maintains its own **independent settings profile**. Changes to Card settings never affect Folder settings and vice versa. Configure each mode's defaults in **Settings > Card Copy** and **Settings > Folder Copy**.

Switch modes before setting up a session. The mode picker is hidden during an active copy to keep the action bar clean. Individual settings remain overridable within the active mode.

## Presets

The **Preset** menu beside the mode picker saves your Card **and** Folder settings under one name and loads them back in a single action.

| Action | Effect |
|--------|--------|
| Build a Preset… | Steps through an ordinary preset with no naming convention: how a copy is checked, reports, proxies, what is left out, folder names, notifications and, if you want, the staged destinations. Starts from the defaults |
| Build an Enforced Naming Preset… | Opens the wizard: the naming convention, what each destination is for, the P5 server, and the current copy settings |
| Edit "…"… | Reopens the wizard on the loaded preset and saves over it. Your own presets only |
| Destination Sets | The saved destination sets, kept here rather than in the toolbar |
| Stage This Preset's Destinations Again | Re-stages what the loaded preset carries — for a volume mounted after launch. Works under an enforced preset |
| Import a Preset… / Export "…"… | Read a `.json` from another Mac, or write this one out. An import is copied into your own presets and given a new identity |
| Save Report… | The naming decisions in RTF, CSV or Markdown — or all three plus the preset `.json`, into one folder |
| Save Current Settings as Preset… | Captures both mode profiles plus shared settings (confirm-before-copy, external codecs, ExifTool, codec extension lists, receipt export, notifications) |
| Load / Reload | Restores all of the above and stages the destinations; a dot (•) on the menu label means settings have drifted since loading |
| Unload "…"… | Lets go of the loaded preset (its name, naming rules and destination check). Keep the current settings or reset them to the defaults. The file is kept. Not shown under a managed policy |
| Update … from Current Settings | Re-captures in place, keeping the preset's name and identity |
| Rename… / Delete | Your own presets only |
| Duplicate as My Preset… | Makes an editable copy of a read-only shared preset |

**Under an enforced preset the menu is shorter.** Where a facility has locked a preset in, the Preset
button carries a lock and Build, Edit, Import, Save, Update, Load, Rename, Delete and Duplicate are
all absent — the preset in force is not the operator's to change. **Export**, **Save Report…** and
**Stage This Preset's Destinations Again** stay: reading out what is in force, and re-staging the
destinations it already names, change nothing about which preset is in force.

**A preset built by the wizard carries its destinations.** Since 2.7.5 a preset made with *Build an Enforced Naming Preset…* stores the destinations that were staged when it was made — as a volume name and a path, not a bookmark to one Mac — and loading it stages them, naming them in the confirmation first. A volume that is not mounted is requested from SMB Connect and named on screen if it does not appear. Confirm the destination list before copying either way.

**And what each destination is *for*** (2.7.8.1). The wizard's *What each destination is for* step gives every staged destination two choices: **Archive to P5** — at most one destination may be the archive source — and **Create proxies**, which is on by default for every destination you add. A facility that archives from one drive and makes proxies on another has to say so, and this is where. A proxies-only destination, added with *Send proxies to another destination…*, takes neither. The load confirmation names which drive does which before it stages anything.

**Destinations are staged on every launch** (2.7.8.5). A preset's settings are written into preferences and are already in force when the app opens; its destinations are session state and are staged fresh each time.

**A volume that arrives late stages itself** (2.8). CopyTrust waits about fifteen seconds for a mount it has requested, and SMB Connect is not cancelled when that elapses — a first mount at login can land afterwards. That destination used to sit unstaged until somebody found **Stage This Preset's Destinations Again**, so an operator who did not know to look had one fewer copy than they believed. It is now picked up on its own, whether the window is in front of you or you have just come back to it. The menu item remains, and still works under an enforced preset.

Shared presets live in `/Users/Shared/CopyTrust/Presets` (read-only to the app, deployable by script or MDM before an operator's first launch); your own are saved in `~/Library/Application Support/CopyTrust/Presets`. Tool *paths*, the **P5 password**, operator name and appearance are deliberately excluded so a preset stays portable between machines.

**A preset does carry the P5 server** (2.7.8.1): address, port, API version, user, archive index, client and plan. Everyone on the job then talks to the same server and plan without typing seven fields each, and the only thing left to set on a new Mac is the password — which stays in that operator's Keychain, filed under the server and user the preset fills in. Whether a job archives to P5 remains a per-job switch; loading a preset never turns it on.

**Contact sheets on proxy/MXF cards:** the contact sheet is a background artifact (never blocks copy/verify/MHL). For cards heavy in camera proxies (`.LRF`) or professional formats (MXF/R3D), enabling **external thumbnail codecs** (Settings > External Codecs, shared) makes CopyTrust run ffmpeg/REDline per file for real thumbnails — worth it for a visual sheet, but expect noticeably longer generation. Leave **external codecs off** for a fast sheet where those files appear as "No Preview" placeholders, and leave **hide placeholders off** unless you specifically want them omitted. See the "Unsupported media, external codecs, and placeholders" section of the User Guide.

**Quick verification and artifacts:** Quick verifies destination existence and size without creating content hashes. Contact sheet PDF, EXIF CSV, HTML tree, and destination sorting use a separate delivered-file inventory and work normally in Quick mode. MHL remains hash-backed and is not produced by Quick mode. Artifact rows always stop at a terminal status rather than spinning after a zero-work result.

**Proxy media beta:** In Settings → Post-Copy → Proxy Media, optionally
choose H.264 or HEVC / H.265 and 12.5%, 25%, or 50%. The pre-copy confirmation
explicitly shows Proxy Off or the selected settings. During encoding, the UI
and active log show per-clip percentage, speed, and ETA. JSON/TXT/LOG evidence
records the choice and original/proxy metadata comparison. MOV and MXF have
real automated encode coverage; other formats depend on the packaged ffmpeg's
decoder support. Use the **Create proxies** checkbox on each destination row to
choose exactly which destinations receive proxies; several or all may be
selected.

**Proxy correctness:** CopyTrust probes each delivered original
before encoding. Display rotation is applied before expected proxy dimensions
are calculated, while reported color range, primaries, transfer, and matrix
drive the encode. The proxy receipt retains raw/display dimensions, rotation,
and original/proxy color fields.

**Package-safe artifacts:** If the copied root is a macOS package such
as `Show Library.fcpbundle`, `Receipts`, `CopyTrust_Proxies`, and
`Final Cut Proxy Media` are written beside the package. CopyTrust never adds
them to the package contents. Ordinary folder placement is unchanged.

**P5 archive post-copy action (testing):** Configure the P5 server,
archive index, client, and a non-deleting archive plan in Settings → P5
Archive. Full or Inline verification can submit one verified destination after
sorting and enabled artifacts finish. Quick or copy-only work writes a deferred
request with `needs_hash_verification` and is never automatically submitted.

**Crash-report privacy:** CopyTrust is configured not to capture or
transmit media paths or private information through Sentry. File/network
tracing, requests, logs, breadcrumbs, sessions, and performance telemetry are
disabled. A final on-device filter removes source/destination paths, media
filenames, P5 connection and job details, credentials, and operator/client
information before a crash or app-hang report can be uploaded.

### Per-queue-item settings snapshots

Each queued session captures a **full snapshot** of the active mode's settings at the moment it is queued. This means:
- You can queue a card copy with inline verification and contact sheet on, then switch to Folder mode, queue a folder backup with quick verification and contact sheet off — each batch runs with its own settings.
- Queue rows show a coloured mode badge (blue Card / green Folder) indicating which mode was active when the batch was staged.
- Editing mode settings after queuing does not affect already-queued items.

## Recommended Workflows

### Direct multi-destination copy
Use this for `A -> B` and `A -> C`.

1. Add one source. In Card mode a mounted camera card is added by itself. To copy a few loose
   files instead (3.1.1), drop them on Sources together: they become one source, and only those
   files are copied.
2. Add one or more destinations: tick them under Destinations, `Add Selected…`, choose the folder.
3. With two or more destinations, leave the `Copy` switch on `Simultaneously` (the default).
4. Check the destination tiles: free space in green, or `Tight` / `Won't fit`.
5. Click `Start`. If the pre-copy review opens, read it, then `Start Copy`. If it names a folder that
   cannot be read, see [below](#a-folder-on-the-source-that-cannot-be-read).
6. Use `Review & Verify` during the run if you want to inspect results without ending the session.
7. When all work is done, click `Review Summary…`, then `End Session`. The window stays on
   the run until you do, so the artifacts still building and the review stay in front of you.
   From 3.1.0 build 143 the drives stay for the next session (the summary's **Keep drives for
   the next session**, ticked by default): after Done, put in the next card and press Start.

Expected result:
- the source copies directly to each loaded destination, all at the same time, reading the source once per destination
- copy, selected verification, receipts, and logs finish before the session is considered complete; Full/Inline also write a hash-backed MHL, while Quick does not
- PDF, CSV, and HTML tree artifacts can continue afterward in the background

### Topping up a folder that is already there

Use this when a copy was made earlier and the source now has more: files added to a card, a folder
that could not be read the first time, or files chosen one by one (3.1.5).

1. Add the source and the same destination. The folder name must come out the same as before: the
   same alias, date and prefix. A different name makes a new folder and copies everything.
2. Read the note beside `Start`, for example *3 of 4 files already there*.
3. Click `Start`. The review says what is there and what is missing. Click `Copy Missing Files`.

Expected result:
- only the missing files are copied, and **a file already there is never replaced**
- at Inline or Full verification, the files already there are read and checked by hash first
- a new MHL and receipt cover every file; the earlier ones stay beside them
- a file that cannot be confirmed as the same one is kept, and listed as not copied

It is not offered when any file there differs, or when the missing files are in the folder in another
place, as they are after a sort. `Start Queue` and auto-advance never do this on their own.

### A folder on the source that cannot be read

macOS may refuse to open a folder, or a card may fail to list it. Before 3.1.6 it was left out
without a word.

1. The pre-copy review names the folder before anything is copied.
2. To fix it first, cancel, then give yourself access in **Finder ▸ Get Info ▸ Sharing & Permissions**,
   or try another reader or cable. Add the source again.
3. Or click `Start Copy`. Everything else is copied and verified, and the folder is listed as not
   copied on every destination. **Do not clear the card.**
4. Once the folder can be read, end the session, add the source again, click `Start`, then
   `Copy Missing Files`.

If you do not need the folder, add it under **Settings ▸ Card Copy ▸ Exclusions**.

```mermaid
flowchart TD
    S(["Start"]) --> Q{"Every folder<br/>readable?"}
    Q -->|"Yes"| C["Copy and verify"]
    Q -->|"No"| R["Review names<br/>the folder"]
    R -->|"Cancel"| F["Fix the access,<br/>add the source again"]
    F --> S
    R -->|"Start Copy"| P["The rest is copied; the folder<br/>is listed as not copied"]
    P --> E["Fix the access, End Session,<br/>add the source again, Start"]
    E --> M["Copy Missing Files"]
    M --> C
```

### Several cards to the same destinations

Use this for two or more camera cards going to the same set of drives.

1. Put the cards in. In Card mode each is added by itself; cards put in later are offered on one
   line under Sources (`Add All`).
2. Add the destinations they all share.
3. Leave the `Copy` switch on `Simultaneously` — this describes the **destinations**, which are
   written in parallel. **Sources are always copied one after another.**
4. Turn `Auto` on in the action bar so the next card starts by itself when the current one finishes.
5. Click `Start`. If the pre-copy review opens, read it, then `Start Copy`.

Expected result:
- one card copies at a time, to all its destinations at once; the next card starts on auto-advance
- the queue row is titled `2 sources` (not the name of one card) with a `Source 1 of 2` status line,
  and lists **one line per source** below it — each with its own bar and its own status:
  `Waiting`, `Copying & Verifying NN%`, `Verifying`, `Complete`, `Cancelled`, `Failed`
- the row's main bar covers the **whole run**, each card weighted by its scanned size. It does not
  reach 100% at the end of the first card and start again
- the estimated time remaining is for the card copying now, and says so
  (`~4m 20s left on this source`) — the clock restarts with each card
- counts are **file copies**, one per file per destination: a 47-file card to two destinations is
  `94` copies, the same number the activity log reports
- the menu bar popover shows `CARD_NAME · Source 1 of 2` and a second "All sources" bar

Per-source lines, the `Source N of M` label and the All-sources bar appear only when a run has
more than one source; a single-card run shows none of them.

### Verified destination to Archiware P5 (testing)

Use this only with expendable media and a non-deleting P5 archive plan until the
beta has passed your site acceptance tests.

1. In Settings → P5 Archive, enter the server and credentials, then click
   `Test Connection & Load`.
2. Select the archive index, P5 client, and non-deleting archive plan. Confirm
   the P5 client sees the CopyTrust destination at the same absolute path.
3. Select Full or Inline verification and enable `Archive verified copies to
   P5`. In the CopyTrust destination list, check `Archive to P5` beside the one
   destination that P5 should archive.
4. Run the copy and wait for copy, verification, MHL, sorting, and enabled
   artifacts to finish.
5. Inspect `Receipts/COPYTRUST_P5_ARCHIVE_REQUEST_*.json` for the P5
   job ID/state, then confirm the job and `CT_*` fields in the P5 web GUI.

Pipeline order:

`copy → verify → MHL → sort/artifacts/proxy/provenance → P5 archive request`

P5 failure is supplementary: it leaves the successful copy result intact and
records an actionable deferred request. Restore is performed in P5; verify the
restored files against the preserved capture MHL/xxHash64 before accepting them.
For relay chains, the pre-copy check evaluates the P5 choice across all legs,
so a P5 destination on a later stop is reported without a false no-destination
warning.
Follow
[CopyTrust → P5 Restore and Hash Verification](CopyTrust_P5_Restore_and_Verify_Workflow.md)
for the complete manual restore, reconciliation, and hash-verification procedure
and the explicitly planned coordinated workflow.

### Relay chain
Use this for `A -> B -> C` — camera card to drive to NAS.

1. Add one source (camera card).
2. Add destinations in order — **fastest drive first** (SSD before NAS).
3. Set the `Copy` switch above the destination list to `In series`. It shows the chain path and
   the reminder to put the fastest drive first.
4. Check the `Stop 1` / `Stop 2` labels. Reorder with the up/down arrows if needed.
5. Set `Archive to P5` and `Create proxies` on the rows you want them on. A new chain starts with
   P5 on the first stop and proxies on the last.
6. Click `Start`. CopyTrust builds the chain and runs it in one action. A new chain has P5 and
   proxies on, so the pre-copy review opens for them (it opens whenever there is something to read).
7. Confirm the pre-copy review, which shows the whole chain plus one card per stop.

Once running, each leg appears in the queue panel:
```
⦿ A001 → Example SSD
A001 · Camera Card  →  Example SSD · Drive
Step 1 of 2 — copies from A001 (camera card).

⦿ Example SSD → Example NAS
Example SSD · Drive  →  Example NAS · Network
Step 2 of 2 — waits for Example SSD (drive) to be verified, then copies from it.
```
Hover any row to see exact folder paths. Right-click for `Reveal Source in Finder` or
`Reveal Destination in Finder`.

Expected result:
- `A -> B` runs first — camera card copies to the local drive and is verified
- once verified, the output of `B` becomes the source for `B -> C` — NAS copy reads from the local drive, not the card
- background PDF, CSV, and HTML tree work does not block the next relay leg
- automatic contact-sheet PDF opening does not block receipt or artifact completion
- the camera card can be ejected as soon as Step 1 is trust-complete
- **contact sheet PDF is faster for Step 2 and later:** thumbnails from Step 1 are cached and reused — no redundant preview generation for the same card content
- building the chain writes an immutable `COPYTRUST_WORKFLOW_PLAN_<sequence-id>.json` with ordered legs, queue/sequence/step IDs, dependencies, and each destination's proxy/P5 choices
- each session log identifies its active queue item and plan; the same plan is exported into every leg's `Receipts` folder

### Relay workflow evidence

The workflow plan is written when the chain is authored, before any leg runs,
and is never rewritten to reflect later state. It contains no password. Session
logs add structured `workflow setup`, `workflow source`, and `workflow
destination` entries that link execution back to the plan. A newly queued chain
always receives a new sequence identity, even if its paths match a prior chain,
so stale completed rows cannot satisfy its dependencies.

### Mixed queued sessions
Use this when different cards need different destination sets.

1. Build one source/destination setup.
2. Click `Queue Current Session`.
3. Build the next setup.
4. Click `Queue Current Session` again.
5. Reorder queued rows with the queue arrows if needed.
6. Click `Start Queue`.

Expected result:
- each queued row runs in visible queue order
- a standalone queued row can be moved ahead of or between relay-chain rows if you intentionally reorder it
- trust-critical copy work finishes before the next queued session starts
- queue rows show a coloured mode badge (blue Card / green Folder) — each session uses its own mode

### Queue manager — staging during active copy
Use this when you want to set up the next batch while a copy is already running. The UI transforms into a compact queue manager when a copy starts.

1. Start a copy. The source/destination panels transform into the **Copy Queue** manager.
2. Click **[+ Add]** in the queue header, or **Add** on the "1 more card mounted" line. Both take you to the **Start** page (from 3.1.0 build 142).
3. Add the card in Sources as usual and name it if the preset asks. It joins the running copy. Drives and the Card / Folder mode are locked until End Session.
4. Alternatively, drag a volume from Volumes onto the drop target strip under the running card. A card added to the same drives as the running copy joins it (*4 sources*) once it is named and reviewed.
5. Repeat to stage more batches if needed.
6. The running row shows its progress panel already — percentage, speed, time remaining, a
   bar per destination, and files as they are copied and verified. Click the summary line to
   collapse it. The row lists one line per source when the run has more than one.

Expected result:
- the currently-running copy is not interrupted
- staged batches auto-advance after the current copy completes (with auto-advance on), including batches added via [+ Add] during a direct-start copy
- destinations default to the same ones the running copy uses
- completed items older than 24 hours auto-prune on app launch; use "Clear Done" for immediate cleanup

### Freeing a card reader without ending the run

When a source reaches **Completed This Run / Completed Sources**, read its trust verdict. If it is
**copied & verified / Ready to eject** and has the required verified-copy count, use **Eject** on
that completed source. An active card does not offer the same unqualified action, and a failed eject
must leave the card visible rather than showing false success. Auto-eject can do this for a clean
source card when enabled.

After the card ejects, put the next card in the freed reader. Add it with **[+ Add]**, the running
copy's drop strip, or **Source** on its Volumes tile. Under enforced naming, answer the naming sheet
and read its landing preview before it joins the run. A card for the same destinations joins the
current run and auto-advances; proxies, reports or P5 still active for an earlier card do not hold
its copy. A card for different destinations stays as a separate queued batch.

This turnover does not erase the earlier card's row, verdict, receipt or copy-map evidence. Queue
**Clear Done** removes completed queue rows from the display; it is not the trust decision that
makes a physical source card safe to remove.

### After cancelling a copy with queued batches

If you cancel a copy and queued batches remain, the action bar simplifies to:
- **Resume** — retry the cancelled copy
- **Resume Queue** — start the remaining queued batches without retrying the cancelled one
- **End Session** — close the session and save partial results

Review Summary, Reveal Receipts, Reveal Log, and Reveal Manifest are accessible from the **File menu** at any time.

## Receipt Speed Summary

Every session receipt now includes a `COPY SPEED SUMMARY` block showing average copy speed and verify speed per destination, making the performance of each leg immediately readable without digging through the detailed timing lines.

For a relay-chain session the summary makes the strategy legible at a glance:

```
COPY SPEED SUMMARY
  [1] MacBook Pro SSD       218 MB/s copy  |  387 MB/s verify  |  4m 32s
  [2] Example NAS           387 MB/s copy  |  412 MB/s verify  |  2m 21s
  --------------------------------------------------
  Session total: 265.7 GB in 6m 53s  (avg 654 MB/s across all legs)
```

This shows directly why the relay strategy works: offloading from the camera card to a fast local SSD first frees the card faster, and the slower NAS copy then reads from the already-verified local copy rather than the original card.

The JSON receipt also stores `averageCopySpeedBytesPerSecond` and `averageVerifySpeedBytesPerSecond` as explicit fields per destination, so speed data is machine-readable without recalculating from duration and byte count.

## Reviewing Queued Sessions Before Running

Click the `›` chevron on any queued row to expand it inline. Shows source name, type, and path (read-only) and destination name, type, and path with an editable alias field. No workspace change. Multiple rows can be expanded simultaneously.

- Edit a destination alias directly in the expanded row — no need to Load.
- Hover any row for a path tooltip. Right-click any row for `Reveal Source in Finder` / `Reveal Destination in Finder`.

The `Load` button is for running a specific leg out of queue order. For editing and inspection, use the `›` expand panel — it does not disturb the workspace.

## Start, Stop, Continue, and Reset

### Starting a copy

| Situation | Button |
|-----------|--------|
| Source and one destination in workspace | `Start` |
| Source and 2+ destinations, `Copy: Simultaneously` | `Start` (all at once) |
| Source and 2+ destinations, `Copy: In series` | `Start` (builds the chain and runs it) |
| Sessions staged in the queue | `Start Queue` |
| Specific queued leg loaded via Load | `Start` (runs that leg only) |

The primary button is always `Start`. The `Copy` switch and the pre-copy review carry the
detail of what it will run.

### During a running copy

| Situation | Button |
|-----------|--------|
| Open the full progress sheet | `Progress` (icon-only, bottom bar) |
| Hide the progress sheet, keep copying | `Hide` (in progress sheet) |
| Inspect results mid-run | `Review & Verify` (main window) |
| Stop the copy | `Cancel Copy` (bottom bar or progress sheet) |
| See live speed | Speed badge in the bottom bar |

The action bar during copy is streamlined: Reset Session, Card/Folder picker, and Preflight
badge are hidden. The running row shows its progress panel by default, and the Activity Log
stays closed unless you open it — turn on *Settings → Post-Copy → During Copy* to have it
open itself as it used to. From 3.1.0 the run is on the **Transfers** page, and **Start** (⌘1)
shows the Sources and Destinations panels at any time: add a card there and it joins the run.
Started cards, the drives and the Card / Folder mode are locked until End Session, and End Session
keeps the drives for the next session unless you untick **Keep drives for the next session**.

### After a cancel — progress sheet

| Situation | Button |
|-----------|--------|
| Resume from where it stopped after cancel or recoverable partial failure | `Resume` |
| Dismiss and return to main window | `Done` |

`Resume` is not offered for a copy with a folder that could not be read. Fix the access, end the session,
add the source again and use `Copy Missing Files` (3.1.6).

### After a cancel — main window

The action bar simplifies to just two (or three) buttons:

```
[ Resume ]  [ Resume Queue ]  ...  "Session cancelled — resume or end?"  ...  [ End Session ]
  primary      if queued                    status label                         secondary
```

- **Resume** — retry the copy from where it stopped
- **Resume Queue** — appears when queued batches remain; starts the remaining queue
- **End Session** — close the session and save partial results

All other controls (Reset Session, Card/Folder picker, Preflight, Auto toggle, naming preview, Reveal buttons) are hidden. Review Summary and Reveal actions are accessible from the **File menu**.

### After a completed run — main window

```
[ Review Summary ]  ...  "Copy complete"  ...  [ End Session ]
     primary ●                                    secondary
```

- **Review Summary** (blue) — open the session summary sheet; `End Session` is also inside it
- **End Session** — close directly without opening the summary sheet

All other controls (Reset Session, Card/Folder picker, Preflight, Queue, naming preview, Start) are hidden. Reset and Start become available after ending the session.

### Loaded session — queue management

When a queued session is loaded via `Load`:

| Button | What it does |
|--------|-------------|
| `Start` | Run this leg now |
| `Return to Queue` | Put the leg back in the queue, clear the workspace, queue intact |
| `Reset Session` | Wipe the workspace AND the entire queue |

**Reset Session is always destructive and always wipes everything — use Return to Queue if you just want to un-load.**

## Fixing a Wrong-Order Relay Chain

If you built a relay chain with destinations in the wrong order (e.g. NAS before SSD), click `Edit` on any leg in the queue panel. This removes all legs of that chain and returns the source and destinations to the workspace in their original order. Reorder the destinations using the up/down arrows in the destination panel, confirm the `Copy` switch still reads `In series`, then click `Start` again.

`Edit` is only available while all legs are still pending — it is disabled once the chain has started running.

## End Of Run

Two exit paths are available from the main window after any run completes or is cancelled:

**Quick exit — no summary sheet required:**
Click `End Session` in the action bar. The session closes, results are saved, and the workspace clears. Use this when you are confident the run is good and just want to move on.

**Review first:**
Click `Review Summary` (after a completed run) to open the summary sheet, then click `End Session` from inside.

After a completed run, the action bar shows only `Review Summary` and `End Session` with a "Copy complete" label. After a cancelled run, the bar shows `Resume` and `End Session` with a "Session cancelled — resume or end?" label.

Summary sheet actions (if you open it):
- `Copy`
- `Reveal Summary`
- `Manifest`
- `Log`
- `End Session`
- `End` / `Wait` when background artifacts are still running

After `End Session`, use the main UI for:
- `Review Last Summary…`
- `Reveal Receipts`
- `Reveal Log`
- `Reveal Manifest`
- `Reset Session`

The main workspace is cleared at session end, so use those review buttons instead of expecting the previous sources or destinations to remain loaded.

## Volume Disconnect Recovery

CopyTrust now monitors destination volumes in real time. If a destination drive or NAS disconnects:

1. The active copy is cancelled immediately with a clear message.
2. The Start button is blocked until the volume returns.
3. When the volume remounts, the copy resumes automatically — verified files are skipped.
4. Failed artifacts (contact sheet, CSV, HTML tree) are retried.

If auto-resume does not trigger, use `Start` manually — the resume infrastructure will detect partial progress and skip verified files.

### Pre-copy check

Before scanning begins, all destination volumes are verified as reachable. If a destination disappeared between setup and start, the copy is blocked upfront.

## macOS Notifications

CopyTrust posts native macOS notifications for: copy complete, copy failed, volume disconnect/reconnect, auto-resume, verification, and artifact completion/failure.

Open **Settings > Notifications** to toggle each event. Use **Send Test Notification** to verify system permissions.

If notifications do not appear, check **System Settings > Notifications > CopyTrust**.

## Self-Test

Open **Settings > Self-Test** to check that your Card or Folder settings do what you expect, without a real camera card. CopyTrust makes sample files, copies them with the real copy engine, and checks every copy.

Fourteen tests cover the copy, the delivery folder name, the file name prefix, this mode's exclusions (switched on and off), sample exclusions, hidden, empty and system files, the verification level, a damaged copy being caught, sorting into type folders, the metadata CSV and contact sheet, awkward file names, a card that arrived with its own MHL, resuming after an interruption, and a P5 dry run. Each check is green (passed), red (failed), grey (skipped, with the reason) or orange (a known problem). Reports are saved to `~/Library/Application Support/CopyTrust/TestReports/`.

See the Self-Test section of the CopyTrust User Guide for details.
