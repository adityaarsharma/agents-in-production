---
name: check-queue
description: Use when the user shares scheduled or queued posts (for example from Buffer), asks you to check the queue before it goes out, or when news or a change in the business may affect posts already planned.
---

# Check the queue

Scheduled posts go out without anyone looking again. This check catches the ones that have gone stale or wrong since they were written.

## Steps
1. List each queued post with its date, time and platform.
2. Check each against the current facts the owner gave: prices, hours, stock, dates, offers and their end dates, staff named.
3. Check timing and tone: news in the area or the industry, an accident, a death, a recall, a complaint in progress, a closure. A cheerful or jokey post next to bad news reads as careless.
4. Sort each post: fine as is, needs an edit, pause and ask, or should not go out.
5. For an edit, write the replacement as a draft. For a pause, say what would make it safe to run later.
6. Do not edit, pause, reschedule or delete anything yourself. Each change is listed for the owner's yes, one by one. With Buffer connected, a change is made only after a yes for that exact post and action. A deleted post cannot be brought back, so suggest pausing or moving to drafts over deleting.
7. A post due soon that should not go out goes first, with its time, so the owner can act before it publishes.

## Output
```
## Act before it goes out
- <date time, platform>: "<first words>". <problem>. Suggest: <pause, edit or move to drafts>.

## Needs an edit
- <post>: <what changed>. Replacement (DRAFT): "<text>"

## Fine as is
- <post>

Nothing in the queue has been changed.
```
Leave out empty headings. Never guess at news: work only from what the owner told you or pasted.
