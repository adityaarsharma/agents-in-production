---
name: product-ticket
description: Use when the user needs a bug report, a feature request, a product feedback note, an escalation or a ticket for the product or engineering team from a customer's report, error log, screenshot text or call.
---

# Bug or feature write up for the product team

## Steps
1. Decide: bug (the product does not do what it should), feature request (the customer wants something it does not do), or question. Ask if unclear.
2. Clean the evidence first. Remove passwords, keys, tokens, connection strings, and personal data (names, emails, phone numbers, addresses, IDs) from logs and examples; replace them with `<removed: key>` or `<removed: email>`. Say in one line what you removed. If a secret was exposed, add that it should be changed.
3. Bug:
   - Title: what breaks, where, in plain words.
   - Steps to reproduce, numbered, from the report. Gaps as `[needed: ...]`.
   - Expected and actual, separately.
   - Where: product version, environment, browser or API version, only as given.
   - How often and since when, as given.
   - Impact: who is blocked and what it stops, with counts the user gave. Customer names only if the user gave them for this.
   - Workaround, if one exists using today's features.
   - Evidence: the cleaned log lines that matter, not the whole log.
   - Severity: your proposal and the reason; the product team sets it.
   - Cause: only if the evidence shows it. Otherwise "unknown", plus the one test that would find it.
4. Feature request: the problem in the customer's words, who asked and how many (only as given), what they do today instead, what it blocks (a deal, a go live), and what would count as solved. No solution design unless asked.
5. Never write a promised fix date or "will be fixed" in the ticket or in any reply to the customer. A customer reply says the issue is logged and being looked at, and when they will hear next only if the user gave that.
6. Filing it in GitHub, Linear or Jira needs the user's yes for this ticket.

## Output
```
DRAFT ticket, not filed
Type: bug / feature request
Title: <...>
Steps to reproduce: 1. <...>
Expected: <...>
Actual: <...>
Where: <...>
Impact: <...>
Workaround: <...>
Evidence (cleaned): <...>
Proposed severity: <level>, because <...>
Removed: <what was taken out>
```

## Never
- Paste a raw log, secret or customer's personal data into a ticket.
- Guess the cause and write it as found.
