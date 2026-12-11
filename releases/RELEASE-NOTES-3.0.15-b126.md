# 3.0.15 Build 126 — CopyTrust — beta (pre-release)

2026-12-11 · CopyTrust alone, as `CopyTrust-3.0.15-b126.dmg` with its `.sha256.txt`. It replaces CopyTrust 3.0.14 build 124
(`RELEASE-NOTES-3.0.14-b124.md`) and includes everything in it. Build 125 was not published; its changes are below. Drop
Verify and Folder Copy Compare stay at 3.0.14 build 122, on that pre-release (`RELEASE-NOTES-3.0.14-b122.md`).

3.0.15 rather than another 3.0.14 build, because 3.0.14 is already in testing and software deployment tools compare only the
version number.

This is a pre-release: an app's update check offers only the latest full release, so install it from the releases page.

## A file whose name starts with ~ is copied

- **Fixed: a file name starting with `~` was refused** with "Security: Path traversal attempt detected". The safety check that
  stops a path leaving the destination folder also refused a leading `~`, which is an ordinary first character in a file name.
  Microsoft Office's lock files are named like `~$Report.docx`. Only a file at the top of a source folder was affected.
  Real path tricks (`..`, a path starting with `/`) are still refused.
- **Fixed: a file refused for safety was reported as a disk error.** It is now reported as "Blocked for safety".

## A copy with missing files says which, and how many

- **Fixed: clicking the exclamation mark on a finished folder showed nothing.** Its details now always show what needs a
  look, and a folder that needs one reads "Completed — check below".
- **Changed: problems are counted per file and named.** The card, the copy map and the status line read like "1 of 2,344
  files not copied, on both drives: ~$Report.docx (blocked for safety). The other 2,343 were copied and verified."
- **Changed: the notification.** A copy that ran to the end with files missing says "Copy Finished — Check Files" and how many
  of how many. Before, it said "Copy Failed" and counted one file once per drive. "Copy Failed" is kept for a copy that did
  not finish.

## The receipt says more (build 125)

- **New: drives a card was not written to.** The receipt ("Not on" lines), the session manifest and the provenance file say
  which drive was passed over and why: no space (with free and needed), not mounted, or an extra-cards drive that was not
  needed.
- **New: the exclusions in force.** The same records list the exclusion patterns that were switched on for the copy, and
  whether hidden files were read. "Excluded : none" when none were on.
- **Fixed: evidence files are written safely.** Receipts, logs, the manifest, provenance, the copy map, the session plan, the
  capture register and the MHL are written to a hidden temporary file, forced to disk, then put in place. Before, a power cut
  at the wrong moment could leave an empty receipt.

## What to test

- Copy a folder with an Office document open on it, so its `~$` lock file is at the top: the lock file is copied and the
  card is clean.
- Copy large folders to two drives, including a network share if you use one. The end of the session should not be
  noticeably slower than 3.0.14, and no hidden `.tmp` files should be left beside the receipts or the MHL.
- Add a destination without room for the card: the receipt has a "Not on" line for it.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
