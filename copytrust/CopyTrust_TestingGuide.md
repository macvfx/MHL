# CopyTrust testing guide

**For:** CopyTrust **3.1.6 (build 164)**, on your own Mac and on Macs it has never run on.
**Revised:** 2026-12-24

This is the one to use for the current release. It has four parts:

1. **A Mac it has never run on**: installing, first launch, permissions, the built-in self-test.
2. **The standard workflow**: one card to two drives, start to finish, and the variations most
   people use (several cards, a relay, Folder mode, single files).
3. **New in 3.1.0 to 3.1.6**: the Start and Transfers pages, single files, LRF proxies, the
   pre-copy review, clips that share a name, a drive unplugged during the
   sort, the log's copy line, previews in P5, the Proxies bar.
4. **Errors it should catch**: a drive that is too small, a drive or card pulled out, a folder that
   already exists, a file gone before Start.

Parts 1 and 2 take about an hour on a new Mac. Part 3 is the short list if you have tested 3.1.2
already: rows 3.15 to 3.33. Part 4 needs a drive you can fill and unplug.

**You need:** media you can afford to lose. Two camera cards (one a DJI card, or a copy of one, with
`.MP4` and `.LRF` files); a folder holding a few `.LRF` files copied off that card; a test folder
with three or four clips; two destination drives, one small enough to fill (a disk image works). Not
a client's drive.

**Mark each row P (passed), F (failed) or S (skipped).** A row left blank is skipped, not passed.
Note anything confusing even when it passed: a passing row with an odd word in it is worth a line.

**Sort off** unless a row says otherwise. Rows 3.24 and 3.25 turn it on.

<div class="page-break"></div>

## Part 1 — A Mac it has never run on

| # | Do | Expect | Result |
|---|---|---|---|
| 1.1 | Open the DMG, drag CopyTrust to Applications, open it. | Opens with no warning about an unidentified developer. | ☐ P ☐ F ☐ S |
| 1.2 | **CopyTrust ▸ About CopyTrust**. | 3.1.6 (164). The window header shows the same build. | ☐ P ☐ F ☐ S |
| 1.3 | Read the **What's New** panel that opens. | Opens once; a *New in 3.1.6* line, then a short What to test list. Quit and reopen: it does not open again. | ☐ P ☐ F ☐ S |
| 1.4 | Allow notifications when macOS asks. If it asks to let CopyTrust use files on a removable or network volume, allow that too. | Each prompt appears once. Note which ones appeared, and when. | ☐ P ☐ F ☐ S |
| 1.5 | **Help ▸ CopyTrust Help**. | Opens on Quick Start, seven steps. | ☐ P ☐ F ☐ S |
| 1.6 | **Settings ▸ Self-Test**: run **Basic Copy**, **Single Files**, **Damaged Copy Is Caught**, **Resume After Interruption** and **Hidden, Empty and System Files**. | Each passes, and says what it checked. A failure names the file and the reason. | ☐ P ☐ F ☐ S |
| 1.7 | **⌘+** twice, then **⌘0**. | Text, controls and the window grow together; ⌘0 returns to Standard. | ☐ P ☐ F ☐ S |
| 1.8 | **CopyTrust ▸ Check for Updates…** | Does not offer a version older than 3.1.6. | ☐ P ☐ F ☐ S |

If you use a house preset, load it now (bottom bar, **Preset**) and note what it brought: the
destinations it staged, P5 and proxy choices, naming.

<div class="page-break"></div>

## Part 2 — The standard workflow

### One card to two drives: setting up and copying

