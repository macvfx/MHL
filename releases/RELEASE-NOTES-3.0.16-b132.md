# 3.0.16 Build 132 — CopyTrust — beta (pre-release)

2026-12-15 · CopyTrust alone, as `CopyTrust-3.0.16-b132.dmg` with its `.sha256.txt`. It replaces CopyTrust 3.0.15 build 129
and includes everything in it. Builds 130 and 131 were not published; their changes are below. Drop Verify and Folder Copy
Compare stay at 3.0.14 build 122, on that pre-release (`RELEASE-NOTES-3.0.14-b122.md`).

This is a pre-release: an app's update check offers only the latest full release, so install it from the releases page.

## New: Tools → History Report…

A report of past copies, read from the receipts CopyTrust already keeps. Nothing new is recorded during a copy.

- **Where it reads from.** This Mac's receipts, and optionally an external folder, such as the evidence folder on a shared
  drive. Both can be on at once. A session found in both places is counted once.
- **Pick the sessions.** Choose a date range, then tick or untick sessions in the list; a filter field finds test runs by
  name. Unticked sessions are remembered next time.
- **Two reports.** **Full** names hosts, operators, cards and drives, and lists sessions, drives and copies with problems.
  **Trends** gives totals per day, week, month or year — sessions, sources, files, footage, data written, verification —
  with no names, paths or ids, so it can be shared.
- **Include folder paths** *(Full only, ticked by default)*. Adds a list of every card-to-drive copy: the folder it was copied
  from and the exact folder it was delivered to, from the card's manifest. Older sessions without that show the destination
  folder chosen for the session, marked *(destination folder)*. Untick it for a Full report with no paths.
- **Speed and file sizes.** Copy speed is all the data copied ÷ all the time spent copying, so small test copies do not drag
  it down. Verify speed counts read-back verification only. Average file size, and the largest and smallest file, with how
  many sources the file sizes came from.
- **Saving.** HTML and CSV are saved automatically on this Mac, and in the external folder when one is set. **Save PDF…** asks
  where to put a PDF.
- **Counted once.** A session written across several receipt files counts once, and a card copied to three drives counts as
  one card's files, not three.

## What to test

- About shows 3.0.16 (132), and What's New opens on 3.0.16.
- Tools → History Report…: the sessions in the last 30 days are listed. Untick a few, close the window, open it again: they are
  still unticked.
- Make a Full report: the totals, drives and sessions match what you remember; the Copies list shows where each card went.
  Untick Include folder paths and make it again: no paths anywhere.
- Make a Trends report: no host, operator, card or drive name in it.
- Save PDF…: no table row is cut across a page.
- Set an external folder with receipts from another Mac: its sessions appear, and a report is written there too.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
