# coparent

A calm expense-splitting app for co-parents: log a kid expense, split it, record a payment, and get it confirmed.

## What's here

| Folder | What it holds |
| --- | --- |
| `docs/` | The product brief (`brief.md`). It's a copy of the Claude Doc, which is the source of truth. |
| `prototype/` | Design rounds from Claude Design. Each round has the canvas source (`Main.dc.html`, `canvas.json`). Reference only, not production code. |
| `app/` | The real app, built with Claude Code. Not started yet. |

## Design rounds

- **Round 1 (Dec 4, 2026):** onboarding (agreement upload, review, invite, co-parent confirms) and the money loop (home balance, add/approve/dispute expenses, record and confirm payments, free-plan limit). Live canvas: https://claude.ai/artifact/S6Hb35UmJLvPaS34AhLZyV
  - Demo link: https://michaelamaru80.github.io/coparent/ (`index.html` shows the build in an iPhone 13 frame; the build has no frame code).
  - Clickable build for reviews and demos: `prototype/round-1/co-parent-expenses-round-1-po-review-2026-12-04.html`. Download it and open it in a browser. It's not for developers: it can include changes the spec doesn't cover yet.

## Agreed product rules (round 1)

- The balance counts approved expenses only. Pending ones show as a smaller line under it.
- A disputed expense stays out of the balance until the person who logged it edits and resends it, or withdraws it.
- The payer records a payment. Only the other parent can confirm it: Received, Partially received (with amount) or Not received yet. There's no auto-confirm, and reminders continue.
- A payment pays off the oldest open expenses first, or the payer picks which ones. Any extra becomes credit.
- Setup goes live only when both parents confirm. Vague wording in the agreement is flagged for a parent to fill in, never guessed.
- Free plan: 5 expenses a month. Payments and confirmations are never capped.
