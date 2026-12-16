# CopyTrust — First Run

Cards copied to every destination at once, verified, with all artifacts, proxies and a P5
archive. Companion to the **CameraCard preset** demo.

## Run it

1. **Load the CameraCard preset** — Inline verification, all artifacts and proxies.
2. **Put the cards in** — in Card mode each is added as a source by itself.
3. **Tick the destinations**, then **Add Selected…**. Two or more is the fan-out case.
4. **Leave `Copy` on `Simultaneously`.** `In series` is the relay chain, a different job.
5. **Turn on `Create proxies` and `Archive to P5`** on each destination's tile.
6. **Turn `Auto` on** if you added more than one card.
7. **Check the tiles fit**, then **`Start`** and read the pre-copy review.

**After it starts, cards copy one at a time** — *Simultaneously* means the destinations, not the cards.
Counts are **file copies**: 47 files to two destinations counts toward 94. When copying
ends the cards are free; artifacts, proxies and P5 continue in the background, so leave
CopyTrust open. Finish with **End Session**: the summary stays on screen until **Done**.

```mermaid
flowchart TD
    A[Load CameraCard preset<br/>add cards and destinations] --> B[Copy: Simultaneously<br/>proxies and P5 per destination]
    B --> C[Tiles fit, then Start<br/>confirm the pre-copy review]
    C --> D[Card copies to every destination at once<br/>hashed and verified inline]
    D --> E{Another card?}
    E -->|Yes, Auto on| D
    E -->|No| F[Cards safe to eject<br/>artifacts, proxies and P5 continue]
    F --> G[End Session,<br/>summary until Done]
```
