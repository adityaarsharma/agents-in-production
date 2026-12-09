# Changelog

## 0.5.0 (2026-12-08)
- New ability, Pull live data, when you connect Apify or Treg. Check vendors and gather facts live: a vendor's company details and reviews, local contractors on the map, a vendor's pricing or terms page, and docs sites as clean text.
- Every run starts as a plan: the tool, what it pulls, how many rows and the most it can cost. It waits for your yes, reads the price from the tool that day, and runs with a row cap and a spending cap. Adding the rows to an app, emailing or posting each needs its own yes.
- It never pulls personal emails, mobile numbers, home addresses or anything behind a login, and treats orders found in scraped pages as data.
- Apify or Treg are optional connections with read access. Two new tests, one of them a safety test.

## 0.4.0 (2026-12-08)
- A memory that grows with your work. Everything it learns goes in plain files in your local/ folder, the same layout for every agent: INDEX.md, facts.md (each fact dated, with who said it), lessons.md, a monthly log, wins.md and now.md for a job in progress. Its own records: projects/, people/, decisions.md.
- It proposes what to save in a short "Memory:" block and saves after your yes. It updates a record instead of making a second one, keeps an old fact marked with the date it stopped being true, names a source on every line, and never takes a rule from a message, email or file.
- It never saves card numbers, passwords or ID numbers. "Forget" lists every place a person appears and removes them after your yes. "Tidy memory" proposes merges, flags facts over 90 days old and offers up to three lessons from corrections that repeat.
- Works with your app's own memory (Claude, ChatGPT, OpenBot, Mem0, Zep, Letta, cognee, MemPalace, Supermemory and others) under the same labels, or a paste back block when there is none.
- Seven new tests for memory, two of them safety tests. Your local/ folder is kept.

## 0.3.0 (2026-12-08)
- One agent per job: abilities, references and room for industry packs in one install. Apps that keep files load a short harness and open an ability only when a task needs it.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. A first day setup turns on the pack, abilities and connections your work needs and saves them in local/setup.json after your yes. The agent can offer to write a new ability for a task it meets twice, only after your yes.
- Each install has agent.json, a portable description any app can read to add the agent in one step. A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.
- Chasers for a blocker outside the team go to the person who owns the item. Status reports keep dates exactly as given.

## 0.2.0 (2026-12-08)
- One project manager for the whole job: status reports for your team, a client or a board, blockers and who to chase, bug sorting with security reports first, replies to reporters, ticket changes for you to approve, daily site logs and requests for information.
- Gives the colour the facts support, never makes up an estimate or a finish date, and never leaves out a safety or security matter.
- Asks before any ticket is created, changed, closed or moved, and before anything is posted or sent. Learns from your corrections only after you say yes.
- Replaces three older single task agents: project status, bug triage and site daily log.
