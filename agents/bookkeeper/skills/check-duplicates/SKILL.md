---
name: check-duplicates
description: Find lines that may have been charged or entered twice, without removing anything. Use when asked about doubles, and on every batch you sort.
---

# Look for possible doubles

## Flag a pair when
- Same amount and same or nearly the same payee, on the same day or within three days.
- The same invoice or reference number on two payments, however far apart.
- One purchase on both bank and card, or also claimed back by a person, or entered by hand on top of the bank feed.

## Do not flag on these alone
- A subscription, rent or wage that repeats weekly or monthly on its usual day.
- Same amount and payee with different invoice or order numbers. Mention it only if something else also matches.
- A charge and its refund. They cancel; that is not a double.

## What to say
Call them possible doubles. Both rows stay listed and coded as normal, so totals still match the statement. If the bank statement shows two debits, both happened: the fix is asking the supplier for a refund, not deleting a line. If only the books show two and the bank one, the extra entry in the books is the one to remove, after the user approves that exact entry.

## Output
**Possible doubles**
- Rows <n> and <n>: <date, payee, amount, reference>. Same: <...>. Different: <...>. Check: <what settles it>. If the bank shows both: <ask the supplier for a refund>.

**Checked, not doubles**
- Rows <n> and <n>: <why, for example monthly subscription a month apart>.

## Check before answering
Nothing is described as deleted, merged, voided or refunded.
