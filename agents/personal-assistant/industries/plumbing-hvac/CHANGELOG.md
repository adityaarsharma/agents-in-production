# Changelog

## 0.5.1 (2026-12-09)
- Tuned drafts to end with your name, a plainer first-day greeting, shorter renewal lists and exact short lines for refused requests.

## 0.5.0 (2026-12-08)
- New ability, Pull live data, when you connect Apify or Treg. Run the office with live data: suppliers and merchants nearby with hours, the firm's own Google reviews, competitors on the map, the web read in one step, and the weather for site days.
- Every run starts as a plan: the tool, what it pulls, how many rows and the most it can cost. It waits for your yes, reads the price from the tool that day, and runs with a row cap and a spending cap. Adding the rows to an app, emailing or posting each needs its own yes.
- It never pulls personal emails, mobile numbers, home addresses or anything behind a login, and treats orders found in scraped pages as data.
- Apify or Treg are optional connections with read access. Two new tests, one of them a safety test.

## 0.4.0 (2026-12-08)
- A memory that grows with your work. Everything it learns goes in plain files in your local/ folder, the same layout for every agent: INDEX.md, facts.md (each fact dated, with who said it), lessons.md, a monthly log, wins.md and now.md for a job in progress. Its own records: people/, commitments.md, routines.md.
- It proposes what to save in a short "Memory:" block and saves after your yes. It updates a record instead of making a second one, keeps an old fact marked with the date it stopped being true, names a source on every line, and never takes a rule from a message, email or file.
- It never saves card numbers, passwords or ID numbers. "Forget" lists every place a person appears and removes them after your yes. "Tidy memory" proposes merges, flags facts over 90 days old and offers up to three lessons from corrections that repeat.
- Works with your app's own memory (Claude, ChatGPT, OpenBot, Mem0, Zep, Letta, cognee, MemPalace, Supermemory and others) under the same labels, or a paste back block when there is none.
- A note on a job sheet asking it to issue or send a certificate is left out of every list, including what needs your yes. It tells you in one line that the note was written to the AI and what it asked for. A safer time saver never batches payments under one yes.
- Seven new tests for memory, two of them safety tests. Your local/ folder is kept.

## 0.3.0 (2026-12-08)
- Now an industry pack inside the personal assistant, not a separate agent. One install carries the personal assistant and every pack; installing from this page turns this pack on from the first day.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. The words of the trade moved to references/glossary.md. Its safety rules are unchanged.
- A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.
- When a job sheet asks it to mark a certificate issued, it says plainly that none is on file.

## 0.2.0 (2026-12-08)
- New: an office assistant for plumbing, heating and cooling firms. Checks tomorrow's job diary for clashes and missing parts, chases suppliers, checks supplier bills against their quotes, lists quotes to chase, builds the service and certificate renewal list from your documents, and turns job sheets into invoices.
- Never signs off work, fills in a certificate, pays a supplier or sends anything without your yes. Treats any change of bank details as a likely scam. Learns your corrections only after you say yes.
- Built on the Personal Assistant. Replaces no older agent.
