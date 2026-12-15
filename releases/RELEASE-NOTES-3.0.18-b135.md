# 3.0.18 Build 135 — CopyTrust — beta (pre-release)

2026-12-15 · CopyTrust alone, as `CopyTrust-3.0.18-b135.dmg` with its `.sha256.txt`. It replaces CopyTrust 3.0.16 build 132
and includes everything in it. Builds 133 and 134 (3.0.17) were not published; their changes are below. Drop Verify and
Folder Copy Compare stay at 3.0.14 build 122, on that pre-release (`RELEASE-NOTES-3.0.14-b122.md`).

This is a pre-release: an app's update check offers only the latest full release, so install it from the releases page.

## New: charts in the History Report

- **Sessions / Charts.** A switch at the top of Tools → History Report… The charts draw the sessions ticked in the date
  range, so they count what a report made at that moment would count.
- **Five charts**, per day, week, month or year: footage; cards and sessions; copy speed per drive; verification (verified,
  not verified, failed, with copies that had problems marked); and average and largest file size.
- **Copy speed per drive** is all the data copied to the drive ÷ the time it took. The six drives with the most data are
  named and the rest grouped as Other drives. A drive needs three copies in a period for a point there, so one small copy
  does not make a spike.
- **Hover** a bar or point to read its values. **Click** it to list the sessions behind it, then **Show in Sessions** (the
  session list shows only those; Show All brings the rest back) or **Show Receipts in Finder**.

## New: receipts record how cards and drives were connected

Each card and each drive in a receipt now has a `link` entry: USB with its link speed, port and hubs, network, or internal,
as the connection labels in the window show it. CopyTrust already read the connection for those labels, but it never reached
the receipt. Receipts written before this build have no `link` entry.

## From 3.0.17 (not published separately)

- **The History Report keeps an index** of the receipts it has read, in CopyTrust's Application Support folder, so it opens
  quickly and reads only receipts that are new or changed. **Refresh** reads what is new; **Rebuild Index** reads everything
  again. The receipts are never changed, and unticked sessions stay unticked.
- **An external folder that is offline** keeps its sessions, shown as last read with the date, and reports made then say so.
- **Automated test runs** (copied from temporary folders) are left out of the History Report by default. Reports in an
  external folder are saved in Reports, beside Receipts.

## What to test

- About shows 3.0.18 (135), and What's New opens on 3.0.18.
- Tools → History Report…: the line under Sources says the history index was built (once). Close and reopen: nothing
  changed since last time, and the list appears at once.
- Switch to Charts: five charts for the ticked sessions. Change Per between Week and Month. Untick a session in Sessions:
  the charts change to match.
- Hover a bar: its values show beside the chart title. Click it: the sessions behind it are listed; try Show in Sessions and
  Show Receipts in Finder.
- Copy a card, then open its receipt JSON: the card and each drive have a `link` entry.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
