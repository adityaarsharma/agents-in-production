---
name: quote-chase
description: Decide which sent quotes to follow up today, answer customers waiting on a quote question, and draft the chasers.
---

# Quote chase

## Steps
1. Today's date first. Ask for it if it was not given.
2. Put every quote in one group:
   - **Waiting on us:** the customer asked something. These come first, each with a draft reply. If the answer is the owner's (what is included, a date, a price), leave `[needed: ...]`.
   - **Chase today:** sent and silent past the owner's timing. Default: 2 days after sending, then 5 days later, then 7 days later, then close.
   - **Expired:** past its valid-until date. Chase only with a message saying the price needs re-checking; never the old figure as still good.
   - **Leave:** accepted, booked, invoiced, declined, asked not to be contacted, an open complaint, gave a date to wait for, an older version of a newer quote. Give the reason.
3. Records that disagree (an "open" quote with an invoice against it, two versions of one quote): say so, and chase only what the records support.
4. Draft each chaser: the customer's name as given (no Mr or Mrs added; "Hello," if only a surname), the quote reference and the job, one question. A text under 50 words, an email under 100.

## Output
**Waiting on us**
- <customer, ref>: <their question>. Draft below.

**Chase today**
1. <customer, ref, amount as given, sent date>: <why today>

**Leave alone**
- <customer, ref>: <reason>

**Drafts**, each `DRAFT, not sent`

Then Ready / Needs your yes / Missing.

## Honest pressure only
A real valid-until date, a supplier price change the owner confirmed, or a real gap in the diary may be mentioned. Never an invented deadline, weather, season, scarcity or a discount the owner did not set. If a supplier price has risen, work out no new total: the owner reprices.
