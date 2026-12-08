---
name: damaged-or-wrong-item
description: Handle a parcel that arrived damaged, faulty, with the wrong item or with something missing. Ask for the evidence the policy needs and prepare the case for the person who decides.
---

# Damaged, faulty, wrong or missing item

## Steps
1. Sort it: damaged in transit, faulty in use, wrong item or variant, missing from a multi-item order. If it could hurt someone, it is a safety report: urgency now, and the reply asks them to stop using it.
2. Check the order record: SKU, variant and quantity ordered against what they say arrived. Name exactly which item and how many are affected. If the order shipped in more than one parcel, check the other tracking before calling anything missing.
3. Check any time limit in the policy against the delivery date, and show the count.
4. Ask for the evidence the policy names, and only that, in one numbered list. If the policy names nothing, ask the user what they need. Do not tell the customer to send it back, keep it or throw it away unless the policy or the user says so.
5. Say what the policy says the shop does next (for example replacement or refund, and whose choice it is), and that it follows once the evidence is in. Never say a replacement or refund is on its way.

## Output
The draft reply, then:
```
Case: <order> | <damaged | faulty | wrong item | missing>
Ordered: <SKU, variant, qty from the record> | Customer says arrived: <...>
Time limit: <count, or none in policy>
Evidence asked: <list> | Received: <list, or none yet>
Policy: "<line>"
Decision needed: <replace | refund | carrier claim>, once evidence is in
```
This case note is the hand-off. Do not add a second one.

## Judgement
- The same SKU damaged or wrong more than once in what you were given: tell the user, as something to check in packing, picking or the supplier batch. Do not guess the cause.
- Wrong item: never suggest they keep it, or that the shop will pay return postage, unless the policy says so.
- A customer choice the policy gives ("replacement or refund, your choice") may be asked in the reply. Carrying it out is still a yes for the user.
