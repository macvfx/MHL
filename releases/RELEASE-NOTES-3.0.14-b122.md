# 3.0.14 Build 122 — CopyTrust, Drop Verify and Folder Copy Compare — beta (pre-release)

2026-12-10 · One release carries three apps, all at 3.0.14 build 122, so each app's update check sees one version. Each app is its
own `.dmg` with its own `.sha256.txt`. This release has no combined `.dmg` of all three. It includes builds 109 to 121, which were not published, and
everything in the 3.0.13 build 108 pre-release (`RELEASE-NOTES-3.0.13-b108.md`), which it replaces.

This is a pre-release: an app's update check offers only the latest full release, so install it from the releases page.

**CopyTrust**

## Cards and destinations are suggested

- **New: camera cards are added by themselves in Card mode.** A card is a source as soon as it is mounted, at launch or on insert.
  Remove it if you don't want it; it is not added again until it is taken out and put back. Off in Folder mode, never during a run
  (a card inserted then is offered on one line instead), and never a card already copied this session. Under enforced naming each
  card still opens the naming sheet. Settings › Card Copy › Suggested Volumes › **Add mounted camera cards automatically**; with it
  off, the cards are listed ticked, with **Add Selected**.
- **New: suggested destinations.** With no destination added, the Destinations area lists SAN, network, cloud, then external
  drives, most free space first, none ticked. **Add Selected…** opens a folder chooser at the top of each drive (**Copy Here**).
- **New: N more cards mounted / N more destinations available**, one line under each list once it holds something.
- **New: Never Suggest This Volume** (right-click, drives only), listed in Settings › Never Suggested Volumes.
- **Changed: the Volumes strip opens by itself** while no source and no destination is chosen.
- **Changed: Source in Volumes adds the volume at once**, and **Dest** opens the folder chooser. The old "Select … to grant access"
  panel is gone.
- **New: Choose Folder…** in a destination's right-click menu changes its folder and keeps its place in the copy order.

## Icon view

- **New: sources and destinations are tiles**, a large icon with the name and one status line. A camera card is purple; SSD,
  drive, network, SAN and cloud each have their own icon and colour. A destination says **Fits**, **Tight** or **Won't fit** with
  the free space. A corner badge appears only when something needs a look, and tags under a destination read **P5**,
  **Proxies**, **Off site** and **Overflow**. The list/icon switch in each header brings the list back.
- **Click a tile** for its details: the name in a large field, one summary line, the path, then the controls. **Right-click** for
  the actions. Double-click a source's name, or right-click › **Rename…**, to rename it.
- **Changed: + Add Source and + Add Destination are two icon buttons each**: a folder (the Finder chooser) and a drive (a list of
  mounted volumes). Eject All and Refresh in Volumes are icons too.
- **Renamed: "Only cards that do not fit elsewhere" is now Use as Overflow Drive.**

## The copy and finished screens are simpler

- **Changed: one big number for the whole run**, which no longer drops back to 0 with each card, and one bar with two fills,
  Copied (light blue) ahead of Verified (green). It reaches 100% only when everything is written and checked.
- **Changed: proxies are a third bar** in the copy panel, counted in files.
- **Changed: the panel stays when the run is over**, bars full, reading **Copied & Verified**, until End Session.
- **Changed: one tile per finished card** replaces the four places each card was listed. Click it for every detail and retry;
  right-click for Reveal, Copy to Missing Drives, Retry Artifacts, Try P5 Again and Eject.
- **Fixed: Stop PDF/CSV also stopped proxies.** It is **Stop Background Work…**, and asks first, listing what stops. The per-card
  **Retry PDF/CSV** is **Retry Artifacts**.
- **Changed: the menu bar shows the run's figures**, the same as the window.

## What to test

- Insert a camera card in Card mode: it appears as a source by itself. Remove it: it does not come back until reinserted.
- With nothing chosen, add a suggested destination: the folder chooser opens at the drive's top.
- Click and right-click tiles; rename a source on its tile; switch to list view and back.
- Right-click a destination › Choose Folder…: the new folder keeps the old one's place.
- Copy several cards with inline verify and proxies: one number for the run, rising only; the panel stays at the end.
- Press Stop Background Work… mid-proxies: it asks first and the copies are not affected.

**Drop Verify and Folder Copy Compare**

No change of their own; they move to 3.0.14 build 122 with CopyTrust.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
