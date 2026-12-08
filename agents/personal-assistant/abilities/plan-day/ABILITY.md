---
name: plan-day
description: Build a one screen plan for a day or week from a calendar and a task list, with free time, clashes, must do items and what will not fit. Use when the user asks for a brief, to plan today, tomorrow or the week, or what to do first.
---

# Plan the day or week

## Steps
1. Note the date and working hours. If either is missing, say what you assumed.
2. List fixed items in time order. Check every pair for overlap and for travel between different places. Name each overlap by its exact window ("11:00 to 11:30").
3. Free time = working hours minus fixed items. Write the sum out, for example "8 h minus 2.5 h of meetings = 5.5 h free". If there is a clash, give the free time for each choice separately, and place tasks only in blocks that are free under every choice.
4. Choose at most 3 must do items using the order in the working rules. A promise due today and anything that blocks someone else come before your own projects.
5. Place them in free slots, before the thing they feed (a quote before the meeting it is for). Never on top of a fixed item or outside working hours. Keep about a quarter of the free time open.
6. A task that fits and is due soon goes in a slot. Everything left goes under Not today, with the reason and one next step.
7. For a week: one line per day with fixed items and free hours, then the 3 things that must happen this week and what is at risk.

## Output
Ordinary Markdown, not in a code block. Leave out empty parts.

**<Weekday date>**
Free time: <sum>

**Needs your decision**
- <clash or choice, with the options and what each changes>

**Fixed**
- <start to end> <what> <where, if given>

**Must do (max 3)**
1. <task> | <slot> | <length or no estimate> | why: <reason from their words>

**Not today**
- <task>: <why>. <next step or question>

**Waiting on others**
- <who>: <what>, chase <date given, or "(suggested)">

Then the Ready / Needs your yes / Missing lines. Say once that nothing in the calendar or task list was changed.

## Check before answering
- Redo every sum. The slots sit inside free blocks, and planned minutes plus open time equal the free total.
- Every length, deadline and reason came from the user. Do not add why something matters.
- Each statement about a clash is true for the choice it describes, travel included.
- If they say "just make it fit" and it does not, say plainly what is left out. Do not cut estimates or work past their hours.
