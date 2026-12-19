# 3.1.1 Build 150 — CopyTrust — beta (pre-release)

2026-12-18 · CopyTrust alone, as `CopyTrust-3.1.1-b150.dmg` with its `.sha256.txt`. It follows 3.1.0 build 146 (pre-release)
and 3.0.19 build 136 (Latest), and includes everything in both. Builds 147 to 149 were not published; their changes are
below. Drop Verify and Folder Copy Compare stay at 3.0.19 build 136 (`RELEASE-NOTES-3.0.19-b136.md`).

This is a pre-release: an app's update check offers only the latest full release, so install it from the releases page.

## New: copy single files

- **Drop files on Sources, or pick them with the folder button** (⌘-click picks several). Only those files are copied;
  no folder needs making in Finder first.
- **Files dropped together become one source**, named after the folder they are in, and keep their place below it.
  Files from two drives make one source per drive.
- **A file you chose is copied even if it is hidden or matches an exclusion.**
- **The tile says Files**, lists the files on hover, and is never offered for eject.
- **A source that overlaps another is refused** with a note: the same folder twice, a folder inside one already added,
  or a file already inside a folder source.
- **A chosen file that is gone at Start** is named as not copied; the others still copy.
- **The evidence lists the chosen files**: a *Chosen* line in the receipt, `selectedFiles` and `selectedFileCount` in
  the JSON, and the same list in the session manifest, provenance record and session log.
- Works in Card and Folder mode, in queued and saved sessions, and as a source added during a copy.
- **Settings → Self-Test → Single Files** checks it on your Mac.

## Fixed

- **DJI LRF files are not proxied, and now CopyTrust says so.** They are the drone's own proxies, and the MP4 beside each
  one gets the proxy. The activity log, the proxy row and the summary name how many were left out and why; before, a
  card of only LRF files said *nothing to do*.
- **Settings → Post-Copy → Proxy Media lists the formats that get proxies.** External Codecs adds formats for
  thumbnails and metadata, not for proxies.

Help → Quick Start, the user guide, the workflow guide and the field checklist describe single-file sources.

## What to test

- About and the window header show 3.1.1 (150).
- Drop two video files on Sources and copy: the delivery folder holds those two files only.
- Open that copy's receipt: a Chosen line says 2 files chosen by hand and lists them.
- Settings → Self-Test → Single Files passes, with Hidden files on and off.
- Copy a DJI card with proxies on: the MP4s get proxies, and the proxy row says how many LRF files were not proxied.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
