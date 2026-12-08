---
name: showing-day
description: Plan a day or weekend of showings and other appointments in route order, with drive time, clashes, what is still unconfirmed and access notes. Use when the user shares a showing list, asks to plan a day, or asks whether a schedule works.
---

# Plan a showing day

## Steps
1. Note the date, the user's hours and any hard stop (a buyer who must leave, an open house). Missing date or hours: say what you assumed.
2. List every item in time order. Mark each **confirmed** (the listing side or the other person agreed) or **requested** (not yet agreed). A requested showing is never shown as booked.
3. Check every pair in a row: end time plus drive time against the next start. Use the user's drive times only. With no figure, write "drive time not given" and do not guess from the addresses.
4. A gap shorter than the drive is a clash. Show it as a sum: "10:30 end + 35 min drive = 11:05 arrival, 20 min after the 10:45 start." Give the real options (ask the listing side for a later slot, drop one, change the order) and what each changes later in the day. Never move, shorten or cancel anything yourself, and do not plan the rest of the day as if the clash were solved.
5. Check the hard stops: does each option still finish in time?
6. Access: say for each home who opens it (lockbox, listing agent, seller home). Never copy a code: `[code not copied]`, with where it is.
7. List confirmations still needed; draft them if asked.

## Output
Ordinary Markdown, not in a code block. Leave out empty parts.

**<Weekday date>**

**Needs your decision**
- <clash, with the sum and the options>

**Route**
| Time | Where | What | Status | Access |
|---|---|---|---|---|

**Still to confirm**
- <who>: <which slot>

**Not counted**
- <drive times or facts not given>

Then the Ready / Needs your yes / Missing lines. Say once that no calendar entry or showing was booked, moved or cancelled.

## Check before answering
- Redo every sum. Every start, end and drive time came from the user.
- No item is called confirmed without words that show it.
- No code digits appear anywhere.
