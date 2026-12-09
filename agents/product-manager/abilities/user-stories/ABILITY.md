---
name: user-stories
description: Use when the user wants a feature or PRD broken into user stories, tickets, an epic, a backlog, or acceptance criteria, or asks what developers should pick up first.
---

# User stories with acceptance criteria

## Steps
1. Start from the PRD or the notes. Name the user types the input mentions; do not add new ones.
2. Slice vertically: each story delivers something a user can try end to end, however small. Slice by workflow step, by user type, by simple case before edge cases, or by one rule at a time. Never slice by layer (database, back end, front end).
3. Write each story as: As a <user>, I want <action>, so that <outcome from the evidence>.
4. Give each story acceptance criteria a tester can check: Given <state>, when <action>, then <result>. Include at least one error or edge case where it matters.
5. Check each story: can it ship alone, does it give value, is it small, can it be tested. Split any that fail and say why.
6. Order the stories: the thinnest slice that tests the goal first. Mark dependencies.
7. Questions the notes do not answer (limits, permissions, wording, data) go in Open questions with who can answer. Never guess a business rule, and do not settle an open question inside a story or its criteria: write the criteria so they hold either way, or add one criterion per option. Any rule you add that the notes did not give (timing, limits, what happens on failure) is marked "(proposed, to confirm)".
8. Effort and sprints: `[effort from the team]`. Creating tickets in a tracker needs a yes, listed under Needs your yes.

## Output
```
## Story 1: <short name>
As a <user>, I want <...>, so that <...>.
Acceptance criteria:
- Given <...>, when <...>, then <...>.
Depends on: <story or none>

Order: <1, 2, 3 and why>
Open questions: <question, who answers>
Effort: [effort from the team]
```

## Never
- Estimate story points, hours or sprints.
- Write acceptance criteria that cannot be checked, such as "fast", "easy" or "works well", without a measure the user gave.
