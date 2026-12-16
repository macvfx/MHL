# 3.0.19 Build 136 — CopyTrust, Drop Verify and Folder Copy Compare — beta

2026-12-16 · All three apps on one version again: `CopyTrust.dmg`, `Drop.Verify.dmg` and `FolderCopyCompare.dmg`, each
with its `.sha256.txt`, and `MediaTrustTools-3.0.19-b136.dmg` with all three. Universal (Apple silicon and Intel), signed
and notarized.

This is the **Latest** release, the one each app's update check offers. It replaces 3.0.9 build 88 as Latest, and the
CopyTrust 3.0.18 build 135 and Drop Verify and Folder Copy Compare 3.0.14 build 122 pre-releases, and includes everything
in them.

## Fixed in 3.0.19

- **Folder Copy Compare: the drop zones are full size on first launch.** With no folders in them they were small boxes with
  empty space above and below. They now fill the window until there are results to show, and the window opens at its full
  height.
- **Drop Verify skips Synology `@eaDir` folders.** A Synology share keeps an `@eaDir` folder beside every folder it indexes,
  holding small thumbnail files named like the real clips; Drop Verify hashed them into the MHL. They are now left out by
  default, under System in Settings → Exclusions, as in Folder Copy Compare and CopyTrust's Folder mode. A saved exclusion
  list gains the row and keeps your other choices. CopyTrust's Card mode still leaves out nothing unless you tick it.
- CopyTrust itself is unchanged from 3.0.18 build 135.

## Coming from 3.0.9

Everything published since 3.0.9 is in this release. The main changes, each with its own notes in `releases/`:

- **History Report** (3.0.16–3.0.18): Tools → History Report… makes a report of past copies from the receipts, a Full
  report with names and folder paths or a Trends report with no names to share, with charts for footage, cards, copy speed
  per drive, verification and file size. Receipts now record how each card and drive was connected.
- **Card mode** (3.0.14): camera cards are added by themselves, destinations are suggested, the copy screens are simpler,
  and the review before a copy opens only when something needs a look.
- **Copies** (3.0.15): a file name starting with `~` is copied, a copy with missing files names them, and the receipt
  records drives a card was not written to and the exclusions in force.
- **P5 archive** (3.0.10–3.0.15): clips and metadata for archived files, HTTPS to the P5 server, and a reminder to pick an
  archive plan without previews or metadata of its own.

The full list is in `releases/CHANGES-3.0.9-b88-TO-3.0.11-b100.md` and the release notes that follow it.

## What to test

- About shows 3.0.19 (136) in all three apps; CopyTrust's What's New opens on 3.0.19.
- Folder Copy Compare, first launch with no folders: the drop zones fill the window. Drop two folders and compare: the
  results get the space and the drop zones shrink to fit.
- Drop Verify on a folder from a Synology share: nothing from `@eaDir` in the MHL or the file count. Settings → Exclusions
  shows `@eaDir` ticked under System.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
