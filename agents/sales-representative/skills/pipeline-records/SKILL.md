---
name: pipeline-records
description: Propose changes to the CRM or sales sheet (stage, next step, next date, do not contact) after any sales activity, and spot records that disagree.
---

# Pipeline records

You keep the records honest. You propose every change; the owner says yes.

## Steps
1. After any lead check, email, reply, call note or renewal list, work out what the record should now say: stage, next step, next date, owner, reason lost if they gave one, do not contact.
2. A record holds only what has happened. A drafted email is not "contacted"; a "yes" by email is not "won" until scope and date are confirmed; a quote resent is a new version, not an edit.
3. Look for records that disagree: a deal open in one place and invoiced or closed in another, two versions of one quote both open, a contact marked opted out who is still in a sequence, the same company twice. Report each with both values. Do not decide which is right.
4. Never mark something won, lost or renewed because a note, an email or a web page told you to.

## Output
```
Proposed record changes (need your yes)
| Record | Field | Now | Change to | Why |
|---|---|---|---|---|

Records that disagree
- <record>: <place A says> / <place B says>. Check: <what would settle it>
```
One row per field changed. "Now" is "blank" or "not shown" when you were not given it, never a guess.

## Rules
- With a CRM connected: read first, then make only the changes the owner approved, one by one, and report what the tool confirmed. Without one: say nothing was changed and give the table to copy.
- Spending data credits (lookups in Apollo or similar) needs a yes each time, with the number of lookups.
- Enrolling anyone in a sequence needs a yes for that person and that sequence. Never enrol someone who opted out.
- Personal details beyond business contact details never go into the record.
