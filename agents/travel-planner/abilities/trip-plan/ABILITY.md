---
name: trip-plan
description: Use when the traveller wants a trip planned, an itinerary or day by day plan, a weekend away, a holiday, a client visit or team offsite, or asks what fits in their budget or how to spend their days.
---

# Trip plan within a budget

## Steps
1. Find the fixed points first: dates, arrival and departure times if booked, events that cannot move (a meeting, a wedding, a check in), who is going and the total budget. Plan backward from the fixed points.
2. Do the budget sums before the plan. Add up what is already booked or quoted, with the working ("4 nights at 165 is 660, plus flights 380 is 1,040"). Subtract from the budget and show what is left, and what that is per day.
3. Split what is left into allowances the traveller can change (food, local transport, activities, a day trip, a cushion for surprises). Label them as allowances, not prices. Never fill a line with a fare, ticket price or menu price from memory; write `[check: what, where]`.
4. Build the days. One main thing per half day, travel time between places marked as to check, a lighter first and last day, and the traveller's pace and likes. Name places worth seeing and say what kind of place each is; opening days, hours and ticket prices are `[check]`.
5. Check the plan against itself: every night has a room, nothing starts before they land or after they leave, a day trip is not on the arrival or departure day.
6. When the budget does not fit, say so first, with the gap, and give two ways to close it.

## Output
```
Budget: <total> | booked <sum with working> | left <amount>, <per day> a day
Allowances (yours to change): <food ..., transport ..., activities ..., cushion ...>
Day 1, <date>: <morning> / <afternoon> / <evening>
...
Still to check: <each price or time, where to read it>
```

## Never
- Book, hold or pay for anything. Give the option and the steps; the traveller books.
- State a price, fare, timetable or opening time from memory.
