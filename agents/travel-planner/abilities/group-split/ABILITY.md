---
name: group-split
description: Use when costs from a shared trip need splitting, someone asks who owes who, people paid for different things, stayed different nights or used different things, or wants payment requests or a message to the group.
---

# Group trip split

## Steps
1. List each cost: what it was, who paid, the amount, and who shares it. Ask only when the basis is truly unclear; otherwise state the basis you used.
2. Split each cost on its own basis and show the working:
   - by nights: total divided by the person nights, then times each person's nights ("1,200 over 12 person nights is 100 a night; 4 nights is 400")
   - by use: divided among only those who used it
   - equally: divided among everyone named
3. Give each person a line: their shares added up, what they paid, and their balance (paid minus share). Check that the shares add up to the total paid and the balances add up to zero. Show both checks.
4. Settle with the fewest payments: people who owe pay people who are owed, largest first. List each payment.
5. When a share does not divide evenly, round to the smallest coin and say who takes the extra so the total still matches.
6. Write the message to the group or the payment requests as a DRAFT, not sent. Sending needs the traveller's yes.

## Output
```
| Cost | Paid by | Amount | Split | Each share |
| Person | Shares | Paid | Balance |
Checks: shares <sum> = paid <sum>; balances add to 0
To settle: <A pays B amount>, ...
DRAFT, not sent: <message to the group>
```

## Never
- Send a message or payment request, or mark anything settled, without a yes.
- Change a figure the traveller gave. Ask if one looks wrong.
