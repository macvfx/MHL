# 3.1.0 Build 146 — CopyTrust — beta (pre-release)

2026-12-18 · CopyTrust alone, as `CopyTrust-3.1.0-b146.dmg` with its `.sha256.txt`. It follows 3.0.20 build 138 (pre-release)
and 3.0.19 build 136 (Latest), and includes everything in both. Builds 139 to 145 were not published; their changes are
below. Drop Verify and Folder Copy Compare stay at 3.0.19 build 136 (`RELEASE-NOTES-3.0.19-b136.md`).

This is a pre-release: an app's update check offers only the latest full release, so install it from the releases page.

## New: two pages, Start and Transfers

- **Start** has Sources and Destinations; **Transfers** has the copy queue, its progress, Post-Copy Verification and the
  finished cards. Switch at the top left of the window, or with **View → Start (⌘1)** and **View → Transfers (⌘2)**.
- Pressing Start moves to Transfers; End Session brings you back to Start. In between, the page stays where you put it.
  The Transfers button shows the run's status (*Copying 2 of 4*, *4 done*).
- The menu bar's **Show CopyTrust**, a click on a CopyTrust notification, and relaunching during a run open Transfers.

## New: add a card during a copy

- **Go to Start and add the card in Sources.** It joins the running copy and copies after the cards already in it, named
  first if the preset enforces naming. Both **Add** buttons on Transfers take you to Start; the Add to Queue window is no
  longer opened from there.
- **A card you put in during a copy is offered on both pages** (*1 more card mounted*, with **Add**). It is not added by
  itself: a card in a run is copied as soon as its turn comes.
- **While a run is open**, only a card that has not started can be removed or renamed, and the drives, presets and the
  Card / Folder mode are locked, with a note, until End Session. The window header keeps the build number.
- **Copy N New Cards**: with a run open but not copying, Start copies only the cards added since.

## New: End Session keeps the drives

- The summary has **Keep drives for the next session**, ticked by default and remembered. Cards are cleared; the drives
  and folders stay on Start, with their names and P5 and proxy choices. Before, End Session cleared everything.

## Fixed

- **A dropped file is refused with a note** instead of becoming an empty *Folder* source with 0 files found that stayed
  "being measured". Drop the folder that holds it, or a card. Copying single files is planned for 3.1.1.
- **The pre-copy review warns when external evidence export is on and its folder cannot be reached**, instead of the
  problem appearing only after the copy.
- **A drive that already holds a destination folder is no longer suggested** under *more destinations available*.
- **Help → What's New** headed its checks with an old version number.

Help → Quick Start, the user guide and the workflow guide describe the two pages.

## What to test

- About and the window header show 3.1.0 (146), also while copying.
- Press Start, then ⌘1, and add a card in Sources: it joins the run, and started cards have no remove button.
- Put a card in during a copy: Transfers offers it; **Add** goes to Start and the card joins the run.
- End Session with **Keep drives for the next session** ticked: after Done, Start has the same drives and no cards.
- Drop a video file on Sources: no tile, an orange note instead.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
