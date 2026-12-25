# CopyTrust User Guide

Date: 2026-12-23
Release status: **3.1.6 build 164** (beta). To test it, see `CopyTrust_TestingGuide.md`. It is the Latest release, of all three apps. CopyTrust, Drop Verify and Folder Copy Compare are usually released together
with the same version and build; builds 123 to 135, and 137 to 163, are CopyTrust alone. What changed in each release is in the release notes and the CHANGELOG, and inside the app under Help ▸ What's New in CopyTrust, which lists the ten newest builds and links to the full release notes on GitHub.

**Shooting away from the facility?** `CopyTrust_OffSite_Workflow.md` is the running order for a card
copied to a drive on location and that drive ingested at the facility, with the folders, files and
receipts each step writes.

**Working a shift rather than reading a reference?** `COPYTRUST_WORKFLOW_ENFORCED_NAMING.md`
and `COPYTRUST_WORKFLOW_PLAIN.md` are the two running orders — one for a facility whose
convention CopyTrust applies, one for copying where you decide the names and places.
For a one-page fan-out walkthrough see [CopyTrust_FirstRun.md](CopyTrust_FirstRun.md).

## Purpose

CopyTrust supports more than one real ingest workflow. The app is strongest when the operator can choose the simplest safe pattern for the job instead of forcing every case into one queue model.

This guide describes the main ways to use the app today and when each method makes sense.

## Core Mental Model

- A **source** is a camera card, a folder or upstream verified copy, or a set of files you chose (3.1.1).
- A **destination** is where CopyTrust writes the copy.
- In a normal session, **every loaded source copies to every loaded destination**.
- With **two or more destinations**, a **Copy** switch appears in the Destinations header, as two
  orange icons: **Simultaneously** (branching arrows) or **In series** (arrows in a line). Hover it
  for what each does. That switch is the only thing that chooses between a fan-out and a relay
  chain. (Before build 123 it was a labelled box above the destinations; the fastest-drive advice
  now sits under the destination tiles, and so do a naming preset's banners, so the source and
  destination tiles start level.) With one destination there is nothing to choose and the icons do
  not appear.
- Under the destination tiles, one line says what Start will do (build 124): in series the chain,
  `DJI Card → RAID → Shuttle`; simultaneously the fan-out, `DJI Card → RAID, Shuttle (at the same
  time)`. With several cards it says `3 cards`. When two destinations share a name, such as two
  folders on one disk, the line uses their folder names instead.
- The window has **two pages**, **Start** (cards and drives) and **Transfers** (the run), from
  3.1.0. See *Start and Transfers — the two pages*, below.
- There is **one Start button**, always labelled `Start`. It runs whatever the Copy switch says.
  The pre-copy review opens first only when something needs a look (build 123).
- A **relay chain** (`In series`) means the verified output from one destination becomes the
  source for the next step. The source is read **once**.
- A **fan-out** (`Simultaneously`) copies to every destination at the same time. The source is
  read **once per destination**.
- `Queue Current Session` saves the current setup and clears the workspace so another setup can be staged.
- `Start Queue` runs queued sessions in order.
- Before a new run begins, the **workflow review** shows the overall topology and one card per destination, including that destination's proxy and P5 choices.
- A queued relay chain writes an immutable, password-free `COPYTRUST_WORKFLOW_PLAN_<sequence-id>.json` that binds its ordered legs, dependencies, and destination choices.

## Start and Transfers — the two pages

*From 3.1.0.* The window has two pages, switched at the top left or with **View → Start (⌘1)**
and **View → Transfers (⌘2)**.

| Page | What it has | When it shows |
| --- | --- | --- |
| **Start** | Sources and Destinations: the cards, the drives, the Volumes strip, the bottom bar with Card / Folder and presets | With no run open, and whenever you switch to it |
| **Transfers** | The copy queue, the running copy's progress, Post-Copy Verification, the finished cards | Pressing Start moves here; greyed out when no run is open |

**Which page shows when.** Pressing Start moves the window to Transfers; End Session (then Done)
brings it back to Start. In between, the page stays where you put it. The menu bar's **Show
CopyTrust** and a click on a CopyTrust notification open Transfers while a run is open, and so does
relaunching CopyTrust with a run open. While a run is open the Transfers button shows its status:
*Copying 2 of 4*, *4 done*.

**Adding a card during a copy.** Go to Start and add it in Sources: drop it, use the Add buttons,
or click **Source** on a tile in Volumes. It joins the run and copies after the cards already in it,
named first if the preset enforces naming, then given the pre-copy review. On Transfers, the queue's
**+ Add** takes you to Start; dropping a card on the queue's drop strip adds it without leaving
Transfers. A card you put in the reader during a copy is offered on both pages as *1 more card
mounted*, with **Add**. It is never added by itself: a card in a run is copied as soon as its turn
comes, so it waits for your click.

**What is locked while a run is open** (until End Session):

- **Started cards.** Only a card that has not started can be removed or renamed; cards copying,
  verifying or finished are shown greyed.
- **The drives**, with *Drives are locked while this run is open* under them. Loading a preset is
  disabled too, because a preset brings its drives.
- **Card / Folder mode.** The toggle leaves the bottom bar and a locked *Card mode* or *Folder mode*
  label shows at the top right of the window.

The window header keeps the name and build number during a run.

**Copy N New Cards.** With a run open but not copying (auto-advance off, or a late card's review
cancelled), Start copies only the cards added since and says how many.

**After End Session.** The summary has **Keep drives for the next session**, ticked by default and
remembered. Cards are cleared; the drives and folders stay on Start, with their names and P5 and
proxy choices. Untick it in the Session Ended summary and the drives leave Start at once. Reset
Session clears everything.

**Single files as a source.** *From 3.1.1.* See *Copying single files*, below. (3.1.0 refused a
dropped file with an orange note.)

## Copying single files

*From 3.1.1.* A deliverable, a grade export, a sound file from set: drop the files on **Sources**,
or press the folder button in the Sources header and pick them (⌘-click picks several). Only those
files are copied. No folder needs making in Finder first.

- **Files dropped together become one source.** Drop two clips at once and there is one tile;
  drop them one at a time and there are two. Files from two drives make one source per drive.
- **The source is named after the folder the files are in**, the nearest folder they share. Files
  at the top of a drive are named *Chosen files*. Rename the tile as usual.
- **Files keep their place below that folder.** `Exports/A001.mov` and `Exports/Audio/A001.wav`
  arrive as `Exports/A001.mov` and `Exports/Audio/A001.wav` under the destination folder, with the
  same naming and sorting as a folder source.
- **A file you chose is copied even if it is hidden or matches an exclusion.** Choosing it is the
  instruction. Folders dropped in the same drop are still walked with the usual hidden-file and
  exclusion settings.
- **The tile says Files**, with a teal badge, and *N chosen files from <folder>*. Hover it for the
  first ten names; the details list up to 200. It is never offered for eject: the files sit on a
  drive that holds other things.
- **Works in Card and Folder mode**, in queued sessions and saved sessions, and as a card added
  during a copy.
- **A source that overlaps another is refused**, with an orange note: a file that is already inside
  a folder source, or the same file chosen twice, would be copied twice.
- **A chosen file that is gone at Start** (deleted, renamed, the drive ejected) is named in the
  result as *no longer where it was chosen*. The other files still copy, and the verdict is not clean.
- **Evidence.** The receipt has a **Chosen** line under the source, "N files chosen by hand - only
  these were copied from this folder", with up to 20 names. The JSON receipt has `selectedFiles`
  and `selectedFileCount`; the session manifest, provenance record and session log carry the same
  list. A folder source writes none of these.
- **Not yet:** adding files to a tile that already exists. Drop them again together, or remove the
  tile and drop them all.

To check it on this Mac, **Settings ▸ Self-Test ▸ Single Files** copies two chosen files beside
ones that are not chosen, one of them hidden, and one deleted before the copy.

## Startup And Help

What opens by itself: the **What's New** panel, once after each new version or build, listing
what changed since the last published release. Nothing else opens at launch. (Before 3.0, Help
opened on first use; it no longer does.)

Help is under `Help > CopyTrust Help`. It opens on **Quick Start**, the order of work for an
ordinary copy (corrected for the 3.0.14 start-up in 3.0.19):

1. Load your house preset first, if you use one; add the P5 password if you archive to P5.
2. Choose Card or Folder in the bottom bar. In Card mode the mounted camera cards are added as
   sources by themselves.
3. Tick the destinations offered (SAN, shares, drives), press **Add Selected…** and choose the
   project folder on each.
4. Read the destination tiles: free space in green, or **Tight** / **Won't fit**.
5. Press **Start**. The pre-copy review opens only when something needs a look.
6. Contact sheet PDF and EXIF / media CSV are per mode, in `Settings > Post-Copy`.
7. Press **End Session** when every card is done; the summary stays until **Done**.

**Advanced Start** covers two or more destinations, the `Copy` switch and relay chains;
**Several Cards at Once** covers a run of several cards. The Quick Start in the public documentation
(`CopyTrust_QuickStart.md`, with a PDF: the steps on one page, a diagram on the next) follows the same steps.

## Interface Size — making the text and controls larger

Added in 2.8.2. CopyTrust can be shown at four sizes, for anyone who cannot comfortably read
the app's smaller text.

| Size | Scale |
|---|---|
| Standard | 100% |
| Large | 125% |
| Extra Large | 150% |
| Maximum | 200% |

Three ways to change it:

1. The `1x / 1.25x / 1.5x / 2x` control at the top right of the main window.
2. `View > Interface Size`.
3. `Command-Plus` and `Command-Minus`. `Command-0` returns to Standard.

`Settings > Appearance` carries the same four sizes with a live sample, so a size can be judged
without closing Settings.

**What grows.** Text, controls, spacing, icons and the constrained columns that hold them — and
the window itself, by the same ratio, clamped to the screen. Doubling the text inside a window
that stays put only means less fits, so the window grows with it and the same content stays on
screen. Where the display cannot give the window the room, the layout reflows instead: the
controls on a destination row move onto their own line rather than being squeezed.

**Where it is stored.** In this Mac's preferences, remembered between launches. It is never
written into an operator or destination preset — interface size is a personal accessibility
preference, not copy policy — so loading a preset never changes how large the app is.

**Known limits in 2.8.2.**

- The tab strip along the top of Settings did not grow. Since 2.8.5 Settings lists its tabs down
  the left side instead, and the list grows with the rest of the app.
- The update alert (`CopyTrust > Check for Updates…`) is a system alert and does not grow.
- Resizing the window by hand and then changing size scales from the window's original size,
  which looks like a jump. Relaunching settles it.

**macOS also helps, and works alongside this.** `System Settings > Accessibility > Zoom` and
`Hover Text`, and a larger text display resolution under `System Settings > Displays`.

## Workflow Summary

| Method | Best for | Current status | Recommended setup |
| --- | --- | --- | --- |
| Method 1: One card to multiple destinations | Safe dual-copy ingest such as `A -> B` and `A -> C` | Implemented | One live session, two or more destinations, `Copy: Simultaneously`, then `Start` |
| Method 2: Relay chain | Fast first copy, then slower downstream copy such as `A -> B -> C` | Implemented | One source plus ordered destinations, `Copy: In series`, then `Start` |
| Method 3: Mixed queued sessions | Different cards going to different destination sets in walk-away order | Implemented | Separate queued sessions, then `Start Queue` |

Methods 1 and 2 are the same three steps — add the card, add the destinations, press `Start`.
The only difference is which side of the `Copy` switch is selected.

## Getting started: suggested cards and destinations

Since 3.0.14, the window does the hunting for you. When it opens with nothing chosen, the empty
Sources and Destinations areas list what is mounted, and the **Volumes** strip below opens so
everything else is in sight too. (Close Volumes and it stays closed until the window is empty again.)

**Sources: camera cards are added by themselves** (Card mode, build 121). Every mounted camera card
becomes a source as soon as it is seen, at launch or when it goes in; there is nothing to tick or
accept. Remove a card you don't want (× on its row, or Remove on its tile's right-click menu) and it
stays out until it is taken out and put back. Not while a copy runs: then a card that goes in is
offered on the one line under the list. A card already copied in this session is not added again.
Turn this off in **Settings › Card Copy › Suggested Volumes › Add mounted camera cards
automatically**; the cards are then listed **ticked** instead, with their detected type (DCIM, Sony
XAVC, Arri…), their size and **NEW**, and **Add Selected** adds them. Folder mode never adds or
suggests sources: there, folders are picked by hand. Only camera cards are suggested. Drives,
including recorder SSDs, come from Volumes or a drag, and a folder copy suggests no sources. With
enforced naming on, each added card is named and given its project before it can copy, as when it
is added any other way.

**Destinations: SAN, shares and drives, nothing ticked.** Listed in that order (SAN, network
shares, cloud filespaces, external drives), each with its kind and free space. Where the footage
goes is your choice, so nothing is ticked for you. Tick and press **Add Selected…**: for each
ticked volume a folder chooser opens at the top of the drive. Pick or make the project folder and
press **Copy Here**. **Copy Here** with nothing selected uses the top of the drive, and Cancel skips
that volume. Never listed: this Mac's own disk, read-only volumes, camera cards, anything already a
source, and shares that are not mounted. When the preset names its destinations or enforces where
the footage goes, nothing is suggested and the preset decides.

**After the first one.** Once a list has a row, what is still mounted and unused shrinks to one
line under it. Under Sources it reads **2 more cards mounted: A002, A003** with **Add All**, whose
arrow adds one card (a single card gets a plain **Add**). Under Destinations it reads **1 more
destination available:** with **Add…**, which asks for the folder as above. **×** stops offering
them until they are taken out and put back. A card already copied in this session is not offered
again while it stays in the reader; the next card in the same reader is.

**Volumes works the same way.** A tile's **Source** button, or dragging the tile onto Sources,
adds it at once. **Dest**, or dragging onto Destinations, opens the same folder chooser.

**Changing a destination's folder.** Right-click a destination row and choose **Choose Folder…**.
It keeps its place in the copy order.

**Hiding a drive for good.** A backup drive that is always plugged in can be hidden: right-click it
in Volumes, or on its suggestion row, and choose **Never Suggest This Volume**. It stays in Volumes,
where the same item reads **Suggest This Volume Again**; **Settings › Never Suggested Volumes**
lists them with **Suggest Again** and **Reset All**. Camera cards cannot be hidden this way, because
card names repeat and some cards have no ID, so a saved one could hide the next card.

**What each row is.** Every suggested and added volume has a large icon whose colour and shape say
its kind: card, SSD, drive, network share, SAN, cloud filespace, this Mac or folder. In list view the
word is written under it; on a tile it is in the tooltip and the details (build 122). The icon is
the same before and after the volume is chosen.

**The add buttons** (build 121). Each panel header has two icon buttons. The **folder** opens the
Finder chooser (what **Add Source** and **Add Destination** did). The **drive** opens a popover of
the mounted volumes as tiles: click one to add it; for a destination the folder chooser follows.
The popover lists everything mounted and not yet chosen, including drives hidden from suggestions.
In Volumes, **Eject All** and **Refresh** are icons too; hover for their names.

**Icon view and list view** (build 120). The switch beside the add buttons chooses how sources and destinations are drawn; one setting covers both panels.

- **Icon view** (the default) shows each one as a tile: a large icon, its name in large type, and
  one status line.
  For a source that is the size and file count, *Scanning…*, or the copy's progress; under enforced
  naming, the project too (orange *No project yet* until it has one). For a destination it is the
  free space, green when the queued cards fit, or **Tight** or **Won't fit** in orange or red
  (build 123; it said **Fits** too before). A long name wraps to two lines and is cut in the middle
  after that; hover it for the full name and path. A corner badge appears only when something needs a
  look: a preflight warning, a slow connection, a missing drive, a failed copy, or a card still
  needing its project. In series, a number in the other corner is the stop. Small text tags under a
  destination say what is on: **P5**, **Proxies**, **Off site**, **Overflow**.
- **Renaming a source:** double-click its name on the tile, or right-click › **Rename…**, or use the
  name field at the top of its details.
- **Click a tile** for its details (build 122): the name in a large field with a pencil, one summary
  line (*Camera card · DCIM ✓, DJI · 13 files · 25.54 GB*), the path, then only what adds to that:
  the manifest and prior-copy lines, the connection, and under enforced naming the project controls
  and landing preview. A destination's details hold the space check, the connection, and its
  choices with a line each: Archive to P5, Create proxies, Off site, **Use as Overflow Drive**, then
  Choose Folder…, Eject… and Remove. **Right-click** a tile for Get Info…, Rename… (sources), Reveal
  in Finder, Choose Folder…, Eject and Remove.
- **Overflow drive** (called "Only cards that do not fit elsewhere" before build 122): a destination
  that takes only the cards that do not fit on the other destinations, for a spare drive added when
  the main one fills.
- Suggested cards and destinations are the same tiles, dimmed until ticked, with the tick in the
  top-left corner and × in the top-right.
- **List view** is every detail in every row, as before build 120.

**Turning it off.** **Settings › Card Copy › Suggested Volumes** brings back the plain drop zones.

## Method 1: One Card To Multiple Destinations

Example:
- camera card `A`
- destination `B`
- destination `C`

Use this when:
- you want the same card copied directly to two or more destinations for safety
- both destinations are ready now
- you do not need to free the card before the slower destination finishes

How to do it:
1. Put camera card `A` in the reader. In Card mode it is added as a source by itself (see
   *Getting started* above); in Folder mode, or with automatic adding off, add it by hand.
2. Add destination `B`: tick it under Destinations, **Add Selected…**, choose the folder.
3. Add destination `C` the same way.
4. Leave the `Copy` switch on `Simultaneously` (the default).
5. Click `Start`. If the pre-copy review opens, confirm it. Since 2.8.7 it is the only window: the
   active Camera Card exclusions and any folders CopyTrust will create — one row per destination —
   are sections of it. Since build 123 it opens only when it has something to say.

What CopyTrust does:
- it treats this as one ingest session
- source `A` copies to both `B` and `C` at the same time, reading the card once per destination
- trust-critical work completes before background PDF/CSV artifacts
- `Review & Verify` lets you inspect the session without ending it
- once all work is done, `Review Summary…` becomes the main review action

Additional cards with the same destinations:
- If you want the next camera card to follow the same destination set, you can keep using the same destination list.
- Add another card source and it will also copy to the preselected destinations.
- If you want a true walk-away queue with cards staged one after another, use `Queue Current Session` after each source-and-destination setup, then click `Start Queue`.

When to prefer separate queued sessions instead:
- when each card should be staged and reviewed as a distinct job
- when the source cards will arrive over time
- when you want a clearer per-card queue history

## Method 2: Relay Chain

Example:
- camera card `A`
- fast destination `B`
- slower destination `C`

Goal:
- copy `A -> B` first
- trust-verify that first leg
- then use verified output on `B` as the source for `B -> C`

Use this when:
- destination `B` is the fastest safe offload target
- destination `C` is slower, remote, or network-based
- you want to free the camera card sooner

How to do it:
1. Add camera card `A` as the source.
2. Add destinations in relay order: `B` first (fastest drive — SSD), then `C` (slower — NAS).
3. Set the `Copy` switch above the destination list to **In series**. It shows the chain path,
   e.g. `Card A → SSD → NAS`, and a line explaining that the source is read once.
4. Check the `Stop 1` / `Stop 2` labels on each destination row. Reorder with the up/down arrows
   if needed — **put the fastest drive first**.
5. Check `Archive to P5` and `Create proxies` on the rows you want them on. A new chain starts
   with P5 on the first stop and proxies on the last — camera archive first, editing storage
   last. Everything stays adjustable on the destination rows afterwards.
6. Click `Start`.
7. Confirm the pre-copy review. It shows the full chain and one card per stop.

CopyTrust builds the queued chain and starts it as a single action, so **a relay chain always
shows the pre-copy review**. There is no separate queue-then-start step.

**Suggested order.** In series, CopyTrust looks at how fast each drive has been in earlier copies, or failing that how fast its connection can
be, and when a later stop is clearly faster than Stop 1 it says so under the chain: *"SSD averaged 410 MB/s and NAS 88 MB/s. Put SSD first so
the card is free sooner."* **Move to Stop 1** applies it. It says nothing about a drive it knows nothing about (a new drive, a network share),
and nothing while copying or in Simultaneously mode. The card is free once Stop 1 is verified, which is the point of putting the fast drive
there.

Speed ordering tip:
- Copy to your **fastest destination first** (SSD before NAS). This frees the camera card sooner and lets the slower NAS leg run from a local verified copy, not from the card itself.
- The `In series` side of the Copy switch reminds you of this.

What CopyTrust does:
- Step 1 copies from the original camera card to the first destination and verifies it.
- Step 2 waits for the verified output from Step 1, then copies from that verified folder — not the card.
- Later steps continue in the same way.
- PDF/CSV artifact work from Step 1 does not block Step 2.
- The end-session receipt summarises the full relay run with per-leg speed data.
- **Contact sheet PDF generation is faster for relay chains:** thumbnails generated for the first destination are cached on disk and reused for every subsequent leg — no redundant preview work for the same card content.
- when the chain is built, it writes one immutable workflow plan with the sequence ID, ordered destinations, step IDs, dependencies, verification/artifact settings, and explicit per-destination proxy/P5 choices
- every relay session log identifies its active queue item and links back to that plan; the plan is exported beside each leg's receipts

What the queue panel shows once the chain is running:

Each relay leg appears as a distinct row with a chain icon prefix and blue tint. For a card-to-SSD-to-NAS relay the operator sees:

**Step 1 row:**
```
⦿ A001 → Example SSD
A001 · Camera Card  →  Example SSD · Drive
Step 1 of 2 — copies from A001 (camera card).
```

**Step 2 row:**
```
⦿ Example SSD → Example NAS
Example SSD · Drive  →  Example NAS · Network
Step 2 of 2 — waits for Example SSD (drive) to be verified, then copies from it.
```

Hovering over either row shows the exact folder paths:
```
Source: /Volumes/A001
Destination: /Volumes/Example_SSD/Ingest/Example_Project
```

Right-clicking a queue row offers:
- **Reveal Source in Finder** — opens the source volume or folder directly
- **Reveal Destination in Finder** — opens the destination folder directly

Right-click on destination rows:
- The context menu offers **Reveal in Finder** and **Remove Destination** for any destination at
  any time. Under a naming preset, Reveal opens the folder the next card will be copied into, or
  the deepest part of it that exists yet (the project folder, say), rather than the top of the
  volume (build 123). It no longer carries a relay-chain action — the `Copy` switch is the one place that
  choice is made.

Destination Sort and relay chains:
- If Destination Sort is enabled, sorting is **skipped on intermediate legs** and only runs on the final destination. This prevents the sort from moving files while the next leg is reading from them. The final destination gets the organized type-folder layout.

Important note:
- The current relay workflow requires **one source and two or more destinations in order**.
- If you want another camera card to follow the same relay path, stage it as a **separate relay-chain session**.
- `A → B → C` and `D → B → C` should be queued as two separate relay chains, not a combined multi-source relay session.

Why this matters operationally:
- the card gets offloaded to the fastest destination first
- the second leg reads from a verified upstream copy instead of keeping the card mounted
- slower NAS or network copies can happen after the first trusted copy exists

The session receipt now shows this directly. The `COPY SPEED SUMMARY` block lists each leg side by side so the speed differential is immediately visible:

```
COPY SPEED SUMMARY
  [1] MacBook Pro SSD       218 MB/s copy  |  387 MB/s verify  |  4m 32s
  [2] Example NAS           387 MB/s copy  |  412 MB/s verify  |  2m 21s
  --------------------------------------------------
  Session total: 265.7 GB in 6m 53s  (avg 654 MB/s across all legs)
```

This is the receipt-level proof that the relay strategy worked — the card-to-SSD leg was faster than a direct card-to-NAS copy would have been, and the NAS leg ran from the verified local copy without keeping the card mounted.

## Method 3: Mixed Queued Sessions

Example:
- Session 1: camera card `A -> B`
- Session 2: camera card `B -> D`

Use this when:
- different cards need different destinations
- you want to preload multiple distinct jobs and then walk away
- not every source shares the same destination set

How to do it:
1. Build the first source/destination setup.
2. Click `Queue Current Session`.
3. Build the second setup.
4. Click `Queue Current Session` again.
5. Repeat as needed.
6. Use the queue arrows if you want to change the run order before copy begins.
7. Click `Start Queue`.

