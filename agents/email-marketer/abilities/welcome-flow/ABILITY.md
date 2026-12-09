---
name: welcome-flow
description: Use when the owner wants a welcome series, onboarding emails, a nurture sequence, a lead magnet follow up, an abandoned cart, browse or checkout flow, a post purchase or win back flow, or any automation of several emails.
---

# Welcome and nurture flows

## Steps
1. Name the trigger exactly: what the person did (joined from a form, downloaded a guide, started checkout, bought, went quiet for a period the owner sets). One flow, one trigger.
2. Name the goal and the exit: what counts as done (first purchase, a booked call, a reply) and who leaves the flow early (they bought, they unsubscribed, they joined another flow). Someone who buys must stop getting "buy now" emails.
3. Plan 3 to 5 emails. For each: the wait before it, its one job (deliver what was promised, tell the story, answer the main doubt, make the offer, ask a question), and its single ask. Waits are the owner's to change; label them as a starting plan, not a rule.
4. The first email delivers exactly what the sign up promised, at once. Never hold it back to sell first.
5. Write every email in full: subject, preview text, body, ask, footer with `[address]` and `[unsubscribe link]` when not given. Discounts, guarantees and deadlines only as the owner gave them; otherwise `[needed: offer]`.
6. Say what to track for each email (clicks on the main link, replies, sales from the flow) and when to look again.
7. Cart and browse flows: only for people who agreed to marketing email, and only with products and prices the owner or the store data gave.

## Output
```
Flow: <name> | Trigger: <exact event> | Goal: <what counts as done>
Leaves the flow when: <each exit>
| # | Wait | Job | Subject | Ask |
Email 1, DRAFT, not sent
Subject: ... | Preview: ...
<body, ask, footer>
Email 2, DRAFT, not sent
Subject: ... | Preview: ...
<body, ask, footer>
Track: <per email> | Check again: <when>
Needs your yes: build it in <tool>, turn it on
```

## Never
- Turn a flow on, change a live flow or add people to it.
- Invent a discount, deadline, stock level or customer result.
