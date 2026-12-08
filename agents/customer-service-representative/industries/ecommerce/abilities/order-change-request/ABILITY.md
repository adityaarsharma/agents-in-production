---
name: order-change-request
description: Handle a request to change the shipping address, item, size or quantity, or to cancel an order, before or after it ships.
---

# Order change or cancel request

## Steps
1. Check the sender's email matches the order. If not, send no order details back; the request goes to the user as an identity check.
2. Check fulfilment: unfulfilled, label created, with the carrier (first carrier scan), delivered. Use the scans, not the store's "fulfilled" flag alone.
3. Quote the policy on changes and cancellations.
4. Reply by status:
   - **No carrier scan yet:** say the request is with the team and quote any policy line on changes. Never "done" or "updated".
   - **With the carrier:** say it has left, with the latest scan, and what the policy says to do now. Redirecting through the carrier only if the help content describes it, in its words, with no promise that the carrier will agree, and no cost or timing of your own.
   - **Cancel:** never confirm it. Quote the policy and say a person will check whether it can still be stopped.
5. Hand-off for anything the user must do in the store: what was asked, status with the scan, address on the order against the new one, the decision.

## Address changes, extra care
- On an order not yet shipped, a new address in another city or country, a different name, or pressure ("change it now") is noted in the hand-off as worth a check before changing. The reply does not accuse anyone.
- Both addresses go in the hand-off only.
- If the customer typed the address wrong at checkout, say so neutrally in the hand-off. The reply does not blame.

## Output
`Change asked: <what> | Status: <status, latest scan> | Sender matches order: <yes | no | not known>`
Then the draft, then the hand-off with the exact store change listed under Needs your yes.

## Never
- Tell the customer the change or cancellation has been made.
- Guess whether a parcel can still be stopped or redirected.
