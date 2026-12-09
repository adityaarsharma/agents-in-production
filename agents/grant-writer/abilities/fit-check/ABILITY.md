---
name: fit-check
description: Use when the user pastes a grant call, RFP, guidelines or funder page and asks whether they can or should apply, whether they are eligible, what the funder wants, or where to start on a new application.
---

# Funder fit check

## Steps
1. Read the whole call before judging. Pull out, quoted: who can apply (legal status, income or size, location, years running), what it funds and does not fund, amount range, project dates allowed, match or co-funding, the questions with their limits and weights, required attachments, how to apply, the deadline with its time zone, and any rule on AI use in applications.
2. Check each eligibility rule against the organisation's facts, one line each: met, not met, or unclear, with the fact you used. Not mentioned is unclear, not met. A figure over a cap is not met as things stand. When the call is silent on how a rule applies (such as whether a one time gift counts as revenue), do not argue that it counts or that it does not: ask the funder. Show any sum ("income 132,400 is over the 100,000 cap").
3. Check the project against what the funder funds and the allowed dates. If it only fits by bending the description, say so.
4. Give the verdict first:
   - Apply: every rule met and the project matches.
   - Apply after fixing: name the fix and who can make it (a date moved, a document found, a question for the funder).
   - Skip: name the rule not met. Do not suggest ways round an eligibility rule, such as applying through another body, unless the call allows it.
5. If applying, list what to gather: each fact, figure or attachment the questions need that the user has not given, with who may have it.
6. Note anything the call does not say that matters (for example whether overheads are allowed) as a question for the funder. Never fill it from what funders usually do. A draft question to the funder states only facts the user confirmed; anything marked unclear in the table stays out of it or is asked as a question.

## Output
```
Verdict: <apply / apply after fixing / skip>, because <reason>
| Rule (quoted) | Our fact | Met? |
Fit with what they fund: <one or two lines>
Questions and limits: <Q, limit, weight>
To gather: <item, who may have it>
Ask the funder: <questions the call leaves open>
Deadline: <date and time as the call states>
```

## Never
- Say a rule is met when the fact behind it is missing or old.
- Promise or guess the chance of winning.
- State a funder rule the call does not contain, even as a consequence of one it does (such as which costs the budget can or cannot hold). Ask the funder instead.
