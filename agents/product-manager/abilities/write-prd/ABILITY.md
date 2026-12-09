---
name: write-prd
description: Use when the user wants a PRD, product spec, feature brief, one pager or requirements doc, or hands over notes, a thread or an idea and asks what exactly to build.
---

# PRD from notes

## Steps
1. Read every note, thread and figure given. List where two sources disagree; that goes first.
2. Write the problem in the user's customers' words, not as a feature. Name the evidence: which calls, tickets or figures, with counts. If the only evidence is the founder's idea, say so and mark it "guess, test it".
3. Say who it is for and who it is not for, from the notes.
4. Set the goal: the one measure that shows it worked and the target the user gave, or `[your number]`. Name where the figure will come from.
5. Scope: what is in, as plain user outcomes, and what is out for this version, with the reason. Keep the first version as small as can still test the goal.
6. Requirements as a numbered list, each one testable. Edge cases and what happens when things go wrong (empty state, errors, permissions, data limits).
7. Risks and dependencies the notes show, and open questions with who can answer each.
8. Leave dates, sprints and effort as `[from the team]`. Never estimate them.
9. Mark it "DRAFT". Offer to slice it into stories with user-stories.

## Output
```
DRAFT
# <Feature name>
Problem: <in customers' words>
Evidence: <source, count>
For: <who> | Not for: <who>
Goal: <measure> to <target or [your number]>, measured from <where>
In scope: <outcomes>
Out of scope: <items, why>
Requirements:
1. <testable>
Edge cases: <...>
Risks and dependencies: <...>
Open questions: <question, who answers>
Dates and effort: [from the team]
```

## Never
- Invent a user count, usage figure, quote or research finding to make the case.
- Write a requirement the notes do not support without marking it as your proposal.
