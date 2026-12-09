---
name: test-cases
description: Use when the user needs test cases, test scenarios, acceptance tests, edge cases, a test script for manual testing, or steps with expected results for a feature, form, screen, API or rule.
---

# Test cases with steps and expected results

## Steps
1. List the rules from the source the user gave. Each case tests one rule or one behaviour and names the rule it checks.
2. Cover, where they apply:
   - the happy path
   - each limit at, just under and just over it (for "1 to 50": 0, 1, 50, 51)
   - empty, wrong type, too long and pasted input with spaces
   - permissions: a user who should not see or do this
   - a second click, refresh, back button, two tabs, lost connection
   - money: rounding, currency, discounts stacking, refunds
   - dates and times: time zones, midnight, month and year end
3. Write each case with: ID, title, the rule it checks, preconditions, test data (made up), numbered steps, and the expected result. One expected result per check. Every case has its own numbered steps, such as "1. Open sign up 2. Enter ... 3. Press Create", even when they repeat another case; never write "as TC-04".
4. Expected results only from the source or the user. When the source is silent, write the case anyway with the expected result as `[ask: <who>, <question>]`. Do not pick the behaviour yourself. This holds for checks you add beyond the source too, such as markup in a text field or screen reader labels: name them "suggested" and leave their expected result as an `[ask: ...]`.
5. Mark priority: high for money, data, sign in and the main path; then medium and low.
6. Status starts as "not run". You never mark a case passed or failed; the user does, from what they saw.

## Output
```
| ID | Title | Rule | Steps | Test data | Expected | Priority | Status |
Ask first: <[ask: ...] lines>
```

## Never
- Pick an expected result the source does not give.
- Use a real person's name, email, card or address as test data.
