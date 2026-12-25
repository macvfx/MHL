# 3.1.6 Build 164 — CopyTrust, Drop Verify and Folder Copy Compare — beta

2026-12-24 · All three apps on one version again: `CopyTrust.dmg`, `Drop.Verify.dmg` and `FolderCopyCompare.dmg`, each
with its `.sha256.txt`, and `MediaTrustTools-3.1.6-b164.dmg` with all three. Universal (Apple silicon and Intel), signed
and notarized.

This is the **Latest** release, the one each app's update check offers. It replaces 3.0.19 build 136 as Latest and the
CopyTrust 3.1.5 build 163 pre-release, and includes everything in both.

## Fixed in 3.1.6: a folder that cannot be read

A folder the app had no permission to open, or could not read, was left out without a word. A copy could finish and pass
verification without it. Now each app says so:

- **CopyTrust** names the folder in the pre-copy review, before anything is copied, and lists it as not copied on every
  destination. Once the folder can be read, **Copy Missing Files** adds what was missed.
- **Drop Verify** ends with *Finished with a problem*, names the folder, and marks the run Partial in History.
- **Folder Copy Compare** shows the folder as different, with the reason, so two sides no longer look identical when one
  could not be read. **Generate MHL** says when the MHL is incomplete.

Folders macOS keeps locked on every drive, such as `.Trashes`, do not count as a problem.

## Coming from 3.0.19

CopyTrust has had several pre-releases since, each with its own notes in `releases/`. The main changes:

- **Copy Missing Files** (3.1.5): when a folder already holds some of your files, Start offers to copy only the rest.
- **One Proxies bar for the whole run**, and stopping proxies really stops them (3.1.5).
- **P5 previews are checked before they are attached** (3.1.5).
- **Clips that share a name are answered in one pre-copy review**, and logs can be exported before a copy (3.1.3).
- **A sort finishes properly after a drive is unplugged and reconnected** (3.1.3).
- **Copy single files**, not only folders and cards (3.1.1).
- **Two pages, Start and Transfers** (3.1.0).

Drop Verify and Folder Copy Compare change only as described above.

## What to test

- About shows 3.1.6 (164) in all three apps.
- Take away your access to one subfolder of a test folder (`chmod 000` in Terminal), then use that folder in each app: each
  names the subfolder. `chmod 755` gives the access back.
- Rows 3.28 to 3.33 of the testing guide:
  [CopyTrust_TestingGuide.pdf](../copytrust/CopyTrust_TestingGuide.pdf).

Not tested before release: a card with a real read error (tested with a folder without permission), unplugging a drive
during a sort, stopping background work during a long proxy, and macOS 14.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
