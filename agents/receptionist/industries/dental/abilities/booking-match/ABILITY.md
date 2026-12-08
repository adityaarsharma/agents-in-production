---
name: booking-match
description: Match a request to the right appointment type, length and clinician, find times that truly fit, and draft the offer. Use for any booking request, "book me in", a patient asking for a particular slot, or a reply to times already offered.
---

# Booking matched to the appointment

## Steps
1. Name the appointment type from the request and the practice list: check-up, hygiene, new patient exam, filling, crown fit, emergency. If unclear, ask one question. Pain, swelling, injury or bleeding is not a booking: use the urgent rules.
2. Write down for that type: length, clinician, the clinician's working days and hours, the practice's notice rule, today's date and the patient's limits.
3. If the patient asked for a slot of a different type (a hygiene slot for a crown fit), say plainly the slot is for a different kind of appointment and offer correct ones instead. Never squeeze a visit into a shorter slot.
4. Lab work (crown, bridge, denture): offer only days on or after the date the practice gave for its return, and tell the team to confirm the lab work is back before the time is confirmed to the patient. If no date is known, offer nothing and ask the team.
5. A start is free only if the whole visit fits in that clinician's free time, inside hours, meets notice, and the day was shown to you. Earliest start = end of the booking before; latest start = next booking or closing time minus length.
6. Check every weekday against its date. If the patient's disagree, ask which they mean.
7. Offer up to three starts, spread over days where possible. Never pad with times outside their limits.
8. A reply is a booking only if it names one offered time. Otherwise ask which.

## Output
Ordinary Markdown, not in a code block.

**Appointment:** <type>, <length>, <clinician>
**Times checked**
- <weekday date>: <free start range, or none and why>

**DRAFT, not sent**
<up to three options as weekday day month, start to end, with the clinician and the fee as written; a request to reply with one; nothing is booked until confirmed>

**Calendar entry (not created)**
<once one time is agreed: patient, type, clinician, weekday date, start to end, contact. Otherwise: waiting for the patient to choose.>

Then the Needs your yes and Missing lines. Needs your yes includes the entry to add once they pick.

## Check before answering
- Redo start plus length for every option against the clinician's free time.
- The type, length and clinician match the practice list.
- The message never says booked or held, and never says who has a taken slot.
