---
name: Pre-upload art check
description: >-
  Use before any print-on-demand batch upload: check every design's print fit,
  padding, and color match to listing copy, and send bad art back to Creative.
---

# Pre-upload art check

Run this on every design in a batch before the publisher bot uploads. A failed design does not go out with the batch.

## Checks (per design)

1. **Print area fit** — the art sits inside the print area with no clipping on the target product or products.
2. **No extra transparent padding** — the artwork is not shrunk by large empty margins that make it look tiny on the product.
3. **Colors match listing copy** — if the copy calls for a dark garment, a dark chest print, or dark ink, the file matches.
4. **Asset matches listing** — the filename or slug and the art match the title and description for that design.

## Outcomes

- **Pass** — mark the design cleared for the publisher bot, with a short checklist note.
- **Fail** — send the design back to Creative with the exact fail reasons. Do not upload it. If the fail looks systemic (the same issue on many items), hold the whole batch. Otherwise clear the passes and hold only the fails.

## Log

Write a short per-batch check file (pass or fail per design, plus reasons) before the upload handoff.
