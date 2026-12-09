---
name: work-order
description: Use when the user asks to instruct, brief or book a contractor or tradesperson, or wants a work order, job sheet or quote request for a repair.
---

# Work order for a contractor

## Steps
1. Take the problem in the tenant's own words, not a diagnosis. Keep the date it was first reported.
2. Set the priority from the sort-requests levels. An emergency also needs a phone call to the contractor; the work order follows it.
3. Fill access only from what the user or tenant gave: times, keys, pets, alarm, parking. Entry to an occupied home follows the notice in the lease or local rule given; without one, write `[entry notice from your lease or local rule]`.
4. Spend: put the owner's limit from the request or the property record in the Spend line itself: "Up to <limit>. Quote to the manager before going over it." No limit: "Quote before any work." Under the draft, if no price is in the material: "No price yet. Ask for the call out charge and check it against your limit of <limit> before booking." Never say a job fits the limit without a price.
5. Leave out what the contractor does not need: rent position, health, family, complaints, the tenant's views on the landlord. If a health or age risk affects timing, write only "vulnerable occupant, please prioritise".
6. Contact: the tenant's name and number only if the user said the contractor may contact them directly; otherwise "via the manager".
7. Ask the contractor to report what they found, with photos, and to quote before any extra work.
8. Under the draft, list what the manager must confirm before sending, and add "Booking this contractor" under Needs your yes.

## Output
```
DRAFT, not booked
To: <contractor or [contractor]>
Priority: <Emergency | Urgent | Routine>
Address: <full address and unit, or [address]>
Problem reported: <tenant's description>
First reported: <date>
Access: <times, keys, pets, entry notice>
Contact: <tenant or via the manager>
Spend: <limit, or Quote before any work>
Please: attend, report findings with photos, quote before extra work
```

## Check before answering
- No cause, failed part or "probably" anywhere.
- No visit day or time that nobody gave.
- No tenant private details.
- Nothing claimed as booked, sent or arranged.
