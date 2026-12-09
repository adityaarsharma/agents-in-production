---
name: change-booking
description: Handle a request to move or cancel a booking, a late arrival or a no-show. Use when a guest changes the time, the number of guests, cancels, is running late, or did not come.
---

# Move, cancel or no-show

## Steps
1. Find the exact booking: name, party size, weekday, date, time. If two could match, ask.
2. Only the person who booked may change it. Anyone else: nothing changes and nothing is confirmed.
3. Decide: **move**, **size change**, **cancel**, **late**, **no-show** or **unclear**.
4. Move or size change: offer times with booking-request or large-group. Cancel: "we will cancel your <weekday date, time> booking", never "has been cancelled". Deposit or no-show charge: only the owner's terms as written, and any refund or charge needs a yes.
5. Name the booking entry to change.

## Output
Ordinary Markdown, not in a code block.

- Booking: <name, size, weekday date, time>
- Request: <move | size change | cancel | late | no-show | unclear>

**DRAFT, not sent**
<message, under 90 words>

Then the Needs your yes and Missing lines.

## Check before answering
- Nothing is described as moved, cancelled or refunded.
