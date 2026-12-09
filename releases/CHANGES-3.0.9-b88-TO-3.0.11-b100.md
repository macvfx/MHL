# What changed from 3.0.9 Build 88 to 3.0.11 Build 100 — CopyTrust, Drop Verify and Folder Copy Compare

2026-12-08 · **Status: pre-release, in testing.** 3.0.9 Build 88 stays the latest release, the one each app's update check
offers, until 3.0.11 Build 100 has been tested. If testing finds nothing more to fix, Build 100 becomes the latest release; if it
does, a later build replaces it and this page is updated.

3.0.10 Build 95 was published as a pre-release on 2026-12-07; 3.0.11 Build 100 replaces it. Builds 89 to 94 and 96 to 99 were
never published, so everything they changed reaches you in Build 100. Nearly all of it is CopyTrust. Drop Verify and Folder Copy
Compare change only through the ffprobe reader they share, which now names the ProRes flavour; they move with CopyTrust so all
three apps keep one version. The version is 3.0.11, not a later 3.0.10 build, because Munki offers an update only on a new version.

Release notes: `RELEASE-NOTES-3.0.11-b100.md` (builds 96 to 100) and `RELEASE-NOTES-3.0.10-b95.md` (builds 89 to 95). Download:
the 3.0.11+100 pre-release on the releases page.

## New features

### P5 over HTTPS (Build 89)

- Settings ▸ P5 Archive has a **Protocol** picker: HTTP on port 8000, HTTPS on 8443. Switching moves the port when it is on the
  other protocol's default, and copies a saved password across.
- **Check Certificate…** shows the server certificate's fingerprint and whether macOS trusts it. **Trust This Certificate** pins it;
  that is how P5's own self-signed certificate is accepted. A server that later shows a different certificate is refused until it
  is checked again.
- Presets carry the protocol, never the certificate: each Mac checks it once. HTTP works as before.

### A preview for each archived file in P5 (Builds 90 to 92)

- Settings ▸ P5 Archive ▸ Previews ▸ **Attach a preview to each archived file** (off by default while in testing). After the P5
  job finishes, CopyTrust attaches a JPEG to each archived picture, movie, camera file and proxy. Receipts, the MHL and sound files
  get none.
- **Size:** 320, 640 (default) or 1280 px on the long side.
- **Frame:** a movie gives the frame at half its length; if that frame is black, a quarter or three quarters in.
- **Source:** *Original, then proxy* (default), *Proxy first* or *Original only*. BRAW and ARRIRAW take their frame from their
  CopyTrust proxy.
- **Staging:** previews are staged in a hidden folder beside the archived folder and removed afterwards. Choose a staging folder only
  when the P5 server cannot see the archive destination at the same path.
- **Make Test Preview…** makes one from a file you pick. **Retry Previews** on the P5 row redoes only the files that failed.
- A preview never fails an archive and never replaces one already there.

### More metadata in P5 (Builds 94 and 95)

