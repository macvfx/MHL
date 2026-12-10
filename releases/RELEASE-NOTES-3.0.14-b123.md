# 3.0.14 Build 123 — CopyTrust — beta (pre-release)

2026-12-10 · CopyTrust alone, as `CopyTrust-3.0.14-b123.dmg` with its `.sha256.txt`. Drop Verify and Folder Copy Compare have no
change of their own and stay at 3.0.14 build 122, on that pre-release (`RELEASE-NOTES-3.0.14-b122.md`). This build includes
everything in CopyTrust 3.0.14 build 122.

This is a pre-release: an app's update check offers only the latest full release, so install it from the releases page.

## The review before a copy, only when needed

- **Changed: the pre-copy review opens only when something needs a look**: a workflow warning, a P5 or proxies notice, active
  Camera Card exclusions, folders to create, or a drive that will be skipped for space. When it would only have said all is
  clear, Start starts the copy.
- **Settings › Post-Copy › Always show the pre-copy review** brings it back for every copy. It is off, and it is this Mac's
  choice: presets no longer switch it on.

## Setup screen

- **Changed: the source and destination tiles start level.** Simultaneously / In series is two icons in the Destinations
  header (hover for what each does). The series chain, the fastest-drive advice and a naming preset's banners sit under the
  destination tiles.
- **Changed:** the source add buttons are purple, the camera-card colour; the destination ones stay blue.
- **Changed:** a destination that fits shows only its free space, in green. Tight and Won't fit stay.
- **Changed:** long names wrap to two lines; hover for the full name and path.

## Fixes

- **Fixed: Reveal in Finder on a destination opened the top of the volume** under a naming preset. It now opens the folder the
  next card will be copied into, or the deepest part of it that exists yet, such as the project folder.
- **Fixed: the proxy-folder name check counted every file in the proxy folder**, while it counts only video on the card. It now
  counts video only, and the alert lists the files already in the proxy folder that a clip matched. If they are this card's
  own proxies from an earlier copy, they are the same clips, and Proceed Anyway is safe.

## What to test

- Start a copy with nothing to warn about: it starts with no review. Leave P5 on with no destination ticked: the review opens.
- With two destinations, both panels' tiles start at the same height.
- Under a naming preset, right-click a destination › Reveal in Finder: the project folder opens.
- Copy a card whose proxies are already in the proxy folder: the alert names them.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
