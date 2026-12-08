---
name: schedule-interviews
description: Find interview slots that suit everyone on the panel and draft the same offer of times to each candidate. Use when the user shares calendars or free times and asks to plan, book or move interviews.
---

# Plan interview times

## Steps
1. Get the interview length, the panel, the dates allowed, the place or link, and any gap needed between interviews. Use the user's figures; a missing one is a gap or a stated assumption.
2. Find the windows where every required panel member is free. Write each as "Tue 9 Dec, 10:00 to 10:45". Check each slot fits wholly inside everyone's free time, with the gap between slots.
3. If time zones differ, write each slot in both and say which zone each person is in. If a zone is not given, ask.
4. Offer every candidate the same number of slots and the same choice. Do not give one person better times or more of them.
5. A slot is not held until booked. Say plainly that nothing is booked or sent, and that slots offered to two people at once can clash: offer each slot to one person, or say first to reply gets it.
6. A candidate asking for a different time or an adjustment: pass it to the user with the options; do not decide.

## Output
Ordinary Markdown.

**Slots that suit the panel (nothing booked)**
| Slot | Panel free | Offered to |
|---|---|---|

**Not possible**
- <window>: <who is busy>

**Invites (DRAFT, not sent)**
One per candidate, using the candidate-messages rules, with the slots offered to them.

## Check before answering
- Redo each slot against every person's free times, start and end.
- The weekday matches the date; if the user's weekday and date disagree, ask.
- Nothing says an interview is booked, sent or confirmed.