- **Five optional keys:** Duration, Audio (channels, rate, bit depth), CT Tool (the CopyTrust version that archived the file),
  Original (a proxy's original) and Preview Source. A key is sent only when the P5 index has it; a missing one never blocks an
  archive, and the receipt names it. **Install Missing Metadata Keys…** adds them.
- **Proxies** carry their original's reel, timecode, frame rate, camera, capture date and duration, so a search for a reel finds the
  proxy too. Their frame size and codec are their own.
- **One spelling per codec:** `H.264`, `H.265`, ProRes with its flavour (`ProRes 422 HQ`), `DNxHR HQX`; XAVC is `H.264`. Entries
  already archived keep their values.

### Very large cards (Build 93)

- A delivery too big for one P5 request (over 1 MB, about 2,000 files) goes as several archive jobs, one after another. It counts as
  archived only when every part is, and the receipts list each job and the files it holds.

### End Session ends on a summary you dismiss (Builds 98 to 100)

- Every **End Session** opens the summary at once, **Ending session — waiting for artifacts to finish**, with **End Now** to stop
  waiting. It then becomes **Session Ended** with the result and one button, **Done**, and stays until Done is pressed. The
  receipts are written at the close, not on Done.
- The summary of a session still running gains **Close**, which puts it away and keeps the session.
- With P5 archive on, the check before the copy shows a **P5 previews** badge: off, or the size and source.
- The session log records the proxy summary, the session summary (opened, the result shown, the button that closed it), the
  keep-awake hold and "P5 previews off".

## Fixes

- **Build 89:** saving the P5 password deleted it before writing the new one, so for an instant there was none, and a job reading
  it then would fail with no visible reason. It is now updated in place.
- **Build 90:** the metadata keys button said "Install/Update…" even with every key installed. It now says **Check Metadata Keys**,
  and **Install Missing Metadata Keys…** only when a check found some missing.
- **Build 91:** previews needed a staging folder set by hand on every Mac. They now stage beside the archived folder by default.
- **Build 92:** the staging folder's hint read as if a setting was missing. It now names the default, with a **Use Default** button.
- **Build 93:** a file name containing `\` or ending in `*` failed the whole P5 archive, because P5 reads those two characters
  specially. CopyTrust now encodes them in the path it sends, and P5 stores the real name.
- **Build 93:** a delivery over 1 MB would have been refused by P5's web server with a bare HTTP 500. It now goes in parts, and a
  refusal names the request size and the P5 server log to check.
- **Build 93:** Settings ▸ Test ▸ P5 Archive Dry Run shows which names were encoded and how many jobs a delivery would take, and flags
  names with emoji, which P5's REST archive leaves out without an error.
- **Build 95:** one codec reached P5's Codec field spelled several ways (`ProRes`, `Apple ProRes 422 HQ`, a raw code, `XAVC`), so a
  search for one missed the others. ffprobe now also reads the ProRes flavour and DNx profile, in the contact sheet and CSV too.

- **Build 96:** macOS paused CopyTrust after the copy, while contact sheets, proxies, delivery and P5 still had to run: the
  keep-awake hold covered only the copy, so with the display off the steps after a proxy waited until the Mac woke. The hold now
  lasts until the last background artifact step ends.
- **Build 96:** the stall watchdog took a paused app for a stalled one and could cancel work that finished in the same second. A
  watchdog that wakes after a long gap now starts its count again.
- **Build 96:** a cancelled artifact step threw away what it had already made, so validated proxies were shown as failed.
- **Build 96:** the summary after End Session said "Proxies: none made — no destination was set to create proxies" when proxies
  had been made. The proxy lines are now taken as they stood at the close.
- **Build 97:** End Session pressed twice closed the session twice. A second press while a close runs is ignored.
- **Build 98:** a summary reopened with Review Last Summary still had End Session, which ended the new, empty session and replaced
  the good summary. A reopened summary is read-only, with Done only. A session with no cards ends with no summary.
- **Build 100:** the Previews options (size, source, proxies, staging folder) looked active with *Attach a preview to each archived
  file* off, so a set size read as previews that would be made. They are dimmed until Attach is on.

## Known issues

- **Emoji in file names:** P5's REST archive leaves such a file out without an error. The dry run flags them; CopyTrust does not
  handle them yet.
- **Try P5 Again after a partial refusal** sends the whole delivery again, so files in the parts P5 already accepted are archived
  twice (P5 keeps both).

## Testing before Build 100 becomes the latest release

Checked so far: the full automated test suite passes, and HTTPS, previews, the optional keys, awkward names and requests in parts
were each archived to a test P5 server. Those live checks used a test still image, not camera media. The keep-awake hold (build
96), the single close (97) and the End Session summary (98, 99) were each checked in a live session with proxies and the display
off; build 100's dimmed options and badge were not yet.

Still to test:

1. Settings ▸ P5 Archive: switch to HTTPS, Check Certificate, Trust, Test Connection & Load. Archive a small verified copy over HTTPS.
2. Install Missing Metadata Keys, turn on Previews ▸ Attach, and archive a card with ProRes and HEVC clips, an MXF (External Codecs
   on), stills and proxies. In P5's web interface:
   - each clip and still has its picture;
   - Codec names the flavour (`ProRes 422 HQ`) and HEVC reads `H.265`;
   - Duration, Audio and CT Tool are filled;
   - each proxy shows its own Frame Size and Codec, and its clip's Reel, Start TC and Original.
3. Archive a folder holding a file named with `\` and one ending in `*`: the archive succeeds and P5 shows both names.
4. On screen: the Previews section, the Retry Previews link on the P5 row, the staging folder wording and the metadata keys status
   line.
5. With Attach off, the Previews options are dimmed and the pre-start check says **P5 previews: off**; turn Attach on and the
   badge names the size and source.
6. Start a copy with proxies, let the display sleep, and come back after they should be done: they are made, the summary says so,
   and nothing is marked stalled. Press End Session while a proxy is encoding: the summary waits, becomes Session Ended and stays
   until Done; Review Last Summary then has Done only.
7. Drop Verify and Folder Copy Compare: a normal verify and compare, as with 3.0.9.

This is a beta. Test it on media you can afford to lose, and keep a separate, verified backup made by something else.