What CopyTrust does:
- each setup becomes its own queued session
- queued sessions run in order
- `Start Queue` remains latched until the runnable list finishes; a queued
  Card/Folder profile with Auto Advance off does not stop an explicit queue run
- trust-critical work for one session finishes before the next queued session starts
- background artifact work can continue afterward without blocking the next queued session
- completed rows distinguish copy completion, artifacts, P5 archive, post-copy
  issues, and full completion
- a completed row's **Reveal** is a menu (2.8.6): for each destination, by name, **Copied Files**
  and **Receipts & Artifacts** (manifest, MHL, contact sheet, metadata CSV, file tree), plus
  **Proxies** when a preset pools them elsewhere — each opening that exact folder, with its path
  shown beneath. With enforced naming these are the project folders the files went to, not the
  volumes. **All Copied Files** / **All Receipts & Artifacts** open every destination at once
- queued rows can be intentionally reordered, including placing a standalone queued job before or between relay-chain rows

This is the strongest fit for:
- load-up-and-walk-away workflows
- different destination groups
- repeated operator staging before copy begins

## Choosing The Right Method

Use Method 1 when:
- the same card should go directly to multiple destinations right now

Use Method 2 when:
- the first destination is the fast safe landing point
- later destinations should read from that verified first copy

Use Method 3 when:
- different cards need different destination sets
- you want a staged queue of separate jobs

## Reviewing a Queued Session Before Running It

### Inline expand — recommended

Click the `›` chevron at the left edge of any queued row to expand a detail panel inline. No workspace change, no reset needed. Multiple rows can be expanded at once — useful for reviewing both legs of a relay chain side by side.

The expanded panel shows:

| | |
|---|---|
| 📷 `A001` | `Camera Card` · `/Volumes/A001` · Reveal |
| 💾 `[Example SSD ]` | `Drive` · `/Volumes/Example_SSD/Ingest/Example_Project` · Reveal |

- **Source rows** are read-only: name, type, path, Reveal in Finder.
- **Destination rows** have an editable alias field — rename a destination without loading the session into the workspace. Changes take effect immediately on the queued item.
- **Reveal** buttons open the exact source or destination folder in Finder.

Hover over any queued row to see the full source and destination paths as a tooltip. Right-click any queued row for `Reveal Source in Finder` and `Reveal Destination in Finder`.

### Load button — for running a specific leg out of queue order

The `Load` button fills the workspace with a queued session's source and destination. Use it when you want to run a specific leg independently rather than using `Start Queue`.

- After loading, press `Start` to run it.
- To put it back without running, click `Return to Queue` — this restores the session to `.queued` status and clears the workspace without touching any other queued items.
- `Reset Session` wipes the entire queue and workspace. Use it only when you want to start completely fresh.
- `Queue Current Session` is hidden while a session is loaded — this prevents accidentally enqueuing a duplicate.
- Load is one-at-a-time: the button is disabled if another session is already loaded or a copy is running.

For inspection and alias editing, prefer the `›` expand panel — it does not disturb the workspace.

## Session Lifecycle — Start, Stop, Continue, Reset

### Starting

| Situation | Button |
|-----------|--------|
| Source and one destination in workspace | `Start` |
| Source and two or more destinations, `Copy: Simultaneously` | `Start` (all at once) |
| Source and two or more destinations, `Copy: In series` | `Start` (builds the chain and runs it) |
| Sessions staged in the queue | `Start Queue` |
| A specific queued leg loaded via Load | `Start` (runs that leg only) |

The primary button is always labelled `Start`. It previously changed with the job
(`Start This Session`, `Copy to Both Now`, `Start Relay Chain`, `Start Loaded Session`), which
read as four different buttons. What `Start` will do is stated by the `Copy` switch above it and
confirmed in the pre-copy review.

**Pre-copy workflow review.** Because dragging a card in auto-selects
the copy mode, it is easy to start a card in Folder mode by accident — which
uses Quick verification and skips the contact sheet. To catch this, a
review appears when you start a copy. Its top-level diagram distinguishes a
single direct copy, multi-source/multi-destination fan-out, an ordered relay
chain, or one active copy followed by queued work. A separate card for every
destination identifies its source context, queue/relay step, verification,
sorting, artifacts, and explicit **Proxies** and **P5 Archive** states. Proxy
and P5 choices are evaluated across the complete relay sequence, including a
choice that exists only on a later stop.

The review says at the top whether anything needs a decision (3.1.3; it was a coloured banner
before). It never blocks: the **Start Copy** button is always available, and each question has its
answer already set.

Each problem is said once (3.1.2). P5 automatic archive on with no destination set to Archive to P5,
or proxies on with no destination set to create them, has its own section with the choices in it, and
is not repeated under **Workflow warnings**. A copy to off-site drives only, where no proxies is the preset's answer,
shows neither.

The review also summarizes the active **mode** (Card / Folder), **verification
level**, enabled **artifacts**, **destination sort**, and **contact-sheet split**. While a loaded
preset is still exactly as it was loaded, the artifacts line reads *Per preset "name"* instead of
listing the contact sheet, CSV and tree — those are the facility's choice. The full list returns
the moment anything is changed by hand.

Each destination card shows its **whole path**, wrapped, below the name. Below the cards, a
**Proxies-only copy** section lists every proxies-only destination with its full path and a
**Proxies Yes / Proxies No**. A proxies-only destination is fed by the proxies a *copy* destination
makes, so if proxy generation is off, or no copy destination has **Create proxies** ticked, it
reads **No**, says why, and the review warns *No destination set for proxies* — nothing will be
made and nothing will be sent. A preset that expects a proxies-only destination which is not
staged (its volume is not mounted) is warned about the same way.

Click **Start Copy** to proceed or **Cancel**
to fix the settings first. It appears only when you start a new session — an
auto-advanced next card or a resumed copy is never interrupted.

**It opens only when something needs a look** (3.0.14 build 123): a workflow warning, a folder on the
source that cannot be read (3.1.6), a destination folder that already holds some of the files (3.1.5), a notice to
confirm (P5 or proxies with no destination chosen, a copy P5 could not archive), clips that share a
name, a Final Cut Relink Aliases folder as a source, active Camera Card
exclusions, folders to create or a delivery note, or a drive that will be skipped for space. When
it would only have said the copy is all clear, Start starts the copy. The session log records
`precheck clear … review=skipped`.

To see it before every copy anyway, turn on **Settings → Post-Copy → Before Copy → Always show the
pre-copy review**. It is this Mac's choice: presets no longer set it (every preset used to switch it
on), and on the first launch of build 123 the old stored value was reset to off.

The **Session Summary** (Review Summary) has a **Proxies** block: whether proxies were made and
on which destination, per card, and whether they reached each proxies-only destination — or that
none were made, so none were sent. It is absent when proxies were never in play, and it is not
shown when a closed summary is reopened later, because it reads the session that is still open.

### During a running copy

| Situation | Button |
|-----------|--------|
| Open the full progress sheet | `Progress` (icon-only, bottom bar) |
| Hide the progress sheet, keep copying | `Hide` (in progress sheet) |
| Inspect results without stopping | `Review & Verify` (main window) |
| Stop the copy | `Cancel Copy` (bottom bar or progress sheet) |

During copy, the action bar is streamlined: Reset Session, Card/Folder picker, and Preflight badge are hidden.

**The running row opens a live progress panel** (2.7.3), which is what a copy shows by
default: the overall percentage, current speed, time remaining, bytes transferred and
file-copy count across the top; a full-width bar; one row per destination with its own
progress and verification state; and a list of files as they are copied and verified —
a blue arrow for copied, a green check for verified, a red cross for failed. Click the
summary line to collapse it.

**The Activity Log stays closed.** It is a running text transcript, useful when
diagnosing rather than operating, and it no longer opens itself when a copy starts.
Open it from its header at any time, or turn on
**Settings → Post-Copy → During Copy → "Open the activity log when a copy starts"** to
have it open automatically. The full log is always written to disk either way.

The run is on the **Transfers** page; see *Start and Transfers — the two pages*, near the top of this guide,
for adding a card, what is locked, and switching back to Start during a copy.

### A card added during a copy

A card added while a copy is running, to the same drives, by the **Add** button or the drop strip,
**joins the running copy**: the run says *4 sources* rather than starting a second batch below, the
card is measured like the others, and the menu bar's *1 of 3* becomes *1 of 4* at once. Under enforced
naming it is named first, with the same naming sheet. It then gets the **pre-copy review** before it
goes into the run. Left unanswered for 90 seconds it is queued as shown; **Cancel** holds that card back
from auto-advance without removing it. From 3.1.0 the drives and mode are locked while a run is open, so a
card for different drives waits for End Session.

### After cancelling — progress sheet

Two buttons appear together:

- **`Resume`** — restarts from where it stopped; reconciled files are not re-copied
- **`Done`** — dismisses the sheet and returns to the main window; the session remains in its cancelled state

### After cancelling — main window

The action bar simplifies to just two (or three) clear options:

```
[ Resume ]  [ Resume Queue ]  ...  "Session cancelled — resume or end?"  ...  [ End Session ]
  primary      if queued                    status label                         secondary
```

- **Resume** (blue) — retry the copy from where it stopped; reconciled files are not re-copied
- **Resume Queue** (blue) — appears when queued batches remain; starts the remaining queue without retrying the cancelled copy
- **End Session** — formally closes the session and saves whatever was captured

All other controls (Reset Session, Card/Folder picker, Preflight badge, Auto toggle, naming preview, Reveal buttons) are hidden in this state. **Review Summary**, **Reveal Receipts**, **Reveal Session Log**, and **Reveal Manifest** are accessible from the **File menu** at any time.

### After completing — main window

```
[ Review Summary ]  ...  "Copy complete"  ...  [ End Session ]
     primary ●                                    secondary
```

- **Review Summary** (blue) — opens the full session summary; `End Session` is also accessible from inside
- **End Session** — ends the session and shows the summary of what was done, which stays on screen until you press **Done** (3.0.11 build 98)

All other controls (Reset Session, Card/Folder picker, Preflight badge, Queue, naming preview, Start) are hidden. Reset and Start are available after ending the session. Review Summary, Reveal Receipts, Reveal Log, and Reveal Manifest are accessible from the **File menu** at any time.

### Queue management with Load

The `Load` button puts a specific queued session into the workspace for running out of order. Three actions are then available:

| Button | Effect on queue |
|--------|----------------|
| `Start` | Runs the loaded leg; removes it from queue on completion |
| `Return to Queue` | Restores the leg to `.queued` status; clears workspace; rest of queue untouched |
| `Reset Session` | Wipes workspace AND entire queue — all legs gone |

Use `Return to Queue` to un-load without committing. Use `Reset Session` only when you want a clean slate.

### Reset Session — what it clears

Reset Session always clears:
- All sources and destinations in the workspace
- All copy results and run history in the current session
- All queued sessions — every relay chain leg and standard queued item
- All preflight and stats state

It does not clear:
- The speed history file (`device_speed_history.json`)
- Previously closed session receipts and manifests on disk
- The last closed review (accessible via `Review Last Summary…`)

## Review And End Session

### During an active session
`Review & Verify` opens the session summary without ending the session. Use this when you want to inspect results, MHL entries, or receipt text while more work may still happen.

### When a run completes or is cancelled

Two paths are available directly from the main window — no need to open the summary sheet first:

| Button | When | What it does |
|--------|------|-------------|
| `Review Summary…` / `Review & Verify` | Always after a run | Opens the summary sheet for inspection. End Session is inside the sheet. |
| `End Session` | Always after a run | Ends the session and opens the summary, which stays on screen until `Done`. |

Use `End Session` when the run is finished. Use `Review Summary…` when you want to check file counts, MHL entries, or receipt text and keep the session open (`Close`).

`End Session` is available after both:
- a **completed** run — all sources verified, queue finished
- a **cancelled or failed** run — any partial results exist

After a cancelled run the action bar simplifies to:
```
[ Resume ]  [ Resume Queue ]  ...  "Session cancelled — resume or end?"  ...  [ End Session ]
```
Resume Queue only appears when queued batches remain.

### What End Session does
- Opens the summary at once with **Ending session…** at the top. If contact sheets, proxies or P5 are still running, their rows keep moving and **End Now** stops waiting for them.
- When all that is left is watching a P5 job that the P5 server has already accepted, the summary says so: the job is on the server, and ending will not cancel it. **End Now — P5 Keeps Running** ends the session at once so a new copy session can start; the receipt records the job as submitted, and its result is in P5. **Wait for P5, then End** waits for the job to finish so the receipt has its result (3.0.12 build 104).
- **Hide** puts the ending summary away while it waits. The session keeps ending, and the summary comes back with the result when it is done. Pressing **End Session** again brings it back sooner.
- When the receipts are written, the summary becomes **Session Ended** with the final result — copy health, artifacts, proxies and any warnings — and only a **Done** button. It stays until you press Done (3.0.11 build 98). Before, End Session went straight back to an empty workspace and the result had to be found with Review Last Summary.
- The receipts are written when the session ends, not when you press Done; the workspace is cleared behind the summary, so nothing is lost if Done is never pressed.
- A session with no cards has nothing to report: it ends without a summary and the last summary is kept.
- **Keep drives for the next session** *(from 3.1.0 build 143)*, a checkbox at the bottom of the summary, ticked by default and remembered. The cards are cleared, but the destination drives and folders stay on Start for the next session, with their names and P5 and proxy choices. Off site and overflow-only are not carried over. Untick it in the Session Ended summary and the drives leave Start at once. Reset Session clears everything.
- **Copy N New Cards** *(from build 143)*: with a run open but not copying, Start copies only the cards added since and says how many.
- After Done, use `Review Last Summary…`, `Reveal Receipts`, `Reveal Log`, `Reveal Manifest`, or `Reset Session` from the main window. A reopened summary is read-only: it has Done and no End Session.

### Summary-sheet actions (if you open Review Summary first)
- `Copy Receipt` — copies the full text receipt to the clipboard
- `Reveal Summary`
- `Manifest`
- `Log`
- `Close` — puts the summary away and keeps the session open
- `End Session`, or `End Now` / `Wait, then End` while background artifacts are still running
- `Done` — on a summary of a session that has ended

The sheet no longer shows the receipt as a block of monospaced text (2.7.3). It repeated
the structured sections above it — destinations, file counts, byte totals, per-source rows,
session health and the MHL files were each stated twice. The three things only that block
carried are still here: **copy speed** joins Destinations and Sources as a summary metric,
and **build, macOS, host, operator, session and close time** are a single line at the foot
of the sheet. `Copy Receipt` still puts the whole text on the clipboard, and the `.json`
and the log are where they were.

## Destination Folder Safety

CopyTrust validates the destination before any file transfer begins.

### Duplicate subfolder names are blocked before copy starts

If two pending sources would render to the same destination subfolder name (e.g. both use the same naming template and resolve to `Example_Project/A001`), `Start` is blocked. The blocked-start message tells the operator which sources conflict and points to the source alias, prefix, or naming template as the fix path.

**Clips that share a name, with proxies on.** Final Cut matches a proxy to its original by name,
wherever the two are, so two different clips with one name can be linked the wrong way round. When
proxies are on, `Start` compares each card's video clips, by the name they will have after the copy
and without the extension, with the other staged cards, the cards already copied in this session and
the videos in the proxy folder. Sidecars (`.XML`, `.CPF`) and the Final Cut Relink Aliases folder are
not counted. With proxies off there is nothing to clash, so nothing is compared.

A conflict opens the pre-copy review, which has the choice in it; there is no separate alert:

- **Rename and copy** (the default) adds the prefix from Settings ▸ Card Copy to every copied file on
  the cards in the conflict. The proxies are named after the copied files, so each pair still matches.
  The cards themselves are not changed. The review shows one clip's name before and after.
- **Copy with original names** makes the proxies too, and saves a conflict report.
- **Copy with original names, no proxies** leaves proxies out for these cards only. To make them
  later, retry Proxy Media for that card.

The choice covers every waiting card in the conflict, and nothing is changed until Start Copy: Cancel
leaves everything as it was. Rename is not offered, and the review says why, when it would not help:
the preset does not allow it, the prefix is empty or the same for both cards, or the clips sharing a
name are on one card. The default is then *no proxies*.

A card that starts by itself, with nobody there to answer, is renamed if that clears the conflict.
If it does not, the card is copied with its own names and proxies, and a conflict report is saved.

**In the review.** Everything to decide is together at the top. **Copy details** opens the settings and
the destination cards. Cancel, Esc and the close button all leave without copying or changing
anything. **Export Logs** saves the session's log as it is at that moment, plain or sanitized.

### Fresh ingests cannot merge silently into existing folders

If a fresh ingest targets a destination subfolder that already has content in it and no matching prior manifest exists, start is also blocked. This prevents the silent “copy into an old folder” scenario where new files are mixed with previous ingest output.

The note beside Start says what is in the folder (click it for the details), compared by name and size with exactly the files you are copying (the ones you chose, or the card after exclusions):

| What is there | What you can do |
|---|---|
| All of them | Nothing needs copying. Verify the folder if you want proof byte for byte. |
| Some of them, none different | Start is not blocked: press it for **Copy Missing Files** (below), or type another name for a separate copy. |
| A file of the same name and another size | It is not the same material. Choose another name or destination. |
| None of them | It is someone else's folder. Check the project, unit and roll, or choose another name. |

### Copy Missing Files (3.1.5)

Press **Start**. The pre-copy review says how many of your files the folder already has and which are to be copied, and its button is **Copy Missing Files**. It copies only the files that are not in the folder yet. **It never replaces a file that is already there.** To copy everything into a new folder instead, cancel and type another name for the source.


- At Inline or Full verification, the files already there are read and checked by hash first, which takes time on a large folder. The new MHL and receipt cover every file, and the earlier ones stay beside them.
- At Quick or None, a file already there is accepted when its size and date match.
- A file that cannot be confirmed as the same one is kept and listed as not copied, so the copy does not finish clean. Copy that file under another name.
- With two destinations, a drive without the folder gets the whole source. If one drive's folder is not this material, it is not offered at all, and Start is blocked.
- It is not offered when missing files are in the folder in another place, as they are after a sort: copying them again would make duplicates.
- Proxies and the P5 archive, if they are on, run for every file, as after a resumed copy.
- Start Queue and auto-advance never add to a folder on their own: they stop, and you press Start.
- With **In series** set, this copy goes to every destination in one pass, not disk to disk.

### A name you type names the folder (3.1.5)

Type a new name for a source, on its tile or in its details, and the destination folder uses it exactly as typed, even with **Preserve original folder names** on. That setting is for names nobody changed. A preset's naming convention still decides the folder when it leaves the source's name out.

### Resume is an explicit, validated path

A pre-existing destination subfolder is only accepted when CopyTrust finds a matching prior manifest for exactly that source, destination set, and rendered subfolder. This is the Resume path. Any other pre-existing folder is treated as a collision, not a continuation, unless you press **Copy Missing Files**.

## Partial-Failure Recovery

If a copy run fails mid-way (network drop, drive ejection, unexpected error), CopyTrust now preserves enough state to offer Resume — the same path available after an explicit cancel. Resume is offered when the source, destination set, and rendered subfolder still match the saved partial manifest.

A copy with a folder that could not be read is not offered Resume (3.1.6). Fix the access, end the session, add the source again and press **Start**: **Copy Missing Files** adds what was left out.

The progress sheet and the source row both surface this state as recoverable rather than treating every failure as a dead end.

## Destination Volume Disconnect and Recovery

CopyTrust actively monitors all destination volumes during a session. If a destination drive or NAS disconnects mid-copy, the app detects it immediately and takes the following steps:

1. **Immediate detection** — macOS mount/unmount notifications are monitored in real time. When a destination path disappears, CopyTrust cancels the active copy within seconds rather than logging misleading "permission denied" errors for every remaining file.
2. **Clear error message** — the log and UI show "Volume X is no longer available (unmounted or disconnected)" instead of a generic permission error.
3. **Artifact cancellation** — any running contact sheet or CSV generation for the disconnected destination is stopped immediately.
4. **Start button blocked** — the Start button is disabled while any destination is unavailable, with a message explaining which volume is missing.

### Auto-Resume on Reconnect

When the destination volume comes back (drive re-plugged, NAS remounted), CopyTrust:

1. Detects the remount automatically via macOS notifications.
2. Clears the unavailable state for that destination.
3. Finds the first cancelled or failed source that was targeting the reconnected destination.
4. Resumes the copy automatically — already-verified files are skipped and only remaining files are copied.
5. Retries any failed artifact tasks (contact sheet, CSV, sort) for the reconnected destination.

If auto-resume does not trigger (e.g. the source was removed or the session was ended), you can still use `Start` to restart manually. The resume infrastructure will detect the partial manifest and skip verified files.

### Pre-Copy Destination Check

Before scanning or copying begins, all destination volumes are verified as reachable. If a destination has disappeared between setup and start, the copy is blocked with a clear message instead of failing mid-scan.

### What Happens to In-Progress Files

If a file was partially written when the volume disconnected, the incomplete file remains on the destination. On resume, CopyTrust reconciles the destination — it re-scans and re-hashes any files already present. A partially written file will fail hash verification and be re-copied from scratch.

## macOS Notifications

CopyTrust posts native macOS notifications for key events so you can walk away during long copies or multi-card queues and still know when something needs attention.

### Notification Events

| Event | Default | What it means |
|-------|---------|---------------|
| Copy Complete | On | A source finished copying and verifying to all destinations |
| Copy Failed | On | A copy failed or was cancelled. A copy that ran to the end with some files missing says "Copy Finished — Check Files" instead, with how many of how many files were not copied and why; the card's details name them |
| Volume Disconnect | On | A destination drive or NAS disconnected mid-session |
| Volume Reconnect | On | A previously disconnected destination is available again |
| Auto-Resume Started | On | CopyTrust is automatically resuming after a volume reconnect |
| Verification Result | On | Hash verification passed or failed |
| Artifacts Complete | Off | Contact sheet and CSV finished successfully |
| Artifacts Failed | Off | Contact sheet or CSV generation failed |

### Settings

Open `Settings > Notifications` to toggle each event type on or off. The test button sends a sample notification to verify your system is configured correctly.

### Remote notifications (phone or chat)

The macOS notifications above stay on the Mac. To be told when you are away from it, turn on
**Remote notifications** in the same tab. CopyTrust sends a push through **Pushover** (an
application token and a user key) or posts JSON to a **webhook URL** you give it.

| Event | Default | Message |
|-------|---------|---------|
| All cards finished | On | `5 of 5 cards copied and verified.` or, with problems, `4 of 5 cards finished, 1 needs attention.` |
| A copy fails | On | `A card did not complete. Open CopyTrust to see why.` |
| A drive disconnects, comes back, or a copy resumes | On | `A destination drive disconnected.` |
| Each card finishes | Off | `2 of 5 cards finished.` |

- **What leaves the Mac is counts and a fixed sentence.** Never a card, project, drive or folder name
  and never a path; there is no way to put one in. The only text you control is an optional station
  name (40 characters), which is sent with every message, so keep it generic.
- **The webhook also carries three identifiers:** `schema_version`, an `event_id` that names one
  event (a retry carries the same one, so a receiver can drop the duplicate), and a `sender_id`, a
  random ID made once for this installation. The sender ID is not taken from the Mac, the user or the
  network, is shown in Settings as *Station ID*, and can be reset there. Pushover is never sent
  either identifier. None of them proves a message is genuine.
- "All cards finished" waits until every card is complete, failed or cancelled, and is sent once per
  run. A card you have not started keeps the run open.
- The token, user key and webhook URL are kept in the **Keychain**, not in preferences or presets.
- A webhook must be `https`, or `http` to this Mac or your own network. A refused or unreachable
  push is a line in the log; it never fails or delays a copy.
- **Save and send test** sends one message and tells you whether it was sent, refused or unreachable.

### CopyTrust Monitor Hub (live progress)

Remote notifications tell you when something finished or went wrong. For a running picture of
every station, send live progress to a **CopyTrust Monitor Hub**: a separate menu-bar app on an
always-on Mac. People away from the station can see what is running, when it should finish, and
whether anyone is needed, on the Monitor's menu and on a wallboard page in any browser on your
network. CopyTrust Monitor is a separate menu-bar app that is in private testing and is not part of
these downloads; its guide is available on request.

To connect a station:

1. In CopyTrust Monitor, choose **Live status ▸ Copy Link**. (Not the notifications webhook link.)
2. In CopyTrust, open `Settings > Notifications > CopyTrust Monitor Hub`.
3. Paste the link, turn on **Send live progress to a Monitor Hub**, and choose
   **Save and send test status**.

