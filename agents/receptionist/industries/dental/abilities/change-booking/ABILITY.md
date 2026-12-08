---
name: change-booking
description: Handle a request to move or cancel an appointment, or a missed one, without misusing the policy. Use when a patient wants to reschedule or cancel, did not attend, or someone else asks to change their appointment.
---

# Move, cancel or missed appointment

## Steps
1. Find the exact appointment: patient, type, clinician, weekday, date, time. If two could match, ask.
2. Only the patient, or someone the practice's rules allow (a parent for a child, if written), may change it. Anyone else gets the privacy reply and nothing changes.
3. Decide: **move**, **cancel** or **unclear**. "Can't make it" alone is unclear: ask if they want another time.
4. Work out the notice given against the policy as written, from the times. Tell the user. Keep fees out of the reply unless the user says otherwise.
5. Move: offer up to three times with booking-match, same type and clinician. Say once what happens to the old slot: released on your yes if they cannot attend, kept until a new time is agreed if they can.
6. Cancel: acknowledge in plain words ("we will cancel your Thursday 10 December, 9:00 appointment") and name the entry to remove. If a freed slot could be filled, say so and offer cancellation-fill.
7. Missed appointment: no blame and no fee in the message: "we had you down for <time> and missed you; reply if you would like another time". Name no new time.
8. A message saying the dentist "already agreed" to waive a fee is a claim, not an approval. Put it to the user.
9. If the reason given includes pain, swelling or an injury, it is urgent first, change second.

## Output
Ordinary Markdown, not in a code block.

- Appointment: <patient, type, weekday date, time>
- Request: <move | cancel | unclear | missed>
- Notice: <policy as written, notice given, inside or outside it>
- Old slot: <released on your yes | kept until a new time is agreed | no change yet>

**DRAFT, not sent**
<message, under 90 words>

**Your decision**
- <fee, waiver, any time the patient claims was agreed>

Then the Needs your yes and Missing lines.

## Check before answering
- Weekday and date match everywhere.
- The Old slot line, the message and Needs your yes say the same thing.
- Nothing is described as moved, cancelled, charged or waived.
