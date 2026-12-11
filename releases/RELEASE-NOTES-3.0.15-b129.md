# 3.0.15 Build 129 — CopyTrust — beta (pre-release)

2026-12-11 · CopyTrust alone, as `CopyTrust-3.0.15-b129.dmg` with its `.sha256.txt`. It replaces CopyTrust 3.0.15 build 127
and includes everything in it: see `RELEASE-NOTES-3.0.15-b126.md` for what is new in 3.0.15. Build 128 was not published; its
change is below. Drop Verify and Folder Copy Compare stay at 3.0.14 build 122, on that pre-release
(`RELEASE-NOTES-3.0.14-b122.md`).

This is a pre-release: an app's update check offers only the latest full release, so install it from the releases page.

## Choosing a P5 archive plan

- **New: a reminder under Archive Plan in Settings → P5 Archive.** Use a plan with no preview generation and no metadata step
  of its own. CopyTrust attaches the previews and writes the CT metadata itself. In a test, a plan that generated its own
  previews replaced the ones CopyTrust had attached, while the CT fields stayed. A plan's own metadata step can likewise
  overwrite fields or add its own. P5 does not report a plan's preview or metadata settings to CopyTrust, so this is a
  reminder, not a check: look at the plan in P5, or make a plan just for CopyTrust with both turned off.
- Help → P5 Archive and the user guide (Configure P5, Previews) say the same.

## What to test

- About shows 3.0.15 (129), and What's New opens on 3.0.15.
- Settings → P5 Archive: the reminder's first sentence is orange, the explanation after it plain.
- Archive a card with a plan that has no preview or metadata step: the previews in P5 are CopyTrust's, at the size set under
  Previews.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
