# 3.0.8 Build 87 — CopyTrust, Drop Verify and Folder Copy Compare — beta

2026-11-28 · One release carries three apps, all at 3.0.8 build 87, so each app's update check sees one version. Each app is its
own `.dmg` with its own `.sha256.txt`; one more `.dmg` holds all three. Builds 83 to 86 were not published; everything in
them is here.

**CopyTrust**

## Metadata that is right with ExifTool off

- **MXF and other formats macOS cannot decode** (R3D, BRAW, ARRIRAW, MKV, and anything listed under External Codecs) now
  read the camera's sidecar and ffprobe as well as ExifTool. They used to be read by ExifTool alone, which is off by
  default, so an MXF card had only its file type. A Canon card now shows camera, lens, serial, resolution, timecode and
  codec.
- **Sound files get a metadata row**: WAV, AIFF, CAF, FLAC, MP3, M4A, and sound-library files with no extension,
  recognised from their first bytes. What other tools leave blank is read with macOS's built-in `afinfo`. They are not
  put on the contact sheet; a P5 archive marks them `CT_KIND` `audio`.
- **Fixed, from a test on real files:** with ExifTool on, an MPEG-2 MXF read 1920×1088 and an MKV's codec read
  `V_MPEG4/ISO/AVC`; AAC audio showed a bit depth of 0; and a WAV made by ffmpeg had ffmpeg's name as its firmware.

## A Tools menu

- **This Session:** Deep Compare Files, Review Deep Compare Results, Re-Verify Destinations, Retry MHL Export,
  Verify Using MHL…, Rename Bad MHL, Retry Contact Sheet — the Verify panel's checks, now findable from Help's search.
- **Check With Another App:** open this session's MHLs in MHL Verify, compare two of them there (the same card on two
  drives), check a delivered folder in Drop Verify, or compare a card with its copy in Folder Copy Compare. Comparing in
  MHL Verify needs MHL Verify 2.7.0, which is not out yet; an older MHL Verify is offered the two files to read.
- **Media and Setup:** Inspect Media File… shows what each tool reads from one file, side by side, and which value
  CopyTrust keeps. Check ffmpeg, ffprobe and ExifTool… says which copy of each tool is used for what and why, and
  **compares every ffmpeg on the Mac**, including Archiware P5's: who signed it, how it was built, 21 formats it can or
  cannot handle with the reason, and a decode test with real samples. P5's ffmpeg is built without zlib, so it cannot
  read PNG or OpenEXR and After Effects renders in PNG-in-MOV get no P5 preview. Test P5 Connection runs the Settings
  test without opening Settings.
- **Receipts and Logs:** the reveal and log-export items, moved from the Window menu.
- **Help ▸ What's New in CopyTrust** opens Help on its release notes.

## Fixed

- **Destination sort renamed files that were already in place.** A card folder named like a sort category (`AUDIO`,
  `Video`) is the same folder on a normal Mac volume, and a flatten sort renamed its files with `_2`.
- **Deep Compare Files reported a card's own MHL as missing** from the copy.
- **REDline showed as "invalid executable" on a working install**, and the tools check could hang; both are fixed.
- **Settings › Test** failed every Card-mode scenario and is fixed; it now re-verifies MHLs and deep-compares on every
  run, makes Real Media with ffmpeg, and adds Artifacts & Metadata, Awkward File Names, Card Arrived With an MHL, Resume
  After Interruption and P5 Archive Dry Run.

## What to test

- With ExifTool off, copy a card with MXF clips and open the metadata CSV: resolution, timecode and codec are filled.
- Tools ▸ Check ffmpeg, ffprobe and ExifTool…: each path says where it comes from; on a Mac with the P5 client, P5's
  ffmpeg shows PNG and OpenEXR missing, and Test Decoding with Sample Files confirms it.
- Copy a card with an `AUDIO` folder with destination sort on (flatten): the WAVs keep their names.
- Settings › Test in Card mode: every scenario passes.

**Drop Verify**

- Sound files, including ones with no extension, get a row in its metadata CSV, as in CopyTrust.
- A folder opened from another app (Open With, a drop on the Dock icon, or CopyTrust's Tools menu) is now checked; Drop
  Verify used to open and do nothing. It asks before stopping a folder it is already checking.

**Folder Copy Compare**

No change of its own; it moves to 3.0.8 build 87 with CopyTrust.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
