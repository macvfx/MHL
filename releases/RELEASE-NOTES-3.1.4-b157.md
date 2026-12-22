# 3.1.4 Build 157 — CopyTrust — beta (pre-release)

2026-12-22 · CopyTrust alone, as `CopyTrust-3.1.4-b157.dmg` with its `.sha256.txt`. It follows 3.1.3 build 156
(pre-release) and 3.0.19 build 136 (Latest), and includes everything in both. Drop Verify and Folder Copy Compare stay
at 3.0.19 build 136 (`RELEASE-NOTES-3.0.19-b136.md`).

This is a pre-release: an app's update check offers only the latest full release, so install it from the releases page.

## Fixed

- **The activity log's copy line matches the window.** It showed one percentage while the window showed another, next to
  a file count that measured something else. It now starts with the window's number, the whole run written and checked,
  and names the rest: `copying & verifying 17% · card written 35%, checked 0% · 8/10 file copies written, 3 checked`.
  Only the log text changed, not the copy.

Help, What's New and the user guide describe the line.

## What to test

- About and the window header show 3.1.4 (157).
- During a copy, compare the log's copy line with the window: the first percentage is the same, give or take the seconds
  between lines.
- What 3.1.3 changed, if you have not tested it: name conflicts in the pre-copy review, and a drive unplugged during
  Destination Sort. Rows 3.15 to 3.27 of the testing guide:
  [CopyTrust_TestingGuide.pdf](../copytrust/CopyTrust_TestingGuide.pdf).

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
