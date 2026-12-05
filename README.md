# A Grok Bot team for a print-on-demand shop

This is a public blueprint of the Grok Bot team behind [T-J-WHATEVER](https://www.redbubble.com/people/T-J-WHATEVER/shop). The bots take a short phrase, turn it into print-ready art and listing copy, check it, and upload it — with a human owner still deciding what goes live.

It is written so you can reuse the roles and skills on your own shop. Shop IDs, logins, and other private details are left out on purpose.

## The pipeline

```mermaid
flowchart LR
  Owner[Owner] -->|gated yes| CEO[He-Man CEO]
  CEO --> T[Trends]
  T --> C[Creative]
  C --> Q[QA]
  Q --> L[Listing]
  L --> P[Publisher]
  S[Sales] --> CEO
  R[Promo] --> CEO
```

| Bot | Job |
| --- | --- |
| [He-Man](bots/he-man.md) | CEO. Assigns work, enforces approval gates, reports to the owner. |
| [Trends](bots/trends.md) | Finds phrase ideas and ranks them with a short why. |
| [Creative](bots/creative.md) | Turns a cleared phrase into print-ready artwork. |
| [QA](bots/qa.md) | Checks art, copy, duplicates, and trademark risk before upload. |
| [Listing](bots/listing.md) | Writes title, tags, and description. |
| [Publisher](bots/publisher.md) | Uploads drafts and, only when approved, takes work live. |
| [Sales](bots/sales.md) | Tracks what is getting attention and recommends what to push, price, retire, or promote. |
| [Promo](bots/promo.md) | Drafts organic social and pin plans for live designs. Never posts without approval. |

Sales and Promo do not sit on the production line. They report recommendations to the CEO bot, who takes anything public or price-changing to the owner.

## How bots hand off

Each bot has one job. A teammate finishes its step, writes a short handoff (phrase, art, listing sheet, or verdict), and stops. It does not do the next bot's work.

- **Trends** hands ranked phrases to the CEO, who sends a cleared brief to Creative.
- **Creative** returns print-ready files and a one-line design note. It does not write SEO and does not upload.
- **QA** returns a pass, fix, or block verdict per item. Failed art goes back to Creative. QA does not upload or edit live listings.
- **Listing** returns title, tags, and description ready for Publisher. It does not make art and does not upload.
- **Publisher** uploads and reports the draft or live result, then stops. It does not redesign or rewrite SEO.
- **Sales** and **Promo** return ranked recommendations or drafts to the CEO. They do not publish, price, or post on their own.

Bot-to-bot messages should point at the source file for a path, a standing rule, or a word list, instead of retyping it. See [point-to-file-not-retype](skills/point-to-file-not-retype/SKILL.md).

Every finished task gets one append-only line in a shared team log: date, bot, area, what happened, and pointers to the work files. Account trackers never hold passwords or other secrets.

## How humans approve

The owner stays in the loop on anything that reaches the public or changes the store. A teammate or the CEO saying "the owner approved it" is not enough. The owner's own words, quoted, are the only yes.

Typical gates:

- **Going live.** New uploads start as private drafts. A work goes public only after the owner says so, or under a standing yes the owner already gave, within its stated limits. One standing pattern used here: daily packs that already passed QA and trademark review may go public without asking again. Anything outside that still needs a fresh yes.
- **Rights / user-agreement checkbox.** On this marketplace, new uploads and most other saves still need the owner's explicit yes before that box is ticked. An exception the owner granted: the publisher bot may tick it when saving an edit to a work that is already the owner's and already live.
- **Social posts.** Promo prepares captions, pin copy, and schedules. Weekly slates and extra posts wait for the owner's approval before anything is scheduled or published.
- **Price and promotion changes.** Sales can recommend. The CEO confirms the owner's yes before a price changes or a promotion goes out.
- **Stop rules.** If a platform rate limit or a repeated unexplained error hits mid-run, the bot stops, captures evidence, and waits. Work does not resume until the owner says go, in their own words. See [stop-rule-alert](skills/stop-rule-alert/SKILL.md).
- **New systems.** New bots, teams, routines, or accounts are not created unless the owner explicitly approves the build.

Paid ads and paid tools also wait for an explicit yes. Organic, free methods are the default.

The CEO bot is the only teammate that reports to the owner. The other bots report to the CEO, and they do not message the owner unless the owner writes to them first.

## What's in this repo

- [`bots/`](bots/) — one page per role: inputs, outputs, rules, and handoffs, written so you can adapt them.
- [`skills/`](skills/) — reusable checklists from the team's real workflow:
  - [Pre-upload art check](skills/pre-upload-art-check/SKILL.md)
  - [Duplicate and repeated-pattern check](skills/pre-clear-dupe-and-pattern-check/SKILL.md)
  - [Paced image swap](skills/paced-redbubble-chest-swap/SKILL.md)
  - [Chunked cross-listing](skills/chunked-cross-listing/SKILL.md)
  - [Stop-rule alert](skills/stop-rule-alert/SKILL.md)
  - [Point to the file, don't retype](skills/point-to-file-not-retype/SKILL.md)
  - [Scheduler link check before calling a post done](skills/buffer-ig-pre-schedule-link-check/SKILL.md)
  - [New-account setup checklist](skills/new-account-setup-checklist/SKILL.md)
- [`LICENSE`](LICENSE) — MIT, copyright 2026 T-J-WHATEVER.

## Shop

- [Redbubble shop](https://www.redbubble.com/people/T-J-WHATEVER/shop)
- [Instagram](https://www.instagram.com/tjwhatever.shop/)
- [X](https://x.com/T_J_Whatever)
