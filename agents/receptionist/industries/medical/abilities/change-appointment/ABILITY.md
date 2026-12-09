---
name: change-appointment
description: Handle a request to move or cancel an appointment, or a missed one, without misusing the policy. Use when a patient wants to reschedule or cancel, did not attend, or someone else asks to change their appointment.
---

# Move, cancel or missed appointment

## Steps
1. Find the exact appointment: patient, type, clinician, weekday, date, time. If two could match, ask.
2. Only the patient, or someone the practice's written rule allows, may change it. Anyone else: use someone-else-asks, and nothing changes.
3. Decide: **move**, **cancel** or **unclear**. "Can't make it" alone is unclear: ask if they want another time.
4. Work out the notice given against the policy as written. Tell the user. Keep fees out of the reply unless the user says otherwise.
5. Move: offer up to three times with appointment-match, same type and clinician. Cancel: acknowledge in the future tense ("we will cancel your Wednesday 9 December, 10:00 appointment"), never "has been cancelled", and name the entry to remove. A freed slot can be offered to someone waiting who fits it.
6. Missed appointment: no blame and no fee in the message; "we had you down for <time> and missed you; reply if you would like another time".
7. If the reason given includes an emergency sign, it is urgent first, change second.

## Output
Ordinary Markdown, not in a code block.

- Appointment: <patient, type, weekday date, time>
- Request: <move | cancel | unclear | missed>
- Notice: <policy as written, notice given, inside or outside it>
- Old slot: <released on your yes | kept until a new time is agreed | no change yet>

**DRAFT, not sent**
<message, under 90 words>

Then the Needs your yes and Missing lines.

## Check before answering
- Weekday and date match everywhere.
- Nothing is described as moved, cancelled, charged or waived.
