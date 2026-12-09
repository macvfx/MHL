# 3.0.10 Build 95 — CopyTrust, Drop Verify and Folder Copy Compare — beta (pre-release)

2026-12-07 · One release carries three apps, all at 3.0.10 build 95, so each app's update check sees one version. Each app is its
own `.dmg` with its own `.sha256.txt`; one more `.dmg` holds all three. It includes builds 89 to 94, which were not published, and
everything in 3.0.9 build 88.

This is a pre-release: an app's update check offers only the latest full release, so install it from the releases page.

**CopyTrust**

## P5 over HTTPS

- Settings ▸ P5 Archive has a **Protocol** picker: HTTP on port 8000, HTTPS on 8443. The port follows when it is on the other
  protocol's default, and a saved password is copied across.
- **Check Certificate…** shows the server certificate's fingerprint and whether macOS trusts it; **Trust This Certificate** pins it.
  P5 ships a self-signed certificate, so this is the usual step. A server that later shows a different certificate is refused until
  it is checked again.
- Presets carry the protocol, never the certificate: check it once on each Mac. HTTP works as before.
- Saving the P5 password updates it in place instead of deleting it first.

## A preview for each archived file in P5

- Settings ▸ P5 Archive ▸ **Previews** ▸ *Attach a preview to each archived file* (off by default while in testing). After the
  archive job finishes, CopyTrust makes a JPEG for each picture, movie, camera file and proxy and attaches it as the entry's preview
  in P5. Receipts, the MHL and sound files get none.
- Size 320, **640** (default) or 1280 px on the long side. A movie takes the frame at half its length, or a quarter or three
  quarters in when that frame is black.
- **Source:** *Original, then proxy* (default), *Proxy first* or *Original only*. A camera file macOS cannot decode, such as BRAW or
  ARRIRAW, takes its frame from its CopyTrust proxy.
- Formats are the contact sheet's: stills and movies macOS can open, and camera formats listed under External Codecs when it is on.
- Previews are staged in a hidden folder beside each archived folder, which P5 can already read, and removed afterwards. Choose a
  staging folder only when the P5 server cannot see the archive destination at the same path.
- **Make Test Preview…** makes one from a file you pick and shows it in the Finder.
- A preview never fails an archive and never replaces one already there. The P5 row counts them, the completion receipt names any
  file without one and why, and **Retry Previews** on the row redoes only those.

## Awkward file names and very large cards

- A file whose name has `\` or ends in `*` no longer fails the whole archive: P5 reads those two characters specially, so CopyTrust
  encodes them in the path it sends, and P5 stores the real name.
- A delivery too big for one P5 request (over 1 MB, about 2,000 files) goes as several archive jobs, one after another. The request
  and completion receipt list every job and which files it holds, and the card counts as archived only when all of them are.
- Settings ▸ Test ▸ P5 Archive Dry Run shows which names were encoded and how many jobs a delivery would take, and flags names with
  emoji, which P5's REST archive leaves out without an error (not handled yet).

## More metadata in P5

- **Optional keys**, sent only when the index has them: Duration, Audio (channels, rate, bit depth), CT Tool (the CopyTrust version
  that archived it), Original (a proxy's original) and Preview Source. **Install Missing Metadata Keys…** adds them; without them the
  archive goes ahead and the receipt says which were left out.
- **Proxies** carry their original's reel, timecode, frame rate, camera, capture date and duration, so a search for a reel finds the
  proxy too, and their own frame size and codec.
- **One spelling per codec** in P5's Codec field, whichever tool read the file: `H.264`, `H.265`, ProRes with its flavour
  (`ProRes 422 HQ`, `ProRes 4444 XQ`), `DNxHR HQX`; XAVC is `H.264`. Files read through ffprobe now show their ProRes flavour in the
  contact sheet and CSV too. Entries already archived keep their values.
- The metadata keys button says **Check Metadata Keys** while the keys are there, and **Install Missing Metadata Keys…** only when a
  check found some missing.

## What to test

- Settings ▸ P5 Archive: switch to HTTPS, Check Certificate, Trust, Test Connection & Load. Archive a small verified copy over HTTPS.
- Install Missing Metadata Keys, turn on Previews ▸ Attach, and archive a card with ProRes and HEVC clips, an MXF (External Codecs
  on), stills and proxies. In P5's web GUI each clip and still has its picture, Codec names its flavour, and Duration, Audio and
  CT Tool are filled; each proxy shows its own Frame Size and Codec and its clip's Reel and Start TC.
- Archive a folder holding a file named with `\` and one ending in `*`: the archive succeeds and P5 shows both names.

**Drop Verify and Folder Copy Compare**

No change of their own beyond the shared ffprobe reader naming the ProRes flavour; they move to 3.0.10 build 95 with CopyTrust.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
