# 3.1.5 Build 163 — CopyTrust — beta (pre-release)

2026-12-23 · CopyTrust alone, as `CopyTrust-3.1.5-b163.dmg` with its `.sha256.txt`. It follows 3.1.4 build 157
(pre-release) and 3.0.19 build 136 (Latest), and includes everything in both. Drop Verify and Folder Copy Compare stay
at 3.0.19 build 136 (`RELEASE-NOTES-3.0.19-b136.md`).

This is a pre-release: an app's update check offers only the latest full release, so install it from the releases page.

## New

- **Copy Missing Files.** When the destination folder already holds some of your files and none differ, press **Start**:
  the pre-copy review says what is there and offers to copy only the rest. It never replaces a file already there. A
  file it cannot confirm as the same one is kept and listed as not copied. Start Queue and auto-advance never do this on
  their own.
- **One Proxies bar for the whole run.** It counts every source's clips from the start, moves by clip size and says so,
  for example *3 of 6 · 11% of 3.81 GB*. It is full only when the last proxy is made.
- **P5 previews are checked before they are attached.** A damaged, missing or changed preview is listed as failed with
  the reason. The archive stays complete, and **Retry Previews** makes it again.

## Fixed

- **Stopping proxies really stops them.** Ending a session, or stopping background work, left `ffmpeg` encoding until
  the clip was done, even with CopyTrust closed.
- **A folder that is already there gets a correct message.** One chosen file was compared as the whole card, and the
  message named a Resume button that was not there.
- **A name you type for a source names its folder**, even with *Preserve original folder names* on.

Help, What's New, the user guide and the testing guide cover all of this.

## What to test

- About and the window header show 3.1.5 (163).
- Copy two files and end the session. Choose those two and a third from the same folder, with the same destination, and
  press Start: **Copy Missing Files** copies only the third.
- During a long proxy, use **Stop Background Work**, then try again by quitting CopyTrust. Each time, *ffmpeg* is gone
  from Activity Monitor.
- Rows 3.28 to 3.32 of the testing guide:
  [CopyTrust_TestingGuide.pdf](../copytrust/CopyTrust_TestingGuide.pdf).

Not tested before release: stopping background work or quitting during a long proxy, and macOS 14.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
