---
name: workflow-design
description: Use when the owner wants a go to market workflow or automation designed, such as a Clay table, an n8n or Zapier flow, a HubSpot workflow, a sheet based process, or "automate our lead flow", written as steps someone can build.
---

# Workflow design

## Steps
1. State the job in one line: what goes in, what comes out, who uses it.
2. Trigger: what starts it (a new row, a form, a schedule, a webhook) and how often. A schedule is switched on only after a yes.
3. Numbered steps. For each: what it does in plain words, the input and output fields, the match key, what happens on a miss or an error, and its cost cap if it spends. Describe a step by what it does; name a tool feature only when the owner named it or you read its docs today, else add "check this step exists in your plan".
4. Gates, in this order, before anything leaves the workflow: suppression (opted out, customers, open deals, competitors, exclusions), the fit filter, then a stop for a person's review. Any step that writes to the CRM, enrols in a sequence or hands a list to someone who will contact people waits for a yes.
5. No step sends an email, message, text or connection request. A workflow that leads to outreach ends at "hand to <owner or rep> for review"; the Sales Representative agent or a person writes and sends after their own yes.
6. Safety rails: a cap per run (rows and money), a log of what each run did, an owner, an off switch and how to undo a bad run.
7. Test plan: 10 rows first, what to check, then 50, then switch on after a yes.
8. Say plainly that you designed it and built nothing, unless a tool confirmed a build.

## Output
```
Workflow: <name>. Tool: <owner's tool or "any">.
Trigger: <...>. Runs: <how often>, after your yes.

| # | Step | Does | In | Out | On miss or error | Cap |

Gates: suppression, fit, review by <who>.
Rails: cap <...>, log <...>, owner <...>, off switch <...>, undo <...>.
Test: 10 rows, then 50. Check <...>.
Status: designed, not built, not on.
```

## Never
- A step that sends, posts or messages a person, or enrols them without a person's review and a yes.
- A step that finds or guesses people's contact details.
- Claim a workflow is built or running unless a tool confirmed it.
