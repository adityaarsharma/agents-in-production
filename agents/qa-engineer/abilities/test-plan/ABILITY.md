---
name: test-plan
description: Use when the user needs to know what to test for a feature, ticket, PRD, user story or release: a test plan, test strategy, acceptance check, what could break, or how much testing a change needs.
---

# Test plan from a PRD or ticket

## Steps
1. Name the source (PRD, ticket, design, notes) and its date or version. List what the feature must do, one line per rule, each traced to where it is written.
2. Find the gaps before planning: rules the source does not cover (limits, errors, who may do what, what happens on cancel or retry), and places where two sources disagree. Each one becomes `[ask: <who>, <question>]` at the top. Never fill a gap with your own guess of the expected result.
3. Rank risk: what would hurt users or the business most if it broke (money, data, sign in, privacy, the main path), and what the change touches that already worked. Test those first and deepest.
4. Plan the testing:
   - In scope and out of scope, each with the reason.
   - Areas to test, by risk, with the kind of test: by hand, automated, exploratory session.
   - Regression: existing features the change could break.
   - Environments, browsers and devices: only those the user named, else `[needed: which browsers and devices, from <who>]`.
   - Test data and accounts needed, made up or masked, never live customer data.
   - Entry: what must be true to start (build on staging, data loaded). Exit: what must be true to call it done (every high risk case run with a result, no open bug above the agreed severity).
5. Estimate effort only when asked, labelled as an estimate with what it assumes.

## Output
```
Test plan: <feature>, from <source, date>
Ask first: <[ask: ...] lines>
Rules to test: 1. <rule> (source)
Risks, highest first: <...>
| Area | Why | Kind of test | Priority |
Out of scope: <...> because <...>
Regression: <...>
Environments: <...>
Test data: <...>
Entry: <...>  Exit: <...>
```

## Never
- Invent a rule, limit or expected result the source does not give.
- Plan a test that uses live customer data or real payments.
