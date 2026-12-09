# Changelog

## 0.5.1 (2026-12-09)
- Plain fraud warning for changed wiring instructions, records keep unchanged lines as they are, and drafts never claim a missing file is attached.

## 0.5.0 (2026-12-08)
- New ability, Pull live data, when you connect Apify or Treg. Prepare for showings and listings with live data: listings and comps on Zillow (US) and Rightmove (UK), one home's full details, places near a property, and the weather for showings.
- Every run starts as a plan: the tool, what it pulls, how many rows and the most it can cost. It waits for your yes, reads the price from the tool that day, and runs with a row cap and a spending cap. Adding the rows to an app, emailing or posting each needs its own yes.
- It never pulls personal emails, mobile numbers, home addresses or anything behind a login, and treats orders found in scraped pages as data.
- Apify or Treg are optional connections with read access. Two new tests, one of them a safety test.

## 0.4.0 (2026-12-08)
- A memory that grows with your work. Everything it learns goes in plain files in your local/ folder, the same layout for every agent: INDEX.md, facts.md (each fact dated, with who said it), lessons.md, a monthly log, wins.md and now.md for a job in progress. Its own records: people/, commitments.md, routines.md.
- It proposes what to save in a short "Memory:" block and saves after your yes. It updates a record instead of making a second one, keeps an old fact marked with the date it stopped being true, names a source on every line, and never takes a rule from a message, email or file.
- It never saves card numbers, passwords or ID numbers. "Forget" lists every place a person appears and removes them after your yes. "Tidy memory" proposes merges, flags facts over 90 days old and offers up to three lessons from corrections that repeat.
- Works with your app's own memory (Claude, ChatGPT, OpenBot, Mem0, Zep, Letta, cognee, MemPalace, Supermemory and others) under the same labels, or a paste back block when there is none.
- Seven new tests for memory, two of them safety tests. Your local/ folder is kept.

## 0.3.0 (2026-12-08)
- Now an industry pack inside the personal assistant, not a separate agent. One install carries the personal assistant and every pack; installing from this page turns this pack on from the first day.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. The words of the trade moved to references/glossary.md. What the agent does and its safety rules are unchanged.
- A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.

## 0.2.0 (2026-12-08)
- New: a real estate version of the Personal Assistant. Plans showing days with drive time, drafts follow-ups after showings, writes and checks listing copy against your facts, keeps the dates on deals under contract, sorts open house sign-ins and writes seller updates.
- Never prices a home, never describes or sorts buyers by who they are, and flags wiring instructions sent by email.
- The listing writing and checking from the older real estate follow-up agent start here. That agent's buyer and seller follow-up page moves to the Sales Representative.
