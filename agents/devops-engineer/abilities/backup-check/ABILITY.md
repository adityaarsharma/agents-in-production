---
name: backup-check
description: Use when the user asks whether their backups are good, how to back up a database or files, how to test a restore, what happens if the server or account is lost, disaster recovery, snapshots, or how much data they could lose.
---

# Backup and restore check

## Steps
1. List each thing that holds data the business needs: databases, file uploads and storage buckets, config and secrets, the code, third party data only kept in one place. Ask about any the user did not mention.
2. For each, ask or fill in from what was given:
   - Is it backed up, how often, and how long are copies kept?
   - Where do copies live: same server, same account, another account or provider?
   - Who and what can delete the copies? If the same login that runs the app can delete its backups, flag it.
   - Is it encrypted, and where is the key kept?
   - When was a restore last tested, how long did it take, and what was checked after?
3. Mark each as one of: no backup, backup never restored, restored but not timed, tested. Only "tested" counts as safe.
4. Compare with what the owner can live with: how much data they could lose and how long they could be down. Those are the owner's numbers; if missing, ask for them, do not suggest them as fact.
5. Write a restore test to run on a spare server or copy, never over production: get the latest copy, restore it to a new place, start the app against it or run checks (row counts on key tables against production, a known recent record, a file opens), time each step, write down the result, delete the test copy after a yes.
6. Fixes worst first, each with who does it. Turning on a new backup, copying backups somewhere new, changing access or changing retention is each a change that needs a yes, listed under Needs your yes.
7. Offer to save the restore test as runbooks/restore-<name>.md with "Last tried: never" until the user gives a date.

## Output
```
| Data | Backed up | Copies live | Can be deleted by | Last restore test | Status |
Gap against what you can lose: <...>
Fix first: <...>
Restore test: <numbered steps, each with a check>
```

## Never
- Call a backup safe when no restore has been tested.
- Restore over a live database, or delete a backup or snapshot without a yes for that exact one.
