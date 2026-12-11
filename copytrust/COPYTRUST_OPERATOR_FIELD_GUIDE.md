# CopyTrust — Operator Field Guide

A short, field-facing summary of what CopyTrust does and how to confirm a copy is
trustworthy on set or in the office. For the full walkthrough see
[CopyTrust_UserGuide.md](CopyTrust_UserGuide.md); for relay strategy see
[CopyTrust_WorkflowGuide.md](CopyTrust_WorkflowGuide.md).

**3.0.15 build 127 is a BETA pre-release** (3.0.9 build 88 is the latest full release) — test on media you can afford to lose, and keep a separate verified backup made by other software such as Archiware P5. Version history is
in [the release notes](../releases/README.md).

> **Check the confirmation before a copy starts.** It shows the active mode
> (Card / Folder), verification level, artifact settings, and either **Proxy: Off**
> or the chosen codec, scale and Final Cut folder. If you meant a Card copy, make
> sure it does not say **Folder** — Folder mode uses Quick verification and skips
> the contact sheet.

> **Archiware P5 archive is a controlled beta.** Use expendable fixtures, Full or
> Inline verification, a non-deleting plan, and a path the selected P5 client sees
> at the same absolute location. Review the request JSON and the P5 Web job; after
> a restore, verify against the preserved capture MHL.

---

## What CopyTrust does

Camera-card ingest with a selectable verification chain: use **Full or Inline** for
hash verification plus an industry-standard MHL, or **Quick** for destination
existence and size verification without hashes.

| Capability | What it gives the operator |
|---|---|
| Multi-source, multi-destination copy | Offload several cards to several drives in one pass |
| Several cards in one run | Cards copy one at a time; the queue row lists every card with its own bar and status. The `Copy` switch describes the destinations, not the cards |
| Queued / walk-away sessions | Stage cards and destinations, start, walk away, return to verified results |
| Per-destination preflight | Free space, write permission, and reachability checked before copy |
| Verification levels | **None / Quick** (size) **/ Full** (xxHash64) / **Inline** (hash during copy) |
| MHL generation | MHL v1.1 written per destination in Full/Inline modes; Quick has no content hashes and intentionally writes no MHL. Reads classic v1.x **and ASC MHL v2.0** |
| Copy switch | With two or more destinations, `Simultaneously` or `In series` — then one button, always **Start** |
| Relay chain (`A → B → C`) | Fast first copy (card → SSD), then downstream copy (SSD → NAS) from the verified local copy — frees the card sooner. Set the `Copy` switch to `In series` and press `Start` |
| Interrupted-job recovery | On launch, a job still marked running is checked against the destination's manifests — one that actually finished is completed and the chain resumes at the next stop |
| Resumable ingest | Cancelled or partially-failed runs resume without recopying verified files |
| Destination Sort (optional) | Reorganizes the copy into type folders (JPG / RAW / Video / …) **after** the trust chain is sealed |
| Receipts & artifacts | JSON + TXT receipts, per-copy log, session manifest, optional contact-sheet PDF, EXIF CSV, HTML directory tree |
| Proxy media (beta) | Optional H.264/HEVC MOV at 12.5%, 25%, or 50%; display-rotation-aware scaling; source-aware color handling; live progress; optional dated Final Cut layout; JSON/TXT/LOG validation evidence |
| Provenance | `<folder>_provenance_<stamp>.json` records the settings used and the source→destination file mapping |
| Space planning and a copy map | With several cards and several drives, a card that does not fit a drive is skipped for that drive whole and recorded in a copy map; **Copy to N missing** tops it up later |
| Volumes and guarded eject | Every mounted volume is listed and marked Source or Destination; eject is refused during use and asks first otherwise; **Eject All** offers every safe volume |
| Remote notifications | Optional push (Pushover) or JSON webhook when a run finishes, a copy fails or a drive needs you; counts only, never names or paths |
| Live progress (3.0) | Optional: numbers and fixed words only, sent every few seconds to a CopyTrust Monitor on your network so someone away from the Mac can see what is running, when it should finish and whether anyone is needed |
| Safe-to-eject + auto-eject | Eject is gated on the selected copy/verification workflow completing; Full/Inline also require their MHL |
| Card-reader turnover | Eject a trusted completed card, insert and name the replacement, and keep the same run moving while earlier proxies, reports or P5 continue |

---

## Field test — confirm a copy in 2 minutes

After a **Full or Inline** copy completes, on the destination drive:

1. **Media is there** — the subfolder (e.g. `A001_2026-06-14`) holds your files and they open.
2. **One MHL at the root** — exactly one `*.mhl` in the destination subfolder root.
3. **Receipts folder** — `Receipts/` inside the delivery holds files named `<delivered folder>_<kind>_<stamp>` (from 2.9.8; earlier builds used `ingest_*`, `SESSION_MANIFEST_*` and `PROVENANCE_*`, and those deliveries are still read):
   - `…_log_….log` (per-copy log with a header: app/build, macOS, host, session tag, source)
   - `…_receipt_….json` + `….txt` (receipt)
   - `…_manifest_….json`
   - `…_provenance_….json`
