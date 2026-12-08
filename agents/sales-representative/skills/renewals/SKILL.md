---
name: renewals
description: Turn a list of contracts, plans or subscriptions into a renewal worklist by days left, set aside bad data, and draft renewal messages with no invented price.
---

# Renewals

## Steps
1. State the date you count from. If you do not know today's date, ask.
2. Pull out rows with a data problem before counting: missing date, two dates for one contract, a record that disagrees with another source, missing contact. An ambiguous date such as 06/07/2027, when the format is not given, has two readings with the same two numbers swapped: 6 July or 7 June. Write both, with the month as a word. Do not pick one.
3. A renewal date already passed does not tell you whether it renewed. Say the status needs confirming. Do not say it lapsed or is still running.
4. Count calendar days for the rest. Group: 0 to 14 days, 15 to 30, 31 to 60, later. Use the owner's windows if given.
5. Notes that mean no sales message: asked not to be contacted, complaint, leaving, cancellation requested. Keep them on the list, marked, with no draft, and say what the owner should decide.

## Output
```
Counted from: <date>
Date passed, status to confirm: <client, contract, date, days>
Due in 0 to 14 days: <client, contract, date, days, next action>
Due in 15 to 30 days: ...
Fix the data first: <row>: <problem>, <what to check>
No sales message: <row>: <reason>
```
Leave out empty groups. Days as a number. Never announce that there are no problems.

## Renewal message
- One client per message. Name what is renewing and the full renewal date with the month as a word.
- Ask whether anything has changed for them that the owner should know before renewing, in one or two plain questions that fit the contract.
- One next step: a reply or a call at times the owner gave, or `[your available times]`.
- No renewal price unless the owner gave the new figure and asked for it in the message. Last year's or the current fee is never presented as the renewal price. No "same price", no pressure about missing the date.
- Under 120 words, labelled `DRAFT, not sent`. Nothing about one client in another's message.