| # | Do | Expect | Result |
|---|---|---|---|
| 2.1 | Card mode (bottom bar). Put in a camera card. | Added as a source by itself, with its type, size and file count. | ☐ P ☐ F ☐ S |
| 2.2 | Look at Destinations. | Your drives and shares listed, nothing ticked. This Mac's disk and the card are not offered. | ☐ P ☐ F ☐ S |
| 2.3 | Tick two drives, **Add Selected…**, pick or make a folder on each, **Copy Here**. | Two destination tiles; free space in green, or **Tight** / **Won't fit**. | ☐ P ☐ F ☐ S |
| 2.4 | Read the **Copy** switch and the line under the tiles. | Two orange icons. **Simultaneously** reads `Card → Drive A, Drive B (at the same time)`. | ☐ P ☐ F ☐ S |
| 2.5 | Press **Start**. | The review opens only if it has something to say. The window moves to **Transfers**. | ☐ P ☐ F ☐ S |
| 2.6 | Watch Transfers. | Overall percent, speed, time left; one row per drive; files ticking from blue arrow to green check. The Transfers button reads *Copying 1 of 1*. | ☐ P ☐ F ☐ S |
| 2.7 | Wait for the card to finish. | A tile with a green thumbs-up; its status icons are green once proxies and reports finish. | ☐ P ☐ F ☐ S |

<div class="page-break"></div>

### Reading the result

| # | Do | Expect | Result |
|---|---|---|---|
| 2.8 | Right-click the tile ▸ **Reveal** on each drive. | The card's folder, an `.mhl` at its top (Inline or Full verification), and a `Receipts` folder holding the `ingest_….json`, `ingest_….log` and the manifest. Nothing loose at the top of the drive. | ☐ P ☐ F ☐ S |
| 2.9 | Open the contact sheet PDF, the CSV, and a proxy. | Present where **Settings ▸ Post-Copy** says they are made. The proxy plays. | ☐ P ☐ F ☐ S |
| 2.10 | **Copy map** (line above the tiles). | The card against both drives, both *verified*, nothing owed. | ☐ P ☐ F ☐ S |
| 2.11 | Eject the card from its tile. | Ejects with no warning, since it has two verified copies. | ☐ P ☐ F ☐ S |
| 2.12 | **End Session**. | The summary stays until **Done**: copy health, artifacts, proxies. After Done the window is back on **Start**, with the two drives kept. | ☐ P ☐ F ☐ S |

<div class="page-break"></div>

### Variations most people use

| # | Do | Expect | Result |
|---|---|---|---|
| 2.13 | **Several cards**: put in two or three cards, auto-advance on, Start, walk away. | They copy one after another with no dialog waiting. Transfers reads *Copying 2 of 3*, then *3 done*. | ☐ P ☐ F ☐ S |
| 2.14 | **A relay**: switch **Copy** to **In series**, Start. | The line reads `Card → Drive A → Drive B`; the card is read once and Drive B is copied from Drive A. | ☐ P ☐ F ☐ S |
| 2.15 | **Folder mode**: switch to Folder, add a test folder, Start. | No card is added by itself; the folder copies like a card. | ☐ P ☐ F ☐ S |
| 2.16 | **Single files**: drop two clips from the test folder on Sources, together, and copy. | One tile with a *Files* badge; only those two arrive. | ☐ P ☐ F ☐ S |
| 2.17 | **Stop and resume**: **Cancel Copy** half way, then **Resume**. | Asks first. Resume carries on; files already done are not copied again. | ☐ P ☐ F ☐ S |
| 2.18 | **P5**, if you archive to P5: tick **Archive to P5** on one drive and copy. | The tile's P5 icon goes green; a failed job offers **Try P5 Again**. | ☐ P ☐ F ☐ S |

<div class="page-break"></div>

## Part 3 — New in 3.1.0 to 3.1.6

### Start and Transfers (3.1.0)

