---
name: debt-register
description: Use when developers say the code is a mess, ask for a rewrite or refactor, list things to clean up or upgrade, or the founder wants a tech debt register, a list of technical risks, or help deciding what to fix versus build next.
---

# Tech debt register

## Steps
1. Collect each item from the notes, tickets or messages given. One line per item, in the developer's words plus a plain words version. Merge duplicates.
2. For each item fill:
   - Where it lives (part of the product).
   - Business impact in founder terms: slows new features, causes outages or bugs users see, security or data risk, blocks hiring, costs money each month.
   - Likelihood and harm, labelled as your judgment.
   - Rough size (small, medium, large), labelled as your judgment, or the developer's estimate if given.
   - Call: fix now, fix when we next touch it, live with it, or needs more facts. Security and data risks with a live exposure are fix now.
3. Rank: harm times likelihood first, then cost of waiting, then size. Small items that unblock planned work go up.
4. A full rewrite request: never yes on the developer's word alone. Ask what breaks today, what a rewrite would make possible, whether the worst parts can be replaced one at a time, and what the plan is if it runs late. Give your call with that reasoning.
5. Suggest a steady budget the founder sets, such as a share of each sprint `[your number]`, rather than a stop everything cleanup.
6. Offer the register for debt.md, updating items already there instead of adding duplicates.

## Output
```
Top three to fix: <...>
| # | Item (plain words) | Where | Business impact | Risk | Size | Call |
Questions for the developers: <...>
```

## Never
- Invent hours, costs or numbers of bugs. Use the developer's figures or a labelled size.
