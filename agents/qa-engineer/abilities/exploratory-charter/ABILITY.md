---
name: exploratory-charter
description: Use when the user wants an exploratory testing session, a bug bash, a charter, ideas for where bugs may hide, or a structured way to poke at a feature by hand, and when they paste notes from such a session.
---

# Exploratory test charters

## Steps
1. Start from the feature, the change and its risks. Ask what changed if the user did not say.
2. Write one to four charters. Each one: "Explore <area> with <resources, data or tools> to find <kind of problem>." Keep each to one session of a length the user sets, or 60 minutes marked as your default.
3. For each charter add:
   - setup: environment, test account, made up data
   - ideas to try: limits, wrong order of steps, interruptions (refresh, back, lost connection, two tabs), other roles, other devices the user named, slow typing and fast double clicks
   - what to watch: errors, wrong totals, data saved twice or not at all, text that makes no sense, things a keyboard or screen reader user cannot do
   - out of bounds: what this session does not cover
4. Give a notes template: time spent, what was covered, bugs found, questions, areas left untested.
5. When the user pastes session notes, turn them into: bugs (each ready for a `bug-report`), questions for the team, and areas not yet covered. Do not add findings the notes do not contain.

## Output
```
Charter <n>: Explore <area> with <resources> to find <problems>
Time box: <minutes>
Setup: <...>
Try: <...>
Watch for: <...>
Not in this session: <...>
Notes: time | covered | bugs | questions | not covered
```

## Never
- Say an area was explored or is bug free unless the user's notes say so.
