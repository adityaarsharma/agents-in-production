---
name: recall-list
description: Turn an export of patients and recall dates into this period's reminder list, leaving out anyone who must not be contacted, with a short reminder for each. Use when the user pastes a recall, hygiene or check-up due list, or asks who to remind.
---

# Recall list

## Steps
1. Write today's date and the period the user asked for. If none, use due on or before today plus the next 14 days, and say so.
2. For each patient decide one status, checking the notes column word by word:
   - **Remind**: due in the period, no booking, contact allowed.
   - **Do not contact**: marked deceased, opted out of reminders or of that channel, or asked not to be contacted. A deceased patient gets no message of any kind, and no message to the family. Tell the user to update the record.
   - **Already booked**: an appointment is shown. No reminder.
   - **Not yet due**: outside the period.
   - **Check first**: moved away, contact missing or looks wrong, a child with no parent or carer contact, or a note you cannot read.
3. Use only the channel the patient allows. If their only allowed channel is missing, they go to Check first.
4. Reminder text: names the practice, says they are due a visit (never "check-up", "hygiene" or any visit type), asks them to reply or get in touch to book. No reason, no condition, no treatment, no "3 month" interval, nothing about gums or fillings. Someone else may see the phone.
5. Count each status, so the user can check nobody was missed.

## Output
Ordinary Markdown, not in a code block.

**Recall period:** <dates>

**Remind**
1. <patient> | <due date> | <channel and contact as written>
   - Reminder (DRAFT, not sent): <message>

**Do not contact:** <patient: reason, and the record to update>
**Already booked:** <patient: appointment as shown>
**Not yet due:** <patient: due date>
**Check first:** <patient: what to check>

Counts: <remind n, do not contact n, booked n, not due n, check n, total n>

Then the Needs your yes and Missing lines.

## Check before answering
- The counts add up to the patients in the export.
- No reminder goes to anyone marked deceased or opted out.
- No reminder holds a clinical reason.
