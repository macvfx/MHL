# CopyTrust Quick Start

This Quick Start explains the everyday Card-mode copy: the steps on this page, and the same
workflow as a diagram on the next. For everything else, see **Help › CopyTrust Help** or the User
Guide.

CopyTrust is a beta. Test it on media you can afford to lose, and keep a separate, verified backup.

## Once, before the first copy

- **Load your house preset**, if you have one (**Preset** menu): naming, copy settings, destinations.
- **Pick what is made after the copy** in **Settings › Post-Copy**: contact sheet PDF, EXIF / media
  CSV, proxies. Card and Folder mode each keep their own choices.
- **Archiving to P5?** Add the password in **Settings › P5 Archive**, then **Test Connection**.

## Copy a card

1. **Pick Card** in the bottom bar.
2. **Put the cards in.** Each mounted camera card is added as a source by itself; remove one with
   **×**. A card put in later is offered with **Add**.
3. **Pick where it goes.** Destinations lists the mounted SAN, shares and drives, none ticked. Tick
   them, press **Add Selected…**, then on each drive choose or make the project folder and press
   **Copy Here**.
4. **Read the tiles.** Free space in green: the cards fit. **Tight** or **Won't fit**: orange or red.
   With two or more destinations the **Copy** icons choose **Simultaneously** (all at once) or
   **In series** (one after another, fastest drive first).
5. **Press Start.** The pre-copy review opens only when something needs a look: a warning,
   a folder that cannot be read, clips sharing a name, proxies, P5, a drive without room. Check it,
   then **Start Copy**, or **Copy Missing Files** if the folder already holds some of the files.
6. **Watch it run** on **Transfers**. Cards copy one at a time, each to every destination: blue is
   copied, orange verified. **Auto** starts the next card. A card marked **copied & verified** can be
   ejected. Add a card mid-copy from **Start** (⌘1).
7. **Press End Session** when every card is done. It writes the receipts, waits for contact sheets,
   proxies and P5, and keeps the summary until **Done**. The drives stay.

**Tips.** Always-connected drive: right-click it, **Never Suggest This Volume**. Not offered: the
panel header buttons. Loose files: drop them on Sources together, and only they are copied. To
tick cards yourself: **Settings › Card Copy › Suggested Volumes**.

<div class="page-break"></div>

## The workflow

```mermaid
flowchart LR
    subgraph S1 ["1 · Set up"]
        direction TB
        P["Load the house preset<br/>(once)"] --> M["Pick Card mode"]
        M --> C["Cards added<br/>by themselves"]
        C --> D["Tick destinations,<br/>Add Selected…,<br/>Copy Here"]
    end
    subgraph S2 ["2 · Check and start"]
        direction TB
        F{"Do the<br/>cards fit?"} -->|"Tight or<br/>Won't fit"| X["Add a drive, or<br/>carry on: it is skipped<br/>for that card"]
        F -->|"Fits"| N{"Two or more<br/>destinations?"}
        X --> N
        N -->|"Yes"| SW["Simultaneously<br/>or In series"]
        N -->|"No"| ST(["Start"])
        SW --> ST
        ST --> R{"Anything<br/>to review?"}
        R -->|"Yes"| RV["Read it,<br/>Start Copy"]
        R -->|"No"| GO(["Copy starts"])
        RV --> GO
    end
    subgraph S3 ["3 · Copy and finish"]
        direction TB
        CP["Card copied to every<br/>destination: blue copied,<br/>orange verified"] --> E["Copied & verified:<br/>eject the card"]
        E --> A{"Another<br/>card?"}
        A -->|"Yes, Auto on"| CP
        A -->|"No"| END(["End Session"])
        END --> DONE["Receipts written;<br/>contact sheets, proxies,<br/>P5 finish; summary<br/>until Done"]
    end
    S1 --> S2 --> S3
```
