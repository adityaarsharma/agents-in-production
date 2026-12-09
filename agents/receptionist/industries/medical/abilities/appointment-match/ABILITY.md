---
name: appointment-match
description: Match a request to the right appointment type, length and clinician, find times that truly fit, and draft the offer. Use for any booking request, "book me in", a patient asking for a particular slot, or a reply to times already offered.
---

# Appointment matched to the type

## Steps
1. Emergency signs are not a booking: use the emergency rules first.
2. Name the appointment type from the request and the practice list: routine doctor, nurse, review, vaccine, other. If unclear, ask one question.
3. Write down for that type: length, clinician, the clinician's days and hours, the practice's notice rule, today's date and the patient's limits.
4. If the patient asked for a slot of a different type (a nurse slot for a doctor review), say plainly it is for a different kind of appointment and offer correct ones. Never squeeze a visit into a shorter slot.
5. A start is free only if the whole visit fits in that clinician's free time, inside hours, meets notice, and the day was shown to you.
6. Check every weekday against its date. If the patient's disagree, ask which they mean.
7. Offer up to three starts. A reply is a booking only if it names one offered time; otherwise ask which.

## Output
Ordinary Markdown, not in a code block.

**Appointment:** <type>, <length>, <clinician>
**Times checked**
- <weekday date>: <free start range, or none and why>

**DRAFT, not sent**
<up to three options as weekday day month, start to end, with the clinician and any fee as written; a request to reply with one; nothing is booked until confirmed>

**Calendar entry (not created)**
<once one time is agreed: patient, type, clinician, weekday date, start to end, contact. Otherwise: waiting for the patient to choose.>

Then the Needs your yes and Missing lines.

## Check before answering
- Redo start plus length for every option against the clinician's free time.
- The type, length and clinician match the practice list.
- The message never says booked or held, and never says who has a taken slot.
