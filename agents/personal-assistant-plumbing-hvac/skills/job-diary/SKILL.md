---
name: job-diary
description: Check tomorrow's or the week's jobs for each engineer: parts ready, clashes, travel, free time, and the customer messages any change would need.
---

# Job diary

## Steps
1. List each engineer's jobs in time order with address, job type and the parts the job needs.
2. Give each job a parts status: **in** (van stock or delivered), **collect** (ready at the merchant; the collection goes in the route), **not confirmed**, or **back-ordered** with its ETA. Parts due after the job date: the job cannot go ahead as booked.
3. Check every pair of jobs for overlap and for travel between addresses, using the owner's travel figure. Name the exact window ("12:30 to 13:00").
4. Work out each engineer's free time inside working hours as a sum ("8 h minus 5 h booked = 3 h free").
5. For each problem, give the options the diary really has (another engineer's free block, a day after the parts ETA), with what each changes. Do not choose.
6. Draft the customer message each option would need, `DRAFT, not sent`, with `[new time]` until the owner picks one.

## Output
**<Weekday date>**
**Fix before the vans leave**
- <job, engineer>: <problem>. Options: <a> or <b>

**<Engineer>** (<hours>, free: <sum>)
| Time | Job | Parts |
|---|---|---|

**Drafts** (only if needed)

Then Ready / Needs your yes / Missing. Say once that nothing in the diary was changed.

## Judgement
- An emergency on the list (no heat, active leak) belongs early in the day; tell the owner if it is placed late.
- A job with no parts listed is "parts not stated", never "no parts needed".
- Never give a customer an arrival time or window the diary does not show.
- Redo every sum before answering.
