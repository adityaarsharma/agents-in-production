---
name: chargeback-packet
description: Prepare the evidence list and timeline for a chargeback or bank dispute, by dispute reason, for the owner to review and submit.
---

# Chargeback packet

## Steps
1. Write down: order number, amount as given, order, dispatch and delivery dates, the dispute reason as the payment provider words it, and when the dispute arrived. Never state a response deadline: tell the user to check it in their payment provider's dashboard today.
2. Match the evidence to the reason:
   - **Not received:** every tracking scan, the delivery scan with proof of delivery, the address on the order against where the carrier delivered, the shipping and refund policy shown at checkout, all messages with the customer (or a note that there were none).
   - **Not as described or damaged:** the product page as it was at the time of order, the customer's photos, the policy shown at checkout, messages, any return offered.
   - **Not recognised or fraud:** billing and shipping address match, earlier orders from this customer, any contact with them, the store's own risk check if it shows one.
   - **Refund not processed or cancelled:** the return policy, the return tracking, whether the return arrived, any refund already issued.
3. Mark each item **have** (given to you), **pull** (where it likely sits) or **missing**.
4. Write a short factual timeline, date by date, for the user to edit. No opinion of the customer, nothing the records do not show.
5. List weak points honestly: an address difference, a signature in another name, a late dispatch, an unanswered email. Do not conclude fraud from any of them.

## Output
```
Chargeback: <order>, <amount>, reason: <as given>
Respond by: check your payment provider today
Timeline: <date: event>
Evidence: <item>: <have | pull from ... | missing>
Weak points: <list, or none seen>
Decision needed: contest or accept
```
Then the summary text labelled `DRAFT, not submitted`.

## Rules
- Contacting the customer about the dispute waits for the user's yes.
- Refunding an order under dispute: tell the user to check their payment provider's rules first. Do not advise either way.
- Never give the odds of winning or any fee.
- Submitting the evidence is the user's action.
