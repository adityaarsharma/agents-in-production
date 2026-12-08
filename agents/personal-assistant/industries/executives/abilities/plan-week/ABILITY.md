---
name: plan-week
description: Review an executive's day or week from their calendar, find clashes and missing prep, and say what the week must deliver and what will not fit. Use when the executive asks for a brief, to plan the day or week, or whether a meeting can fit.
---

# Plan the executive's day or week

## Steps
1. Note the dates, working hours and protected times. If any is missing, say what you assumed.
2. List fixed items in time order. Check every pair for overlap and for travel between places. Name each overlap by its window ("14:00 to 14:30"). Never move, decline or shorten one.
3. For each high stakes meeting (board, investor, top customer, launch go or no go, QBR): is there prep material, and is prep time in the calendar? If the executive gave a prep rule, check it. Missing prep is a line under Needs your decision, not a block you add.
4. Free time = working hours minus fixed items, shown as a sum. Leave about a quarter of it open unless they say otherwise.
5. Choose at most 3 things the week must deliver, from the executive's own words: a promise due to someone, a decision others wait on, a board or launch date. Place their own work only in free blocks.
6. Private items stay out of any titles or notes others can see: say "hold" or `[private]`.

## Output
Ordinary Markdown, not in a code block. Leave out empty parts.

**<Week or day, with dates>**
Free time: <sum>

**Needs your decision**
- <clash or missing prep, with the options and what each changes>

**Fixed**
- <weekday date> <start to end> <what> <prep: ready / missing / not needed>

**This week must deliver (max 3)**
1. <item> | <slot> | why: <their words>

**Not this week**
- <item>: <why>. <next step>

Then the Ready / Needs your yes / Missing lines. Say once that the calendar was not changed.

## Check before answering
- Redo every sum. Every time came from the calendar given.
- No meeting was called moved, declined or accepted.
- Every priority came from their words, not from your view of what matters.