4. **Verify it** — drag the `.mhl` back into CopyTrust (or verify with **MHL Verify**); it should report **all files matched**, 0 missing.
5. **Health verdict** — the Session Summary shows a green/clean health verdict (or clearly-labelled warnings). After **End Session** it waits for proxies, contact sheets and P5, then stays on screen as **Session Ended** until you press **Done** (3.0.11); read the Proxies line there before you go.

If verification reports files missing on a copy you believe is good, and **Destination
Sort was on**, update — the current release verifies against the delivered (sorted) layout.

For a Quick copy, confirm the files, clean Session Health result, receipt/log, and
enabled descriptive artifacts. No MHL is expected because Quick does not calculate
content hashes.

For an `.fcpbundle` or another macOS package root, confirm
the `Receipts` folder and any proxy folder are **beside** the package, not inside
it. Ordinary folder copies retain their existing internal receipt placement.

---

## Pre-shoot smoke test (optional)

Before relying on a new build or a new machine:

- Copy one small card to two destinations (one APFS, one exFAT) with **Full** verification.
- Confirm all the receipt files above appear on **both** destinations (exFAT included).
- Eject the trusted completed card, reuse its reader for another card, and confirm the replacement
  joins the same run and starts without waiting for earlier proxy, report or P5 work.
- Cancel a copy mid-run, then **Resume** — verified files are reused, not recopied.
- Run a relay chain (`card → SSD → NAS`): add the destinations in order, set the `Copy`
  switch to `In series`, press `Start`, confirm the pre-copy review appears, and confirm
  both legs copy and verify.
- Quit CopyTrust mid-chain, relaunch, and confirm a leg that had already finished is
  recorded complete and the chain resumes at the next stop rather than reopening stuck.

---

## Artifact test (contact sheet PDF / EXIF CSV / HTML tree)

Artifacts are optional and some depend on external command-line tools. Verify they
generate before relying on them on a job.

1. **Install the helper tools you need** (Homebrew, or point CopyTrust at them in
   Settings):
   - `exiftool` — richer EXIF metadata for the CSV and pro/unsupported formats
   - `ffmpeg` — contact-sheet thumbnails for MXF and **any file extension you add that ffmpeg can decode** (the `Settings > External Codecs` ffmpeg panel has an editable File extensions list — defaults include `mxf`, `m2v`, `m2ts`; add others such as DJI `lrf` low-res files)
   - `redline` (REDline) — contact-sheet thumbnails for R3D
   - HTML tree output is native; no external `tree` command is required
   *(Install only what your media needs — e.g. REDline only for RED jobs.)*
2. **Configure the artifact options** in `Settings > Post-Copy` (per Card / Folder
   mode): enable Contact sheet PDF, EXIF CSV, and/or HTML directory tree, choose Project summary index, One HTML per top-level folder, or Entire project, and under
   `Settings > External Codecs` enable ExifTool / external thumbnail codecs and
   `Auto-Detect` (or `Browse…`) each tool.
3. **Run a Folder-mode copy with Quick verification** and let its copy + size check finish.
4. **Confirm the artifacts appear** in the destination (and `Receipts/`):
   - Contact sheet **PDF** — and that it **auto-opens** when configured to
   - EXIF **CSV**
   - **HTML** directory tree
   - Pro-format thumbnails render (not placeholders) for MXF, R3D, and any
     extension you've added to ffmpeg's list (e.g. DJI `lrf`) when the matching
     tool is enabled.
5. **Confirm all three artifact rows stop** at done, failed, skipped, or
   **Nothing to do** — no row should spin after the artifact task finishes.
6. Repeat with Full or Inline verification and confirm the normal hash-backed MHL
   is also present.

Artifacts run as background work after the selected verification is sealed, so a
missing or failed descriptive artifact never invalidates the copy. These artifacts are
built from a delivered-file inventory; Quick mode does not invent hashes.

For the proxy beta, test both codecs with expendable media first. Real
automated encodes cover MOV and MXF; broader input support depends on the
packaged ffmpeg decoder. Confirm the pre-copy choice, live progress, exact
original basename with `.mov`, and matching proxy JSON/TXT/LOG evidence.

---

## Known issues — Destination Sort only

These affect the optional **sort** step. The copy / verify / MHL trust chain is never
affected — your integrity proof is valid in every case.

1. **Relay chains sort only the final destination** *(known limitation, for now).*
   With a relay-chain queue and sort enabled, intermediate destinations keep their
   original layout. If you need every copy sorted, use a non-relay multi-destination
   session (each destination sorts independently).
2. **A destination disconnect *during* the sort can re-run it** *(bug).* If a drive
   drops while files are being sorted and you reconnect it, the sort may re-run over a
   partially-sorted folder (Flatten mode can create `…_2` duplicates). Workaround:
   don't unplug the destination until the post-copy sort/artifact step reports complete.

See the User Guide → **Destination Sort → Known Issues** for detail.
