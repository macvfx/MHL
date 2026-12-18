# 3.0.20 Build 138 — CopyTrust — beta (pre-release)

2026-12-18 · CopyTrust alone, as `CopyTrust-3.0.20-b138.dmg` with its `.sha256.txt`. It follows 3.0.19 build 136, the
Latest release, and includes everything in it. Build 137 was not published; its changes are below. Drop Verify and Folder
Copy Compare stay at 3.0.19 build 136 (`RELEASE-NOTES-3.0.19-b136.md`).

This is a pre-release: an app's update check offers only the latest full release, so install it from the releases page.

## Fixed: a good copy no longer reads as a doubtful one

- **Post-Copy Verification starts by saying whether the copy worked**, for example *Copy verified: all 5 files from 1
  source match the originals*, or how many sources did not finish verified.
- **Follow-up recommended is kept for MHL problems** (a check that failed, a bad MHL, an MHL that could not be made).
  Before, a receipt or log problem raised it too: with external evidence export switched on and its folder unavailable, a
  copy that had copied and verified every file was followed by *CopyTrust found something worth checking*.
- **A receipt, evidence export or session log problem is an orange note** beginning *Receipts:* or *Session log:* and
  ending *The copied files are not affected*. The section header then reads *Copy verified · receipt note*.

## New: the destination folder is shown

- **Destination tiles** show the folder under the drive name when they differ. Hover the tile for the full path.
- **List view**: hover the path to see it in full.
- **Copy Queue rows** read *Drive › folder*, with the full paths on hover. They named only the drive.
- **The queue header** says how many copies are done (*1 done*) over a finished copy, instead of *empty*.

## New: shorter What's New, and Help → Reports

- **Help → What's New** lists one *New* line and one *Fixed* line per version, and five short checks under What to test.
- **Help → Reports** explains Tools → History Report: making a report, where it is saved, folder paths, charts, test runs,
  the index and an offline external folder.

## From 3.0.20 build 137 (not published separately)

- **Settings → Self-Test** (was Test) is in plain language, and its tests now test something even when the feature is off in
  your settings. New tests: *Damaged Copy Is Caught*, and *Hidden, Empty and System Files*.
- **Fixed: Tools → Deep Compare Files reported every hidden file a copy delivered** (`.DS_Store` and the like) as missing,
  and offered to copy it again.

## What to test

- About shows 3.0.20 (138), and What's New opens on 3.0.20.
- Choose a folder inside a drive as a destination: the tile shows the folder; hover for the full path. In list view, hover
  the path.
- After a copy: the Copy Queue row reads *Drive › folder*, and the header says *1 done*.
- With external evidence export on and its folder unavailable, copy a card: Post-Copy Verification says *Copy verified*, the
  receipt note is orange and says the copied files are not affected, and there is no *Follow-up recommended*.
- Settings → Self-Test at Inline: *Damaged Copy Is Caught* and *Hidden, Empty and System Files* pass.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
