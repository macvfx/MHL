# 3.1.2 Build 153 — CopyTrust — beta (pre-release)

2026-12-20 · CopyTrust alone, as `CopyTrust-3.1.2-b153.dmg` with its `.sha256.txt`. It follows 3.1.1 build 150
(pre-release) and 3.0.19 build 136 (Latest), and includes everything in both. Builds 151 and 152 were not published;
their changes are below. Drop Verify and Folder Copy Compare stay at 3.0.19 build 136 (`RELEASE-NOTES-3.0.19-b136.md`).

This is a pre-release: an app's update check offers only the latest full release, so install it from the releases page.

## New

- **A DJI LRF file copied without its clip gets a proxy.** An LRF next to its clip (same name, same folder, for
  example `DJI_0001.LRF` and `DJI_0001.MP4`) is still not proxied: the clip gets the proxy. An LRF copied on its own,
  or chosen without its MP4, is the only media there is, so it is proxied like any video. The activity log, the proxy
  row and the summary say which happened: *N LRF files not proxied: their clips get proxies*, or *N LRF files proxied:
  no matching clip in this copy*.

## Fixed

- **The pre-copy review says each problem once.** P5 automatic archive with no destination set to Archive to P5, and
  proxies on with no destination set to create them, were listed under both Workflow warnings and Check before
  continuing, so the banner counted two items for one. They are now listed only under Check before continuing.
- **A copy to off-site drives only** no longer asks to *Continue without making proxies*: there, no proxies is the
  preset's answer.

Help, Settings → Post-Copy → Proxy Media and the user guide say which files get proxies.

## What to test

- About and the window header show 3.1.2 (153).
- Copy a whole DJI card with proxies on: the MP4s get proxies, the LRF files do not, and the proxy row says so.
- Copy a folder of LRF files without their MP4s: each gets a proxy, and the proxy row says so.
- P5 automatic archive on, no destination set to Archive to P5: the review shows it once and the banner says 1 item.
- Settings → Post-Copy → Proxy Media: the caption says a lone LRF is proxied.

A two-page field test sheet covers these, single files, cards added during a run and the errors CopyTrust should catch:
`COPYTRUST_3_1_2_FIELD_TEST.pdf` in this folder.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
