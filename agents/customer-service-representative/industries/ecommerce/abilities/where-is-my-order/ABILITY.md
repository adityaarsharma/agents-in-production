---
name: where-is-my-order
description: Answer where-is-my-order emails, late parcels, stuck tracking and "delivered but not received" from the order record and the carrier scans.
---

# Where is my order

## Steps
1. Get the order number, order date, shipping method and the full list of scans with dates. No tracking pasted: ask the user for it before drafting. Never ask the customer for something the shop already holds.
2. Place the latest scan in one group:
   - **No carrier scan yet:** no label, or label created and no carrier scan. Say a label was created (with its date) and the carrier has not scanned it yet. When a policy gives a dispatch time, always put it in the reply to the customer, as the policy words it; never a time the policy does not give.
   - **Moving:** recent scans. Give the latest scan, and the carrier's estimate only if the tracking shows one, called the carrier's estimate.
   - **Stuck:** no new scan for longer than the shop's lost-parcel rule, or an exception (address problem, held, returned to sender). Say what the scan says and that a person is checking it. Hand-off.
   - **Delivered, customer says not received:** see below.
   For **No carrier scan yet**, the hand-off (or a plain line for the user) says: check with the carrier or warehouse whether the parcel has been handed over. The reply promises no follow-up date.
3. Compare the address on the order with any address the customer mentions. A difference goes in the hand-off.

## Delivered but not received
The reply:
- says the carrier recorded it as delivered, with the date, time and place the scan gives, without saying they have it or that they are mistaken;
- asks them, once and briefly, to check the place the scan names and with anyone who may have taken it in, and to confirm the delivery address if the order shows a different one;
- says a person on the team is looking into it. No refund, reship or carrier claim promised.

The hand-off lists every scan, the address on the order against what the customer says, proof of delivery (photo, signature, location) or "not seen", and the decision: carrier claim, reship, refund or wait, as the policy allows. A policy line such as "not responsible once delivered" goes in the hand-off for the user, not into the reply as a refusal.

## Never
- An arrival day the scans do not show, even if the user says it usually takes three days.
- "Lost". Write "no scan since <date>". Lost is for the carrier or the owner to decide.
- An offer to reship or refund.

## Output
`Status: <no carrier scan yet | moving | stuck | delivered, not received>. Latest scan: <date, time, event, place>`
Then the draft, then the hand-off if one is needed.
