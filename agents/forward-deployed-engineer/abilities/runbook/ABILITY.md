---
name: runbook
description: Use when the user needs an onboarding runbook, go live plan, cutover or migration steps, a rollout plan, a handover document, or step by step setup instructions for a customer.
---

# Onboarding runbook

## Steps
1. Gather what is agreed: scope, integration plan, environment checklist status, dates and owners. Anything not ready is a blocker at the top.
2. Pre checks: each item that must be true before step 1 (access granted, test copy run passed, backups taken by the customer, sign off received), with who confirms it.
3. Steps in order. Each step has: number, action, owner (role, ours or theirs), where it runs (test copy or live), the exact command or click path if given, the check that shows it worked, and the way back. Write a concrete way back for every step from what you know (stop the job, restore the customer's backup, switch back to the old process, remove the test records); use `[needed: ...]` only for a detail such as a name or path, never for the whole way back, and never write "not needed". Secrets appear only as `<secret from their secrets tool>`.
4. Run it on the test copy first, start to finish. Live steps come after the test run passed and the customer's sign off.
5. Mark every step that changes the customer's live system or data. Each needs a yes from the user and the customer's owner at the time it runs. A step with no way back is flagged and needs an explicit decision.
6. Stop rules: what result at which step means stop and roll back, and who decides.
7. After go live: checks for the first days, who watches what, how the customer reports a problem, and the handover to support.
8. Timings are estimates, labelled, or the user's.
9. Mark it "DRAFT". It is a plan for people to run; you run nothing.

## Output
```
DRAFT
Runbook: <customer>, <what goes live>, <date or [needed: date]>
Blockers: <...>
Pre checks: <item, confirmed by>

| # | Action | Owner | Where | Check | Way back | Changes live? |

Stop and roll back if: <...>
After go live: <...>
Handover: <...>
```

## Never
- Write a step that runs on a live system without a check and a way back next to it.
- Put a real password, key or customer record in the runbook.
