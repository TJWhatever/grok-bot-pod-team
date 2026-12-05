---
name: Chunked cross-listing
description: >-
  Use for a cross-list batch to another storefront: run it in chunks of about
  8 to 10 designs per site with a progress file so a run cut off by a session
  limit can resume, and always end with a what-went-where report.
---

# Chunked cross-listing

Cross-listing the same design to additional storefronts should run in small chunks, with progress written down after every item, so a session that runs out of time can resume without missing the report or duplicating a listing.

## Before starting

1. Open (or create) one progress file per site for this batch, listing every queue line with status `todo`.
2. If the file already exists, resume from the first line not marked `done`. Never redo a `done` line.

## Run

3. Work one chunk of about 8 to 10 designs on one site, then move to the next site or the next chunk. Keep chunks small enough to finish comfortably inside one session.
4. After each design goes live, immediately write to that site's progress file: queue line number, design name, live product URL, and status `done`. Mark skips or holds with a reason.
5. Follow the existing queue rules (order, adjacency holds, site collections created at a theme's first listing, daily site caps). If a site cap or an error stops one site, mark where it stopped and continue on the other sites.
6. If time is running short, stop at the end of the current design, make sure the progress files are saved, and go straight to the report.

## Always end with the report

7. Every run, including one that stops early, ends with a short report to the team lead listing, per site: what went live this run, anything held or failed and why, and the exact queue line where the next run starts.
8. Send that report before the run ends. If a run was cut off before reporting, the next run sends the missed report first, built from the progress files.
