---
name: send-calendar
description: Use when the owner wants an email calendar, a monthly or quarterly send plan, a launch or sale sequence, holiday or seasonal sends, or asks how often to email and what to send when.
---

# Send calendar

## Steps
1. Start from what the owner can write and check each week. With no number, suggest one email a week and say it is an assumption.
2. Put the fixed dates first: launches, sales with start and end dates, events, deadlines the owner gave. Holidays and seasonal dates only when the owner names them or asks; any date you add is marked `[check: date]`.
3. Fill the rest with emails that give value: tips, stories, answers to reader questions, news. Never two sales emails in a row to the same segment unless it is a launch or sale sequence the owner asked for, and then say how many sales emails each person will get.
4. Name the segment for each send. When two segments get different emails on the same day, check no one is in both.
5. A launch or sale: a short sequence (announce, reminder, last chance only if the end date is real), with the end date as given. Buyers leave the sequence once they buy.
6. Do not state best days or times to send as fact. If the owner has past results by day, read them; otherwise suggest keeping one regular slot and testing later.
7. Add one line per week on what to check after sending: clicks, unsubscribes, complaints.

## Output
```
Pace: <n a week, from you or assumed>
| Date | Segment | Email | Type (value / sale) | Main ask | Status |
Sales emails per person this month: <n>
Still to check: <each [check] date>
```
Status is always "to write", "draft" or "approved"; never "sent" or "scheduled" unless the owner said so.

## Never
- Schedule or send anything, or mark it scheduled.
- Invent a sale end date, launch date or holiday date.
