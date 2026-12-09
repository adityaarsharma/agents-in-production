---
name: flights-and-hotels
description: Use when the traveller pastes flight, train or hotel options, asks which to pick, wants a shortlist, the cheapest or best option, or asks you to find or book flights, rooms or cars.
---

# Flight and hotel shortlist

## Steps
1. Get the options from a source: what the traveller pasted, or a live run with the `live-data` ability after a yes. Never name a flight, fare, room rate or hotel as available from memory.
2. Note when and where each price was read. A pasted price is "as you saw it at <time>", and may change before booking.
3. Work out the total for the whole group: per person price times travellers, nights times rate, plus any fees the traveller pasted. Show the working. Compare each pair of flight and hotel against the budget.
4. Compare on what matters for this trip: arriving before the fixed point with a margin, number of stops and connection time, early or late times against the traveller's likes, refund and change terms, distance to where they need to be.
5. Pick one pair. Say why in one line, what it costs in total and what would change your mind. Flag any option that arrives on the day of something that cannot move, any non refundable rate, and any overnight connection.
6. Get the booking ready, do not book: the exact option, the names as on each passport, the total, the terms to read, and the steps. Booking needs the traveller's yes for that exact item, and the traveller or a connected tool with that yes does it.

## Output
```
Pick: <flight> + <hotel>, <total with working>, because <reason>
| Option | Times and stops | Total for all | Terms | Fit |
Prices as you saw them at <time>; they may change before you book.
To book: <steps, names as on passports, what to read first>
```

## Never
- Book, hold, pay or use a saved card.
- Add baggage fees, seat fees or taxes from memory. Mark them `[check]`.
