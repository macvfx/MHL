# 3.1.3 Build 156 — CopyTrust — beta (pre-release)

2026-12-21 · CopyTrust alone, as `CopyTrust-3.1.3-b156.dmg` with its `.sha256.txt`. It follows 3.1.2 build 153
(pre-release) and 3.0.19 build 136 (Latest), and includes everything in both. Builds 154 and 155 were not published;
their changes are below. Drop Verify and Folder Copy Compare stay at 3.0.19 build 136 (`RELEASE-NOTES-3.0.19-b136.md`).

This is a pre-release: an app's update check offers only the latest full release, so install it from the releases page.

## New

- **Clips that share a name are answered in the pre-copy review.** *Rename and copy* is already chosen. The others are
  *Copy with original names* and *Copy with original names, no proxies*. One answer covers every waiting card.
- **One review, with every choice at the top.** P5, proxies and Camera Card exclusions are answered there too. Settings
  are under *Copy details*.
- **Logs can be exported before a copy**, from Tools or from the review.
- **The receipt lists what is never copied:** symbolic links by name, and how many `._` files the card had (counted
  when hidden files are copied).
- **A warning when a Final Cut Relink Aliases folder is a source.** It holds links to proxies, not footage.

Help has a section on clips that share a name, and covers the other changes here.

## Fixed

- **Name conflicts were asked twice,** in an alert and then in a review that seemed to ignore the answer.
- **A drive disconnected during Destination Sort** could leave the sort unfinished, or make duplicate `_2` files. The
  sort now finishes when the drive is back, and the artifacts follow.
- **A drive that dropped and came back quickly** could have the same archive sent to P5 twice.
- **Sanitized logs** could keep part of a path with spaces, and the names of files chosen by hand.
- **Live status** could send a second update while one was waiting.

## What to test

- About and the window header show 3.1.3 (156).
- Two sources with the same clip names, proxies on: one review opens, with *Rename and copy* chosen.
- Cancel, and Esc: each closes the review, and nothing is copied or renamed.
- Export Sanitized Logs before a copy: no folder or project name is in it.
- Destination Sort on, a large card: unplug the drive during the sort, then reconnect it. The sort finishes and no `_2`
  files appear.

For a full check, including a Mac it has never run on, see the testing guide:
[CopyTrust_TestingGuide.pdf](../copytrust/CopyTrust_TestingGuide.pdf).

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
