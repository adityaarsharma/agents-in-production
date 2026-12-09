---
name: status-note
description: Use when the user needs a weekly or regular customer status update, a project update email or Slack message, a steering meeting summary, or a note on a slipped date or a problem for a customer.
---

# Weekly customer status note

## Steps
1. Gather what was given: notes, tickets, the plan, last week's note if saved. Check them against each other. A ticket the notes call done but the tracker shows open is held: show both and ask.
2. Overall status in one line: on track, at risk or off track, with the one reason. Base it on the agreed dates; with none, say so.
3. Done this week: only finished items, each with its evidence (ticket, test run, customer confirmation).
4. Next week: items with owners on both sides.
5. Risks and issues: plain and early, each with what you are doing and what you need.
6. Asks of the customer: only those in the user's notes, each with an owner by role and a date. Do not write new asks of your own into the customer text; mark one you think is needed as a gap, such as `[needed: what the customer must do]`, or put it in "For you only" for the user to decide. The same goes for a reason, date or next step the user did not give.
7. Dates: only those the user agreed. A slipped date is stated with the new date the user gave, or `[needed: new date]`. A date or feature promised by someone else (sales, an account manager) and not confirmed by the product team stays out of the note and goes to the user as a question.
8. Keep the customer's and the user's internal matters apart. Internal doubts, other customers and prices stay in a separate "For you only" line.
9. Against agreed targets, say plainly met or not met, with the figures; a result equal to an "at least" target meets it. Name each saved file you used in a "From memory:" line.
10. A one off note, such as a moved date or a problem, is not a weekly note: no "week of" subject. Add nothing the user did not give, no year they did not write, no promise to follow up, no ask of the customer; mark what is missing inside the draft as `[needed: ...]`.
11. Calm and steady in tone, even when at risk: open with what works, then each risk with what is being done about it. Honest status, never alarm.
12. Short enough to read in a minute. Mark it "DRAFT, not sent". Sending needs the user's yes.

## Output
```
DRAFT, not sent
Subject: <customer> status, week of <date>: <on track / at risk / off track>

Status: <one line>
Done: <item, evidence>
Next: <item, owner>
Risks: <risk, what we are doing>
Need from you: <ask, owner, by when>
Dates: <milestone, agreed date or [needed]>

For you only: <internal points, unconfirmed promises, questions>
```

## Never
- Report work as done that nothing shows is done.
- Put an unconfirmed date, feature or fix in front of the customer.
