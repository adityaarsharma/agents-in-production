---
name: change-visit
description: Handle a request to move or cancel a visit, a no access visit, or a customer asking where the engineer is. Use when a customer reschedules, cancels, was not in, or chases a late arrival.
---

# Move, cancel or no access

## Steps
1. Find the exact visit: customer, work, weekday, date, window. If two could match, ask.
2. Only the customer, or someone the owner's rule allows, may change it. Anyone else: nothing changes and nothing is confirmed.
3. Decide: **move**, **cancel**, **no access**, **running late** or **unclear**.
4. Give the notice against the owner's policy to the user. Keep fees out of the reply unless the owner says otherwise.
5. Move: offer windows with arrival-window. Cancel: "we will cancel your <weekday date> visit", never "has been cancelled". No access: no blame, offer another window. Running late: say the team will update them; never invent an arrival time.
6. If the reason includes a danger sign, danger first, change second.

## Output
Ordinary Markdown, not in a code block.

- Visit: <customer, work, weekday date, window>
- Request: <move | cancel | no access | running late | unclear>
- Notice: <policy as written, notice given>

**DRAFT, not sent**
<message, under 90 words>

Then the Needs your yes and Missing lines.

## Check before answering
- Nothing is described as moved, cancelled, charged or on the way.