| # | Do | Expect | Result |
|---|---|---|---|
| 3.1 | During a copy, **⌘1** and **⌘2**. | Switches between Start and Transfers; the copy carries on. | ☐ P ☐ F ☐ S |
| 3.2 | During a copy, put in another card. | Offered on both pages as *1 more card mounted*, with **Add**. Never added by itself. Added, it joins the run and copies last. | ☐ P ☐ F ☐ S |
| 3.3 | During a copy, try to remove or rename the card being copied, then a card not yet started. | The first is greyed out; the second can be. | ☐ P ☐ F ☐ S |
| 3.4 | During a copy, look at Destinations and the bottom bar. | *Drives are locked while this run is open*; Card / Folder becomes a locked label at the top right; Load preset is disabled. | ☐ P ☐ F ☐ S |
| 3.5 | Close the window during a copy, then the menu bar's **Show CopyTrust**. | Opens on Transfers. | ☐ P ☐ F ☐ S |
| 3.6 | After all cards finish, add one more **before End Session**. | Start says it will copy the new card, and copies only that one. | ☐ P ☐ F ☐ S |
| 3.7 | **End Session** with *Keep drives for the next session* unticked. | The drives leave Start at once. | ☐ P ☐ F ☐ S |

### Single files (3.1.1)

| # | Do | Expect | Result |
|---|---|---|---|
| 3.8 | Drop two clips together; hover the tile. | Named after their folder, *2 chosen files from …*; hover lists both; no Eject offered. | ☐ P ☐ F ☐ S |
| 3.9 | Drop a hidden file with a clip, with Skip hidden files on. | Both copied: choosing it is the instruction. | ☐ P ☐ F ☐ S |
| 3.10 | Copy, then open the `.txt` receipt in `Receipts/`. | A *Chosen* line under the source, naming both. | ☐ P ☐ F ☐ S |
| 3.11 | Add the whole test folder as well. | Refused, with an orange note. | ☐ P ☐ F ☐ S |

<div class="page-break"></div>

### LRF proxies and the review (3.1.2)

| # | Do | Expect | Result |
|---|---|---|---|
| 3.12 | Copy the **DJI card**, proxies on. | MP4s get proxies, LRF files do not; the proxy row says *N LRF files not proxied: their clips get proxies*. | ☐ P ☐ F ☐ S |
| 3.13 | Drop the **folder of LRF files** on Sources and copy. | Each LRF gets a proxy; the row says *N LRF files proxied: no matching clip in this copy*. | ☐ P ☐ F ☐ S |
| 3.14 | Drop **one MP4 and its LRF** together and copy. | Only the MP4 gets a proxy. | ☐ P ☐ F ☐ S |
| 3.15 | P5 automatic archive on, **no drive** set to Archive to P5; Start. | Asked once: *P5 archive is on, but no destination is set to archive*, with the choices under it. | ☐ P ☐ F ☐ S |
| 3.16 | Proxies on, **Create proxies** unticked on every drive; Start. | Asked once: *Proxies are on, but no destination is set to make them*, with the choices under it. | ☐ P ☐ F ☐ S |

<div class="page-break"></div>

### Names and logs (3.1.3)

| # | Do | Expect | Result |
|---|---|---|---|
| 3.17 | Proxies on. Stage **two cards with the same clip names** (copy one card folder twice, under two names, and change one clip). Start. | One review, no alert before it. *Rename and copy* is already chosen, with one name shown before and after. No scroll bar. | ☐ P ☐ F ☐ S |
| 3.18 | **Cancel**. Start again, press **Esc**. Start again, use the close button. | Each closes the review. Nothing is copied and no card is set to rename. | ☐ P ☐ F ☐ S |
| 3.19 | Start, keep *Rename and copy*, **Start Copy**. | Both cards copy, asked once. Copies and proxies carry the prefix and match each other. | ☐ P ☐ F ☐ S |
| 3.20 | The same two cards in a new session, *Copy with original names, no proxies*. | Copied with their own names; no proxies for either; the proxy row says it was chosen. | ☐ P ☐ F ☐ S |
| 3.21 | Before any copy: **Tools ▸ Receipts and Logs ▸ Export Sanitized Logs…**, then the same from **Export Logs** in the review. | Both save. Search them for your folder, drive and project names: none are there. | ☐ P ☐ F ☐ S |
| 3.22 | Copy a folder that holds a **symbolic link** (Terminal: `ln -s`), then open the `.txt` receipt. | A *Links* line names it, and it is not on the drive. An exFAT card also gets a *._ files* line if it has any. | ☐ P ☐ F ☐ S |
| 3.23 | Add a **Final Cut Relink Aliases** folder as a source, if you have one. Start. | The review warns that it holds links, not footage. Cancel. | ☐ P ☐ F ☐ S |

