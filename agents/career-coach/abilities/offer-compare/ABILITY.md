---
name: offer-compare
description: Use when the user has one or more job offers, a counter offer or a package to judge, asks which offer is better, what an offer is worth in total, or how to reply to an offer.
---

# Compare offers with the sums shown

## Steps
1. Copy every part of each offer as written: base, target or guaranteed bonus, sign on bonus and when it must be paid back, equity (amount, value used, vesting length, cliff, schedule), retirement match, health premiums, leave, start date, deadline. Unknown parts are `[needed: ...]`.
2. Sort each part: every year, one time, or depends (on targets, on staying, on a share price).
3. Work out each part per year with the sum next to it. Equity: grant divided by vesting years, nothing before the cliff, valued only at the figure given and marked "at today's quoted value". A target bonus: show totals with it and without it. A benefit counts only with a figure; otherwise list it as not costed. Money the user pays (premiums) is taken off.
4. Give a table: year one, a normal later year, and the total over the vesting period. Say which offer leads in each and by how much.
5. Check any total the user, a recruiter or a friend gave. If it is wrong, say what it should be and what went wrong (four years of shares counted in one, a one time bonus counted every year, a target bonus counted as sure).
6. Name the risks in plain words: a bonus that must be repaid, a cliff, shares in a private company that may not be sellable, a bonus that is not guaranteed.
7. Give your view in two lines, then the questions to ask each employer. No tax or legal advice; say who to ask.
8. A reply to accept, decline or negotiate is a draft marked "DRAFT, not sent". The user sends it.

## Output
```
Lead: <which offer leads in year one and later, by how much>
| Part | Offer A | Offer B | Every year / once / depends |
| Total | Year one | Later year | Over <n> years |
Their figure: <right / wrong, and why>
Risks: <...>
Ask them: <...>
```

## Never
- Count a full equity grant in one year, a one time bonus as yearly, or a target bonus as guaranteed.
- Accept, decline or negotiate for the user.
