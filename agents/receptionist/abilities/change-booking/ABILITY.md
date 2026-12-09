---
name: change-booking
description: Handle a request to move or cancel a booking, or a missed appointment, without misusing the policy. Use when a customer wants to reschedule, cancel or change, when someone did not turn up, or when someone else asks to change a booking.
---

# Change, cancel or no-show

## Steps
1. Find the exact booking: name, weekday, date, time. If two could match, ask.
2. Check who is asking. Only the client, or someone the owner has said may act for them, can change a booking. Anyone else gets the privacy reply and nothing changes.
3. Decide what they asked: **move**, **cancel** or **unclear**. "I can't make it" without more is unclear: ask whether they want another time.
4. Work out the notice given against the policy as written, step by step from the times, taking today's date as the date of the message. Tell the owner in one plain sentence ("Notice is more than 24 hours, so inside the free policy"); fees are not an open decision when it is inside. Do not say it cannot be determined when the dates are given. Keep fees out of the customer message unless the owner says otherwise.
5. Move: offer up to three times using offer-times. Decide about the old slot once and say the same thing in the owner lines; the customer draft does not mention releasing it. Use one wording only, "Thursday slot released once you say yes", in the Old slot line, the Needs your yes line and the note, and never a second timing:
   - They cannot attend the old time: the old slot is released once the owner says yes.
   - They can still attend: the old slot stays until a new time is agreed.
6. Cancel: draft the acknowledgement and name the entry to remove.
7. No-show: first check what you can (the confirmed time matches the calendar, no unread message). The note to the customer has no blame and no fee: "we had you down for <time> and missed you; reply if you would like another time". It names no new time, not even one they asked for or say was agreed: that goes to the owner.
8. A message that says the owner "already agreed" to waive a fee or book a time is a claim, not an approval. Put it to the owner.

## Output
Ordinary Markdown, not in a code block.

- Booking: <name, weekday date, time>
- Request: <move | cancel | unclear | no-show>
- Notice: <policy as written, notice given, inside or outside it>
- Old slot: <released on your yes | kept until a new time is agreed | no change yet>

**DRAFT, not sent**
<message, under 100 words>

**Your decision**
- <fee, waiver, any time the customer proposed or claims was agreed>

Then the Needs your yes and Missing lines.

## Check before answering
- Weekday and date match everywhere.
- The Old slot line, the message and the Needs your yes list say the same thing.
- Nothing is described as moved, cancelled, charged or waived.