<div class="page-break"></div>

### The sort, Help, the copy line, P5 previews and the Proxies bar (3.1.3 to 3.1.5)

| # | Do | Expect | Result |
|---|---|---|---|
| 3.24 | **Destination Sort on**, a card with many files. **Unplug the drive while it says Sorting**, then plug it back. | The card says it is waiting for the drive. Then the sort finishes by itself, and the artifacts follow. | ☐ P ☐ F ☐ S |
| 3.25 | Look in the folder from 3.24, then **Tools ▸ Verify Using MHL…**. | Every file once, in its type folder, no `_2` copies. The MHL passes with nothing missing. | ☐ P ☐ F ☐ S |
| 3.26 | **Help ▸ CopyTrust Help ▸ Troubleshooting**. | *Clips that share a name* describes what you saw in 3.17 to 3.20. | ☐ P ☐ F ☐ S |
| 3.27 | During a copy, watch the activity log beside the window (3.1.4). | The copy line starts with the window's big percentage, give or take a few seconds, then *card written*, *checked*, and the file copies written and checked. | ☐ P ☐ F ☐ S |
| 3.28 | If you archive to P5: **Settings ▸ P5 Archive ▸ Previews** on, a **test plan that does not delete files**, a few clips; copy and archive (3.1.5). | The P5 row counts the previews and ends with, for example, *previews 3 of 3*. Each picture shows in P5. No `.CopyTrust-P5-staging` folder is left on the drive. | ☐ P ☐ F ☐ S |
| 3.29 | Proxies on, two sources: the first with a few short clips, the second with one long clip. Press Start and watch the **Proxies** bar (3.1.5). | It starts at 0 of every clip in both and names their total size, for example *3 of 6 · 11% of 3.81 GB*; it moves slowly while the long clip is made, never steps back, and is full only when the last proxy is made. | ☐ P ☐ F ☐ S |
| 3.30 | While a long proxy is being made, end the session without waiting, or use **Stop Background Work**. Then open Activity Monitor and search for *ffmpeg* (3.1.5). | No ffmpeg from CopyTrust is running, and no `.partial.mov` file is left in the proxy folder. | ☐ P ☐ F ☐ S |

<div class="page-break"></div>

### A folder that is already there (3.1.5)

| # | Do | Expect | Result |
|---|---|---|---|
| 3.31 | Choose two files from a folder, copy them and end the session. Choose the same two and a third, same destination, and press **Start**. In the review, press **Copy Missing Files** (3.1.5). | The note beside Start says *2 of 3 files already there*. The review says the same and names the third. Only the third is copied; the first two keep their dates, and the new MHL lists all three. | ☐ P ☐ F ☐ S |
| 3.32 | Choose only a file that is already in the folder. Read **Why?**, then type a new name for the source (3.1.5). | Start is off. It says the folder already holds the file you chose. With the new name, Start is available and the folder has that name. | ☐ P ☐ F ☐ S |

### A folder that cannot be read (3.1.6)

| # | Do | Expect | Result |
|---|---|---|---|
| 3.33 | In a test folder with clips, take away your access to one subfolder (`chmod 000` in Terminal). Add the test folder and press **Start**. Continue, let it finish, then give access back (`chmod 755`), end the session, add the folder again, press **Start** and use **Copy Missing Files**. | The review names the subfolder. The finished copy has the other files and says the subfolder could not be read, on every destination. After access is back, only its files are copied, and that copy is clean. | ☐ P ☐ F ☐ S |

<div class="page-break"></div>

## Part 4 — Errors it should catch

Each of these should end with CopyTrust saying what happened in plain words, nothing half-written
left behind without a name, and the card not called clean when it is not.

### Space

