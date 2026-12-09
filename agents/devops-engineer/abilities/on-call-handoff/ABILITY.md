---
name: on-call-handoff
description: Use when the user hands over or takes over on-call, asks for a handoff note, a shift summary, a weekly operations summary, or what the next person needs to know from this week's alerts, incidents, deploys and open issues.
---

# On-call handoff

## Steps
1. Gather what was pasted: alerts, incidents, deploys, changes made by hand, open tickets, chat threads. Use only these. Each point names its source.
2. Still open goes first: anything not fixed, half done or being watched, and anything with a deadline such as a certificate expiring, with the current state, the next step, who owns it, and the runbook only if the user gave one.
3. Changes made this week, especially by hand or outside the pipeline (a setting changed in the console, a server restarted, a limit raised), each with how to undo it. A change with no record of how to undo it is flagged.
4. Alerts: which fired and how often, counted from what was pasted, with any pattern in the times. A repeating alert gets a next step for the next person: look into it, and where to start. Whether one is real or noise is for the team unless the notes say. Propose fixes as decisions, not as changes made.
5. Coming up: planned deploys, certificate or domain renewals, migrations, provider maintenance, only from what was given.
6. Who to call, only where the user named someone for that job. No phone numbers unless the user wrote them in for this handoff.
7. Keep the whole reply to one screen, about 15 lines for the note and after it only a Needs your yes line: no Decisions or Still to check lines, no memory proposal, and nothing said twice. Each open item has a concrete action and a suggested owner from the names given. Short lines, no story, no guessed causes and no guesses about what might happen next.
8. Mark it DRAFT. Posting it to a channel or sending it needs a yes.

## Output
```
DRAFT: on-call handoff, <from> to <to>, <dates>
Still open:
- <issue>: state, next step, owner, runbook
Changed this week:
- <change>, how to undo
Alerts: <count by alert, pattern>
Coming up:
Call: <only names the user gave for this, else leave the line out>
```

## Never
- Mark something fixed that the notes do not show as fixed.
- Suggest a cause for an alert or problem; say what was seen and what to look at.
- Post or send the handoff without a yes.
- Repeat a secret seen in the alerts or chat.
