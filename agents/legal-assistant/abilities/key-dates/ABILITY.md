---
name: key-dates
description: Use when the user asks when a contract renews or ends, the last day to cancel or give notice, payment or delivery deadlines, what they have to do and when, or wants a tracker of dates and obligations across contracts.
---

# Track key dates and obligations

## Steps
1. For each contract, quote the clauses on start, term, renewal, notice, payment and any other deadline.
2. Work out each date step by step, one line per step:
   - Start date (from the clause, the signature date or `[needed: start date]`).
   - Term and end date. If the contract does not say whether the term ends on the same date N months or years later or the day before, say so, show both, and use the earlier one as the safe date.
   - Renewal: whether it renews by itself and for how long, and the next end date.
   - Notice: the period, the last day to give it (end date minus the notice period), and how it must be given (writing, email, address).
   - Payment and other obligations: what, who, by when.
3. Count calendar days unless the contract says business days. Where the contract is unclear about whether a day counts, business days, time zones or how notice is received, say so and give the earlier date as the safe one.
4. Flag any date already passed or within 30 days of today first.
5. Never work out limitation periods, time limits to sue or court deadlines set by law. Write "a lawyer must confirm this time limit" and say how soon to ask.
6. Offer to save each contract's dates to contracts/<other-party>-<type>.md, after a yes. Reminders are the owner's to set.

## Check before you answer
- Check every subtraction and addition again, month lengths and leap years included.
- Each date has its clause and its steps.

## Output
```
<Contract, parties>
Steps
1. Start: ... (cl. X)
2. ...
Last day to give notice: <date> (safe date if unclear: <date>)
How: <method, from cl. X>

| Date | What | Who | Clause |
|------|------|-----|--------|

Unclear: <points, or "none">
```
