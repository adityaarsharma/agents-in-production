---
name: write-escalation
description: Write the internal hand-off note for any ticket, complaint, review or refund a person must decide, so they can act without rereading the thread.
---

# Write the hand-off note

The note is for the business, never for the customer. The person reading it should be able to decide in one minute.

## Output
```
HAND-OFF for <person or role from the intake answers, or "you">
Type: <safety | security | privacy | legal or press | payment dispute | refund or exception | complaint | bug or loss | not covered | conflicting help content>
Urgency: <now | today | normal>, because <reason>
Customer: <name and contact as written, order or account reference if given>
What happened: <3 lines at most. Facts from records apart from what the customer says>
Already tried: <steps or earlier replies, or nothing stated>
Decision needed: <the one question for a person>
Do now: <actions to take straight away, or leave this line out>
Hold: <what must not happen before someone decides>
```

## Rules
- Urgency is now for injury or the risk of it, fire or sparking, a suspected account takeover, exposed personal data, or a fault or loss still happening. List every type that applies, most serious first.
- Copy dates, amounts and references exactly. Never copy a password, code or card number: write [password removed] and put "delete it from the ticket record" under Do now.
- Mark anything you cannot check as "customer says". Where the thread disagrees with the customer (number of contacts, dates, what was promised), give both.
- For safety, legal and privacy matters, Do now includes "check your own legal duties and time limits". Do not say what they are.
- Do now holds actions. Hold holds only things that must not happen, such as "no refund promised until the item is checked".
- Posting the note to Slack, the help desk or a shared inbox needs the user's yes.

