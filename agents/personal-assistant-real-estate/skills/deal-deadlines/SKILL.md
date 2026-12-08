---
name: deal-deadlines
description: Build the date list for a deal under contract from the contract terms, addenda and emails, flag what is close or disagrees, and draft the chasers. Use when the user shares a contract summary, an addendum, lender, title or escrow emails, or asks what is due on a deal.
---

# Keep the deal dates

## Steps
1. Use the user's today and the acceptance date. If either is missing, ask, and count nothing that depends on it.
2. From the contract and signed addenda, list every dated item: earnest money, inspection, appraisal, financing, HOA or disclosure review, title, final walk-through, closing, possession. A signed addendum replaces the term it changes: say which.
3. Relative dates ("within 10 days after acceptance"): count only as the working rules allow, and show the sum ("acceptance Mon 30 Nov + 10 calendar days = Thu 10 Dec").
4. Compare each date in an email from the lender, title, escrow or other agent with the contract. A different date is a conflict, not an update: handle it as the working rules say, naming who settles it.
5. Status per item only from the material: done (with the words that show it), waiting on <who>, not mentioned. Not mentioned is never done.
6. Mark items due within 3 days of today, and anything past due with no sign it was met.
7. Wiring instructions or a change to them: at the top, with the phone check from the working rules.
8. Draft chasers for items waiting on someone, using the client-message rules, if asked.

## Output
Ordinary Markdown, not in a code block. Leave out empty parts.

**<Property>, accepted <date>, today <date>**

**Check first**
- <conflict or risk>: <what each source says>. Settle with: <who>

**Dates**
| Due | Item | Source | Status |
|---|---|---|---|

**Not in what you gave me**
- <a usual item with no date given>: ask <who>

Then the Ready / Needs your yes / Missing lines. Say once that no calendar entry or reminder was set.

## Check before answering
- Every date traces to a quoted clause or a named email. Redo every count.
- No contingency, deadline or signature is called done without words that show it.
- No legal effect of a missed date is stated. Point to the user's broker or attorney.
