---
name: Paced Redbubble chest swap
description: >-
  Use whenever replacing the main or chest art, or other per-product images,
  on an existing marketplace work, so a burst of image uploads does not trip
  rate limits.
---

# Paced image swap on an existing work

Replacing art on a live or draft work can re-upload into many product groups at once. A burst often trips an HTTP 429 rate limit, which may show up as a generic or "unexplained" error. This is separate from the marketplace's daily cap on new uploads.

## Before you start

1. Confirm recent image-upload requests are not already returning 429s.
2. Prefer fewer image re-uploads when you can. For a new work, copy settings from an existing work instead of doing a mass per-group replace.

## Pace

1. Replace one product group at a time.
2. Wait a few seconds between groups.
3. Pause between works. Do not chain several full multi-group swaps back to back.
4. Skip groups that should keep their existing art, per the batch brief.
5. Re-enable groups that the swap turned off in a separate, paced save, still one group at a time with a short pause.

## On the first 429 or unexplained error

1. Stop the burst immediately. Do not hammer retries in the same session.
2. Capture evidence: the exact page or endpoint, the full error text, the page state, a screenshot, any retry guidance in the response, how long the session had been open, and how many group uploads succeeded before the fail.
3. Wait 15 to 30 minutes, then test one single upload to see whether the window has cleared.
4. That wait-and-single-test is part of the current retry, not a new daily loop. If the upload is still blocked, pause automatic retries and hold until the owner says to go.
5. Write the facts to a dated note in the publisher logs and send the team lead one short summary that points at that note.
