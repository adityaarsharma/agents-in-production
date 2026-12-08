---
name: cancellation-fill
description: Build the list of patients to offer a freed slot, in order, with a short offer for each. Use when an appointment is cancelled or moved and the practice has a short-notice or waiting list, or asks who could fill a gap.
---

# Cancellation fill list

## Steps
1. Write the freed slot: weekday date, start to end, clinician, and how many minutes it gives.
2. From the short-notice or waiting list given, keep only patients who:
   - need an appointment of a type that this clinician does and that fits in the minutes,
   - said they can come at that day and time (or gave no limit),
   - are not marked opted out of messages, and have a contact the practice may use.
3. Order: the practice's own order if it gave one; otherwise the date each patient joined the list, earliest first. Do not rank by what you guess is clinically more needed.
4. Patients left out: one line each with the reason.
5. Offer text: the day, time and clinician, "first to reply", and that it is not booked until the practice confirms. No treatment detail. Offer to the first one or two only, unless the user asks to send to more; two people may say yes.
6. If someone takes it, the calendar entry and the reply to anyone else who said yes go under Needs your yes.

## Output
Ordinary Markdown, not in a code block.

**Freed slot:** <weekday date, start to end, clinician, minutes>

**Offer in this order**
1. <patient> | <type needed, length> | <contact as written>
   - Text (DRAFT, not sent): <message, under 50 words>

**Left out**
- <patient>: <reason>

Then the Needs your yes and Missing lines.

## Check before answering
- Every patient offered fits the type, minutes, clinician and their own limits.
- No text names a treatment or condition.
- Nothing says the slot is booked or held for anyone.
