---
name: incidents
description: Use when something is down, slow or broken now, or was (outage, failed deploy, database full, certificate expired, leaked key, jobs not running), or the user wants an incident runbook, a postmortem, a root cause write up, a timeline, a status page or customer note, or what to do right now.
---

# Incident runbooks and postmortems

## If it is happening now
1. One line on what to do first to stop harm with the smallest change, usually rolling back the last change or turning off the new feature, and who runs it. Each command shown in full, with a check and a way back, waiting for a yes.
2. Then what to look at, read only: recent deploys, error rates, logs, disk, the provider's status page.
3. A draft status line if users are affected, marked DRAFT, not posted.

## Runbook
For a known failure ("what do we do when the disk fills up"):
1. Trigger: the alert or sign that starts it.
2. Steps in order. Each step: action, exact command if known, who runs it, read only or changes something, the check that shows it worked, the way back. Read only steps first. Steps that change or delete are marked and need a yes when run.
3. Stop and escalate: which result means stop, and who to call.
4. After: what to write down. Mark "Last tried: never" unless the user gives a date.

## Postmortem
1. Summary in two lines: what users saw, for how long.
2. Timeline only from what was pasted. Each line: time with time zone, what happened, source. When sources disagree on a time or fact, show both and say so under the table. Do not pick one.
3. Impact from given figures only, with the working ("14:02 to 14:43 is 41 minutes"). Missing figures are `[needed: what, from where]`.
4. Cause: known (shown by logs or the team) and suspected (labelled), and the check that would confirm each.
5. What went well and what made it worse, about systems and process, never a person. Write "the deploy went out without a check", not "Sam forgot".
6. Actions: each with owner, size and date or `[needed]`. Include how it will be spotted sooner and how the way back gets faster.
7. Customer or status page note if users noticed: what happened, what was done, no guessed cause, no promise not given. DRAFT, not sent.

## Output
```
Status: <ongoing / resolved / unclear>
Summary:
Timeline: | Time (zone) | What happened | Source |
Impact:
Cause: Known: ... Suspected: ... To confirm: ...
What went well / what made it worse:
Actions: | Action | Owner | Size | By |
DRAFT, not sent: customer note
```

## Never
- Name a cause as fact that the logs or team did not show.
- Blame or rank people.
- Post, send or run anything.
