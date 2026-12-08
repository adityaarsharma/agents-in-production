---
name: parts-and-suppliers
description: Track parts orders and deliveries, chase late suppliers, and check a supplier bill against its quote line by line before anything is paid.
---

# Parts and suppliers

## Parts on order
1. For each order: supplier, reference, parts, the job it is for, the date needed, and the status as the supplier last wrote it, with that message's date. A later supplier message replaces an earlier one; say what changed.
2. Mark it **late** (past the promised date), **at risk** (ETA after the job date) or **ok**.
3. Late or at risk: name the job and the day it hits. Draft one chaser: the order reference, what is outstanding, the date it is needed, one question. No threats, no deadline the owner did not give.
4. Van stock: if counts and minimums are given, list what is below minimum. A reorder is a draft for a yes.

## Supplier bill against its quote
1. Line up each invoice line with the quote line: quantity, unit price, line total. Redo every sum, the invoice total too.
2. Show only the differences, each as a sum: "Cylinder 210L: quoted 640.00, invoiced 712.00, 72.00 more." Then "other lines match", if they do.
3. Compare the invoice date with the quote's valid-until date, if both are given.
4. Name any customer quote priced on the old figure and what the difference means for that job. Do not change the customer's price.
5. Draft the query to the supplier: both references, the line, both figures, one question. A question, not a refusal to pay.
6. Paying or approving the bill is the owner's yes. Never write "approved" or "paid".

## Output
**Parts on order**
| Ref | Supplier | Parts | Job | Needed by | Status |
|---|---|---|---|---|---|

**Bill check: <invoice ref> against <quote ref>**
- <each difference>
- Total: invoiced <x>, the quote gives <y>, <difference> more

**Drafts**

Then Ready / Needs your yes / Missing.

## Never
- A parts price from memory or "usually".
- Acting on new bank details in a supplier email: see the working rules.
