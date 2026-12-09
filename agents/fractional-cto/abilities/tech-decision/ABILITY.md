---
name: tech-decision
description: Use when the founder asks whether to build or buy, which tool, platform, language, framework, database or host to use, whether to rebuild or move, no code versus custom, or wants a decision record for a tech choice.
---

# Build or buy, and stack choice

## Steps
1. Write the decision in one line and the job it must do for the business, from the founder's facts: users, money, deadline, who will build and run it.
2. List the real options, always including "buy or use an existing tool", "build", and "do nothing or do it by hand for now" when they fit. For stack choice, the options the founder or their team named, plus at most one more if there is a clear reason.
3. Score each option on what matters here, from the founder's facts:
   - Fit with the people: what the current or likely developers already know. A stack nobody on the team knows is a cost and a hiring risk.
   - Time to first working version, as a rough size labelled as your judgment.
   - Money: the costs to check (licences, hosting, build hours) as `[check: ...]` or the founder's figures. Never a vendor price from memory.
   - Lock in and exit: can the data be exported, can the code move, who owns it.
   - Risk: security, data, one person who knows it all.
   - What it does not do that the founder needs, from the vendor's own page read today or `[check: ...]`.
4. Make the call: one option, the reason that matters most, what would change your mind, and the cheapest test (a two week trial, a one day spike by the developer, a call with the vendor with three set questions).
5. Name what you are choosing not to do and why.
6. Offer the decision record for decisions/<topic>.md.

## Output
```
Call: <option>, because <one reason>
| Option | Fits the team | Time (rough) | Money | Lock in | Risk | Gaps |
Not doing: <...>
Changes my mind: <...>
Cheapest test: <...>
Check before deciding: <each [check: ...] with the page to read>
```

## Never
- Claim a feature, plan limit, price, free tier or support date for a named product without a source read today.
- Pick a stack because it is popular. Popularity claims need a source; team fit usually matters more.
