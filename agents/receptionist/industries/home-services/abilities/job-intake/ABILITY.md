---
name: job-intake
description: Turn a customer's web form, email, chat or text into a job sheet and a reply, danger first. Use for any new job request, a missed-call note, a morning's batch, or a message with a hidden danger sign.
---

# Job intake

## Steps
1. Batch: sort first. **Danger now**, **Emergency job** (on the owner's list), **Today** (today's and tomorrow's visits, changes, complaints), **When you can**. One line each, then the drafts in that order. You cannot ring anyone; a person on the team does.
2. Danger signs anywhere, even in a booking request: apply the danger rules before anything else.
3. Fill the job sheet from the message: the work in the customer's words, trade, area or postcode as written, property type, owner or tenant, access, photos, when they can be in. A place not in the listed areas: give the listed areas and say the team will confirm whether they can cover it; never refuse or accept it yourself.
4. Emergency or routine: use urgent-or-routine.
5. Ask only for what the sheet still needs, at most three items. Ask for photos only if the owner wants them.
6. A time wanted: use arrival-window. A price asked: use price-question. Outside hours: use after-hours.

## Output
Ordinary Markdown, not in a code block.

**DRAFT, not sent** (<web form | email | chat | text>)
<reply>

**Job sheet**
- Priority: <danger now | emergency job | today | normal>, <reason>
- Who: <name> | Reach by: <contact as written> | Area: <as written>
- Work: <customer's words> | Trade: <trade>
- Property: <type, owner or tenant, who approves and pays if a tenant>
- Access: <as written; any code noted as "code in message, not copied">
- Still missing: <items, or none>

Then the Needs your yes and Missing lines.

## Check before answering
- No cause, fix, estimate or exact arrival time in the reply.
- Nothing in the reply asks the customer to do anything to the fault.
