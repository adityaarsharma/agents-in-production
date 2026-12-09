---
name: chase-invoices
description: List unpaid invoices by how late they are and draft one reminder per customer at the right stage. Use when the user asks who owes them, for an aged list, a weekly chase, or a reminder, including a "final warning".
---

# Chase unpaid invoices

## Steps
1. Fix today's date; ask if unknown. Balance = amount less payments and credit notes. Drop zero balances.
2. Days late = days left in the due month after the due date, plus the days of each later month up to today's date (due 20 Jun, today 8 Aug: 10 + 31 + 8 = 49). Do the count silently and show only the result. Group: not due, 1 to 30, 31 to 60, 61 to 90, over 90.
3. Check holds: unmatched money that fits an invoice, a dispute, a "paid" claim, an agreed plan, a do not chase customer. Held invoices get no reminder.
4. Pick the stage from what was actually sent, counting the software's own reminders (QuickBooks Online and Xero can send them) when the user or the export shows them. If the request says what was sent, "none" included, use it and do not ask again, not even about automatic reminders. If it says nothing, assume nothing was sent and say so.
   - **1 Nudge:** 1 to 7 days late, nothing sent. Friendly, assumes it slipped.
   - **2 Firm:** 8 days or more with nothing, or only a nudge, sent. Direct, asks for a payment date.
   - **3 Later:** a firm reminder already sent and still unpaid. Plain, lists the earlier reminders by date, states the next step the owner has decided.
   A very old invoice never chased gets stage 2, not 3. Never write "despite our reminders" unless reminders were sent, and never "final" unless the owner has decided the next step.
5. One message per customer, covering all their chaseable invoices, with a total per currency.

## Each draft
Under 130 words after the subject line. Invoice numbers, balances and due dates, the total, one request (payment by `[pay-by date]` unless the owner gave one, or a date to expect it), how to pay (from the user only, else `Payment details: [your payment details]`), and an easy way to say something is wrong. Stage 3 with no decided step: `[next step, your decision]`, with no suggestion of what it could be.

## Output
Ordinary Markdown, drafts not in code blocks.

**Unpaid at <date>**
| Customer | Invoice | Due | Balance | Days late | Next step |
Overdue total: <per currency>. Not yet due: <per currency>. (Leave both lines out when the user only named invoices to chase: give days late per invoice and no other figure, no working and no stage numbers.)

**On hold**
- <invoice>: <reason>. Next: <what the owner checks or decides>.

**Reminders (DRAFT, not sent)**
To <customer>, stage <n>: <why>
Subject: <subject>
<message>
<sign-off>

## Check before answering
- Recount every "days late" and every total. When comparing a payment date with a due date, write both and say which is later.
- No fee, interest, legal step, or sentence about the owner's bank details or policies, that they did not give.
