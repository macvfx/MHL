# CopyTrust 3.1.2 — field test sheet

About an hour. Use media you can afford to lose. **You need:** two camera cards (one a DJI card, or a
copy of one, with `.MP4` and `.LRF` files); a folder holding only a few `.LRF` files copied off that
card; a test folder with three or four clips; two destination drives, one of them small enough to
fill. Proxies on, with **Create proxies** ticked on a destination. Sort off unless a row says otherwise.

## New in 3.1.2, and single files from 3.1.1

| # | Do | Expect | Result |
|---|---|---|---|
| 1 | Open **About**. | 3.1.2 (153), also in the window header. | ☐ P  ☐ F |
| 2 | Copy the **DJI card**. | MP4s get proxies, LRF files do not; the proxy row says *N LRF files not proxied: their clips get proxies*. | ☐ P  ☐ F |
| 3 | Drop the **folder of LRF files** on Sources and copy. | Each LRF gets a proxy; the proxy row says *N LRF files proxied: no matching clip in this copy*. | ☐ P  ☐ F |
| 4 | From the card, drop **one MP4 and its LRF** together and copy. | Only the MP4 gets a proxy. | ☐ P  ☐ F |
| 5 | P5 automatic archive on, **no destination** set to Archive to P5; Start. | The review shows it once, under *Check before continuing*; the banner says *1 item*. | ☐ P  ☐ F |
| 6 | **Create proxies unticked** everywhere; Start. | Said once, under *Check before continuing*. | ☐ P  ☐ F |
| 7 | **Settings ▸ Post-Copy ▸ Proxy Media**. | Says an LRF beside its clip is skipped, a lone one proxied. | ☐ P  ☐ F |
| 8 | Drop **two clips** from the test folder on Sources, together. | One tile, badge *Files*, named after the folder; hover lists both; no Eject. | ☐ P  ☐ F |
| 9 | Copy, then open the **receipt** (`Receipts/`, the `.txt`). | Only the two clips arrive; a *Chosen* line names both. | ☐ P  ☐ F |
| 10 | Add the **whole test folder** too. | Refused, with an orange note. | ☐ P  ☐ F |
| 11 | Drop two clips, **delete one in Finder**, then Start. | It is named *no longer where it was chosen*; the other copies; not clean. | ☐ P  ☐ F |

<div class="page-break"></div>

## Cards, the run, and errors it should catch

| # | Do | Expect | Result |
|---|---|---|---|
| 12 | Card mode: put in **both cards**. | Each is added as a source by itself. | ☐ P  ☐ F |
| 13 | Press **Start**. | The review opens only if it has something to say; the window moves to Transfers. | ☐ P  ☐ F |
| 14 | During the copy, put in a **third card** (or re-insert one). | Offered on Start and Transfers with **Add**; added, it joins the run and copies last. | ☐ P  ☐ F |
| 15 | During the copy, try to **remove or rename** the card being copied. | Not allowed; a card that has not started can be. | ☐ P  ☐ F |
| 16 | When all cards finish, add one more **before End Session**. | Start says *Copy N New Cards*. | ☐ P  ☐ F |
| 17 | **End Session**, with *Keep drives for the next session* ticked. | Summary stays until **Done**; the same drives are on Start afterwards. | ☐ P  ☐ F |
| 18 | Add the **small drive** as a destination for a full card. | Its tile reads *Tight* or *Won't fit* in orange or red; the review names it. | ☐ P  ☐ F |
| 19 | **Unplug a destination** during a copy. | the drive’s name, then *disconnected — will resume when reconnected*. Plug it back: the copy resumes and verifies. | ☐ P  ☐ F |
| 20 | **Pull a card** during its copy. | That card ends not clean, with a reason; the other cards carry on. | ☐ P  ☐ F |
| 21 | **Eject All** while a copy runs. | Anything still copying or verifying is left mounted and listed. | ☐ P  ☐ F |
| 22 | After a clean copy, read **Post-Copy Verification**. | The first line says the copy worked; nothing reads as a doubt about it. | ☐ P  ☐ F |

**Send back** P / F per row, and anything confusing even if it passed. For any F: a screenshot,
**Tools ▸ Export Sanitized Logs…** and that copy's receipt. Row 19 with Sort on is a known issue: test
it with Sort off.

<style>
body { font-size: 8.5pt !important; line-height: 1.3 !important; }
h1 { font-size: 18pt !important; margin-bottom: 2pt !important; }
h2 { font-size: 11pt !important; margin: 8pt 0 3pt !important; break-before: auto !important; page-break-before: auto !important; }
p { margin: 0 0 5pt !important; }
li { margin: 0 0 2pt !important; }
table { font-size: 8pt !important; width: 100% !important; margin: 4pt 0 6pt !important; }
th, td { padding: 2pt 5pt !important; vertical-align: top !important; }
td:first-child { width: 3% !important; }
td:nth-child(2) { width: 38% !important; }
td:last-child { width: 9% !important; white-space: nowrap !important; }
.guide-meta { margin: 0 0 8pt !important; padding-bottom: 5pt !important; }
</style>
