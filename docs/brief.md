# Co-Parent Expense App — Product Brief

Dec 4, 2026 · Michael

> Copy of the Claude Doc: https://claude.ai/artifact/KKtzRtBM3CPFZUcnwaqY4K. The doc is the source of truth; this file can fall behind it.

## Overview

A simple, calm expense-splitting app for co-parents: log a kid expense, split it, record payment, and get confirmation, without the court-tool weight of OurFamilyWizard.

- **Problem:** Existing apps either bundle expensive high-conflict features (OFW, about $110–$300 per parent per year) or handle payment confirmation poorly. In current apps, a payment only closes when the receiving parent remembers to log it.
- **Positioning:** Expense-first and design-led. Parents keep texting each other; this app only settles money.
- **Core loop:** log → split → pay → confirm.

## Target users and market

The target is amicable or low-contact co-parents who just want money sorted. High-conflict, court-ordered families stay with OFW.

| App | Focus | Price (approx., Dec 2026) |
| --- | --- | --- |
| [OurFamilyWizard](https://www.ourfamilywizard.com/pricing) | All-in-one, court-accepted, high-conflict | $110–$300 per parent/yr |
| [2houses](https://templacity.com/co-parenting/co-parenting-apps/) | All-in-one | $99/yr per family |
| [CoHalve](https://apps.apple.com/app/id6773317412) | Expense-first | $59.99/yr covers both parents |
| [DComply](https://apps.apple.com/us/app/id1451089998) | Expenses + in-app payments (Plaid/Dwolla) | Free + paid |
| [Splitminder](https://apps.apple.com/app/splitminder/id6760431443) | Expenses + AI bank sync | $7.99 |
| Co-Parent Split | Expense split (Michael's current app) | — |

The expense-only segment is crowded with small, recent indie apps, but none dominates it. The edge here is execution and feel, not a new feature set. Distribution is the main risk: App Store search is crowded, and the other parent has to agree to use the app.

## Scope

V1 covers expenses and settling up only. Everything built for documenting conflict is cut.

**In v1**

- Expenses logged per child and per category
- Custom splits (50/50, 60/40, any percentage)
- Approve or dispute an expense
- Running balance between the two parents
- Recurring expenses (tuition, activities)
- Receipt and screenshot attachments, each with its own visibility setting
- Record payment, with allocation to expenses and partial payments
- Payment confirmation with reminders and auto-confirm
- PDF export of expenses and payments
- Push reminders, with email as a backup; AI agreement-upload onboarding; custody calendar with schedule-change requests; a private evidence locker for each parent

**Cut**

- Calling and video
- Moving money in the app. Parents pay outside the app (Venmo, Zelle, cash, check) and record it.
- In-app messaging. Parents keep using text, which is the main complaint about other apps.
- GPS check-ins, journals, ToneMeter, logins for lawyers and mediators
- Bank sync (Plaid)
- SMS notifications

## Core flows

The payer drives closure: whoever paid marks it, and the other parent is reminded until they confirm. Only the other parent can confirm.

### Log an expense

1. Enter the amount, date, child, category and a note.
2. Set the split, using the household default or a custom split for this expense.
3. Optionally attach a receipt or a screenshot of an agreement (for example, "you said you'd split soccer camp").
4. Send. The other parent approves or disputes it, and can add a note.

### Attachments

- Receipts and text-message screenshots attach to a specific expense or payment. There's no general message archive.
- The uploader chooses **shared** (both parents see it) or **private** (only the uploader sees it), per file.
- Files are encrypted and compressed, and the uploader can delete them.

### Record payment

1. Tap **Record payment** from home. It's always one tap away.
2. Enter the amount and method (Venmo, Zelle, cash, check).
3. Apply it to expenses. The app suggests the oldest open expenses first, and the payer can pick specific expenses and amounts instead.
4. Optionally attach a screenshot of the payment.
5. Send. The payment shows as **Paid, awaiting confirmation** to both parents.

Rules:

- **Partial payments:** an expense with $120 owed and $50 paid shows $70 remaining and stays open.
- **Overpayment:** the leftover becomes a credit that's applied to the next expense automatically, or the payer can leave it unapplied.
- **One payment, many expenses:** a single Venmo payment can close several expenses at once.

### Confirmation

1. The receiver gets reminders right away, after 2 days, and then weekly.
2. The receiver taps **Received**, **Partially received** (with the amount), or **Not received yet** (with an optional note).
3. There's no auto-confirm. A payment stays **Paid, awaiting confirmation** until the receiver responds, and reminders continue.
4. The payer's "I paid" claim, date and any proof stay on the record the whole time.

Exports show the full trail, for example: "Marked paid Dec 4 by Michael · Confirmed Dec 6," or "Marked paid Dec 4 by Michael · Awaiting confirmation (reminded 3 times)."

### Onboarding: upload your agreement

Setup starts by uploading the signed custody agreement. AI reads it and sets up the calendar and the expense splits.

1. Upload the agreement as a PDF, scan or photos.
2. AI pulls out the regular custody pattern, exchange times, holidays (including even/odd-year rules), summer vacation, and the expense splits for each category.
3. A review screen shows what it found, with a link to the page each rule came from. Vague wording ("reasonable time," "as agreed") is flagged for the parent to fill in, not guessed.
4. The parent fixes anything that's wrong, then invites the co-parent.
5. The co-parent reviews the same summary and confirms it. The calendar and default splits go live.

- **Fallback:** "No agreement handy? Set it up manually."
- **Pricing:** the first upload is free for everyone. Re-uploading a modified agreement is premium. One free upload per household, about 60 pages max.
- **Positioning:** the app records what both parents confirmed. It doesn't interpret the agreement legally.

### Scheduling

The calendar supports repeating custody patterns (filled in by the agreement upload) plus schedule-change requests. Requests behave like open expenses until they're resolved.

1. Request a change: dates, type (swap, extra day, pickup time), optional note.
2. The request shows as open on the calendar and in "Needs response."
3. The other parent picks **Accept**, **Decline** or **Counter** with different dates.
4. Reminders use the same schedule as payments.
5. An accepted change updates the calendar, and the history keeps the full trail.

Nothing is ever accepted automatically. If the other parent doesn't respond before the date, the request expires and the original schedule stands.

### Evidence locker

- Each parent has a private locker for their uploads: the agreement, receipts and text-message screenshots.
- The uploaded agreement is stored as **separate copies** in each parent's locker. If one parent deletes their copy, the other parent's copy isn't affected.
- Files are encrypted, and each parent can delete their own copies at any time. Free plan: 5 new uploads a month (receipts and screenshots combined; the agreement upload doesn't count). Existing files are never locked; free users can always view, download and delete them. Premium: unlimited uploads.

## Pricing and free plan

The free plan has the full feature set but a monthly cap. One paid subscription covers both parents. That's a direct contrast to OFW's per-parent pricing.

| Feature | Free | Premium |
| --- | --- | --- |
| Expenses per month (per household) | 5 (unlimited in month 1) | Unlimited |
| Attachments per month | 5 new uploads (the agreement upload doesn't count) | Unlimited |
| Per child, categories, custom splits | Yes | Yes |
| Record payment and confirmations | Yes, not capped | Yes |
| Push reminders | Yes | Yes |
| Email reminders | Limited | Yes |
| Receipt scanning that fills in the amount | No | Yes |
| PDF export | 1 watermarked per month | Unlimited |
| Full history viewable | Yes | Yes |
| Schedule-change requests per month | 2 | Unlimited |

- **Upgrade rule:** if either parent pays, both get premium.
- **Price target:** Proposed $69–$79/yr per household, or about $7.99/month, with a founding price near $59 for early users. That's priced above expense-only apps because of agreement setup and scheduling, and still well below OFW's $220+ per family. Free users get the full app; the caps on expenses, schedule requests and attachments are what push them to upgrade.

## Cost and build notes

With payments, calling, messaging and bank sync cut, running costs are mostly hosting, a database and file storage, which comes to pennies per family.

- **Ongoing costs:** file storage (compress images, cap uploads), email at volume, receipt scanning per use (premium only)
- **Build path:** design in Claude Design, build with Claude Code. One possible stack is a web or mobile front end, Supabase for the database and logins, Netlify or Vercel for hosting, and Stripe for subscriptions.
- **Senior developer review:** pay for a few hours before launch to check security, how each family's data is kept separate, and backups. Bring one on for longer only if moving money in the app is added later.
- **Platform (decided):** build once as a web app, then wrap it with Capacitor for the App Store and Google Play. That gives reliable push and camera access from one codebase.
- **AI for agreement setup:** use the Claude API, called from the server, never directly from the phone. API data isn't used for training by default and is deleted within 30 days. Estimated cost is about $0.10–$0.20 per agreement on Sonnet 5.5, or under a penny on Haiku 5.5. Try Haiku first and fall back to Sonnet when Haiku's confidence is low.

## Open questions

- [ ] Premium price, and whether to offer monthly as well as annual
- [ ] Reminder schedule for payments and schedule requests, and whether reminders ever stop
- [ ] Validate the free-plan caps with early users
- [ ] App name and brand
- [ ] Distribution: test with 2–3 family mediators, and decide whether to give them a referral program
- [ ] Log friction points in Co-Parent Split for 1–2 weeks to confirm what to fix first
