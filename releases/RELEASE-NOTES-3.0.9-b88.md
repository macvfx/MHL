# 3.0.9 Build 88 — CopyTrust, Drop Verify and Folder Copy Compare — beta

2026-11-29 · One release carries three apps, all at 3.0.9 build 88, so each app's update check sees one version. Each app is its
own `.dmg` with its own `.sha256.txt`; one more `.dmg` holds all three. It includes everything in 3.0.8 build 87.

**CopyTrust**

## A P5 archive says video for MXF, RED and BRAW

- **`CT_KIND` (Media Kind in P5) is `video`** for MXF, R3D, BRAW, M2V, M2T, M2TS, VOB and LRF files. It said `media`, because macOS cannot
  decode them, so a camera MOV was `video` and a camera MXF was not, and a search in P5 for video missed the MXF.
- **An MXF with sound and no picture** (a P2 card keeps each sound track in its own) is `audio`.
- A still or sound format listed under External Codecs is `image` or `audio`.
- `media` is left for a single ARRIRAW or CinemaDNG frame, and for a listed format that nothing could read.
- Proxies are still `proxy` and receipts `evidence`.
- Files already archived keep the value they were archived with.

## What to test

- Archive a small verified copy with an MXF and a MOV to P5. In P5, both show Media Kind `video`, with their frame size, codec, frame rate
  and timecode.
- With proxies on, the proxy shows `proxy`; the MHL and receipts show `evidence`.
- Contact sheets, thumbnails and the metadata CSV are as they were.

**Drop Verify and Folder Copy Compare**

No change of their own; they move to 3.0.9 build 88 with CopyTrust.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
