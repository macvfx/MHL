# 3.0.12 Build 107 — CopyTrust, Drop Verify and Folder Copy Compare — beta (pre-release)

2026-12-08 · One release carries three apps, all at 3.0.12 build 107, so each app's update check sees one version. Each app is its
own `.dmg` with its own `.sha256.txt`; one more `.dmg` holds all three. It includes builds 101 to 106, which were not published, and
everything in the 3.0.11 build 100 pre-release (`RELEASE-NOTES-3.0.11-b100.md`), which it replaces.

This is a pre-release: an app's update check offers only the latest full release, so install it from the releases page.

**CopyTrust**

## Copied and Verified, two bars

- **Changed: the copy shows two bars, Copied (blue) and Verified (orange)**, in the window and the menu bar. The big number is the
  Verified figure, so 100% means written and checked; with verifying off there is only the blue bar. The word beside it is the
  stage: **Copying**, then **Verifying copies**. The card row and the queue read `Copied 82% · Verified 75%`, where they said
  "Copying & Verifying" while the headline said "Verifying".
- **Fixed: the headline said 100% while the copies were still being checked.** Inline verification reads each file back after
  writing it, and for a very large clip that took minutes with nothing moving on screen. The read-back now reports progress, the
  headline rounds down, and the counter reads `3 / 3 copied · 1 / 3 verified`.
- A multi-card run shows the current card's bars, with the run underneath (`Card 2 of 4 · run 41%`).

## One bar for all the proxies

- **New: a purple Making proxies bar at the top of the window** covers every card's proxies: files made of the total, how many are
  encoding at once, the percent, the time left and the clip being encoded. It turns green when all are made, and the menu bar shows
  the same total. Before, proxy progress was only inside each card's Artifacts disclosure.
- Stopping the work (End Now, Stop) marks the bar **Proxies stopped** in grey, and End Session clears it.

## End Session and P5

- **Fixed: End Session did nothing after Hide.** It now brings the ending summary back.
- The ending summary can be hidden; it comes back with the result.
- When all that is left is watching a P5 job the server has already accepted, the summary says ending won't cancel it and offers
  **End Now — P5 Keeps Running** or **Wait for P5, then End**.
- **Fixed: with no destination ticked for Archive to P5**, every card showed an orange P5 warning with Try P5 Again. Not choosing P5
  is a choice: the card shows no P5 row.

## Sanitised logs leak less

- Exported sanitised logs now remove paths with spaces whole, report and clip names, the project number, the header's host and
  source lines, and the names of this session's cards, destinations and volumes and of this Mac, wherever they appear. Card logs
  are exported as `card_log_<time>.log`. Settings text such as `25%/FCP` is no longer taken for a path. Review an export before
  sharing it all the same.

## Check a preset file

- **New: Preset ▸ Check a Preset File…** reads any preset `.json` without loading or importing it, and says whether it loads in
  this version, what it sets, every setting it leaves out with the value CopyTrust uses instead, older keys and what CopyTrust does
  with them, and keys this version does not read. **Save Report…** writes it as Markdown, named with the date and time of the
  check. For administrators of managed Macs, which cannot edit a preset.

## What to test

- Copy a card to two drives with inline verify: blue leads, orange follows, and the number reaches 100% only when every copy is
  checked. Try one very large clip too.
- Copy several cards with proxies on: one purple bar covers them all, then turns green. Press End Session mid-encode: the bar
  goes, or reads Proxies stopped.
- Press End Session, Hide, then End Session again: the summary comes back.
- Export Sanitized Logs from a session whose card and destination names have spaces, and read it for names.
- Check an older preset file and read the report's first line.

**Drop Verify and Folder Copy Compare**

No change of their own; they move to 3.0.12 build 107 with CopyTrust.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