It is **off until you turn it on**. The line under the button says what the hub last answered:
*Connected*, *The hub could not be reached*, or *The hub does not recognise this URL* (the usual
cause is the wrong link, or a Monitor older than 0.3).

| Station shows | When |
|---|---|
| Scanning, Copying, Copying and verifying, Verifying | A card is being worked on. Percent, bytes, speed, time left and file-copy count come from the same numbers as CopyTrust's own progress. |
| Preparing | Between cards, while the next one starts. |
| Waiting for an operator | A card stopped and can be resumed; cards are waiting to be named; or the next card has to be started (auto-advance off). Shown after about 15 seconds, because the next card normally starts by itself. |
| Background work | The copy is done and contact sheets, proxies or reports are still running, with "3 of 12 done" and the number of cards ready to eject. |
| Finished / Failed / Cancelled | The run has ended. |
| Idle | CopyTrust is on and nothing is running. |

- **What leaves the Mac is numbers and fixed words.** The phase, percent, bytes, speed, time left,
  card and file-copy counts, background-job counts, and a reason code when a person is needed
  (resume, name, start). Never a card, project, drive or folder name, and never a path.
- **The station name** is the one under Remote notifications. If it is empty, the Mac's local
  network name is used (the computer name is not, because it often carries a person's name). The
  same random *Station ID* as the webhook tells two stations with the same name apart.
- **Updates are about every five seconds** while a run is going. They are never queued or retried:
  a slow, unreachable or refusing hub is a status line in Settings, and never slows or fails a copy.
  If the hub answers with a refusal, CopyTrust backs off for a while instead of asking every few
  seconds.
- **Live, Update delayed (15 seconds), Status unknown (45 seconds)** describe the connection between
  the station and the hub, not the copy. A station that has gone quiet may be asleep, off the
  network, or fine. Open CopyTrust to see.
- **It is status, not evidence.** Receipts, MHLs and the session log remain the record of what was
  copied.
- The hub link is kept in the **Keychain** and must be `https`, or `http` to this Mac or your own
  network.

With auto-advance off, the progress window's button after a card finishes reads **Start Next Card**
and starts the next one (after the usual pre-copy review).

### System Permissions

On first launch, macOS will prompt you to allow notifications from CopyTrust. If notifications do not appear:
1. Open **System Settings > Notifications > CopyTrust**.
2. Ensure **Allow Notifications** is enabled.
3. Choose your preferred alert style (Banners or Alerts).

## Troubleshooting

### Copy says "no permission" but the drive was disconnected

Prior to v2.4.4, macOS would report "permission denied" errors when a volume mount point disappeared, which was misleading. In v2.4.4 and later, CopyTrust detects the real cause — volume unavailability — and reports it accurately. If you see this on an older version, check whether the destination drive or NAS is still connected.

### Start is blocked, and I do not know why

When Start is greyed out for a reason CopyTrust can name, an orange **Start blocked** chip appears in the button
row with the reason beside it (3.0.2 build 66). Click **Why?** for the full explanation and the way forward;
hovering the chip or the Start button shows the same text. The usual reasons and what to do:

- **A card has no project, unit or roll number** under a preset that requires one: choose one, enter one, or
  mark it Unknown.
- **Two cards would copy into the same folder**: change a card's alias or the prefix.
- **A destination already contains the folder**: **Why?** says whether your files are all there, partly there
  or not the same. When some are missing and none differ, Start is not blocked: its review offers **Copy
  Missing Files**. Otherwise type another name
  for the source, correct the roll number or choose another folder.
- **A destination cannot be used** (not mounted, or not writable): the chip names it. Mount it, fix its
  permissions, or remove it from the destinations.
- **Nothing to copy to**: no staged destination is mounted. Mount one, or add a destination that is here.

### "Could not be read, so nothing in it was copied"

CopyTrust was not allowed to open a folder on the source, or the card failed to list it (3.1.6; before, the
folder was left out without a word). The pre-copy review names the folder before you start. If you continue,
everything else is copied and verified, and the folder is listed as not copied on every destination.

To fix it, give yourself access in **Finder ▸ Get Info ▸ Sharing & Permissions**, or try another reader or
cable. Then end the session, add the source again and press **Start**: **Copy Missing Files** adds what was left out. If you do not need the folder,
add it under **Settings ▸ Card Copy ▸ Exclusions** and it is not reported.

On a whole drive with hidden files included, macOS locks some folders of its own (`.Trashes`,
`.Spotlight-V100`). The receipt lists them as not copied. They are not a problem.

### Where to see the Session Health verdict

After every copy, CopyTrust classifies the results into a plain-language **Session Health** report:

- **Session Summary sheet** — a Session Health card per source → destination with a status badge (green Clean / orange Warnings only / red Action required), a summary sentence, warnings and action items grouped by category (click to expand the file list and explanation), and recommendations.
- **Receipt TXT** — a `Health:` verdict block per destination; every `MISMATCH:` line is annotated with its classification; transient skips are listed as `TRANSIENT:` lines.
- **Receipt JSON** — per-destination `healthReport` object plus `transientFiles` and per-mismatch `classification`.
- **Session log** — one `healthReport` line per destination with status and counts.

### Session finished with warnings — "N transient files skipped"

New in v2.5.0. When copying live editing projects (especially Final Cut Pro libraries), some files routinely vanish between the scan and the copy. These are recorded as **transient skips** instead of errors, and the session ends as `completed_with_warnings` rather than `completed_with_errors`. Every skipped file is listed in the session manifest (`transientFiles`), so the archive record stays complete — review the list to confirm nothing you care about was skipped.

**macOS sandbox temp files** (`name.sb-XXXXXXXX-XXXXXX`, created by FCP/Motion during editing) are handled differently as of **v2.5.5**: they are treated like any other exclusion pattern — skipped silently at scan time, never copied, and **not** listed as transient skips or shown in the Session Health report. The count is noted once in the session log (`excluded N macOS sandbox temp file(s) (.sb-*)`) and nowhere else, so they no longer add noise to your warnings.

Real problems are never downgraded: a disconnected source volume, a destination write failure, or a hash mismatch still reports as a real error.

A related FCP note: the *Original Media* folder inside a project `.fcpbundle` is almost always symlinks — often broken ones pointing at old storage or a media transport drive. The real original media nearly always lives outside the bundle in the project folder structure, which CopyTrust archives directly.

### A mismatch was reported — is my copy corrupt?

New in v2.5.0: every size or hash mismatch now gets its own log line. Quick verify logs a three-way comparison — `scanSize` (when the source was scanned), `destSize` (what was copied), and `sourceNowSize` (the source right now):

- **"source changed during session"** — the destination matches the source's current size. The file changed after the scan (normal for live FCP bundles); the copy is faithful.
- **"UNEXPLAINED"** — the destination matches neither the scan-time nor the current source. Investigate: re-run the copy for that file or run a full-hash verify.

### Copy was interrupted — can I resume?

Yes. CopyTrust saves a session manifest to local App Support after each verified file. When you restart a copy with the same source and destination, CopyTrust finds the manifest and offers resume. Already-verified files are skipped. If the interruption was a volume disconnect, auto-resume handles this automatically when the volume returns.

### Artifacts stuck after a volume disconnect

Prior to v2.4.4, artifact generation (contact sheet, CSV) could appear stuck after a destination disappeared because the failure was not detected promptly. In v2.4.4, running artifacts are cancelled immediately on disconnect and retried automatically on reconnect. If artifacts remain stuck, use `End Session` and re-run artifacts via Drop Verify on the destination folder.

### Card 2 did not start after Card 1

If Card 1's copy failed due to a volume disconnect, Card 2 was not started because the queue waits for trust-critical work to complete before advancing. In v2.4.4, the volume disconnect is detected immediately, so the failure is reported faster. Once the volume returns and auto-resume completes Card 1, the queue advances to Card 2 normally.

### Notifications not appearing

1. Check **System Settings > Notifications > CopyTrust** — notifications must be allowed.
2. Check **Settings > Notifications** in CopyTrust — the event type must be toggled on.
3. Use the **Send Test Notification** button in Settings to verify the system is working.
4. Focus mode or Do Not Disturb will suppress notifications — check your macOS Focus settings.

### CopyTrust is stuck, or has crashed or hung (including on launch)

This applies when CopyTrust stops responding, quits unexpectedly, or crashes every
time you open it. It is most often seen after a long unattended session — for
example, a large many-sources, many-destinations job left open for days.

A common cause is a **shared-storage volume that has stopped answering** — a SAN
(Xsan or StorNext) volume or a network share that is mounted but stuck. macOS then
never returns from reading that volume, and any app that touches it appears frozen.
Diagnostic reports for this case show CopyTrust's main thread waiting inside a
directory read on the volume, and often other tools stuck on the same volume. If
other apps or Finder windows on that volume are also frozen, the volume is the
problem, not CopyTrust. CopyTrust 3.0.1 and later list a volume that does not answer
within a few seconds as **Not responding** instead of freezing, but a stuck volume
usually needs the SAN or share restarted, or the Mac restarted.

Work through these in order and stop as soon as CopyTrust launches normally.
Nothing in steps 1–3 changes your copies, receipts, or manifests.

1. **Restart the Mac first.** Use **Apple menu > Restart**, then open CopyTrust
   again. A restart clears a hung or half-quit process, stale volume mounts, and
   system services left in a bad state. In one reported case, a Mac left alone
   for days with CopyTrust open launched CopyTrust normally again after a
   restart, even though it had crashed on every launch before.
2. **Check that nothing is still running.** If you did not restart, open
   **Activity Monitor**, search for `CopyTrust`, and quit any CopyTrust or
   CopyTrust Monitor process still listed (select it, then **Quit**; use
   **Force Quit** only if it does not respond). Then open CopyTrust again.
3. **Confirm your copies are safe before doing anything else.** Your finished
   copies are on the destination drives, and the receipt, MHL, and manifest for
   each completed copy are already written. If a copy was in progress when the
   problem happened, CopyTrust offers to resume it from its session manifest
   when you start the same source and destination again (see *Copy was
   interrupted — can I resume?*). Already-verified files are skipped.
4. **Find the crash report.** If it still crashes, open **Console** (in
   `/Applications/Utilities`) and choose **Crash Reports** in the sidebar. Look
   for the newest `CopyTrust` report, and note its date. Send it with the
   CopyTrust version and build (**CopyTrust > About CopyTrust**) when asking for
   help. Crash reports contain stack functions and addresses, not your media
   paths — see *Crash-report privacy* below.
5. **If it hangs rather than crashes** (the window opens but never responds),
   capture what it is doing while it is stuck. In Terminal:

   ```bash
   sample CopyTrust 5 -file ~/Desktop/CopyTrust-sample.txt
   ```

   Send `CopyTrust-sample.txt` along with the version and build.
6. **Test whether saved state is the cause.** If it crashes on every launch and
   a restart did not help, something CopyTrust saved from the last session may
   be at fault. Quit CopyTrust, then move one item aside (move it to the
   Desktop — do not delete it), open CopyTrust, and see whether it launches.
   Put the item back if it made no difference, and try the next one:
   1. Saved window state — the CopyTrust folder in
      `~/Library/Containers/com.copytrust.app/Data/Library/Saved Application State/`.
   2. Session and queue data — the contents of
      `~/Library/Application Support/CopyTrust/` (or the same folder inside the
      app container above). Moving these aside means CopyTrust cannot offer to
      resume an interrupted copy, so do this only after step 3.
   3. Settings — `~/Library/Preferences/com.copytrust.app.plist`. Moving this
      resets CopyTrust to its default settings, including any destinations,
      presets, and verification choices you changed.

   macOS may refuse access to the app container from Terminal. If so, grant
   Terminal **Full Disk Access** in **System Settings > Privacy & Security**, or
   use Finder with **Go > Go to Folder**. If CopyTrust launches after you move a
   specific item, keep that item and include it when asking for help.
7. **Rule out CopyTrust Monitor.** If you use the CopyTrust Monitor menu-bar
   app, quit it and check **System Settings > General > Login Items** to see
   whether it starts at login. Test CopyTrust with the Monitor not running.

Before a long unattended job, it helps to start from a fresh launch of
CopyTrust, and to **End Session** when the job finishes rather than leaving the
app open on the last session for days.

### The pipeline: what runs when

Understanding the order of operations helps diagnose where an issue occurred:

1. **Workflow review and pre-copy checks** — topology, per-destination choices, destination reachability, free space, and subfolder collisions
2. **File scan** — enumerate source files, apply exclusion patterns
3. **Copy + Inline Verify** — write files to all destinations; with inline verification (the default), each file is hashed at the source during copy, then immediately hashed at the destination and compared — pass/fail feedback appears per-file during this phase
4. **Batch Verify** — if using Full (batch) verification instead of inline, all destination files are re-hashed and compared after the copy phase completes
5. **MHL (Full/Inline only)** — write an MHL v1.1 manifest from hash-backed entries; Quick intentionally skips MHL
6. **Receipt + Log** — write per-copy receipt and session log
7. **Sort** — reorganize files into type folders (if enabled)
8. **Contact sheet PDF + EXIF CSV + HTML tree** — descriptive artifacts run concurrently (when enabled)
9. **Proxy media** — starts after the descriptive artifacts so encoding does not starve them
10. **P5 archive** — submits the destination with **Archive to P5** checked after enabled artifacts finish

Steps 1–6 are trust-critical for the selected verification level. Steps 7–10
are background work that does not block the next queued session. End Session
waits for that background work unless the operator explicitly stops it. An
artifact or P5 failure does not change the already sealed copy/verification
verdict.

### Workflow plan and log evidence

When a relay chain is queued, CopyTrust writes
`CopyTrust/workflow-plans/COPYTRUST_WORKFLOW_PLAN_<sequence-id>.json`. This is
an immutable record of the operator's queued intent: sources, ordered
destinations, queue and sequence identifiers, step dependencies, verification
and post-copy settings, and each destination's explicit proxy/P5 selections.
It contains non-secret P5 configuration only; passwords are never written.

Each leg's session log records a structured `workflow setup`, `workflow source`,
and `workflow destination` block. It also identifies the active queue item,
sequence step, dependency, and workflow-plan path. A copy of the plan is placed
in that leg's `Receipts` folder so exported evidence remains linked
to the run that consumed it. A later relay with matching paths receives a new
sequence ID and cannot silently reuse rows from the earlier chain.

With inline verification (step 3), the separate batch verify phase (step 4) is skipped — verification completes as part of the copy. This means trust-complete status is reached sooner.

## Verify Diagnostics

Before verification hashing begins, CopyTrust logs a structured diagnostic showing file count, byte count, reused files, and whether any prior copy failures or skipped files already exist. This provides context that was previously only reconstructable by replaying the full session log.

If verification aborts, the abort path now logs the exact stage (source hashing vs destination hashing) and the file path that triggered the failure, instead of collapsing into a vague terminal error. JSON and plaintext receipts preserve failed/skipped file counts and the first recorded error line for post-run analysis.

### A quiet verify

Hashing one large file reports nothing until it is done, so the line beside the spinner just says
*Verifying <file>*, however long it is quiet. CopyTrust knows when it is verifying: with inline
verification a file is reported as copied and then checked, in silence, and a verify phase after the
copy is the same. A copy that is simply quiet between updates keeps its line, *Copying <file>*, and
after 30 seconds adds the time of the last update in lighter type, for example *· last update 14:02:11*.

Up to 3.0.1 build 51 a quiet copy turned amber with a warning triangle and *no new data for 1m 35s*.
That was informational but read as an alarm on a healthy copy, so the line never changes colour now.
The gap is written to the session log when updates resume (*Copy activity resumed after N s without an
update*). A copy that has really failed, for example on a volume that went away, is reported by the copy
itself.

## The Tools Menu

*New in 3.0.8.* The checks the Verify panel offers after a copy are also in the **Tools** menu, so
the Help menu's search finds them, and so do checks in CopyTrust's companion apps. Items that need a
finished copy are greyed out until there is one.

*From 3.0.14 build 109* the Tools menu is where the post-copy checks live. The **Post-Copy
Verification** section appears in the window only when there is something to act on: a recommended
check (an MHL, receipt or log problem), a check running, or a result to read (a deep compare, a
re-verify, an MHL verification). A clean copy no longer adds the section, and its tools, below the
completed cards. Run a check from the menu and the section opens with its progress and result.

*From 3.0.20 build 138* the section starts with one sentence saying whether the copy worked, for
example *Copy verified: all 5 files from 1 source match the originals*. **Follow-up recommended**
appears only for an MHL problem. A receipt, external evidence export or session log problem is an
orange note beginning *Receipts:* or *Session log:* that ends *The copied files are not affected*,
and the header reads *Copy verified · receipt note*.
*From 3.1.0 build 145* an unreachable external evidence export folder is also said before the
copy, in the pre-copy review: **Continue without the external evidence export**, or connect the
folder's drive or choose another in Settings ▸ Post-Copy ▸ Export.

| Section | Items |
|---|---|
| **This Session** | Deep Compare Files, Review Deep Compare Results, Re-Verify Destinations, Retry MHL Export, Verify Using MHL…, Rename Bad MHL (only when an MHL file itself could not be read), Retry Contact Sheet |
| **Check With Another App** | **Open MHL in MHL Verify** ▸ each of this session's MHLs, or Choose MHL…; **Compare Two MHLs in MHL Verify** ▸ the same card on two destinations, or the manifest a card arrived with against a destination's, or Choose Two MHLs…; **Check Folder in Drop Verify** ▸ each delivered folder, or Choose Folder…; **Compare in Folder Copy Compare** ▸ each card against its delivered folder, or Choose Two Folders… |
| **Media and Setup** | **Inspect Media File…**, **Check ffmpeg, ffprobe and ExifTool…**, **Test P5 Connection** |
| **History** | **History Report…** (from 3.0.16) |
| **Receipts and Logs** | Reveal Receipts, Reveal Manifest, Reveal Session Log, Reveal Export Folder, Export Logs…, Export Sanitized Logs… (these were in the Window menu up to 3.0.7) |

The other apps are a second opinion that does not share CopyTrust's copy run: MHL Verify re-hashes
files against an MHL, Drop Verify checks a folder and writes its own MHL and receipts, and Folder
Copy Compare compares the card with the copy file by file. An app that is not installed shows
*(not installed)*. Comparing a card needs the card still mounted; the item says *(card not
mounted)* otherwise. Drop Verify asks before stopping a folder it is already checking.

**Compare Two MHLs** opens MHL Verify's comparison with both files already loaded and compared. It
needs MHL Verify 2.7.0 or later; an older copy is offered the two files to read, and its own
Compare button takes it from there.

**History Report…** *(new in 3.0.16)* shows what CopyTrust has copied over time. It reads the
receipts CopyTrust already saves after every session and never changes them.

- **Sources.** This Mac's receipts, and optionally an **external folder**: one several ingest Macs
  export receipts to, such as a team NAS. **Use Evidence Export Folder** picks the folder set in
  Settings for the external evidence export; **Choose…** picks another. When it is set and
  reachable it is read together with this Mac's receipts, and the same session found in both places
  counts once. When it is not reachable the window says so and reads this Mac's receipts alone.
- **Date range and sessions.** Pick Last 7 days, Last 30 days, This year, All or Custom. The window
  says what it found ("Found 42 sessions, 97 cards, 3.1 TB of footage from 2 sources") and lists
  the sessions. Untick test runs and rehearsals; filter by host, operator, card or version and use
  Select All or Select None on what is shown. **An unticked session stays unticked** in later
  reports on this Mac; **Show excluded** shows or hides them.
- **Two reports.** **Full** lists sessions, cards, drives and copies with problems by name, for this
  Mac. **Trends** gives totals per day, week, month or year (sessions, sources, files and footage
  ingested, data written across all drives, verified, failed and not verified copies, copy and
  verify speed, average, largest and smallest file) and carries **no names**: no host, operator,
  card, drive, project, path or id. It is the one to share. Both say how many sessions were left
  out.
- **Speed and file sizes** *(from build 131)*. Copy speed is all the data copied ÷ all the time
  spent copying, so a pile of small test copies does not drag it down the way a median of copies
  did. Verify speed counts read-back verification only: inline verification hashes during the
  copy and records no separate time. Average file size is footage ÷ files. Largest and smallest
  file (not counting empty files) come from each card's manifest; older sessions or folders from
  another Mac may have none, and the report says how many sources the figures cover.
- **Charts** *(from 3.0.18)*. The switch at the top of the window changes between **Sessions**
  and **Charts**. Charts draws the sessions ticked in the date range, per day, week, month or year:
  footage, cards and sessions, copy speed per drive, verification, and file size. Hover a bar or
  point to read its values; click it to list the sessions behind it. **Show in Sessions** shows
  only those in the session list (**Show All** brings the rest back); **Show Receipts in Finder**
  selects their receipt files.
- **Connection** *(from 3.0.18)*. Each receipt records how every card and drive was connected
  (USB and its link speed, port and hubs; network; internal), under `link`.
- **The history index** *(from 3.0.17)*. The window keeps an index of what it has read
  (`history.sqlite` in CopyTrust's Application Support folder), so reopening reads only receipts
  that are new or changed. The line under Sources says how many files it holds and what was read.
  **Refresh** reads anything new; **Rebuild Index** reads everything again. The receipts are never
  changed, and unticked sessions stay unticked. When the external folder is offline, its sessions
  are still shown as last read, with a note giving the date, and reports made then say so.
- **Test runs** *(from build 133)*. **Leave out test runs** is on by default: sessions copied only
  from macOS temporary folders (`/var/folders/…`) are CopyTrust's own automated tests, and are
  hidden from the list and the reports. The line above the list says how many were left out.
- **Folder paths** *(from build 132)*. With **Full** chosen, **Include folder paths** is ticked by
  default. The report then ends with **Copies: where each card went**: for every card-to-drive copy,
  the folder it was copied from and the exact folder it was delivered to, taken from the card's
  manifest. Older sessions without one show the destination folder chosen for the session, marked
  *(destination folder)*. The Cards and Copies CSVs gain the same paths. Untick it for a Full
  report with no paths at all; the choice is remembered. The Trends report never has paths.
- **Saving.** HTML and CSV are saved automatically on this Mac, in CopyTrust's Application Support
  folder under `reports`, and, when the external folder is set, in `Reports` beside its `Receipts` folder (build 132 used `CopyTrust_History_Reports`)
  inside it, full reports included. **Save PDF…** makes a PDF where you choose. Each file's name
  gives the kind, the range and when it was made, never a name.

Files ingested counts each file once: a card copied to two drives is its files, not twice them.
Data written to all drives is shown separately as copies.

**Inspect Media File…** shows what every metadata source reads from one file, side by side:
AVFoundation (or ImageIO for a still), the camera's sidecar, ExifTool (shown even when it is
switched off for copies, so you can see whether it would help), ffprobe and, for sound, `afinfo`.
The last two columns are the value CopyTrust keeps and where it came from, exactly as the
metadata CSV records it. A reading that differs from the kept value is orange. **Copy as Text**
puts the table on the clipboard for a support message.

**Check ffmpeg, ffprobe and ExifTool…** lists each tool by what it is used for, with its version,
the exact path, and where that path comes from:

| Used for | Tool | Path from |
|---|---|---|
| Contact-sheet previews | ffmpeg (and REDline, Blackmagic RAW if set) | Settings › External Codecs |
| Proxies | ffmpeg and ffprobe | the fixed pair in `/usr/local/bin`; Settings does not change it |
| Metadata | ffprobe | beside the ffmpeg set in Settings, else the fixed pair |
| Metadata | ExifTool | Settings › External Codecs, and whether it is on for copies |
| Metadata (sound) | `afinfo` | built into macOS |

Other copies found in the usual install folders are listed as *not used*: CopyTrust never picks a
tool by searching. That includes Archiware P5's own ffmpeg, in `/usr/local/aw/binaries/Darwin/`,
which P5 uses for its previews.

**ffmpeg builds compared** (*new in 3.0.8 build 87*). Two ffmpegs can share a name and differ
completely. Below the list, every ffmpeg found (Settings, the fixed pair, P5's, Homebrew's,
MacPorts') gets a column, with its version, who signed it, what CopyTrust or P5 uses it for, and
its build flags (home folders shown as `~`). The table compares 21 formats CopyTrust and P5 meet:
camera codecs, PNG and QuickTime Animation renders, OpenEXR and DPX, MXF, MOV and MKV files, and the
proxy encoders including 10-bit x265. A missing one is marked with the reason when the build says,
for example *built without zlib*, which is why P5's ffmpeg cannot read PNG or OpenEXR and an After
Effects render in PNG-in-MOV gets no P5 preview. **Test Decoding with Sample Files** makes a
half-second sample in nine formats and asks every build to decode it, so the table is proved, not
only declared. **Copy Report** includes the comparison. Previews and proxies can use two different ffmpeg builds; the window says so
when they do. **Test P5 Connection** runs the Settings test against the saved settings and changes
none of them.

## Hidden Files

Settings → Card Copy (or Folder Copy) → Hidden Files → **Skip hidden files and folders** controls whether dot-prefixed files and directories (e.g. `.git`, `.ssh`, `.Trash`) are included in copies. **Off by default from build 60** (hidden files are copied unless you turn this on): it dropped files without saying so, `.DS_Store` included. A Mac that already has a saved setting keeps it. Card and Folder modes store this setting independently.

Two kinds of item are never copied, and from 3.1.3 build 155 the receipt says so for each card. **Links** (symbolic links) point at a file and are not one; the receipt lists them by name. **`._` files** hold extra file information that macOS keeps on exFAT cards and leaves out of its own folder listing; the receipt gives how many there were, when hidden files are copied.

## Exclusions (Card and Folder)

Both Settings → Card Copy → Exclusions and Settings → Folder Copy → Exclusions use the **same grouped editor**: pattern groups with per-pattern checkboxes, an All/None toggle per group, and an active count. Card and Folder modes store their checkbox states independently.

**Groups changed in 2.7.6, and receipts were renamed in 2.7.7.** *File Storage* had become a drawer — desktop clutter, a copy's evidence, and the proxy folder names all under one heading, so a single All/None toggle carried three unrelated consequences. The groups now are:

| Group | Holds | Default |
|---|---|---|
| **Receipts & Manifests** | `.mhl` manifests (two rows: any, or only ours), `receipt_`, `Receipts`, `CopyTrust_Receipts`, `Drop Verify_Receipts` | Off |
| **Proxies** | `CopyTrust_Proxies`, `Final Cut Proxy Media` | Off |
| **System** | `.DS_Store`, `Thumbs.db`, `.Spotlight-V100`, `.fseventsd`, `.DocumentRevisions-V100`, `.TemporaryItems`, `.Trashes`, `__MACOSX`, `@eaDir` (NAS), `System Volume Information` (Windows) | On Off |
| **Camera Card** | `THMBNL`, `MISC`, `BACKUP`, `CLIPINF`, `.THM`, `.LRV`, `.SCR`, `.db`, `.Db` | Off |
| **Custom** | Anything you add | As you set it |

`.DS_Store` and `Thumbs.db` moved to **System** because that is what they are — metadata no app copies — and they had been sitting beside a camera card's manifest, which is evidence. Your existing checkbox states are carried across unchanged; only the heading a row appears under has moved. Drop Verify uses the same group names.

Defaults as of **3.0.1 build 56**: **Card mode starts with no row on. Folder mode starts with only the System group on** (`.DS_Store`, `Thumbs.db`, `.Spotlight-V100` and the rest, which are the Mac's and Windows' own metadata). Receipts & Manifests, Proxies, Camera Card and `Final Cut Relink Aliases` start **unchecked** in both modes, so a copy carries everything but that metadata unless you choose to leave something out. This was changed at an operator's decision: an exclusion omits files without a message, and the earlier defaults had skipped proxy folders a facility wanted. Before build 56, `Final Cut Relink Aliases` started on in both modes and System started on in Card mode too.
- `Final Cut Relink Aliases` holds Finder aliases to proxies on the drive they were made on, so a copy to another volume carries links to a drive that is no longer there. Tick it if you do not want them; nothing in it is lost.
- Camera Card patterns that you enable are named in a mandatory pre-run warning. From 3.0.2 build 66 the warning has three answers beside Cancel: **Start Copy** (carry on with the exclusions), **Edit Exclusions…** (opens Settings and does not start; press Start again when they are set) and **Turn Off Exclusions and Copy**, which switches the Camera Card exclusions off, saves that, and starts the copy. Only the Camera Card group is changed. The log records which was chosen.
- **Upgrading keeps your saved checkbox states, and so does loading an operator preset**: a preset applies the exclusions it was saved with. A preset saved before build 56 may switch rows on. To clear them, load the preset, untick the rows in Settings, and save the preset again, or use **Preset ▸ Unload** with **Reset Settings to Defaults** and build the preset again with **Preset ▸ Build a Preset…**.

**Two manifest rows, and they mean opposite things.** *Any MHL manifest — including one another tool wrote* skips every `.mhl`. *MHL manifests written by CopyTrust, Drop Verify or mhl-tool* skips only ours, matched on the filename this suite writes. Use the second if you want a re-copy to leave a stale CopyTrust manifest behind while still carrying the manifest ShotPut, Hedge, OffShoot or the camera wrote — that one is often the only record of what a source held.

Rows that can match files you made, rather than files CopyTrust made, say so beneath the pattern. `Final Cut Proxy Media` is **Final Cut Pro's** own folder name, so it skips proxies whoever transcoded them, and it takes the whole folder. `receipt_` is a plain prefix that also matches production paperwork named `receipt_something`.

> **One-time correction on upgrade.** Before build 30 these seven were switched on for you — not by the card default, which had them off, but by the migration that seeded per-mode profiles. Installing build 30 switches them off once, in both modes, and records that it has. If you deliberately want any of them on, switch it back on and it stays on: nothing re-enables a pattern you have turned off.

No pattern is forced on during copy — what you see checked is exactly what is excluded. Drop Verify exposes the same Camera Card pattern set in its own Exclusions tab, with its own independent checkbox states, and keeps its **Generated Artifacts** group enabled: verifying a folder in place, CopyTrust's post-copy artifacts genuinely are not part of what was copied into it.

### Custom patterns

The add row at the bottom of the editor takes a pattern, a match type, and a target group. **Also add to Card/Folder mode** adds the same pattern to the other mode's list in one step. Custom patterns can be deleted (trash button); built-in patterns can be unchecked but not deleted.

### Pattern Types

| Type | Matches when… | Example |
|------|---------------|---------|
| **Exact** | A folder or file name equals the pattern | `MISC` skips any folder named MISC |
| **Suffix** | A folder or file name ends with the pattern | `.THM` skips `DJI_0001.THM` |
| **Prefix** | A folder or file name starts with the pattern | `._` skips `._DSC0001.ARW` |
| **Contains** | A folder or file name contains the pattern | `cache` skips `fcpcache` |
| **Regex** | A folder or file name matches the regular expression | `(?i)\.mhl$` skips any `.mhl` file |

### Dot-prefix shortcut

Any pattern that starts with `.` (e.g. `.MP4`, `.THM`, `.LRV`) is automatically treated as a file-extension match. It works as a case-insensitive suffix regardless of which type is selected. This means `.MP4` will match `DJI_0001.MP4`, `video.mp4`, and `clip.Mp4`.

### Case insensitivity

All pattern types are case-insensitive. `MISC` matches `misc`, `.MP4` matches `.mp4`, and so on.

## Archiware P5 Archive (Testing)

CopyTrust can hand one verified destination to an Archiware P5 archive plan
after the copy trust chain and enabled post-copy work finish. This is opt-in, and
remains in controlled testing before production use.

See the [Illustrated Workflow Guide](CopyTrust_Illustrated_Workflow_Guide.md)
for direct, fan-out, relay, Archive Master, offline handoff, and restore
topology charts.

### Configure P5

1. Open **Settings → P5 Archive**.
2. Enter the P5 host or IP address, choose the **Protocol** (HTTP or HTTPS), then the
   REST port, API version (normally `v1`), and username. P5 answers REST on port 8000
   over HTTP and on 8443 over HTTPS; switching the protocol moves the port between the
   two when it is still on the other one's default, and copies a saved password to the
   new port.
   - **HTTPS:** click **Check Certificate…**. It shows the certificate's SHA-256
     fingerprint, its subject, and whether macOS already trusts it. P5 ships a
     self-signed certificate that macOS does not trust; compare the fingerprint with
     the one on the server and click **Trust This Certificate** to pin it. A server that
     later presents a different certificate is refused with a certificate error until
     it is checked again. A certificate macOS trusts needs no pin.
   - A preset carries the protocol but never the pinned certificate: check it once on
     each Mac.
3. Enter the password and click **Save Password**. It is stored in the macOS
   Keychain, not UserDefaults or an archive request file.
4. Click **Test Connection & Load**.
5. Select the live **Archive Index**, **P5 Client**, and **Archive Plan**.
6. Confirm that the selected P5 client can access the CopyTrust destination at
   exactly the same absolute path.
7. In the CopyTrust job, check **Archive to P5** beside the one destination P5
   should archive. Selecting another destination clears the previous selection.
8. Turn on **Archive verified copies to P5** only when the destination and P5 selections are
   correct.

CopyTrust labels and refuses any plan whose P5 details say it deletes source
files. Use a non-deleting archive plan for camera originals.

**Use a plan with no preview generation and no metadata step of its own.** CopyTrust
attaches the previews (see Previews below) and writes the CT metadata fields itself. A
plan that generates its own previews replaces CopyTrust's: in a 3.0.15 test the archived
entries ended up with the plan's previews, while the CT fields stayed. A plan with its own
metadata step can likewise overwrite fields or add its own beside CopyTrust's. P5's REST
interface does not report a plan's preview or metadata settings, so CopyTrust cannot check
this; Settings → P5 Archive shows the reminder under **Archive Plan**. Check the plan in P5,
or make a plan just for CopyTrust with both turned off.

The **metadata keys** button reads **Check Metadata Keys** while the CopyTrust keys
are present (or not yet checked), and **Install Missing Metadata Keys…** only after a
check found some missing; the label beside it says which.

### File names and very large cards

- **Names with `\` or ending in `*`.** P5's archive call reads `\` as an escape and drops a
  trailing `*`, and then refuses the whole archive. CopyTrust encodes those two characters in the
  path it sends, so P5 archives the file under its real name; the metadata and receipts keep the
  real name too (3.0.10 build 93).
- **Names with emoji.** P5's REST archive leaves such a file out without an error. CopyTrust does
  not handle this yet; Settings ▸ Self-Test ▸ P5 Archive Dry Run flags these names.
- **Very large cards.** P5 refuses an archive request over 1 MB, which is about 2,000 files with
  their CopyTrust metadata. A bigger delivery goes as several archive jobs, sent one after another,
  each named "…, part 2 of 3: 900 files". The request and the completion receipt list every job and
  which files it holds, and the card counts as archived only when every job has. If P5 refuses one
  part, the parts after it are not sent, the jobs already accepted keep running, and the message
  names them; **Try P5 Again** then sends the whole delivery again.

### Previews (thumbnails for P5)

Settings → P5 Archive → **Previews** sets the thumbnail CopyTrust attaches to each
archived entry as its P5 preview (3.0.10 build 92).

The archive plan must not make previews of its own; if it does, they replace the ones
CopyTrust attached (see Configure P5).

- **Attach a preview to each archived file**: off by default while this is in testing. While it is off, the size, source, proxy and staging settings below it are dimmed: they take effect only once it is on (3.0.11 build 100). Make Test Preview… stays usable, to try a size first. With P5 archive on, the pre-start check shows a **P5 previews** badge — `off`, or the size, source and whether proxies get their own — and the session log carries it as `p5Previews=` on the copy line; with Attach off the log also says `stage=previews state=off` after the archive job.
  When on, CopyTrust makes and attaches the previews after P5 reports the archive job
  finished (P5 refuses a preview on an entry it has not indexed yet). The P5 row says
  "Adding previews: 3 of 10…" while it works and ends with, for example, "previews 9 of
  10". Camera files that are pictures or movies, and proxies, get one; the MHL, manifest,
  receipts and sound files do not. A preview that cannot be made or attached never fails
  the archive: the completion receipt lists every file without one and why, and **Retry
  Previews** on the P5 row makes and attaches only those, without archiving anything
  again. An entry that already has a preview is never replaced.

- **Thumbnail size**: 320, 640 (default) or 1280 px on the long side, as a JPEG.
  1280 is sharper in P5's single-entry view and about four times the storage.
- **Thumbnail source**: *Original, then proxy* (default) takes the frame from the
  camera file and uses its CopyTrust proxy when the camera file cannot be decoded or
  shows only black; *Proxy first* uses the proxy whenever there is one (faster for RAW
  cards); *Original only* never uses the proxy.
- **Formats** are the contact sheet's, with no separate list: stills and movies macOS
  can open (JPEG, PNG, TIFF, HEIC, camera RAW stills, ProRes, H.264, HEVC and the like),
  and camera formats macOS cannot open only when Settings → External Codecs is on and
  lists the extension: ffmpeg's list is MXF, M2V, M2T, M2TS, VOB and DJI LRF by default
  (MKV and others can be added), and REDline's is R3D. BRAW and ARRIRAW have no decoder here, so their previews come from the
  CopyTrust proxy when there is one. Sound files get none.
- A movie's thumbnail is its middle frame, or a quarter or three quarters in when the
  middle is black.
- **Proxies get their own thumbnail**: on by default.
- **Staging folder**: P5 *moves* each thumbnail into its own storage, taking it from a
  path on the P5 server. Unless you choose a staging folder, CopyTrust writes
  thumbnails to a hidden `.CopyTrust-P5-staging` folder beside each archived folder,
  never inside it, and removes it afterwards (**Use Default** goes back to this); this works whenever the P5 server sees the
  archive destination at the same path, as it does when it archives from there. Set a
  folder only when it does not (a P5 server on another machine that mounts the
  destination elsewhere): pick an empty folder the server can read and give its path on
  the server in **Same folder as P5 sees it**.
- **Make Test Preview…** makes one thumbnail from a file you pick, with these choices,
  and shows it in the Finder, with its size and where the frame came from.

From 3.1.5, CopyTrust opens and fully reads each thumbnail it makes, then reads it again just
before P5 takes it and compares it with the first reading (SHA-256). A damaged, missing or
changed thumbnail is not attached: it is listed as a preview failure with the reason, the
archive stays complete, and **Retry Previews** makes it again. A thumbnail may be at most 50 MB,
8,192 pixels per side and 16 megapixels; the sizes above are far below that. A good thumbnail
does not prove the original clip is complete or healthy. Hash verification proves the copy
matches the card; to check the clip itself, play it.

A preset carries the size and source choices but not the staging folders.

### What is submitted

Automatic P5 submission requires a destination with successful hash
verification and a valid xxHash64 for every file. Inline and Full verification
can satisfy this. Quick and None/copy-only modes cannot: CopyTrust does not
invent hashes or describe them as MHL-verified.

Before submission, CopyTrust additively creates these P5 archive-index keys so
they are visible and searchable in the P5 web GUI:

| P5 key | GUI label | Value |
| --- | --- | --- |
| `CT_ASSET` | CT Asset | Stable CopyTrust result identifier |
| `CT_XXH64` | CT xxHash64 | Original verified/MHL xxHash64 |
| `CT_FRAME` | Frame Size | Video frame or still-image dimensions |
| `CT_KIND` | Media Kind | video, image, audio, or file; `media` for a single ARRIRAW or CinemaDNG frame, or a format nothing could read — `proxy` on proxy media, `evidence` on receipts |
| `CT_CODEC` | Codec | Video codec, one spelling whichever tool read it (3.0.10 build 95): `H.264`, `H.265`, ProRes with its flavour (`ProRes 422 HQ`, `ProRes 4444 XQ`), `DNxHR HQX`, `MPEG-2`, `REDCODE`, `Blackmagic RAW`, `ARRIRAW`; XAVC is `H.264`; an unknown codec keeps its raw code. A sound file keeps the codec as read (`AAC`, `LPCM`) |
| `CT_FPS` | Frame Rate | Reported frame rate |
| `CT_TC` | Start TC | Reported starting timecode |
| `CT_REEL` | Reel | Reported reel or clip basename |
| `CT_CARD` | Source Card | CopyTrust source alias |
| `CT_CAMERA` | Camera | Reported camera make/model |
| `CT_DATE` | Capture Date | Reported capture date |
| `CT_STATE` | CT State | `verified` or `needs_hash_verification` |

**Optional keys** (3.0.10 build 94). Sent only when the index has them; an index without them
still archives, and the completion receipt names the ones left out. **Install Missing Metadata
Keys…** adds them, and Settings shows "Ready … · optional keys not installed: …" until it does.

| P5 key | GUI label | Value |
| --- | --- | --- |
| `CT_DUR` | Duration | A movie's or sound's length, `HH:MM:SS.mmm` (e.g. `00:01:23.457`) |
| `CT_AUDIO` | Audio | What is known of channels, sample rate and bit depth, e.g. `2 ch, 48 kHz, 24-bit` |
| `CT_TOOL` | CT Tool | The CopyTrust that archived it, e.g. `CopyTrust 3.0.10 (94)`; on every entry, receipts included |
| `CT_SOURCE` | Original | On a proxy: its original's path within the delivered folder |
| `CT_THUMBSRC` | Preview Source | Where the entry's P5 preview came from: `original` or `proxy`; written after the preview is attached |

Detailed EXIF, contact sheets, MHL, provenance, proxy evidence, and normal
CopyTrust receipts stay as files beside the originals and are included as
`supporting_evidence` paths in the same P5 request. The P5 fields on originals
remain bounded and useful for operator search.

**Proxy media is archived with the originals** (2.7.6), marked `CT_KIND
proxy` and `CT_STATE derivative` so it is never mistaken for camera media. Only
proxies belonging to the destination being archived are included — CopyTrust
reads that destination's own proxy receipts to find them — so a separate
proxies-only delivery on another volume is not swept in. Proxies carry no
`CT_XXH64`: the copy was hashed, and a proxy is made afterwards from the copy.
That does not put the request into `needs_hash_verification`, which reflects the
originals only.

**A proxy carries its original's searchable fields** (3.0.10 build 94): reel, start timecode,
frame rate, camera, capture date and duration, plus `CT_SOURCE` naming the original, so a P5
search for a reel or camera finds the proxy too. Its frame size and codec are its own, read from
the proxy (3.0.10 build 95), never copied from the original, which would describe a different file. The pairing comes from the proxy receipt,
never from file names; a proxy with no receipt pairing keeps only the proxy keys.

Before this, the proxy *receipts* were archived and the proxies were not, so the
request carried a document naming every proxy by path and none of the files.

### Multi-destination output policy

For a normal multi-destination copy, CopyTrust generates each enabled contact
sheet, EXIF CSV, and HTML tree independently on every eligible destination.
Proxy output is destination-specific: use **Create proxies** on each destination
row to send proxies to one destination, several destinations, all destinations,
or none. The global Post-Copy proxy setting still controls codec, frame size,
Final Cut folder layout, and whether proxy generation is enabled at all.

P5 is intentionally narrower: it selects exactly one successfully verified
destination using the **Archive to P5** checkbox on that destination row. The
selection is retained in destination sets and captured with queued jobs.
Other destinations remain ordinary verified copies and are not submitted to P5
by that job.

The checkbox is **disabled while P5 archiving is off** (2.7.3) — with neither
*Archive verified copies to P5* nor the deferred request enabled in
**Settings → P5 Archive**, checking it produced no archive job and no request
file, so it is no longer offered. Its tooltip names the setting to change.

Checking it **asks first when the active mode's verification level cannot produce a hash**
(2.8.8) — Folder mode's Quick default is the common case. P5 only archives files it can hash, and
a request built without one used to be saved to disk but never submitted, with nothing at the
checkbox to say so. The checkbox now opens a short dialog instead: switch this mode to Inline or
Full verification, or cancel and leave Archive to P5 off.

The tick survives a later change of mode, and a preset can set it, so **Start says it too** (3.0.13
build 108): when a destination archives to P5 and the mode's verification makes no hash, the review
before the copy shows that P5 will not archive this copy, with the choice to switch to Inline, even with the
review switched off. **Switch to Inline and archive** changes the mode to Inline when the copy starts;
**Copy without archiving**, the default, runs it without the archive (the log says `resolution=continueWithoutArchive`).

A missing P5 selection **never blocks a copy** (2.7.3). If P5 archiving is on
and no destination is routed to it, the pre-copy review says so, offers to archive
from one of the destinations, and writes the notice to the session log. Start Copy
stays available. Archiving a card afterwards is straightforward; holding up
the copy on the card in front of you is not.

For a relay chain, the pre-copy confirmation reviews the P5 selection across
the complete chain. A first leg therefore identifies a P5 destination selected
on a later relay stop instead of incorrectly warning that no destination was
selected.

### Offline or unconfigured P5

Keep **Always write a deferred P5 request JSON** enabled. The selected
**Archive to P5** destination then receives:

`Receipts/COPYTRUST_P5_ARCHIVE_REQUEST_<source>_<timestamp>.json`

The file contains exact local paths, sizes, hashes, P5 metadata, server target
hints, archive job ID, and state. It never contains the P5 password. If P5 is
offline or incomplete, the verified copy remains successful and the JSON
explains what is required next.

The `copytrust-p5-archive.py` helper below is distributed with the CopyTrust
source, not with these docs. Validate the request without changing P5:

```bash
copytrust-p5-archive.py \
  "/path/to/COPYTRUST_P5_ARCHIVE_REQUEST_A001_20260729_120000.json"
```

Submit only after reviewing the dry run:

```bash
copytrust-p5-archive.py --submit \
  "/path/to/COPYTRUST_P5_ARCHIVE_REQUEST_A001_20260729_120000.json"
```

The script prompts for the password without echoing it. For unattended
automation it can read `P5_PASSWORD` from the environment. It updates the same
JSON atomically with the P5 job ID and final state.

### Restore and re-verification

Restore remains a deliberate P5 operator action. After P5 restores the archived
folder, use the preserved MHL in CopyTrust, MHL Verify, or another compatible
tool to calculate xxHash64 again and compare it with the capture-time values.
The `CT_XXH64` field is searchable context in the P5 web GUI; the MHL remains
the portable file-by-file verification record.

The complete current operator procedure—including restore preview, receiving
client and landing-path checks, path/count/byte reconciliation, MHL result
interpretation, and the planned coordinated workflow—is in
[CopyTrust → P5 Restore and Hash Verification](CopyTrust_P5_Restore_and_Verify_Workflow.md).
CopyTrust 2.7.0 does not yet submit or automatically verify a P5 restore.

## Destination Sort (Post-Copy)

CopyTrust can optionally reorganize files on the destination into type-based subfolders after the trust chain is complete. The sort runs after copy, verify, MHL, and receipt writes — the integrity proof is sealed before any files are moved.

### Enabling

1. Open `Settings > Post-Copy`.
2. Pick **Card Copy** or **Folder Copy** in the mode picker at the top — all Post-Copy artifact settings are stored per mode.
3. Toggle **Sort files into type folders on destination**.
4. Choose a folder mode and review the category list.

### Folder Modes

| Mode | Result | Example |
|------|--------|---------|
| **Flatten** (default) | All files of a type go directly into the type folder | `JPG/IMG_001.JPG` |
| **Preserve Structure** | Source directory tree is kept inside the type folder | `JPG/DCIM/100/IMG_001.JPG` |

In Flatten mode, if two files have the same name, the second is renamed automatically (`IMG_001_2.JPG`, `IMG_001_3.JPG`, etc.).

### Default Categories

| Category | Folder | Extensions |
|----------|--------|------------|
| JPG | `JPG` | jpeg, jpg, heic, heif, png, tiff, tif, bmp, gif |
| RAW | `RAW` | cr3, cr2, arw, nef, dng, raf, orf, rw2, pef, srw, iiq, 3fr, fff, erf, nrw, gpr |
| Video | `Video` | mov, mp4, m4v, avi, mts, m2ts, m2t, m2v, vob |
| Pro Video | `Pro Video` | mxf, r3d, braw, ari, cdng |
| Audio | `Audio` | wav, mp3, aac, aiff, bwf, flac |
| Sidecar | `Sidecar` | xmp, thm, aae, lrv, srt |

### Customizing Categories

- Toggle individual categories on or off.
- Edit the folder name (the actual subfolder created on disk).
- Edit the extension list (comma-separated, case-insensitive).
- Add new categories for project-specific file types.
- Delete categories you do not need.
- Use **Reset to Defaults** to restore the original six categories.

### Relay chains and sorting

In a relay chain (e.g. Card A → SSD B → NAS C), sorting is **skipped on intermediate destinations** and only runs on the final leg.

Why: the next relay leg reads files from the previous destination. If the sort were moving files at the same time, the downstream copy could encounter missing files or a mix of sorted and unsorted paths. The intermediate destination is a transit point — the final destination is where the organized layout matters.

Example with a three-leg relay and sort enabled:

| Leg | Source | Destination | Sort? |
|-----|--------|-------------|-------|
| Step 1 | Card A | SSD B | No (intermediate — Step 2 reads from B) |
| Step 2 | SSD B | NAS C | Yes (final leg — files sorted into type folders) |

For a normal multi-destination session (not relay), every destination is sorted independently.

### What is not moved

- The `Receipts/` folder is never touched by the sort.
- Files with extensions that do not match any enabled category remain in place.
- Empty source directories are cleaned up after sorting.

### Pipeline order

1. Copy files
2. Verify hashes
3. Write MHL
4. Write per-copy receipt and log
5. **Sort files on destination** (if enabled)
6. Generate contact sheet PDF (uses sorted paths)
7. Generate EXIF CSV (uses sorted paths)
8. Export artifacts

The contact sheet PDF and EXIF CSV reflect the sorted file locations, not the original copy layout.

### Known Issues (Destination Sort)

Both items below affect only the optional sort step. The copy, verify, MHL, and
receipt trust chain is never affected.

**1. Relay chains sort only the final destination — _known limitation, for now._**
If you set up a relay-chain queue **and** enable Destination Sort, only the **final**
destination is sorted. Intermediate destinations stay in their original layout — and
because the sort decision is made once, at copy time, they are not sorted later either
(there is no second pass after the chain finishes). This is intentional: it stops the
sort from moving files while the next leg is reading from them.

| Leg | Source | Destination | Sorted? |
|-----|--------|-------------|---------|
| Step 1 | Card A | SSD B | No — intermediate, keeps original layout |
| Step 2 | SSD B | NAS C | Yes — final leg, type-folder layout |

If you need every copy sorted, use a normal (non-relay) multi-destination session,
where each destination is sorted independently.

**2. A destination disconnected _during_ the sort finishes when it is back.**
The card says it is waiting for the drive. Reconnect it and the sort carries on from the files already
moved, then the contact sheet, proxies and other artifacts follow. The copy and its verification are
already done and are not affected. Before 3.1.3 build 155 the sort could be left unfinished, or repeated
with duplicate `…_2` files.

## Contact Sheets (Post-Copy)

Contact sheet settings live in **Settings > Post-Copy > Contact Sheet**, stored per mode (Card/Folder). Layout is **Row** (one clip per row with detailed metadata, 7 per page) or **Grid** (3×4 poster, 12 per page).

### Unsupported media, external codecs, and placeholders

CopyTrust makes thumbnails natively for photos and common video, but it can't decode **professional and proxy formats** — MXF, R3D, BRAW, ARRIRAW, CinemaDNG, the MPEG‑2 family, and DJI `.LRF` proxies. What happens to those files on the contact sheet depends on two settings:

- **External thumbnail codecs** (Settings > External Codecs — a *shared*, not per-mode, setting). This is the switch that lets CopyTrust shell out to **ffmpeg** (MXF, MPEG‑2 family, LRF) and **REDline** (R3D) to extract real thumbnail frames.
  - **Off:** unsupported files appear as **"No Preview" placeholder tiles** with their filename and metadata. Fast — no external tools run.
  - **On:** CopyTrust runs ffmpeg/REDline per file to get real thumbnails. This is the right choice when you want a visual sheet of MXF/R3D footage, but it is **much heavier**: a card full of proxies or MXF means one external-tool invocation per file, so contact-sheet generation takes substantially longer than an all-JPEG/RAW card. Plan for it on proxy/MXF-heavy ingests.

- **Hide unsupported format placeholders** (per mode, under Contact Sheet).
  - **Off (default, recommended):** no-preview files still appear as placeholder tiles in the sheet. This is the leanest path — CopyTrust does not do any extra up-front work to decide what to hide.
  - **On:** files that can't produce a thumbnail are **omitted** from the PDF entirely (they still appear in the EXIF CSV and MHL). Turning this on makes CopyTrust run an extra preview pass up front to determine which files to drop, so it is slower on proxy/MXF-heavy cards. Use it only when you specifically want a clean sheet with no placeholder tiles.
  - Cosmetic note: with hide-placeholders **off**, the sheet header does not print a "N files without preview" count (the placeholder tiles convey it); with it **on**, that count appears.

**Practical guidance for proxy/MXF-heavy cards:** decide whether you actually need real thumbnails for those formats. If yes, enable external codecs and expect longer generation. If placeholders are fine, leave external codecs off for a fast sheet. Either way, leave **hide placeholders off** unless you specifically need the no-placeholder look — it's the lighter path. (Contact sheet generation is a background artifact and never blocks copy, verify, MHL, or receipts; if it fails you can retry just that artifact — see below.)

### Where each value came from

Camera details come from up to four places, each filling what the one before it left blank:
**AVFoundation** (the file itself), the **sidecar** next to the clip (Sony `M01.XML`, Canon `.XML`),
**ExifTool** if switched on, and **ffprobe**. The contact sheet's footer says which tools supplied
the sheet: `Metadata: AVFoundation 12 · Sidecar 12 · ffprobe 3` (the number is clips the tool gave
at least one value for).

- **Lens and serial number** are shown with the camera, which is what tells A-cam from B-cam when a
  card has several bodies.
- **The date says which clock it is.** A MOV or MP4 stores UTC, shown in this Mac's time zone
  (*UTC, shown local*); an MXF or a still stores the camera's own wall-clock (*camera clock*).
- A bitrate is checked against the file (size over duration). A figure that cannot be right is
  replaced and the replacement is marked *Derived*; the EXIF CSV says so.

### Formats macOS cannot decode

*Fixed in 3.0.8.* MXF, R3D, BRAW, ARRIRAW, MKV and the formats listed under External Codecs are
read the same way as a movie: the camera's **sidecar** (a Canon `<clip>.XML` gives serial, lens and
firmware), then **ExifTool** if switched on, then **ffprobe** (resolution, frame rate, codec,
timecode, audio), then the file type from the extension. Up to 3.0.8 build 84 they were read by
ExifTool or not at all, so with ExifTool off an MXF row had only its file type. ffprobe's
timecode, bitrate, resolution and codec replace ExifTool's where both answer: on real files
ExifTool gave a timecode in seconds, one audio track's bitrate, an MPEG-2 MXF's coded height
(1088 for a 1080 picture) and an MKV's internal codec ID.

### Audio files

*New in 3.0.8.* Sound files on a card or in a folder (WAV, AIFF, CAF, FLAC, MP3, M4A) get a row in
the EXIF CSV, with `MediaKind` `audio`: channels, sample rate, bit depth, codec, duration and
bitrate. So does a sound-library file with **no extension** ("Door Slam", not "Door Slam.wav"),
recognised from its first bytes. They are not shown on the contact sheet, and a P5 archive marks
them `CT_KIND` `audio`.

The values come from AVFoundation, then ExifTool if switched on, then ffprobe, then macOS's own
**`afinfo`**, which needs no install and reads a file by its content. Each fills only what the
ones before it left blank, and `MetadataSources` says which one gave each field
(`FileType=afinfo`). A file macOS cannot open as audio keeps its row with the fields empty. To see
what `afinfo` reads from a file yourself:

```bash
afinfo "/Volumes/YourDrive/SFX/Some Sound"
```

### The EXIF CSV beside the sheet

One row per clip, in CopyTrust's and Drop Verify's CSV alike. Read it **by column name**, not
position. After the camera and exposure columns, five say where the row's values came from:

| Column | Says |
|---|---|
| `DateNote` | A date that looks wrong: a reset camera clock (a recorder never set reads 1 Jan 2014), a date in the future, or days away from the file's own date. The date itself is never changed |
| `DateBasis` | `utc`, `offset` (a sidecar that writes the zone) or `camera-local` |
| `DateTakenWallClock` | What the camera's clock said, for `camera-local` dates only |
| `MetadataSources` | Which tool gave each field, e.g. `Make=Sidecar; StartTimecode=ffprobe` |
| `MetadataNote` | Corrections and disagreements, one sentence each |

### What the Receipts folder is called

Every file in a delivery's `Receipts` folder follows one rule, **`<delivered folder>_<kind>_<stamp>`**,
flat in the one folder, with one stamp (the time the copy began) for the whole delivery, so they
sort together:

| File | Kind | Example |
|---|---|---|
| Session manifest | `manifest` | `2026-033_Audio_roll1_manifest_2026-10-14-211718.json` |
| Provenance | `provenance` | `…_provenance_….json` |
| Metadata CSV (was the EXIF CSV) | `metadata` | `…_metadata_….csv` |
| Contact sheet | `contactsheet` | `…_contactsheet_….pdf`, or `…_part2of9.pdf` |
| Copy log | `log` | `…_log_….log` |
| Receipt | `receipt` | `…_receipt_….txt` |
| HTML tree | `tree` | `…_tree_….html` |
| Proxy receipt (`.json`, `.txt`, `.log`) | `proxy-receipt` | `…_proxy-receipt_….json` |
| Copy map | `copymap` | `…_copymap_….csv` |

What each file is, when it is written and what reads it is in CopyTrust's receipts notes, available on request.

Deliveries made by earlier builds keep the names they were given (`SESSION_MANIFEST_…`,
`…_copytrust_exif.csv`, a `Proxy Media` subfolder) and are read exactly as before. A regenerated or
retried file replaces its earlier version instead of leaving a second one a minute later.

### Split large contact sheets

A 4,000+-file card in Grid layout produces a single PDF with hundreds of pages. **Split large contact sheets** caps how many files go into each PDF:

- **Off — single PDF** (default) · **Every 250 files** · **Every 500 files** · **Every 1,000 files**
- Cards over the limit are written as numbered parts: `<delivered folder>_contactsheet_<stamp>_part1of9.pdf`, `_part2of9.pdf`, …
- Each part's header carries a **"Part x of y — files a–b"** line so a printed or emailed part identifies its file range on its own. Thumbnails, EXIF, and all other content are unchanged — only how many PDFs carry it.
- Receipt export, the extra export folder, and **Retry missing artifacts** all recognize split parts.

Example: a 4,391-file card split at 500 produces 9 PDFs of roughly 42 grid pages each.

## Proxy Media (Post-Copy)

> **Beta in 2.6.0:** Test proxy creation and relinking with expendable copies
> before adopting it as production policy. Proxy generation is separate from
> the original-copy trust result.

Enable **Generate proxy media after verified copy** in **Settings > Post-Copy >
Proxy Media** for the selected Card or Folder mode. Then check **Create
proxies** beside every destination that should receive proxy output. Choose:

- **HEVC / H.265** — HEVC Main 10 in a MOV container, recommended for current
  Final Cut Pro workflows.
- **H.264** — H.264 High in a MOV container for broader compatibility.
- **Frame size** — 12.5%, 25%, or 50% of each source dimension. Aspect ratio is
  preserved and dimensions are rounded to even pixels.

**Which files get proxies.** A built-in list, shown in Settings ▸ Post-Copy ▸ Proxy Media: AVI,
BRAW, CRM, M2T, M2TS, M2V, M4V, MKV, MOV, MP4, MPEG, MPG, MTS, MXF, R3D, TS, VOB and WEBM.
Settings ▸ External Codecs does not add to it: that list is for thumbnails and metadata. Files
already inside a proxy folder are never proxied again.

**DJI `.LRF` files** are the drone's own low-resolution copy of the `.MP4` beside each one. What
happens to one depends on whether its clip is in the same copy: a video with the same name in the
same folder (`DJI_0001.LRF` and `DJI_0001.MP4`).

- **Its clip is in the copy** (a whole card, or a folder copied off one): the LRF is not proxied, and
  the clip gets the proxy. The activity log and the proxy row read *12 LRF files not proxied: their
  clips get proxies*, and the session log has a `proxyMedia: skippedCameraProxies` line naming them.
- **Its clip is not in the copy** (LRF files copied on their own, or chosen without their MP4s,
  from 3.1.2): the LRF is proxied like any video, since it is the only media there is. The log and
  the proxy row read *2 LRF files proxied: no matching clip in this copy*, and the session log has a
  `proxyMedia: loneCameraProxies` line naming them.

The summary's proxy line carries the same notes.

CopyTrust uses the packaged `/usr/local/bin/ffmpeg` and
`/usr/local/bin/ffprobe`; it does not select a Homebrew or MacPorts copy.
Transcoding begins only after copy and verification, and after the lighter
contact-sheet/CSV/tree work. A proxy failure is reported in its own retryable
status row and never changes the verified-copy result.

From 2.9.5 the pre-copy review warns, under Workflow warnings, when proxies are on and
`ffmpeg` or `ffprobe` is not at that path, and when contact sheets and external codecs are on and
the ffmpeg path in Settings is empty or not executable. It never blocks Start Copy.

By default, proxies are written beneath:

`CopyTrust_Proxies/<source subfolders>/OriginalFileName.mov`

Enable **Create Final Cut Proxy Media dated folder** to write:

`Final Cut Proxy Media/YYYY-MM-DD/<source subfolders>/OriginalFileName.mov`

The date is the completed-copy date. Source subfolders are retained so camera
cards containing duplicate basenames do not overwrite one another. The proxy
basename always matches the delivered original exactly, with only its extension
changed to `.mov`.

### Relinking every proxy at once in Final Cut Pro (2.9.3)

Final Cut Pro accepts CopyTrust proxies, but its **Locate All** search matches
files by name *before* it looks at the media, and it does not count a changed
extension as a match. Pointed at the proxy folder, it finds nothing for
`clip001.MP4` in `clip001.mov`, so before 2.9.3 every clip had to be relinked
one at a time with **Locate Selected**.

From 2.9.3, CopyTrust also writes a **Final Cut Relink Aliases** folder beside
the proxy folder, with the same date and card folders beneath it:

`Final Cut Relink Aliases/YYYY-MM-DD/<source subfolders>/OriginalFileName.MP4`

Each file there is a Finder alias with the original's exact name — extension and
case included — that opens the real proxy. To relink a whole batch:

1. In Final Cut Pro, select the clips, event or library.
2. Choose **File > Relink Files > Proxy Media**, click **All**, then **Locate All**.
3. Choose the **Final Cut Relink Aliases** folder (or the date or card folder inside it).
   The window should read *N of N files matched*. Click **Relink Files**.

This folder is for Final Cut only. Added to CopyTrust as a source, it copies small links and no footage; the pre-copy review warns about it (3.1.3).

Final Cut stores the path of the real `.mov`, not the alias, so the proxies stay
connected after a relaunch and the alias folder can be deleted once you have
relinked. Field-tested on Final Cut Pro 12.4.

- The aliases are kept **out of the proxy folder** on purpose: a proxies-only
  delivery copies the proxy tree to another volume, and a copied alias would
  still open the proxy on this one. Make aliases on the machine that will relink,
  or relink from the destination that made the proxies.
- **Proxies sent to a proxies-only drive (2.9.9) get their own aliases there.** After the delivery is
  verified, a *Final Cut Relink Aliases* folder is written on that drive beside the delivered proxies
  and pointing at them, so an editor relinking from a cloud volume or an edit share has them in one pass.
  Before, the aliases existed only beside the edit copy and resolved to that drive.
- **A delivery is counted.** After each proxy delivery the proxies that were in the tree are checked
  against the receiving drive by name and size. A shortfall fails the *Proxy Delivery* row and names the
  missing files, instead of the run looking complete. Deliveries run one at a time, and a proxy still
  being encoded (`.partial.mov`) is never sent.
- Nothing is ever written inside a `.fcpbundle`. An alias placed inside a library
  by hand crashed Final Cut Pro in testing.
- Each alias is checked after it is written: it must be a real Finder alias (not
  a symlink) and must open its own proxy. A file at that path that is not an
  alias is left untouched and reported. The proxy receipt lists the alias folder,
  how many were prepared, and any that failed. It says *prepared for relinking* —
  Final Cut is not connected to anything until you relink.
- `Final Cut Relink Aliases` is recognised as proxy output like the proxy folders
  below, so a later copy never tries to transcode its `.MP4`-named aliases.
- Proxies made before 2.9.3 can be given aliases with the stand-alone tool
  `make_relink_aliases.swift`, which is distributed with the CopyTrust source, not
  with these docs.

Automated real-encode tests cover a MOV source and an MXF source. Other
standard formats should work when the packaged ffmpeg can decode their video
and audio streams. File-extension recognition is not a decoder guarantee;
proprietary media such as R3D or BRAW is not claimed as supported by this beta
unless the packaged ffmpeg can decode it. Failures are logged and remain
retryable without changing the verified-copy result.

A later CopyTrust run does not transcode proxies again: `Final Cut Proxy Media`,
`CopyTrust_Proxies`, `Drop Verify_Proxies` and `Final Cut Relink Aliases` are recognised as proxy output
wherever they sit in a tree, and files under them are not offered as proxy
inputs. Until 2.7.6 this was achieved by **excluding those folders from
the copy**, which also meant a proxy tree could not be archived or handed on —
pointing CopyTrust at one copied nothing and reported a clean finish. The files
copy now; only the transcode is skipped.

### Proxy receipt, summary, and session log

After proxy generation, each destination receives three evidence files beneath:

`Receipts/`

- `<delivered folder>_proxy-receipt_<stamp>.json` is the structured receipt. It records
  the operator, session, selected codec and percentage, packaged tool paths,
  every original-to-proxy path pair, both ffprobe snapshots, individual
  comparison results, and failed encode attempts.
- `<delivered folder>_proxy-receipt_<stamp>.txt` is the operator-readable summary. It
  states the explicit choice (for example, **H.264 at 50%** or **HEVC / H.265
  at 25%**), identifies the original and proxy paths, and lists every
  comparison as PASS, FAIL, or N/A.
- `<delivered folder>_proxy-receipt_<stamp>.log` records timestamped encode starts,
  percentage/speed/ETA heartbeats, completions, failures, comparison results,
  and the final batch result.

Before encoding, CopyTrust probes the delivered original. For a source whose
container reports 90- or 270-degree display rotation, frame scaling and
validation use the displayed orientation rather than the raw encoded width and
height. The receipt records both encoded and displayed frames plus rotation.

Reported full/limited color range, color primaries, transfer, and matrix are
passed into scaling and encoding. If the original does not report one of these
fields, CopyTrust uses the documented BT.709 proxy default but records the
source comparison as N/A instead of claiming preservation.

The proxy comparison validates the requested codec and calculated displayed frame size,
then compares frame rate, duration within approximately one frame, starting
timecode, reported color metadata, audio track count, and each reported audio
track's sample rate, channels, channel layout, and language. Codec, profile,
pixel format, bitrate, and frame dimensions are expected proxy changes.
Container-private metadata that ffprobe cannot meaningfully compare is not
described as equal. A missing original field is recorded as N/A, while a
reported original value that differs is a validation failure.

During a long encode, the Proxy Media status row updates about every five
seconds with the current clip/total, percentage, encode speed, and estimated
remaining time—for example, `Proxy 2/12 — 63% · 1.40× · ~18s remaining`.
The app's live session log records the same heartbeat with numeric percentage,
encoded seconds, speed, and ETA, along with the selected codec and scale.
Clips that do not report a usable duration still show encoded time and speed
without inventing a percentage or ETA.

The log also records original and proxy paths, dimensions, audio-track counts,
timecodes, comparison pass/fail counts, and the final receipt paths. All three
proxy evidence files are included when receipt export to an additional folder
is enabled.

### macOS packages and Final Cut libraries

Finder presents macOS packages as conceptually single items even though they
are directories ([macOS bundle background](https://en.wikipedia.org/wiki/Bundle_%28macOS%29)).
When the copied root is a recognized package—for example,
`Show Library.fcpbundle`—CopyTrust does not add receipt or proxy directories to
the package contents. It writes these as siblings instead:

```text
Destination/
├── Show Library.fcpbundle
├── Receipts/
└── Final Cut Proxy Media/        (when enabled)
```

This applies to contact sheets, CSV, HTML, provenance, archived source MHL,
proxy evidence, and proxy media. Ordinary folders retain the existing layout,
with `Receipts` inside the copied folder.

### Open automatically with multiple parts

When **Open contact sheet automatically after creation** is on:
- a single PDF opens in Preview as before;
- a split run **reveals the parts selected in Finder** (in `Receipts/`) instead of opening a stack of Preview windows.

### Per-artifact status and retry

Contact Sheet, EXIF CSV, HTML Tree, and Proxy Media each show their own status
line (working / done / failed). Each spinner changes to a checkmark or result as
soon as that artifact generator finishes, so a slower proxy does not leave an
already-created PDF, CSV, or tree spinning. Failed rows have their own **Retry**
button, and **Rebuild All** regenerates the whole set.

**Proxy Media** reports the work left across the whole run, not one destination:
`7 of 10 · A001 → RAID 01 · 15%` — the encode number out of every encode the run will
perform (five clips to two destinations is ten), the card and drive, and how far into the
current clip. Codec, scale, speed and ETA stay in the activity log and the proxy receipt.

**If an artifact stops responding**, it is failed automatically after five minutes of
silence rather than spinning indefinitely: the source shows `Artifacts stalled — retry`, each
artifact still mid-flight becomes individually retryable, and the log records the last step
it reached. Use the artifact's own **Retry** — Rebuild All is not needed to recover.

**End Session always ends the session.** While background artifacts are running it becomes a
menu: **End Now — skip remaining artifacts**, or **Wait for Artifacts, then End**. Either way the
summary opens and shows the artifacts finishing, then the result, until **Done**; pressing End
Session again while it is ending does nothing. Waiting is
bounded by progress rather than by a clock — artifacts that keep reporting are allowed to
finish however long they take, but once they have been silent for a minute the session closes
without them and says so in the log.

### Quick verification and descriptive artifacts

Quick verification checks that every delivered file exists and has the expected size; it does not calculate the content hashes required for an MHL. Contact sheet PDF, EXIF CSV, HTML tree, and destination sorting do not require those hashes and are generated from CopyTrust's delivered-file inventory.

Delivered files and hash evidence are tracked separately:

- Quick mode creates enabled contact sheet, EXIF CSV, and HTML tree artifacts after the size check succeeds.
- Quick-mode destination sorting works and the descriptive artifacts use the sorted paths.
- Quick mode still does **not** write an MHL or claim hash verification.
- Full and Inline modes retain their hash-backed MHL behavior.
- Every enabled artifact status row reaches a terminal done, failed, skipped, or **Nothing to do** state.

### If no contact sheet appears: check the active mode

Artifact settings are per mode, and drag-dropping a source can auto-select the copy mode — a card copied in Folder mode uses the Folder profile, where the contact sheet is **off** by default. The activity log states this explicitly (`contactSheet: disabled in Folder mode settings — skipped`), and the `contactSheet: generating` line shows the style, split setting, and timeout in effect. The metadata pass — which runs before the first preview and can take a while on RAW-heavy cards — logs its start and progress every 500 files, and split runs log each part as it is written.

### Large-card generation time and timeout

Contact sheet generation for RAW-heavy cards is preview-bound (roughly 0.25 s per file — a 4,391-file JPG+RAW card takes ~17 minutes). Before v2.5.4 a fixed 180-second timeout raced this work but could not stop it: the session reported *"Contact sheet timed out after 180s"* and *"1 failed"* while the full PDF was silently written to `CopyTrust_Receipts/` anyway — never acknowledged, never auto-opened.

From v2.5.4:
- the timeout scales with the card (180 s minimum, ~0.75 s per file — a 4,391-file card gets ~55 minutes);
- a genuinely timed-out or cancelled run now stops promptly and removes any partial or already-written part PDFs, so a reported failure means no PDFs are left on the destination;
- use **Retry missing artifacts** (or Drop Verify on the destination folder) to regenerate after a timeout.

## Running a Queue of Cards

How several cards go to several destinations in one run. Cards are copied one after another, each to
every destination, and a finished card can be pulled at once.

### Naming comes first, when naming is enforced

With an enforced-naming preset loaded, a card being added opens the **naming sheet**: project,
unit, roll, location and date, with the landing preview. **Add Source** is enabled once the naming is
valid; **Cancel** removes the card. Several cards dropped together are named one after another. A
card waiting for its name is never auto-started, though it is scanned while the sheet is open.

### Progress across the whole run

The main window and the menu bar show the run, not just the card being copied: overall percentage,
bytes, file copies, speed and time left, and a labelled line for the current card ("Card 2 of 4").
Speed is bytes over time actually spent copying, so card swaps and the naming sheet are not charged
to the drives. No time-left is shown until every card has been measured and there is enough to go on.
A sign of life (the file being worked on, and a note if nothing has moved for a while) shows during
large files and verification. Auto-advance is shown as a read-only label when the loaded preset
fixes it.

### Will it all fit?

The five places a card's size is weighed against a drive's free space, and what each can change, are
in CopyTrust's capacity decision notes, available on request. In short:

```mermaid
flowchart TD
    A([Cards added]) --> B{"Will every card fit<br/>on every drive?"}
    B -->|yes| S([Start])
    B -->|"no: banner"| C["Add a destination for all cards,<br/>or for just the extra cards,<br/>or carry on"]
    C --> S
    S --> D["As each card starts:<br/>free space read again"]
    D --> E{"Room on a drive?"}
    E -->|yes| F[Receives the card whole]
    E -->|no| G["Skipped for this card, nothing written,<br/>owed: Copy to N missing later"]
    F --> H([Copy map: what is on which drive])
    G --> H
```

Space is checked across the whole queue, in order, with each drive's free space used up as it goes.
The **copies per card** are set in **Settings › Copy Behaviour › Copies of each card**:

- **Minimum** (default 1): a card is not safe to clear until this many verified copies exist.
- **Preferred** (default 2): the target. It is capped by the destinations present, so a single
  off-site SSD is never reported as a shortfall.

When the queue or the destinations change and not everything will fit, a banner names the cards that
have nowhere to go and the cards that will have fewer than the preferred copies, with the sizes, and
offers **Add a destination for all cards** or **Add one for just the N extra cards**. An *extra-cards*
drive takes only a card that did not fit elsewhere.

Before each card starts, free space is read again. A drive without room is **skipped for that card
whole**, never partly written; the others still receive it. The pre-copy review names the skipped
drive and the sizes. If no drive has room, nothing is written, the card is marked resumable and the
queue moves on, since a smaller card may fit.

### The copy map and topping up

**Copy map** (on the line above the card tiles) lists every card against every drive: unit, roll, project and
location, size, and what became of each pair (verified, skipped for space, not mounted, not needed,
incomplete, pending), the copies held, and what is still owed. Cards sort by unit, so A-cam cards
sit together, then B-cam, audio and drone. It is written as CSV and JSON to the Receipts folder on
each drive that received something, and to `~/Library/Application Support/CopyTrust/CopyMaps`.

A card owed to a drive can be copied there later, with the same folder name, leaving the others
alone: **Copy to N Missing Drives** in the card tile's right-click menu, **Top up** per row in the copy map, or **Top up
all**. A drive that still has no room is skipped again and said so.

### Reading a finished card

Each finished card is one **tile** under the copy panel (3.0.14 build 113): a large icon (card,
drive or folder) with a badge, the card's name, and a row of small status icons. Before, each card
was said four times: a line in the copy panel, a large *copied & verified* line, a long row with
Reveal, Eject and Artifacts, and a P5 row.

- The badge: a green thumbs-up means the copy and its check passed with nothing outstanding, so the
  card is ready to eject; an orange triangle means something needs a look.
- The status icons, left to right: the copy (green seal, or orange triangle), the artifacts
  (a spinner while proxies, contact sheet and reports are made, green when done, orange if one
  failed), P5 (the same), and eject (blue to eject, grey once ejected). Hover over any of them for
  what it means.
- **Click** a tile for its details: the verdict and reasons, Reveal, Manifest, Eject, the artifact
  rows with Retry and Rebuild All, and the P5 row with Try P5 Again.
- **Right-click** for the actions: Reveal on each destination (Copied Files, Receipts & Artifacts,
  Proxies), Reveal Manifest, Reveal Session Log, Show Details…, Copy to Missing Drives, Retry
  Artifacts, Rebuild All Artifacts, Try P5 Again, Eject.

**Copy map**, **Auto-eject on**, the count of cards with background work and **Stop Background
Work…** are on one line above the tiles.

An orange badge's reasons, in the tile's tooltip and details (with *+N more* if there are several): verification did not pass, fewer
verified copies than the minimum, an MHL missing after Inline or Full verification, a report that could not be
written, or a card not yet archived to P5. At **Quick** verification no MHL is written, and that is not a
warning. Session Health in the Review Summary agrees with the card; both are green for a clean copy.

### Stopping a copy and resuming it

**Cancel Copy** asks first (*Stop this copy?*), because stopping is not losing: files already copied stay on the destinations and the file being
written right now is removed. To pick it up, start the same card again to the same destinations; CopyTrust offers to resume.

What a resume reuses depends on the verification level. At **Quick**, a file the first run finished is kept when the destination still holds it at
the same size and modification time, which is what Quick checks; a half-written, touched or changed file is copied again. At **Inline** and
**Full**, the files the first run verified are kept, provided they are still on the destination at the recorded size; the rest are copied and
verified. The receipt counts reused files with the reconciled ones.

If CopyTrust itself stops (a crash, a force quit, the Mac powering off), there is no record of that run to resume from; the next run copies the card
again, replacing any half-written file.

### Connections and slow ports

Each source and destination row shows how that volume is connected as a small chip: `USB 10 Gbps · SSD`, `USB 5 Gbps`, `USB 2.0 · 480 Mbps`,
`Network` or `Internal`. Hover for the device name, the port (`port 2.1 (behind 1 hub)`) and the most the link can allow.

A drive or card reader on a USB 2 link, which is about 40 MB/s whatever the drive can do, is shown in orange with a line saying what to try: a
different port or cable, or a port on the Mac itself instead of a hub. It never blocks the copy. A 5 Gbps link is not flagged, because many
drives are 5 Gbps drives.

The connection is written to the session log (`link source=… bus=usb link=10Gbps port=2.1 hubs=1`) and saved with each speed in the device speed
history, so it is possible to see afterwards whether a drive was slower in one port than another. It is not part of the receipt.

### Power: laptops on battery

On a laptop, CopyTrust reads where the power comes from and says so in the session log: `power state`, `power changed` when it is plugged
in or unplugged (and as the charge falls), `power atCopyStart`, and a `power heartbeat` every five minutes during a copy.

**The chip.** A small chip at the right of the bottom bar shows the power state, only on a Mac with a battery. Plugged in it shows a plug and the
charge (`80%`, or `60% · charging`). On battery it shows the charge and macOS's own time left (`41% · 2h05m`). It goes orange when the queue needs
nearly all of the battery (`41% · needs 1h40m`) and red when it will not last (`8% · plug in`). Hover for the sentence, or click it for the
detail. A Mac held at 80% while plugged in (macOS's Optimized Battery Charging) is normal and is not flagged.

**The banner.** Only when something needs doing, a banner appears above the destinations: orange when there is little to spare, red when the battery
will probably not last (plug in), or when the charge is falling while plugged in, which means the adapter is too small for the load.

**How the estimate works.** It compares the battery's own time estimate, minus a 10% reserve, with the time the queued copies still need. Once
copying, the need is the run's own time left. Before a copy starts it is a rough figure from the speeds of earlier copies to the same drives, and a
rough estimate is never shown worse than orange. At 10% or less it always says to plug in. Nothing here stops or blocks a copy. Closing the lid on
battery will still put a Mac to sleep; keep the lid open, or use AC power with an external display.

### Volumes and ejecting

**Volumes** (called Available Volumes before 2.9.8) lists every mounted volume. A volume picked as a
source or destination stays in the list, marked *Source* or *Destination* with its own button greyed,
so a card does not seem to vanish. Click a tile to reveal it in Finder. Every drive and network volume
that can be ejected has an eject icon, and destination rows have **Eject Drive…** in the context menu.
From 3.0.1 build 54 the icon (and the context-menu item) is **not shown** while the volume is copying
or verifying, or is a destination of the copy in progress, or has proxies or artifacts still writing to
it; it comes back when that ends. Before, it was shown and only refused when pressed.

Completed cards also offer **Eject** for any whole volume (auto-eject stays for camera cards).

- A card is **never** ejected while it is being copied or verified, nor a destination during the copy
  that uses it, nor while proxies or artifacts are still writing to it. Eject is not offered then.
- Everything else **asks first**, and says why when Eject is pressed: *"X" is selected as a source and
  its copy has not started* (or *did not finish*), a card with fewer verified copies than the minimum,
  or a card with warnings. A card short of the preferred copies because of space says so and is not
  auto-ejected.
- **Eject All** in the Volumes header offers every volume that is safe to eject in one answer and lists
  what it left mounted and why. Nothing in use is touched, and network volumes are not included.

**Filtering the strip (3.0.2 build 66).** The **Card**, **Drive** and **Network** labels at the top of the
strip are buttons. Click one to show only that kind; **All** appears beside them while a filter is on, and
clicking the chosen label again brings the whole list back. A volume that is **Not responding**, or that has
just mounted, is always shown whatever the filter, so a card put in while *Drive* is chosen does not seem not
to have arrived. The filter is not remembered between launches.

**Right-click a volume** (in the tiles and in the list) for **Show in Finder**, **Get Info** and **Eject**
(**Disconnect** for a network share; not offered while the volume is busy). Get Info groups what is known
under **Volume** (location, kind, read and write or read-only), **Space** (capacity, free, used) and
**Connection** (USB speed or Thunderbolt, the device, and the USB port, direct or behind a hub).

A drive (not a camera card) also has **Never Suggest This Volume**, for a drive that is always
plugged in, such as a backup drive. See *Getting started: suggested cards and destinations*.

On a tile, **Eject** sits at the far right, clear of **Source** and **Dest**, so a click aimed at Dest cannot
eject the drive. **Source**, or dragging the tile onto Sources, adds the volume at once. **Dest**, or dragging
onto Destinations, opens a folder chooser at the top of the drive, with **New Folder** for making the
destination folder on the spot; **Copy Here** with nothing selected uses the top of the drive. A volume that misses the 3-second probe is
asked again every 4 seconds, up to four more times, so **Not responding** on a healthy drive clears by
itself; each give-up is a `volume NOT RESPONDING` line in the session log.

### Skip measuring

A card row that is still *Scanning…* has a **Skip measuring** button, for a card going to a NAS or a
large SSD where the space is known to be there. The row then says *Size not measured* with a
**Measure** button to run the scan after all. The copy is unaffected: it walks the source itself and
reports the real count and size as it starts. A destination whose cards were not measured says *Size
not measured* rather than *Needs 0 bytes*. Starting a copy stops any size scan or preflight walk still
running for that card.

### A new drive with no project folder

A drive that would take the ingest folder, while another destination found the project's folder,
shows *No project folder here · going to the ingest folder* and **Use the same structure as…**. The
folders to create are listed in the review and made only when the copy starts. **Remember for this
drive** keeps the choice for that pair of drives (never in a preset). The delivery records which
destination's structure it took.

### Working off site: project list, End Off Site, project folders

On location the facility's storage cannot be reached, so the project picker has nothing to offer.
Next to *Working off site*:

- **Load project list…** fills the picker without making the facility's storage a destination. Load a
  saved list (the CSV from *Save project list…*, or one project per line) or read a volume or folder
  once. The list is kept on disk and the status line says it was loaded by hand: *Project list loaded
  from <name>: N projects*.
- **End Off Site** ends the declaration and clears what is remembered for a relaunch. When the preset's
  drives are all mounted again the line says so and suggests ending it; it never ends by itself.
- **Create project folders…** makes the folders for the loaded list on a volume you choose. Each project
  is *already there*, *will make* or *blocked*, everything is listed before anything is written, and an
  existing folder is never touched. Project folders (and the year or client folder above them) only,
  empty. The preset must allow project creation. **Template…** on a row opens that project in Project
  Folder Creator, with its number and name filled in.
- **Declaring off site when nothing is missing** (the drives are reachable, over a VPN say, but you are copying to a drive you carry) is **Preset ▸ Declare Off Site…**, offered whenever a preset that names drives or a project list is loaded. Before 3.0.2 build 67 it was a permanent line under the window.
- In Folder mode there is no off-site banner: off site means the facility's storage cannot be reached
  for a card ingest, which does not apply to a plain folder-to-folder copy.

The running order for the whole job is `CopyTrust_OffSite_Workflow.md`.

### Off-site folders arriving on site

A folder that arrives already named is kept under its name; the copy still gets its own receipts and
verification. If the destination already holds a folder of that name, the review says what is in it
(same files, extra files, different files) and the verdict decides, never the name. See
`CopyTrust_OffSite_Workflow.md`.

## Safety Concept

CopyTrust is designed around the idea that safety can mean either:
- **multiple direct copies from the original card**, or
- **a fast trusted first copy followed by downstream relay copies**

Both are valid, but they serve different operational needs:
- Direct multi-destination copy is simpler and gives parallel redundancy from the original source.
- Relay chaining is better when the first destination is much faster than the later destination and the card needs to be freed sooner.

### Crash-report privacy

CopyTrust uses Sentry for crash and app-hang diagnosis. It is configured **not
to capture or transmit media paths or private information**. This includes
source and destination paths, media filenames, P5 hosts and URLs, credentials,
request headers, P5 client/plan/index/job details, and operator, customer,
project, or client information. It does not attach session logs, receipts,
manifests, contact sheets, screenshots, or media.
Automatic file-I/O and network tracing, performance tracing/profiling,
failed-request capture, session tracking, interaction breadcrumbs, and Sentry
logs are disabled.

Before an event is uploaded, CopyTrust removes messages, exception text,
requests and headers, user/server fields, tags, extras, breadcrumbs, source
context, filenames, and full binary paths. It retains the app release/build,
Sentry platform identifier, crash addresses, image identifiers, module
basenames, and stack functions required for symbolication. IP-address storage
must also be disabled in the Sentry project's server-side privacy settings;
the application cannot enforce retention or deletion after an event reaches
Sentry.

In a Debug build, **Settings → Test → Sentry Integration → Send Privacy-Safe
Test Event** sends one synthetic exception through this same on-device filter
and displays its event ID. The event contains no media, path, P5, credential,
operator, or client data and does not force a crash. In Sentry it remains
identifiable by the exception type `CopyTrustSentryIntegrationTest`, while its
exception value is replaced with `Redacted by CopyTrust privacy filter`.

## Inline Verification

Inline verification is the new default verification mode. It replaces the batch verification pass with per-file verification during the copy phase.

### How it works

1. Each file is hashed at the source as it is being copied (xxHash64).
2. Immediately after the file is written to the destination, the destination copy is hashed.
3. The two hashes are compared. A pass/fail indicator appears next to each file in the progress view.
4. If a mismatch is detected, the file is logged as failed and the copy continues to the next file.

### Why inline is the default

- **Faster feedback.** Errors are detected as they happen, not minutes later in a separate verification phase.
- **Shorter total time.** Trust-complete status is reached as soon as the last file is copied and verified, with no separate verify pass.
- **Same trust guarantee.** The hash comparison is identical to batch verification — the only difference is timing.

### Verification levels

| Level | Behaviour |
|-------|-----------|
| **Inline** (default) | Per-file hash during copy. No separate verify phase. |
| **Full** | All files copied first, then all destination files re-hashed in a separate batch pass. |
| **Quick** | Metadata-only check (size, date) — no hash verification. |
| **None** | No verification at all. |

### Post-copy re-verify

An optional post-copy re-verify pass can be enabled in Settings. When on, the traditional batch verification runs after inline verification completes, using `bypassCache: true` to force reads from disk rather than OS cache. This provides a belt-and-suspenders guarantee for high-value ingests.

### UI labelling

Since 3.0.12 build 107 the screen shows the two steps as two bars rather than one label:
**Copied** (blue) and **Verified** (orange). With inline verification the orange bar trails the
blue one by about a file. "Copying & Verifying" is the setting's name and no longer appears as a
status:
- The live panel's stage reads **Copying & Verifying** with inline verification, where each file is checked as it lands, and **Verifying** once only checking is left; with verification after the copy it reads **Copying**, then **Verifying** (3.0.14 build 112)
- The card row and the queue list read `Copied 82% · Verified 75%`
- The menu bar shows the same two bars and figures
- Session log lines still record `phase=copying+verifying`, and the copy line every few seconds:
  `copying & verifying 17% · card written 35%, checked 0% · 8/10 file copies written, 3 checked · …`.
  From 3.1.4 the first percentage is the window's big number (the whole run, written and checked as
  halves); the rest is this card. Before, it was the share of this card written, with no label

When using Full (batch) verification, labels remain unchanged: "Copying" during the copy phase, then "Verifying" during the separate verify phase.

### MHL and receipts

MHL generation works identically with inline verification. Hashes are accumulated during the copy phase and written after the last file completes. Receipts show the same fields regardless of verification mode.

#### Sorted copies and MHL verification (since 2.5.2; in 2.5.3 stable)

When **Destination Sort** is on, files are moved into type folders (`Video/`, `Proxy/`, …) *after* the copy. The MHL written during the copy describes the pre-sort layout, so a single MHL alone would point at paths that no longer exist once sorting completes.

Since 2.5.2 (stable as of 2.5.3), CopyTrust handles this automatically:

- A **delivery MHL** describing the sorted layout is written to the destination root, and every verify action — **Verify Using MHL**, **Re-Verify Destinations**, **Retry MHL Export** — targets it.
- The original **source MHL** is preserved as provenance under `Receipts/… - Source.mhl`, so the destination root holds exactly one verifiable MHL.
- A **`<delivered folder>_provenance_<stamp>.json`** record is written to `Receipts/` for every copy: the settings used (naming, sort categories, folder mode) plus the per-file source→destination mapping (identity for a plain copy).
- If a network destination drops and reconnects mid-pipeline, a finished sort is **not** run again; one that was cut off is finished, then the unfinished artifacts are retried.

> Sorted-copy MHL handling shipped in the 2.5.3 stable release. Plain (unsorted) copies are unchanged: the single copy-time MHL at the destination root is the one you verify against.

## Copy Modes (Card / Folder)

Copy modes let operators switch between camera-card and folder-copy configurations with one click. Each mode maintains its own independent settings profile — changes to Card settings never affect Folder settings and vice versa.

> **Naming note:** the Card / Folder control is the copy **mode**. **Preset** refers only to the saved settings bundles described in [Presets](#presets) below.

### Mode picker

A segmented control in the bottom bar shows the active mode: **Card** or **Folder** (orange tint). Switching modes saves the current settings to the outgoing profile and loads the incoming profile. While a run is open the picker is hidden and a locked *Card mode* or *Folder mode* label shows at the top right of the window, until End Session (from 3.1.0).

**Switching to Folder with an enforced naming preset loaded** (2.8.4 build 25) also lets go of the
card setup the preset created, because Folder mode is not enforced: the preset's destinations are
removed — a proxies-only destination included — and a preset drive that mounts later no longer
adds itself; destinations you added yourself stay with **Create proxies** and **Archive to P5**
cleared; Inline verification becomes Quick (Full and None are left alone) and proxy generation
turns off. Switching back to Card restores the preset's settings but does not re-stage its
destinations — load the preset again for those.

A destination's **Create proxies** box is greyed out while proxy generation is off for the active
mode, and a destination added in that mode arrives unticked.

### Mode defaults

| Setting | Card | Folder |
|---------|------|--------|
| Subfolder naming | `{alias}_{date}` | `{alias}` |
| Preserve original folder names | On | On |
| Skip hidden files | Off (build 60; was On) | Off (build 60; was On) |
| System exclusions | Off (fresh profiles, v2.5.0 b2) | On |
| Receipts, manifest and proxy exclusions | Off | Off — all eight rows offered and unticked (2.7.6) |
| Camera card exclusions | Optional, default off | Optional, default off |
| Exclusion groups | Receipts & Manifests, Proxies, System, Camera Card, Custom | Receipts & Manifests, Proxies, System, Camera Card, Custom |
| Destination sort | On | Off |
| Verification level | Inline | Quick |
| Auto-advance | On | Off |
| Contact sheet | On | Off |
| EXIF CSV | Off | Off |
| Auto-eject | Off | Off |

### Per-mode settings

Each mode stores its own complete settings profile including: naming template, subfolder prefix, file prefix, preserve original names, verification level, post-copy re-verify, hidden-file handling, exclusion pattern checkboxes, auto-advance, auto-eject, contact sheet (on/off, style, open after creation, hide placeholders, split limit), EXIF CSV, HTML directory tree (on/off, mode), and destination sort (on/off, categories, folder mode). HTML tree modes are **Project summary index** (native, no `tree` required), **One HTML per top-level folder**, and **Entire project** (recursive modes require `tree`).

Configure each mode independently:
- **Settings > Card Copy** — card-specific settings plus the grouped Exclusions editor and Hidden Files toggle
- **Settings > Folder Copy** — folder-specific settings plus the grouped Exclusions editor and Hidden Files toggle
- **Settings > Post-Copy** — all artifact settings (contact sheet, EXIF CSV, HTML tree, destination sort) per mode via the Card/Folder picker at the top
- **Settings > Self-Test** — try a copy with sample files to check either mode's settings (see Self-Test below)

Shared settings (not per-mode): operator name, external codecs, notifications, appearance, destination sets, receipt export.

### External session evidence

When **Settings > Post-Copy > Mirror complete session evidence to folder** is enabled, CopyTrust freezes that
choice and folder when the session's first copy starts. Later preset or settings changes do not redirect or disable
the active session's evidence.

The selected folder receives `Receipts/YEAR-MM-DD/Session_<ID>/`. Before file copying begins, CopyTrust writes an
immutable JSON/CSV session plan and `CopyMap_Initial.json/.csv`. The plan records every configured source and
destination, destination role, P5 selection, verification mode, app build and the pending initial state. During the
run, `CopyMap_Latest` and timestamped progress maps are updated, and completed copies mirror their logs, receipts,
manifests, provenance, MHLs and generated artifacts. P5 request and confirmed-completion evidence are mirrored when
their state changes. **End Session** adds `CopyMap_Final` and the aggregate summary; it is no longer the first or only
external write.

If another source card joins the active run, CopyTrust does not rewrite the original setup. It immediately appends
a `sourceAdded` record to `CopyTrust_Session_Events_<ID>.jsonl/.csv`, refreshes the external session log, and writes
a `CopyMap_SourceAdded_*` snapshot showing that card as pending against the session's destinations. Later additions
append more rows/events to the same journal. Progress and final maps then update those pending cells with the copy
outcome.

Logs can be exported at any time, before a copy too: with cards staged, the export is the current
session's log. After End Session, with nothing staged, it is the session just closed.

**Tools ▸ Receipts and Logs** provides **Export Logs…** for an exact session-log copy and **Export Sanitized Logs…** for a new copy
with paths, quoted values and identity-bearing fields removed: paths whole, including names with spaces, the
project number, generated report names, clip names in preview lines and the header's host and source lines. The card, destination and volume names of the session, and this Mac's names, are removed wherever they appear. Card logs,
which are named after their delivered folder, are exported as `card_log_<time>.log`. Sanitized logs preserve timestamps,
stages, states, counts and chronology. Always review a sanitized export before sharing it; the originals remain untouched.

### Per-queue-item snapshots

When a batch is queued, the full active profile and non-secret P5 target choices
are captured as snapshots. Each queued item runs with exactly the settings
chosen at staging time. P5 passwords remain only in Keychain and are resolved
for the captured server identity when post-copy work begins. You can queue a
Card batch with inline verification, switch to Folder mode, queue a Folder
batch with quick verification, and each runs independently. Already-queued
items and their background artifacts are not affected by later settings
changes.

### Persistence

Both profiles are saved to disk and survive app restarts. On first launch after upgrading, existing settings are migrated into the Card profile. The Folder profile starts with factory defaults.

---

## Presets

A **preset** saves your Card **and** Folder settings under one name, so a whole
configuration can be restored in a single action. Where the mode picker chooses *which*
profile is active, a preset sets *what is in both of them*.

Presets are for the case where someone sets the app up once — for a camera, a show, or a
house standard — and operators load it and start work.

### The Preset menu

The **Preset** menu sits next to the Card / Folder picker in the bottom action bar.

| Action | What it does |
|---|---|
| Build a Preset… | Steps through an ordinary preset, with no naming convention enforced: name and starting mode, how a copy is checked, reports made afterwards, proxies, what is left out, how delivered folders are named, who is told, and (optionally) the destinations staged now. Starts from the factory defaults, or from this Mac's current settings if you switch that on. Card and Folder settings are set separately. The last step reads it back, and Save Preset saves and loads it |
| Build an Enforced Naming Preset… | Opens the wizard: the naming convention, what each destination is for, the P5 server, and this Mac's current copy settings |
| Edit "…"… | Reopens the wizard on the loaded preset and saves over it rather than leaving a second copy. Your own presets only |
| Destination Sets | The saved destination sets, kept in this menu rather than in the toolbar |
| Stage This Preset's Destinations Again | Re-stages the destinations the loaded preset carries. Since 2.8 a volume that mounts after launch is picked up on its own, so this is for asking rather than for rescue |
| Import a Preset… | Reads a `.json` exported from another Mac into your own presets, with a new identity, so two Macs cannot overwrite each other |
| Check a Preset File… | Reads any preset `.json` without loading or importing it, and lists what it sets, every setting it leaves to CopyTrust (with the value CopyTrust then uses, and what a new preset would have), keys this version does not read, the naming convention's problems and warnings, and whether the file would load at all. **Save Report…** writes it as Markdown. Offered under a managed policy too, because it changes nothing. See *Checking a preset against this version* below |
| Export "…"… | Writes the loaded preset out as a file |
| Save Report… | The naming decisions in RTF, CSV or Markdown — or all three plus the preset `.json`, into one folder |
| Save Current Settings as Preset… | Captures the current Card and Folder settings under a new name |
| Load / Reload | Replaces both mode profiles and the shared settings with the preset's, and stages its destinations |
| Update … from Current Settings | Re-captures the loaded preset in place, keeping its name and identity |
| Unload "…"… | Lets go of the loaded preset: its name, naming rules and destination check stop applying and nothing reloads it at launch. Choose **Keep** to leave verification, exclusions, proxies and notifications as they are, or **Reset to Defaults** to start a different preset from a clean start. The preset file is not deleted. Not shown under a managed (enforced or seeded) policy |
| Rename… / Delete | Your own presets only |
| Duplicate as My Preset… | Makes your own editable copy of a shared preset |

The menu label shows the loaded preset's name. A **dot (•)** after the name means settings
have changed since it was loaded — choose *Update…* to keep those changes, or *Load* again
to discard them.

**A folder dropped while a naming convention is loaded.** In Card mode an enforcing preset asks every new source for a project, unit and roll. If what you dropped is a plain folder rather than a camera card, the naming sheet says so and offers **Switch to Folder Mode**, which keeps the source and copies it as it is. Pressing Escape or Cancel on the sheet takes the source out again; the session log records which of the two happened (`namingAtAdd decision=…`).

**Starting a different preset.** Moving a preset's file out of the presets folder does not stop it applying: its naming rules, destination check and name are held in settings, not read from the file. Use **Preset ▸ Unload "…"** instead. For an ordinary preset use **Preset ▸ Build a Preset…**: unload the old preset first (Reset to Defaults if you want a clean start), then step through the builder, which starts from the factory defaults. The wizard under *Build an Enforced Naming Preset…* is for a naming convention.

**Under an enforced preset the menu is shorter, and the button carries a lock.** Where a facility
has locked a preset in, Build, Edit, Import, Save, Update, Load, Rename, Delete and Duplicate are
all absent: the preset in force is not the operator's to change. **Export**, **Save Report…** and
**Stage This Preset's Destinations Again** stay — reading out what is in force, and re-staging the
destinations it already names, change nothing about *which* preset is in force.

**A preset can reload itself at launch, without a profile** (2.9.0). The wizard's last step has
two options, off unless ticked: **Always reload this preset when the app launches** puts the whole
preset back — settings and destinations — each time the app starts; **Always open in Card (or
Folder) mode** puts only the mode back, for an operator who switched to Folder mode and quit. Both
apply only while that preset is the loaded one, and only once per launch, so nothing is reverted
under an operator's hands. They are choices in the preset, so a house preset can hold them and a
personal one need not. For a lock that also stops the preset being changed, use the MDM profile.

**Destinations are staged on every launch.** A preset's settings are written into preferences when
it is applied, so they are already in force when the app opens. Its destinations are session state
and are staged fresh each time the app starts.

**A volume that arrives late stages itself** (2.8). CopyTrust waits about fifteen seconds for a
mount it has requested, and SMB Connect is not cancelled when that elapses, so a first mount at
login can land afterwards. That destination used to sit unstaged until somebody found *Stage This
Preset's Destinations Again* — an operator who did not know to look had one fewer copy than they
believed. It is picked up on its own now. The menu item remains for the times you want to ask.

### What a preset contains

Everything that describes *how* a copy is made:

- **Per mode, for both Card and Folder** — naming template, subfolder and file prefix,
  preserve original names, verification level, post-copy re-verify, auto-advance,
  auto-eject, hidden files and exclusion patterns, contact sheet (on/off, style, open after
  creation, hide placeholders, split limit), EXIF CSV, HTML tree (on/off, mode), proxies
  (on/off, codec, frame scale, Final Cut proxy folder), destination sort (on/off,
  categories, folder mode).
- **Shared** — confirm before copy, external codecs on/off, ExifTool metadata, the ffmpeg /
  REDline / BRAW extension lists, receipt export, and the four notification settings.
- **The naming convention**, where the preset enforces one — and, since 2.7.5, **the
  destinations** it expects, written portably as a volume name and a path. Since 2.7.8.1 that
  includes **what each destination is for**: which one is the P5 archive source, which make
  proxies, which receives proxies only.
- **The P5 server**, since 2.7.8.1 — address, port, API version, user, archive index, client and
  plan. Not the password; see below.

### What a preset deliberately does not contain

| Not included | Why |
|---|---|
| External tool paths | ffmpeg, REDline, BRAW Decode, ExifTool and tree live in different places on each Mac and are detected locally. The *extensions* that route to each tool do travel. |
| The P5 password | The one part of the P5 setup that cannot travel. It stays in each operator's own Keychain, entered once in Settings ▸ P5 Archive and filed under the server and user the preset fills in — which is exactly what makes their saved password the one that gets used. A preset is a file people copy around; a password in it would be a password in a shared folder. |
| Whether a job archives to P5 | *Archive verified copies to P5* and the deferred request stay per-job decisions. A preset that quietly started submitting archive jobs on load would be a surprise with a cost at the other end. |
| Operator name | It is stamped on receipts as who performed the copy. A shared preset must never put someone else's name on your receipts. |
| Appearance mode | A personal preference, not a copy setting. |
| Drop Verify settings | A separate part of the app. |
| Minimum and preferred verified copies, P5 plan deletes source | Set on each Mac; not part of the preset format. |

### Checking a preset against this version

A preset saved before a setting existed does not mention it, and an absent setting is read the way it
was before the setting existed, which is not always what a new preset gets. **Preset ▸ Check a Preset
File…** reads any preset `.json` without loading or importing it and shows, in order: whether it
would load, the naming convention's problems and warnings, every setting it leaves out (with what
CopyTrust uses instead and what a new preset would have), keys this version does not read, and what it
does set. **Save Report…** writes the same as Markdown, named with the preset and the date and time
of the check, so checking the same preset again does not replace the last report.

The first line answers whether it loads: **Yes**, **Yes, but the naming convention would not take
effect** (see Problems), or **No** (see Would not load). Keys from an older CopyTrust that this version
still reads are listed under **Older keys this preset uses**, each with what CopyTrust does with it. A
storage shape that names a volume is the common one: CopyTrust keeps that volume exactly as written,
and uses it only to know which volumes to wait for at launch when the preset names no destinations.

It is meant for the administrator's own Mac. A managed workstation cannot edit a preset; check the
file here, change it (Import, load, Edit, Export, or edit the JSON by hand), check the exported
file again, and redeploy it.

### Shared presets

Presets appear in two groups:

- **Shared** — set up for everyone on this Mac, in
  `/Users/Shared/CopyTrust/Presets`. CopyTrust only ever *reads* this folder. These cannot
  be renamed, edited or deleted from the app; use **Duplicate as My Preset…** to make your
  own copy.
- **My Presets** — your own, saved in
  `~/Library/Application Support/CopyTrust/Presets`.

Because the app never writes to the shared folder, re-deploying house presets cannot
overwrite your own, and two operators on the same Mac cannot overwrite each other's.

### Deploying presets to a team

Presets are plain, readable JSON files. To put a preset on other machines, copy its `.json`
file into `/Users/Shared/CopyTrust/Presets` — by hand, from a script, or as part of an
imaging or MDM step. That folder exists on every Mac from the moment macOS is installed and
does not require the user to have launched CopyTrust first, so presets can be placed before
anyone's first run.

**CopyTrust watches that folder** (2.7.8.3). A preset added, replaced or removed while the app is
running is picked up within a second or two — no relaunch. That is what makes it practical to
iterate on a convention while people are working: replace the `.json` and the new one is in force.

If a preset file cannot be read, the Preset menu says so and names the file; every other
preset still loads.

**A facility can go further and lock one in.** A configuration profile can pin *which* preset must
be in force, by name, so an operator cannot switch conventions mid-shoot. The preset's *content*
stays a `.json` in the shared folder and can be redeployed as often as testing needs — the profile
pins a name and nothing else, so it is written once. Setup, the keys and a ready-made profile are in
`CopyTrust_ManagedPresetDeployment.md`.

## Enforced Naming (Preset-Activated)

**Off unless a preset turns it on.** With no enforcing preset loaded, nothing in this
section applies and the app behaves exactly as the rest of this guide describes.

A preset can carry a **naming convention**: from the moment it is loaded, CopyTrust will not
copy a card until that card has a **project**, a **unit** (ACAM, BCAM, SOUND, DRONE…) and a
**roll**, and it names the delivered folder from them. A convention can go further and decide
*where* the copy goes, derived from the project rather than picked.

The two gates are separate. A facility can enforce names without enforcing destinations.

**Card ingest only.** A Folder copy has no card, no unit and no roll, so it is never asked
for them.

### The order you work in

| Step | Scope | Notes |
|---|---|---|
| 1. Add card sources | — | One or several |
| 2. Choose the project | Per card, carried | Pick it once and cards staged afterwards arrive with it filled in and marked *carried from this session*. Change any card without changing the rest |
| 3. Choose the unit | Per card | From the preset's list; pre-filled where a card rule matches |
| 4. Confirm the roll | Per project + unit | Proposed automatically; an override is recorded |
| 5. Confirm the destination | Per destination | Derived and locked when destination enforcement is on |
| 6. Start | — | Blocked only while a *required* field is unanswered |

Step 3 is usually a confirmation rather than a choice. A recognised DJI card arrives already
showing `DRONE` with renaming marked, so you only intervene on cards no rule anticipated.

A carried value is worth disagreeing with rather than clicking past. Under destination
enforcement the project decides which folder the footage lands in and which sequence the roll
is drawn from, so a card that belongs to a different job has to be corrected on its own row.
Only a value a person picked ever becomes the session's answer, so one card's inherited mistake
cannot spread. The location carries the same way; the unit and the roll never do, because they
are what tells one card from the next.

### Where the roll number comes from

The roll is proposed, and the proposal is a proposal — change it and the change is recorded
on the session as an override rather than silently accepted.

It continues from the highest of: other cards staged in this session, the last roll used for
that **project and unit** (so day two of a shoot does not restart at 1 and collide with day
one), and any folders already present at the destination. **A gap is never filled** — with
roll 2 and roll 4 present, the proposal is 5, not 3.

Rolls run per project *and* unit: two ACAM cards are roll 1 and roll 2, while an ACAM and a
BCAM are both roll 1.

### Nothing stops a card

Every gate has a way through. **Enforcement is never the reason a card is not copied** — a
gate with no exit at 2am, with a card about to be wiped, would cause the loss it exists to
prevent.

| Situation | What happens |
|---|---|
| Nobody knows the project | **Unknown** is a listed choice, written into the name as `UnknownProject` |
| The unit is not in the preset's list | Accepted as an ad-hoc unit, marked and reported |
| The roll is not known | `UnknownRoll`, rather than a blank where a number should be |
| The project folder is missing and may not be created | The card goes to a dated ingest folder on that destination, reported, and re-filable later because the folder *name* is already correct |
| An expected volume is not mounted | You are told at launch, by name — with Try Again, Open SMB Connect, and Off Site (which asks you for a drive that *is* connected) |

**Off site, with the project's folders made on your drive.** If the preset has *Let operators create
a project folder on an off-site drive* turned on (the wizard's last step; off by default, and
separate from the setting that guards your own storage), then after you take **Off Site** and choose
a drive, picking a project from the list CopyTrust last scanned lets it make that project's folders
on the drive: your storage's layout, with the landing folder inside. The pre-copy review lists every
folder before anything is written and says when the project list was scanned. Only the drive you
chose is written to, and a project that is not in the list, a preset with the option off, or any
other drive goes to the dated ingest folder as before. The list is scanned when CopyTrust
is open with your preset loaded and its storage mounted, so open it once that way, with the network up, before you leave. Your
facility's list is kept for the session; scanning only your drive does not replace it. A drive
ingested later is checked against the manifest and the provenance record the first copy left on it,
as the files are read (Inline or Full verification); the result is reported as **Drive** and is
separate from how the footage arrived. A second
preset option, *Proxies on an off-site drive*, sets whether the drive's Create proxies box starts
ticked: not by default, because proxies are made at the facility from the verified copy. The full
running order, including how off-site mode starts and bringing the drive in, is
`CopyTrust_OffSite_Workflow.md`, and Help ▸
Off Site Capture carries the same steps.

Unknown is written as a **word, not a blank**, on purpose: a blank cannot be searched for
later, and a card nobody could identify is then findable only by someone remembering it
exists.

### Required, suggested, or off

Each field is set in the preset to one of three levels.

| Level | Behaviour |
|---|---|
| **Required** | Blocks Start until answered |
| **Suggested** | Shown on the source row, never blocks |
| **Off** | Not asked for |

**Only make something Required where a truthful answer is always available.** An operator
with a card, no information and a blocked Start will type `ASDF` and move on — and wrong data
wearing the authority of a required field is harder to find and correct later than the blank
it replaced. Project, unit and roll are Required by default because each has a truthful way
through; file renaming is Suggested, because whether a particular card needs it is a
judgement you are better placed to make than a preset written weeks ago.

### Destinations, when the convention decides them

**Naming and placement are separate switches.** A convention can name the delivered folder
without deciding where it goes, and that is how one behaves until told otherwise: the card lands
in the destination you staged, carrying its enforced name and nothing more. **Put the card inside
its project folder** is in step 4 of the preset wizard, beside the paths it governs. If a card
arrives at the top of a drive with exactly the right name, that switch is off.

The Destinations panel says which you have: a **blue** *the project list is read from these
destinations* note means naming only; an **orange** *delivery folder set by the naming preset*
note means placement as well.

With placement on, **what is decided is the folder within a destination, not which volumes take
part.** You still add each destination — fan-out to a second drive is your decision, not the
preset's — and each row shows the resolved absolute path, with the project folder found inside
the volume you picked. *Check delivery folder…* on any row reads the full path back before the
copy starts.

**Which root holds the project is asked of the disk.** Where a convention has more than one root
— a root per year, say — every root that exists on a destination is searched, and whichever one
already holds that project is used. Only when none of them holds it does the **year in the
project number, not today's date**, choose where it is created: `2026-003` belongs in `2026/`
whether it is ingested in March or the following January. Two roots holding folders for the same
project is reported rather than chosen between.

**Creating a folder is never silent.** A missing year folder and a missing project folder are
both listed in the pre-copy confirmation before anything is created, and written to the
session log afterwards. Creating directories on a client's archive volume is not something
anyone should discover later.

With more than one destination, **each resolves independently** — including the case where
one holds the project and another does not.

**A proxies-only destination is filed the same way.** It resolves its own project folder on its
own volume — under the convention's *proxy* path, not its footage one — and it is scanned for the
project list alongside the copy destinations, so the picker tells you whether that volume holds the
job before you copy rather than after.

**Check delivery folder…** on any destination row lists every staged card against every
destination: the card, where its proxies are made, and where they are delivered, with the volume in
bold. Destination rows carry an icon coloured by the kind of storage — network, SAN, removable, or
this Mac's own disk.

#### When two destinations disagree about the project's name

A project folder is matched by its **number**. The rest of the name is a label, so
`2026-014`, `2026-014 Northern Lights` and `2026-014_OLD_DO_NOT_USE` all match `2026-014`.

That is deliberate — folder names are not stable enough to match on — but it means an archive
NAS and a working drive can hold the same job under different names. When that happens:

- The pre-copy review **always** appears before the copy — even with the routine review switched
  off, and even though nothing is being created or redirected — and its delivery section names both
  folders. (Before 2.8.7 this was a separate alert after the review.)
- **CopyTrust does not choose.** It cannot know which name is the current one. You confirm, or
  cancel and fix the folders.
- The divergence and your answer go into the session log.

Case-only differences count too: `2026-014 northern lights` and `2026-014 Northern Lights` are
reported like any other pair.

To check before you get there, use **Check delivery folder…** on any destination row. It lists
where every staged card will land on every destination and flags any project with more than one
name. It reads the destinations, so on a network volume it takes a moment — which is why it is a
button rather than something that happens when the pointer passes over.

### Seeing the whole list

**Show project list…** on the destinations panel opens what CopyTrust actually found: one row
per project, one column per destination, each cell showing the folder name found there or a
dash. A job on two of three destinations is visible at a glance, and one filed under two
different names shows as two different cells on the same row.

It also states which destinations were read and when, whether you are looking at a last-known
list, what was skipped as a template and where, and anything that could not be read.

That last part matters because a project missing from the picker has three quite different
causes — it is not on the storage, it is on a destination that could not be read, or it was
skipped as a template — and only this view tells them apart.

### Building a convention, and agreeing it

**Preset ▸ Build an Enforced Naming Preset…** walks through every decision.

Set the Mac up the way you work **first**. The wizard captures your current copy settings
alongside the naming decisions, so one preset carries house naming and house options together
and an operator loads one thing.

**You point at folders rather than describing them.** *Choose a Project Folder…* and pick a
project the facility already has. CopyTrust then offers what that one folder could stand for,
with how many projects each reading would list:

```
Projects/2026 — 12 projects
Projects — 47 projects across 2024, 2025, 2026
```

Choose the one that matches **how they file**, not what is on the drive today: a root inside a
year folder lists that year alone and stops finding anything when the year turns over.

*Choose the Footage Folder…* and *Choose the Proxy Folder…* work the same way — point at where
they went inside that project, and the path is written for you with the project's own number
turned back into `{project}`, so the answer describes every future job rather than one. Pointing
straight at the folder CopyTrust would itself create is understood: it takes the folder above and
keeps your name for it.

Typing still works, and is the only option for storage with no projects on it yet.

**No volume is named.** A convention describes how a drive is laid out; which drive it applies
to is the destination staged for the copy. One convention therefore covers a facility whose
volumes are named differently on every Mac.

**Locations are optional.** A convention can ask where a card was shot and use `{location}` as a
folder level. It is off unless a facility turns it on, it never blocks, the list is a starting
point that operators can type past, and whatever they type is offered again on that Mac next
time. A card with no location loses that folder level entirely — never a gap, and never a folder
called `UNKNOWN`, which is right for a project or a roll but not for this.

**A preset says what each destination is *for*, not only where it is.** The wizard's *What each
destination is for* step lists every destination staged right now, by volume and path, with two
choices each:

| Choice | What it means |
|---|---|
| **Archive to P5** | This destination is the source for the P5 archive job. At most one can be — turning it on for one turns it off for the others, because that is the rule the copy itself follows. |
| **Create proxies** | Proxy media is generated on this destination when proxy generation is on in Post-Copy settings. |

A proxies-only destination — one added with *Send proxies to another destination…* — is listed
separately and takes neither: it receives proxies and never originals.

This matters because **Create proxies is on by default for every destination you add**. A facility
that archives from one drive and makes proxies on another has to say so, and this is where. Setting
it here writes the *preset*; the destinations in front of you keep their own settings until the
preset is loaded. Loading it says which drive archives and which makes proxies before staging
anything.

**A preset can carry the P5 server.** The *P5 archive server* step captures what is set in
Settings ▸ P5 Archive on this Mac — address, port, API version, user, archive index, client and
plan — so every operator on the job talks to the same server, client and plan without typing seven
fields each.

**The password is never in a preset**, and there is no field in the file that could hold one. It
stays in each operator's own Keychain, entered once in Settings ▸ P5 Archive. The Keychain entry is
filed under the server, port and user — the fields the preset fills in — which is what makes their
saved password the one used. Loading a preset on a new Mac leaves exactly one thing to do.

*Archive verified copies to P5* and the deferred request are deliberately **not** carried. Whether
a particular job talks to P5 is the operator's decision on the night, and a preset that quietly
started submitting archive jobs on load would be a surprise with a cost at the other end.

**A facility can lock a preset in.** Where one has been, the Preset button carries a lock and the
menu names the enforced preset — and says whether that came from your organisation or from a local
test. Loading, editing, importing and saving are unavailable; **Export** and **Save Report…** stay,
because reading out what is in force is not what the lock is protecting against.

An enforced preset is applied at **every launch** (2.9.0 — before, only when it differed from the
loaded one) and again whenever it is redeployed, so a changed convention reaches you without a
relaunch. It fixes *which preset is in force*, not every control: a setting you change still shows
the modified dot and is put back at the next launch. Setting this
up is in [CopyTrust_ManagedPresetDeployment.md](CopyTrust_ManagedPresetDeployment.md).

**Preset ▸ (any preset) ▸ Save Report…** writes those decisions out in prose:

| Format | For |
|---|---|
| **RTF** | The copy that gets signed and filed |
| **CSV** | Comparing one facility's convention with another |
| **Markdown** | Committing beside the preset, so a change shows in a diff |
| **All three, and the preset (.json)** | Handing the whole job over — pick a folder and get all four |

The fourth option writes the three documents *and the preset itself* into one folder. The `.json`
is the file CopyTrust would save, so it can be imported on the next Mac rather than only described
— and it carries no password, which stays in each operator's Keychain.

A convention only works if the decisions are **known, understood and agreed**, and a preset
file is none of those to anyone who does not read JSON. The report states the fixed behaviour
too — a copy is never prevented, a name is only added to, the year comes from the project
number, nothing is created silently — because anyone bound by the convention is equally bound
by those.

**The report covers the whole preset, not the naming half.** As well as the naming decisions it
lists:

- **Every destination the preset carries**, as a volume and a path, with what each is for — which
  makes proxies, which is the P5 archive source, which receives proxies only.
- **The P5 archive server**: address, port, API version, user, archive index, client and plan —
  and, in the same section, the statement that the password is not carried and never will be.
- **Every copy setting the preset applies on load**, for both Card and Folder mode: verification
  level, re-verify, folder template and file prefix, contact sheet, EXIF CSV, HTML tree, proxies
  and codec, destination sort, hidden files and the exclusions in force — plus the shared ones,
  external codecs, ExifTool, receipt export and the notifications.

Those are the parts nobody can recover by looking at a delivered folder six months later, which
is what makes them worth signing for. All three formats carry all of it.

### What gets recorded

The **session log**, saved with the session receipts, records the convention in force and one
line per card:

```
copy mode=Card verify=full … enforced=naming+destination template="{project}_{unit}_roll{roll}"
  landing="Camera/{unit}" unknownPath="_Unknown Project" fallbackPath="_Ingest/{date}"
performCopy assignment source=CARD_A01 project=2026-014 unit=ACAM roll=3
  rollProposed=yes rollSource=memory filePrefix=inherit
```

`rollProposed` and `rollSource` answer *"why is this roll 7?"* months later, where the number
alone would only restate the question.

**Receipts and manifests do not yet carry the assignment as structured fields.** The session
log is where to look for now.

### A name is only ever added to

A delivered folder keeps exactly the characters its source had. Enforcement **appends**
project, unit and roll; it never introduces, collapses or trims a separator inside a value. A
card named `A--CAM` is delivered as `A--CAM`.

That is what keeps a delivered folder name traceable back to the card it came from: a name
the app had quietly tidied could no longer be matched against a camera report, a sound report,
or your own notes.

## Preserve Original Folder Names

When **Preserve Original Folder Names** is enabled (default in both Card and Folder presets), the destination subfolder keeps the exact name, case, and spacing from the source volume's mount-point name.

### What changes

| Setting | Destination subfolder for source `2026-001 My Project` |
|---------|--------------------------------------------------------|
| Preserve off | `2026_001_My_Project` (sanitized, underscored) |
| Preserve on (default) | `2026-001 My Project` (original name kept) |

Preserve mode reads the raw volume name directly — dashes, spaces, dots, mixed case, and Unicode are all kept exactly as the source provides them. The source alias shown in the UI also matches the raw volume name.

### What is still sanitized

Only characters that are illegal on macOS/APFS are removed: `/`, `:`, and null bytes. Everything else — spaces, mixed case, Unicode, dashes, dots — is preserved.

**The subfolder prefix follows the same rule.** While preserving, a prefix of `2.1.8_b6` is
delivered as `2.1.8_b6`; with Preserve off it is underscored to `2_1_8_b6`, matching the name
beside it. Until 2.7.4 Build 30 the prefix was always underscored, even while preserving — one
folder name assembled under two rules, with the stricter one applied to the part you typed.

### The two things a dot may not do, in either mode

Neither is about tidiness — both change whether the delivered folder can be found:

- A **leading** dot is removed. A folder whose name starts with `.` is invisible in Finder, and
  a card delivered somewhere nobody can see is worse than one named awkwardly.
- A **trailing** dot or space is removed. SMB and Windows drop them silently, so the folder that
  arrives is not the one that was written — and a later verify looks for a path that is not
  there.

Dots anywhere else in the name are left exactly as they are.

### What is not affected

MHL filenames, receipt filenames, and manifest filenames always use the safe sanitized form. Only the destination subfolder name honours this setting.

## Name Length Guard

CopyTrust checks subfolder name length before copy begins.

### APFS limit

APFS allows a maximum of 255 bytes per path component. With ASCII characters this means 255 characters; with multi-byte Unicode (emoji, CJK) the byte count may be higher than the character count.

### What happens

- If the rendered subfolder name exceeds 255 bytes, it is truncated at a clean character boundary (no split multi-byte characters).
- The subfolder naming preview in the main window shows an orange warning icon when truncation would occur.
- The total path length (destination root + subfolder + longest relative file path) is also checked against 1024 bytes.

### When to expect this

Name length issues are more likely with the Folder preset and Preserve Original Folder Names enabled, since sanitized names are typically shorter than original names.

## Dark Mode

CopyTrust defaults to dark appearance. The pre-copy review follows the same setting.

### Settings

Open `Settings > Appearance` to choose:

| Mode | Behaviour |
|------|-----------|
| **Always Dark** (default) | Dark appearance regardless of macOS setting |
| **Follow System** | Follows the macOS Light/Dark appearance setting |

## Menu Bar Progress

CopyTrust shows copy progress in the macOS menu bar.

During the post-copy verification phase the blue copy bar is replaced by an **orange verification bar** with its own percentage, averaged across destinations and matching the activity log's `verify NN%` lines, under a "Copy complete — verifying" label. The live activity log carries a copy-phase heartbeat — a line every ~5 seconds with percent, file-copy count, bytes copied, and current speed.

The expanded activity log pane is **resizable**: drag the handle at its bottom edge to grow it toward filling the window, and the chosen height is remembered across launches. Each copy logs a one-line mode summary at the start, including `proxy=off` or the selected codec/scale/Final Cut folder (`copy mode=Card verify=inline artifacts=[…] proxy=hevc-25%-fcpFolder=on sort=on contactSheetSplit=500 exclusionsEnabled=3 destinations=2`), so a saved log shows exactly how the session was configured.

### Menu bar icon

A `doc.on.doc` icon appears in the menu bar. During an active copy the icon fills in (`doc.on.doc.fill`).

### Popover content (during copy)

| Field | Example |
|-------|---------|
| Source name | `A001 · Source 1 of 2` |
| Destination count | `2 destinations · Copying` |
| Progress bar | Visual bar with percentage, for the source copying now |
| File copies | `142 / 380 file copies` |
| Bytes | `48.2 GB / 128.7 GB` |
| All sources | Second bar with percentage — only when the run has more than one source |
| Show CopyTrust | Button to bring the main window forward |

The counts are **file copies**, not files: every file is written once per destination, so a
47-file card going to two destinations is 94 copies. Both halves of the ratio — and the byte
totals beside them — count the same thing, and they match the activity log's
`75/94 file copies written`.

Once checking has begun, copied and verified are counted apart: `3 / 3 copied · 1 / 3 verified`.
With inline verification each file is read back from each destination after it is written. For a
large file that takes minutes, so when every copy is written and only checking is left, the headline
turns orange and reads **Verifying**. The bar then shows the check, and the time left is
the check's. The headline rounds down and does not show 100% until every copy is checked (3.0.12
build 104; before, it rounded up and could sit at 100% for the whole check).

Every number in the panel covers **the whole run**, every card and every destination
(3.0.14). One bar shows both steps (build 110): how much is written, in light blue, and over it
how much is read back and checked, in green, labelled `Copied 92% · Verified 78%`. The written fill
runs ahead and the checked fill follows it. Both move left to right once, across all the cards,
and do not start again when a new card begins. A card counts by its
size, so a large card moves them further than a small one. The big number counts copying and
checking as half the job each (build 112): `Copied 35% · Verified 0%` reads 17%. It rises from
the first byte, and 100% means every card is written and checked. (Build 111 showed the Verified
figure alone, which sat at 0% while a large first clip was written.) It is green (3.0.13 build 108),
the colour of neither stage, and it stays below 100% while a card is still waiting. With
verification after the copy, the green fill catches up once each card's blue share is written;
with verification off there is only a blue fill and the number is the Copied figure.

Before 3.0.14 the big number and both bars were the current card's and went back to 0 with each
card. On cards holding a few large clips that looked like a count for each file.

Proxies are made after each card is copied, and several cards can be encoding at once. While
copying, a second bar, **Proxies** in purple, covers the whole run: every source's clips are counted
before the first copy starts, once for each destination that makes proxies. It reads `3 of 6 · 11% of 3.81 GB`:
3 of 6 proxies made, and 11% of the clips' total size done. The bar follows the size, so one long clip
counts for more than several short ones. The size is of the clips being read, not of the proxies. It never steps back, and it stops at 99% until the last proxy is made and checked.
A source that fails, is stopped or is to have no proxies leaves the total. One added during the run
makes the total larger, and the bar waits until the work catches up. If you skipped measuring a
source, its clips cannot be counted ahead, and the label says `1 card not counted yet`. (3.1.5; before,
a source joined the total when its copy finished, and the bar dropped back.)
Ending the session without waiting, **Stop Background Work** and quitting CopyTrust all end the
encode in progress and remove its unfinished file (3.1.5; before, `ffmpeg` could carry on in the
background). Proxies already made are kept.

Once the copy is over, proxies still being made show as one line above the card tiles:
**Making proxies**, the files, a small bar, the percent and the time left. When every proxy is
made it turns green and reads **Proxies made**. The menu bar shows the same total. Each card tile's
details have the per-artifact rows (3.0.12 build 106).

### After the copy, while background work continues

Copying finishes before proxies and other artifacts do. Rather than going straight to "No
active copies" — accurate, but it reads as *the whole job is done* — the popover shows:

- **No active copies**
- which cards are **ready to eject**, so they can be pulled without waiting
- what is still running, e.g. `Proxies 7 of 10 · A001 → RAID 01`, with a reminder to leave
  CopyTrust open until it finishes

### Idle state

Once the background work ends, the popover shows a green checkmark and "No active copies"
with a Show CopyTrust button.

### Use case

The menu bar progress lets operators monitor copies without keeping the main CopyTrust window visible. Minimize or hide the window and check the menu bar icon for status.

## Queue Manager — Staging During Active Copy

When a copy starts, the UI transforms from the source/destination setup panels into a compact **Copy Queue** manager. This provides a clear visual mode shift and makes it obvious that the app is in a running-copy state.

### A card added after the run's copies have finished

When every copy in the run has finished and only artifacts (proxies, a P5 archive) are still going, a card added
for the same drives joins the run and is started by auto-advance (3.0.2 build 66). Artifacts never hold the next
copy; before build 66 such a card was parked as a separate queued batch that nothing started. A card for
*different* drives is still queued as its own batch. While Files is closed, the copy progress panel takes only
the height it needs instead of reserving most of the window.

### Reusing a card reader in the same run

The completed source remains as a card tile after its copy. Read the badge first: a green thumbs-up
means its required trust work and minimum-copy policy passed; an orange triangle names, in the
tooltip and details, what still needs review. Use **Eject** in the tile's right-click menu or details,
or enable **Auto-eject completed source cards** for clean card sources. CopyTrust does not offer the
same unqualified eject while a source is active, and a failed eject leaves the source visible.

Once macOS reports that the card ejected, remove it, insert the next card in the freed reader, and
add it with the queue's **+ Add** button, the drop strip beneath the running row, or **Source** on the
card's Volumes tile. Enforced naming opens for the new card before it can start. For the same drives
it joins the current run and auto-advances even while the prior card's proxies, reports or P5 job are
still active. For different drives it is a separate queued batch.

The earlier card's tile, verdict, receipt and copy-map evidence stay in the session after
the physical card is removed. **Clear Done** clears completed queue rows from the display; it does
not decide whether a card is safe to eject.

### Queue Manager layout

The queue manager replaces the two side-by-side panels with a single full-width panel showing:
- A **running row** for the active copy — status icon, source name, arrow, destination names, preset badge, and live progress bar
- **Queued rows** for staged batches — each showing source, destinations, preset, and status
- **One chip per card** in the progress panel when the run has more than one card: done, copying with its own share, or waiting
- **Completed/failed rows** that remain until manually cleared or auto-pruned after 24 hours
- A **drop target strip** directly under the running card for dragging volumes from the Volumes pool

### Inline progress panel

The running row **opens its progress panel by default** (2.7.3). Click the summary line
to collapse or reopen it; the choice is remembered. The panel shows:

- The run's percentage at a glance, copying and checking as half each (the **Copied** percentage with verifying off), with the stage, `Copying & Verifying`, `Copying` or `Verifying`, and the file being worked on
- One speed and one time left, both for the run, and beside them bytes done of the run's total and the
  file-copy count
- The run's bar, written and checked on one track, and **Proxies** when proxies are on
- A **Cards** line when there is more than one card, closed by default (`2 of 3 done · Canon running`); open, a chip per card
- **One row per destination** only when there are two or more, each with its own progress, speed
  and verification state. With one destination the row repeated the bars, so it is left out
- **Files** — every file as it lands and again as it passes: a blue arrow for copied, a
  green check for verified, a red cross for failed, with a running
  `copied · verified · failed` count. The list fills at every verification level, not only
  inline. **Reveal Log** is on the same line

When the run is over the panel stays, bars full, until End Session (build 112): the stage reads
**Copied & Verified** (or **Finished with problems** in orange when a card stopped or failed), the
time reads `took 4m 12s`, and the proxy bar keeps filling while proxies are made. Before, the panel
disappeared the moment the last file was checked.

While the panel is open the running row is just its title; collapsed, it shows the run's speed,
file copies, `Copied · Verified` and a small green bar. **Cancel Copy** and an icon-only
**Progress** button are in the bottom action bar; the button opens the full progress sheet on
demand. The bottom bar shows the speed and the current file only while the panel is collapsed. The progress sheet does not auto-open when a copy starts — this panel is the
primary view, and the activity log stays closed unless you ask for it.

### Runs with more than one source

Sources are copied one after another, not simultaneously — "simultaneous" describes the
destinations, which are written in parallel. A run staged with two cards therefore has a
first card and a second card, and the queue row now shows both:

- The row title reads **`2 sources`** instead of naming only the card copying right now, and
  the status line adds **`Source 1 of 2`**.
- Below the row, **one line per source** gives that source's own bar and status —
  `Waiting`, `Copied 81% · Verified 78%` (the card copying now), `Verifying`, `Complete`, `Cancelled` or `Failed`.
  The active source's name is bold.
- The row's main progress bar covers the **whole run**, each source weighted by its scanned
  size. It no longer fills to 100% at the end of the first card and start again from zero.
- The **estimated time remaining** is still for the source copying now, and says so:
  `~4m 20s left on this source`. The clock restarts with each source.
- The **file copies** count in the status line is per file per destination — the same unit
  as the activity log.

A run with a single source looks exactly as it did: no extra lines, and the row title is the
card's name.

### How to stage the next batch

Three ways to add a new batch during an active copy:

1. **[+ Add] button** — click in the queue manager header. From 3.1.0 build 142 it takes you to the Start page, where you add the card in Sources the usual way; it joins the running copy. (Before build 142 it opened an Add to Queue sheet with its own source chips, destinations and Card/Folder preset.) A card for different drives or the other mode waits for End Session.

2. **Drop a volume** — drag a volume chip from the Volumes pool onto the dashed drop strip at the bottom of the queue manager. This creates a queued batch using that volume as the source and the current active destinations.

3. **Click a volume in the pool** — while the queue manager is active, clicking a volume in the Volumes pool adds it directly to the queue using the current destinations.

### What happens to staged batches

Staged batches appear as queued rows in the queue manager. When the current copy completes, auto-advance picks up the next queued session and starts it automatically (if auto-advance is enabled). This works for batches added via [+ Add] during both direct-start copies and queued runs.

### After cancelling with queued batches remaining

If you cancel the first copy and queued batches remain, **Start Queue** appears prominently in the bottom action bar. Click it to start the remaining queued sessions without restarting the cancelled copy. The action bar is streamlined in this state — Reveal buttons are hidden, and Review & Verify is the primary inspection action.

### Returning to setup mode

When all queued items finish and no copy is running, the UI transitions back to the original source/destination setup panels. If queued items remain visible (completed, waiting for manual start), the queue manager stays active.

### Auto-cleanup

Completed, cancelled, and failed queue items older than 24 hours are automatically removed on app launch. Use the "Clear Done" button in the queue manager header for immediate manual cleanup.

## Mixed Presets in Queue

Each queued session stores the active copy preset at the time it was created.

### Visual indicator

Queue rows show a coloured badge next to the session name:
- **Card** — blue badge
- **Folder** — green badge

### Behaviour

When a queued session starts, its stored preset is applied before the copy begins. This means different queue items can use different presets in the same queue run — for example, a Card-preset camera card ingest followed by a Folder-preset folder backup.

### How presets are stored

The preset is saved with the queued session item and persists across app restarts. Changing the active preset in the toolbar does not retroactively change already-queued sessions.

## Current Practical Guidance

- For `A -> B` and `A -> C`, use one normal session with multiple destinations and `Copy: Simultaneously`.
- For `A -> B -> C`, set the `Copy` switch to `In series` and press `Start`.
- For `A -> B -> C` followed by another card taking the same path, queue each card as its own relay chain.
- For different cards going to different destinations, use separate queued sessions and `Start Queue`.
- For camera card ingest, use the **Card** preset. For folder backup or archive, use the **Folder** preset.
- To stage the next job while a copy runs, load sources and destinations, then click **Queue This Batch**.
- Check the menu bar icon for copy progress without switching to the CopyTrust window.
- Use `Help > CopyTrust Help` any time you want the in-app startup checklist again.
- Use **Settings > Self-Test** to check that your current Card or Folder settings do what you expect before copying a real card.

## Self-Test

**Settings > Self-Test** (called *Test*, with the heading *Test Harness*, before 3.0.20) makes sample files, copies them with the current Card or Folder settings, and checks every copy. It uses the same copy engine as a real copy; only the files are made up. Your own files and saved settings are not touched: each run works in a new folder of its own inside the places you choose.

### Why it exists

Folder names, file name prefixes, exclusions, verification and sorting affect each other, and a change to one can surprise you. Self-Test shows what your settings actually do, without a real card and without waiting for a full copy.

### The tab

From the top: the mode (**Card** or **Folder**) with the settings the test will use, the test to run, **Sample card** and **Copy to**, **Sample Files**, and the results. **Run Test**, **Show Sample Card** and **Show Test Report** stay in the bar at the bottom.

Debug builds also show **Sentry Integration** at the top of this tab. Use its
privacy-safe test-event button after changing the Sentry project or DSN. Match
the displayed event ID in Sentry and inspect the received event to confirm that
the privacy filter removed private fields. This verifies delivery and filtering;
it does not replace a separate controlled crash/dSYM symbolication test.

### Tests

| Test | What has to happen for it to pass |
|------|-----------------------------------|
| **Basic Copy** | Every sample file arrives on each drive and matches the original. |
| **Delivery Folder Name** | The copy lands in a folder named as Keep original folder names or the naming template says. |
| **File Name Prefix** | Every copied file starts with the prefix. If the mode has the prefix off, the test switches it on for this run only. |
| **This Mode's Exclusions** | One sample file is made for every exclusion in the mode's list. Files for exclusions that are switched on are left out; files for exclusions that are switched off are copied. (Exclusions written as expressions are not tried.) |
| **Sample Folder and File Exclusions** | Three sample exclusions are added for this run only; matching files and folders are left out and everything else is copied. |
| **Hidden, Empty and System Files** | A hidden file, a hidden folder, an empty file, an Office lock file (`~$Report.docx`), `.DS_Store`, `Thumbs.db`, a Synology `@eaDir` folder and an editing app's temporary file (`.sb-…`) are each copied or left out as the mode's **Hidden files** setting and exclusions say. The temporary file is always left out. Each kind gets its own line in the results. |
| **Verification Level** | The mode's level did what it promises: Inline and Full write an MHL with a checksum for every file; Quick compares sizes and writes no MHL. |
| **Damaged Copy Is Caught** | After the copy, one byte of one copied file is changed on each drive, keeping its size and date. Checking the MHL and reading every copy back must both find that file, and only that file. At Quick verification nothing records a checksum, so the test is skipped and says why. |
| **Sort Into Type Folders** | Copied files are moved into type folders on each drive. If the mode has sorting off, the test switches it on for this run only. |
| **Metadata CSV and Contact Sheet** | Both are written and their rows checked. With **Real Media** files, the values are checked too: MXF resolution, timecode, the Canon sidecar's camera serial and lens, audio sample rates, and a sound file with no extension read as audio. |
| **Awkward File Names** | Names with `*`, `\`, emoji, decomposed and composed accents, trailing and double spaces, `+`, `&`, `#`, `%`, a 200-character name and `~$Report.docx` at the top of the card copy and check, and the P5 fields say how P5 would take each name. |
| **Card Arrived With an MHL** | Another tool's MHL is put on the sample card and one card file damaged afterwards; the copy reports every file matched but that one. |
| **Resume After Interruption** | Each drive is left as a stopped copy would leave it (one file gone, one cut short); the resume keeps finished files and copies those two again correctly. |
| **P5 Archive Dry Run** | What CopyTrust would send to P5 is built without a server and checked: checksums, kind, codec and frame fields, names P5 would refuse or drop, and the request size against P5's 1 MB limit. |

Every run also checks each drive's MHL again and reads every copy back against the checksums the copy recorded. At Quick verification both are skipped, and the line says why.

Tests that make a fixed set of files (Awkward File Names, Sample Folder and File Exclusions, Hidden, Empty and System Files) always make the whole set, whatever number of files is picked. Before 3.0.20, five files tried only five of the awkward names.

*Fixed in 3.0.8 build 86:* in Card mode, where sorting is on by default, every test failed, each file reported both missing and unexpected: the sort ran after every test and the checker expected the unsorted layout. The sort now runs only in **Sort Into Type Folders**, with the tested mode's categories, and the checker expects files where it put them. The same test found two app bugs, fixed in that build: a flatten sort renamed a file already in its category folder to `_2`, and Deep Compare reported a card's own copied MHL as missing.

**Sample Folder and File Exclusions** adds these for the run only:

| Exclusion | Kind | Leaves out |
|-----------|------|------------|
| `EXCLUDE_SAMPLE_FOLDER` | Exact name | Any folder or file with exactly that name |
| `exclude_sample_file` | Name starts with | Files whose names start with it |
| `cache_proxy` | Name starts with | Files whose names start with it |

### Sample card and Copy to

- **Sample card** — the folder the sample card is made in.
- **Copy to** — one or more drives or folders to copy to. **Add Drive or Folder…** adds one; the remove button takes it out of this test.
- **Use Preset** — loads a destination set saved from the main CopyTrust window.
- **Save as Preset…** — saves these drives and folders as a destination set.

### Sample Files

| Option | Choices | What it controls |
|--------|---------|------------------|
| **How many** | 5 / 20 / 50 files | Number of sample files |
| **Kind of files** | Camera Card / Mixed Media / Document Folder / Real Media | Folder layout and file types |
| **Size** | Tiny (1–10 KB) / Small (1–20 MB) / Realistic (200 MB – 4 GB) / Large (1–20 GB) | Size of each file (ignored by Real Media) |
| **Repeat a test exactly** | Sample set number | The same number makes the same files again, so a test that found a problem can be run again after a fix |

Use **Tiny** for a quick check and **Small** to cross the copy engine's chunk size. **Realistic** and **Large** take proportionally longer and need the space: 20 Realistic files are about 40 GB on the sample card's drive and on each drive copied to.

- **Camera Card** — a `DCIM/` layout with `IMG_`, `DJI_`, `MVI_`, `DSC_` and `CLIP_` files in `.JPG`, `.CR3`, `.MP4`, `.MOV`, `.ARW` and `.MXF`.
- **Mixed Media** — `images/`, `video/`, `audio/`, `docs/` and `sidecar/` folders with photo, video, audio, document and sidecar files.
- **Document Folder** — nested folders (`reports/`, `invoices/`, `contracts/`, `notes/`, `archive/2025/`) with `.pdf`, `.xlsx`, `.docx`, `.txt` and `.csv` files.
- **Real Media** — real, playable files made with ffmpeg (it needs ffmpeg and ffprobe in `/usr/local/bin`): a Canon-style MXF with its sidecar XML, a Sony-style MP4, a ProRes MOV, an MKV, a WAV, a sound file with no extension, a still and a placeholder R3D. The other kinds are placeholder bytes with media extensions: they copy like media but carry no metadata.

### Running a test

1. Pick **Card** or **Folder**.
2. Pick a test.
3. Choose the **Sample card** folder and at least one **Copy to** drive or folder.
4. Change **Sample Files** if you want; the defaults are fine for a quick check.
5. Click **Run Test**.

Under the test you picked, a line says what the test will do with this mode's settings: for example that the file name prefix is off and will be switched on for this run, how many exclusions are switched on, or that the verification level will skip parts of the test.

### Reading results

The headline says **Everything checked out** or **Something did not match — see below**. Then:

| Label | Means |
|-------|-------|
| **Sample files** | How many files were made |
| **Should be copied** / **Should be left out** | What the settings say should happen to them |
| **Delivery folder** | The folder the copy should land in was found on each drive |
| **File name prefix** | The prefix the files should start with |
| **Copy check** | The copy's own check passed or failed |
| **MHL** | An MHL was written |
| **Sorted** | How many files were moved into type folders |

Below them, **Checks** lists each check: green passed, red failed, grey skipped with the reason, **orange a known problem** already in the backlog (P5's REST archive leaving out a name with emoji). Orange is shown but not counted as a failure, so a new problem still stands out. Each drive then gets a card: how many files it should have and has, and any missing, extra or not-copied files. **What did not match** lists the first eight problems.

*Fixed in 3.0.20, found by Self-Test:* reading every copy back, and **Tools ▸ Deep Compare Files**, skipped hidden files on the drive, so in a mode that copies hidden files each one read as missing although it was copied and verified.

### Test reports

Every run saves a report to `~/Library/Application Support/CopyTrust/TestReports/`: the settings used, the sample files made, what should and did happen, and every problem. **Show Test Report** opens it in Finder. Runs record **CopyTrust Self-Test** as the operator in their MHLs.

### Typical order

1. Set up your Card or Folder settings.
2. Run **Basic Copy** with 5 Tiny files to see the copy works.
3. Run **Delivery Folder Name** and **File Name Prefix** after changing naming.
4. Run **This Mode's Exclusions** and **Hidden, Empty and System Files** after changing exclusions or the Hidden files setting.
5. Run **Verification Level** and **Damaged Copy Is Caught** after changing verification.
6. Run **Sort Into Type Folders** after changing sort categories.
7. Run **Metadata CSV and Contact Sheet** with **Real Media** after updating ffmpeg or ExifTool, or when metadata looks wrong.
8. Run **Card Arrived With an MHL**, **Resume After Interruption** and **P5 Archive Dry Run** at Inline or Full verification before relying on those features.
9. When nothing is red, the settings do what they say.

### Not tested yet

Self-Test drives the copy engine directly, not a whole session, so it does not yet cover: receipts and the other evidence files, copying In series, a drive passed over for space, several cards in one run, naming presets and project folders, and a drive that disconnects and comes back. These are planned in `docs/COPYTRUST_SELF_TEST_SESSION_PLAN.md`.
