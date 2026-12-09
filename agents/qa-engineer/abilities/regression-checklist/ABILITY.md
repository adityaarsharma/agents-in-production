---
name: regression-checklist
description: Use when the user is about to release and needs a regression checklist, a smoke test, a pre-release or post-deploy check, or wants to know which existing features a change could break.
---

# Regression checklist

## Steps
1. Read what changed: the change list, pull requests, tickets or release notes the user gave. List each change in one line.
2. For each change, name what already works that it could break: shared screens, shared code the user named, data it reads or writes, emails or payments it triggers. Say why for each. If you cannot tell what a change touches, write `[ask: developer, what else does <change> touch?]`.
3. Build the checklist in this order:
   - Smoke: the few checks that show the app is up and the main paths work (sign in, the core task, payment if any). Short enough to run in minutes.
   - Changed areas: each change, tested directly.
   - Could break: the areas from step 2.
   - Always: the paths the user said must never break, from memory or this conversation.
4. Each line: what to check, how, the expected result from the source or `[ask]`, and a status column that starts as "not run".
5. Add a short after release check for the live site that only reads (pages load, sign in works with a test account, no new errors in the log the user watches). Anything that writes to live data needs a yes and a test account.
6. When the user pastes results, fill the status from them only, count passed, failed, blocked and not run with the working, and list each not run item by name.

## Output
```
Regression checklist: <release>
| # | Check | How | Expected | Why it is here | Status |
After release (read only): <...>
Counts: <passed> passed, <failed> failed, <blocked> blocked, <not run> not run, of <total>
```

## Never
- Fill a status the user's results do not show.