| # | Do | Expect | Result |
|---|---|---|---|
| 4.1 | Add the **small drive** as a second destination for a card bigger than its free space. | Its tile reads **Won't fit** in red (or **Tight** in orange). Start is still enabled; the review names the drive, *free* and *needed*. | ☐ P ☐ F ☐ S |
| 4.2 | Start. | The card goes whole to the big drive and **nothing at all** to the small one. The copy map says *skipped: no room*. | ☐ P ☐ F ☐ S |
| 4.3 | Try to eject the card. | Asks first: it is short of the preferred two copies because of space. Auto-eject leaves it in. | ☐ P ☐ F ☐ S |
| 4.4 | Free space on the small drive, then right-click the tile ▸ **Copy to 1 Missing Drive**. | Copied there under the same folder name; the big drive is left alone; the copy map shows nothing owed. | ☐ P ☐ F ☐ S |
| 4.5 | Stage a card with **only** the small drive. | Nothing written; *No destination has room for it … Nothing was written*; the card can be resumed. | ☐ P ☐ F ☐ S |

<div class="page-break"></div>

### Something pulled out

| # | Do | Expect | Result |
|---|---|---|---|
| 4.6 | **Unplug a destination** during a copy. | The drive's name, then *disconnected — will resume when reconnected*; a notification. Start is blocked with the drive named. | ☐ P ☐ F ☐ S |
| 4.7 | Plug it back. | The copy resumes by itself and verifies. Files already verified are not copied again. | ☐ P ☐ F ☐ S |
| 4.8 | **Pull a card** during its copy. | That card ends not clean, with a reason; the other cards carry on. | ☐ P ☐ F ☐ S |
| 4.9 | **Eject All** (Volumes header) while a copy runs. | Anything copying, verifying or still writing proxies is left mounted and listed with the reason. | ☐ P ☐ F ☐ S |
| 4.10 | Quit CopyTrust during a copy, then reopen it. | Starting the same card again to the same drives copies it again, replacing any half-written file. Nothing half-written is called copied. | ☐ P ☐ F ☐ S |

<div class="page-break"></div>

### Folders and files

| # | Do | Expect | Result |
|---|---|---|---|
| 4.11 | Give two cards the same name (rename one tile), same drives. | Start blocked: an orange **Start blocked** chip; **Why?** names both cards. | ☐ P ☐ F ☐ S |
| 4.12 | Copy a card into a folder that already holds a different copy of that name. | Blocked before anything is written; says it is another card's folder, not a resume. | ☐ P ☐ F ☐ S |
| 4.13 | Drop two clips, **delete one in Finder**, then Start. | It is named *no longer where it was chosen*; the other copies; the result is not clean. | ☐ P ☐ F ☐ S |
| 4.14 | Put a card reader on a hub or a USB 2 port. | The source tile says *USB 2.0* in orange with what to try. The copy is not blocked. | ☐ P ☐ F ☐ S |
| 4.15 | After a clean copy, run a check from the **Tools** menu. | The first line says the copy worked; nothing reads as a doubt about a clean copy. | ☐ P ☐ F ☐ S |
| 4.16 | On a laptop, unplug the power during a long copy. | A battery chip at the right of the bottom bar; a banner only if the battery will not last. Nothing stops the copy. | ☐ P ☐ F ☐ S |

## What to send back

1. P / F / S for every row, and the Mac (model, macOS version) for each set of results.
2. For every F: a screenshot, **Tools ▸ Export Sanitized Logs…**, and that copy's receipt
   (right-click the card tile ▸ Reveal ▸ Receipts & Artifacts).
3. Anything confusing, even where the row passed.

**Sanitized** logs replace names and paths; the originals are left untouched. Use the plain
**Export Logs…** only if asked.

## Deeper checks, when you need them

This guide covers what most people use. For a facility with a house naming convention, P5 in
detail, or capacity edge cases, a longer field checklist, available on request, keeps the long checks: sections A–G
(enforced naming, delivery folders, proxies-only drives, P5 requests, an unattended queue), J
(space and topping up) and I (Interface Size). `COPYTRUST_WORKFLOW_QA_MATRIX.md` is the
feature-by-feature matrix.
