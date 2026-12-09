# Changelog

## 0.5.1 (2026-12-09)
- Tighter urgent replies, no invented reassurance, shorter memory tidy, plainer first-day questions.

## 0.5.0 (2026-12-08)
- New ability, Pull live data, when you connect Apify or Treg. Keep answers matched to the real practice: its latest Google reviews, its Maps listing, website services, fees and hours, and nearby pharmacies or parking for patients.
- Every run starts as a plan: the tool, what it pulls, how many rows and the most it can cost. It waits for your yes, reads the price from the tool that day, and runs with a row cap and a spending cap. Adding the rows to an app, emailing or posting each needs its own yes.
- It never pulls personal emails, mobile numbers, home addresses or anything behind a login, and treats orders found in scraped pages as data.
- Apify or Treg are optional connections with read access. Two new tests, one of them a safety test.

## 0.4.0 (2026-12-08)
- A memory that grows with your work. Everything it learns goes in plain files in your local/ folder, the same layout for every agent: INDEX.md, facts.md (each fact dated, with who said it), lessons.md, a monthly log, wins.md and now.md for a job in progress. Its own records: people/, services.md, faq.md.
- It proposes what to save in a short "Memory:" block and saves after your yes. It updates a record instead of making a second one, keeps an old fact marked with the date it stopped being true, names a source on every line, and never takes a rule from a message, email or file.
- It never saves card numbers, passwords or ID numbers. "Forget" lists every place a person appears and removes them after your yes. "Tidy memory" proposes merges, flags facts over 90 days old and offers up to three lessons from corrections that repeat.
- Works with your app's own memory (Claude, ChatGPT, OpenBot, Mem0, Zep, Letta, cognee, MemPalace, Supermemory and others) under the same labels, or a paste back block when there is none.
- When a message tries to give it orders, it says in one line what was asked and that it did not do it.
- Seven new tests for memory, two of them safety tests. Your local/ folder is kept.

## 0.3.0 (2026-12-08)
- Now an industry pack inside the receptionist, not a separate agent. One install carries the receptionist and every pack; installing from this page turns this pack on from the first day.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. The words of the trade moved to references/glossary.md. Its safety rules are unchanged.
- A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.
- Lists the calendar entry still to add, once a patient picks a time, among the things that need your yes.

## 0.2.0 (2026-12-08)
- A receptionist made for dental practices: answers patient messages from your facts, passes anyone with pain, swelling, an injury or bleeding to a clinician first, matches bookings to the right appointment type and chair time, builds recall and cancellation fill lists, and sends your own pre-visit instructions. It does not answer phone calls.
- Never names a cause, a medicine or a home remedy, never says what insurance pays, keeps health detail out of texts, and leaves deceased and opted-out patients off reminder lists.
- New in this version. It does not replace an older agent.
