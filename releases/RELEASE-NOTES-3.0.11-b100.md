# 3.0.11 Build 100 — CopyTrust, Drop Verify and Folder Copy Compare — beta (pre-release)

2026-12-07 · One release carries three apps, all at 3.0.11 build 100, so each app's update check sees one version. Each app is its
own `.dmg` with its own `.sha256.txt`; one more `.dmg` holds all three. It includes builds 96 to 99, which were not published, and
everything in the 3.0.10 build 95 pre-release (`RELEASE-NOTES-3.0.10-b95.md`), which it replaces.

This is a pre-release: an app's update check offers only the latest full release, so install it from the releases page.

**CopyTrust**

## Proxies and artifacts finish with the screen off

- **Fixed: macOS paused CopyTrust after the copy.** The keep-awake hold covered only the copy, so contact sheets, proxies, delivery
  and P5 ran without one; with the display off, the steps after a proxy waited until someone woke the Mac. The hold now stays
  taken until the last background artifact step has finished.
- **Fixed: the stall watchdog took a paused app for a stalled one** and could cancel work that finished in the same second. A
  watchdog that wakes after a long gap now starts its count again instead of judging the gap.
- **Fixed: a cancelled artifact step threw away what it had already made**, so validated proxies were shown as failed. Anything
  already made, skipped or failed keeps its result.
- **Fixed: "Proxies: none made — no destination was set to create proxies"** in the summary after End Session, when proxies had
  been made. The proxy lines are now taken as they stood at the close.

## End Session ends on a summary you dismiss

- Every **End Session** opens the summary at once: **Ending session — waiting for artifacts to finish**, with **End Now** to stop
  waiting. It then becomes **Session Ended** with the result and one button, **Done**, and stays on screen until Done is pressed.
  The receipts are written at the close, not on Done.
- The summary of a session still running gains **Close**, which puts it away and keeps the session.
- **Review Last Summary** shows a closed session read-only, with Done only. Before, its End Session could close the new, empty
  session and replace the good summary.
- A session with no cards ends with no summary and keeps the last one.
- End Session pressed twice closes the session once.

## Previews in P5, plainer

- Settings ▸ P5 Archive ▸ Previews: size, source, proxy and staging options are dimmed while *Attach a preview to each archived
  file* is off. **Make Test Preview…** stays usable.
- With P5 archive on, the check before the copy shows a **P5 previews** badge: **off**, or the size and source.

## The log says more

- The proxy summary, the session summary (opened, the result it showed, the button that closed it), the keep-awake hold, an ignored
  second End Session and "P5 previews off" are written to the session log, and Done goes into the ended session's own log.

## What to test

- Start a copy with proxies on, lock the screen or let the display sleep, and come back after the proxies should be done: they are
  made, the summary says so, and nothing is marked stalled.
- Press End Session while proxies are still encoding: the summary waits, turns into Session Ended, and stays until Done. Then
  Review Last Summary: Done only.
- With Attach off, the preview options are dimmed and the pre-start check says P5 previews: off; turn it on and the badge names the
  size and source.

**Drop Verify and Folder Copy Compare**

No change of their own; they move to 3.0.11 build 100 with CopyTrust.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
