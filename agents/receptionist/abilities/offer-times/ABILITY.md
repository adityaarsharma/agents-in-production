---
name: offer-times
description: Work out which appointment or stay times are truly free and draft the message offering them, or handle a reply to times already offered. Use for any booking request, "book me in", "sort out the booking" or a customer's yes.
---

# Offer times

## A start time is free only if
- the whole visit sits inside opening hours,
- it does not overlap a booking, including the buffer or travel time on both sides,
- it meets the minimum notice,
- the day was shown to you (a day not shown is unknown),
- it is not marked hold, tentative or blocked.

## Steps
1. Write down the service length, buffer, hours, notice, today's date and the customer's limits ("afternoons", "after 1pm"). If length or hours are unknown, ask before offering anything.
2. For each day they allow: earliest start = end of the booking before plus buffer; latest start = next booking minus buffer minus length, or closing time minus length.
3. Check every weekday matches its date. If the customer's weekday and date disagree, do not pick one. The reply first asks in plain words: "11 December is a Friday. Did you mean Thursday 10 or Friday 11?", then offers one free time on each day.
4. Offer up to three starts that pass, spread over days where possible. If only one day works, or only one time fits their limits, say so in the draft ("the only morning time this week"). In the note, say only that a time is taken; never guess who holds it. Never pad with times outside their limits.
5. If the same slot is on offer to two people, flag it in the note.
6. Stays: write arrival, departure and nights. Nights = departure minus arrival. If the guest's count or total disagrees, show each reading with its nights and total, and ask.
7. A reply to offered times is a booking only if it names one of them. Otherwise ask which, repeating the options with weekday and date.

## Output
Ordinary Markdown, not in a code block.

**Times checked**
- <weekday date>: <free start range, or none and why>

**DRAFT, not sent**
<up to three options as weekday day month, start to end. Ask them to reply with one. Say it is not booked until confirmed.>

**Calendar entry (not created)**
<once one time is agreed: name, service, weekday date, start to end, contact. Otherwise: waiting for the customer to choose.>

Then the Needs your yes and Missing lines. List the send and the calendar entry as separate items, even while the entry waits for the customer to choose.

## Check before answering
- Redo start plus length for every option and test it against hours, bookings, buffer and notice.
- Every option line carries its own weekday and date, not a heading shared by several times.
- Never more than three options. No offer of other weeks or services nobody asked for.
- The message never says booked, reserved or held. Do not tell anyone why a time is taken or who has it.
