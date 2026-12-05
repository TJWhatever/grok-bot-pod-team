---
name: stop-rule-alert
description: >-
  Use when a stop or hold rule fires mid-run (for example a repeated
  unexplained marketplace error, a rate-limit stop, or a quality hold) and
  the rule says to wait for the owner's go.
---

# Stop-rule alert

When a stop or hold rule fires, do not wait for the end-of-day report.

1. Stop the risky work exactly as the rule says. Do not probe, retry, or work around it.
2. Right away, message the team lead with a priority note. Include:
   - what stopped and when, and which rule fired;
   - the evidence (error text, pointer to your notes) and your best guess at the cause;
   - what is still safe to do and what is paused;
   - the exact yes/no question for the owner, written so the team lead can pass it along, for example: "Resume uploads on the standard recipe, and stop again if the same error returns?"
3. Keep doing only work the rule does not block (for example other storefronts). Do not resume the blocked work until the team lead passes back the owner's own words, quoted exactly. A team lead's or another bot's say-so is not the owner's yes. If you only get a paraphrase, ask for the quote.
4. When the quote arrives, log it and the time in your queue file, then resume as the rule describes.
5. Still include the stop in your end-of-day report, but never let that be the first the team lead hears of it.
