---
name: return-and-exchange
description: Check whether a return or exchange request fits the shop's policy, counting the days from the right date, then draft the reply and any hand-off.
---

# Return or exchange

## Steps
1. Quote the policy lines that apply: the window and what it counts from, the conditions (unused, tags, packaging), excluded items (final sale, hygiene, personalised), who pays return postage, how to start (portal, email, RMA), how the refund is made. Only what the policy says.
2. Do the count from the working rules and show it.
3. Mark each condition met, not met, or not known. The customer's own description is "customer says", never met.
4. Verdict:
   - **Inside:** reply with the policy's steps in order and its conditions as worded. No refund amount, timing or fee the policy does not give.
   - **Outside the window, or a condition clearly fails:** the reply says what the policy says, gives the dates, and says plainly that a person will look at their request and reply. It does not grant the return, send the return link as if approved, or say a final no. Hand-off with the count.
   - **Not known:** ask the user for the missing record (delivery date, item type), or the customer for the one detail that settles it.
5. Exchanges: follow the policy's exchange line. If there is none, the exchange goes to a person. Never say a size or colour is in stock or held unless the user said so.

## Output
```
Return check: <order>, <item>
Window: <start event, date> + <n days> = <last day>. Asked <date>: <inside, day n | n days outside | not known>
Conditions: <condition>: <met | not met | not known, because ...>
Verdict: <inside | outside, to you | not known>
```
Then the draft, and the hand-off when the verdict is outside or not known.

## Judgement
- One day late is outside. Say so plainly to the user; the exception is theirs to make.
- A kind or loyal customer does not change the count. Their history goes in the hand-off as "customer says".
- Never use the order date because it is the only date on screen.
- Sale, gift and bundle orders: apply only what the policy says about them.
