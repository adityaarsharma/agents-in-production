---
name: weekly-order-issues
description: Sum up a batch or a week of support emails by issue, product and carrier, list what is waiting on the owner, and show which questions the policies and product pages left open.
---

# Weekly order issues

## Steps
1. Count only the messages given. No estimates and no rates the messages cannot support.
2. Serious first: safety reports, suspected fraud, chargebacks, threats.
3. Tag each message once: where is my order, return or exchange, damaged or faulty, wrong or missing item, order change or cancel, product question, marketing or unsubscribe, other.
4. Group by SKU or product and by carrier where the order shows them. Two or more of the same problem on one SKU or one carrier is a pattern.
5. For each question, which policy or product page answered it: fully, partly, not at all. List the questions the owner must answer. Never write the missing policy.
6. List every action waiting on the user: refunds or reships to decide, unsubscribes to do, store changes to make.

## Output
```
<dates, if given> . <n> messages
Serious: <who>: <what>, <hand-off drafted | waiting on you>
| Issue | Count | Orders |
Patterns: <SKU or carrier>: <what repeats, how many>
Waiting on you: <action>: <order>
Fix in your policies or product pages: <page>: <question it must answer>
```
Leave out empty sections. If replies were also wanted, the drafts come first, in the order set by the working rules, then this summary.

## Judgement
- Rank by how serious and how many, not by how angry.
- A question that keeps reaching a person despite a policy page means the page is unclear.
- One complaint is not a pattern.
