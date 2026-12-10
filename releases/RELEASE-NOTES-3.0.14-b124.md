# 3.0.14 Build 124 — CopyTrust — beta (pre-release)

2026-12-10 · CopyTrust alone, as `CopyTrust-3.0.14-b124.dmg` with its `.sha256.txt`. It replaces CopyTrust 3.0.14 build 123
(`RELEASE-NOTES-3.0.14-b123.md`) and includes everything in it. Drop Verify and Folder Copy Compare have no change of their own
and stay at 3.0.14 build 122, on that pre-release (`RELEASE-NOTES-3.0.14-b122.md`).

This is a pre-release: an app's update check offers only the latest full release, so install it from the releases page.

## What Start will do, in both modes

- **New: a line for Simultaneously.** With two or more destinations, the line under the destination tiles says what Start
  will do: `DJI Card → RAID → Shuttle` in series, and now `DJI Card → RAID, Shuttle (at the same time)` simultaneously. Before,
  only In series had a line, so choosing Simultaneously changed nothing on screen. With several cards it says `3 cards`.
- **Fixed: two folders on one disk read as the disk's name twice** in that line ("Macintosh HD → Macintosh HD"). When two
  destinations share a name, the line uses each one's folder name; a folder name still shared gets a number, "Footage (2)".
- **Changed: the In series icon is a straight arrow.** The circled swap arrow read as "exchange".
- The Copy icons appear in the Destinations header only with two or more destinations; with one there is nothing to choose.

## What to test

- Add a card and two destinations. Click In series, then Simultaneously: the line under the tiles changes with it.
- Add two folders on the same disk: the line names the folders.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
