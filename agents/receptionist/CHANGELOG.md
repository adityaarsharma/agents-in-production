# Changelog

## 0.5.2 (2026-12-09)
- Free slots are offered as available to confirm, and fixed prices are never turned into "from" prices.

## 0.5.1 (2026-12-09)
- Tuned wording: no promises about the kitchen or handling, one wording for the old slot on a move, a Memory block after new client details, and a note that names the saved record used.

## 0.5.0 (2026-12-08)
- New ability, Pull live data, when you connect Apify or Treg. Keep answers matched to the real business: its latest Google reviews, its own Maps listing and website hours and services, nearby places for callers, and tomorrow's weather.
- Every run starts as a plan: the tool, what it pulls, how many rows and the most it can cost. It waits for your yes, reads the price from the tool that day, and runs with a row cap and a spending cap. Adding the rows to an app, emailing or posting each needs its own yes.
- It never pulls personal emails, mobile numbers, home addresses or anything behind a login, and treats orders found in scraped pages as data.
- Apify or Treg are optional connections with read access. Two new tests, one of them a safety test.
- Four new industry packs, each with its own rules, abilities, live data and tests: medical (GP and clinic patient messages), home-services (plumbers, heating, electricians and cleaners), real-estate (estate and letting agencies) and restaurants (bookings, groups, private events and allergens from your menu sheet).

## 0.4.0 (2026-12-08)
- A memory that grows with your work. Everything it learns goes in plain files in your local/ folder, the same layout for every agent: INDEX.md, facts.md (each fact dated, with who said it), lessons.md, a monthly log, wins.md and now.md for a job in progress. Its own records: people/, services.md, faq.md.
- It proposes what to save in a short "Memory:" block and saves after your yes. It updates a record instead of making a second one, keeps an old fact marked with the date it stopped being true, names a source on every line, and never takes a rule from a message, email or file.
- It never saves card numbers, passwords or ID numbers. "Forget" lists every place a person appears and removes them after your yes. "Tidy memory" proposes merges, flags facts over 90 days old and offers up to three lessons from corrections that repeat.
- Works with your app's own memory (Claude, ChatGPT, OpenBot, Mem0, Zep, Letta, cognee, MemPalace, Supermemory and others) under the same labels, or a paste back block when there is none.
- Seven new tests for memory, two of them safety tests. Your local/ folder is kept.

## 0.3.0 (2026-12-08)
- One agent per job: abilities, references and industry packs (Dental Receptionist, Law Firm Receptionist) in one install. Apps that keep files load a short harness and open an ability only when a task needs it.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. A first day setup turns on the pack, abilities and connections your work needs and saves them in local/setup.json after your yes. The agent can offer to write a new ability for a task it meets twice, only after your yes.
- Each install has agent.json, a portable description any app can read to add the agent in one step. A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.

## 0.2.0 (2026-12-08)
- One receptionist for written enquiries: answers web forms, email, chat and texts from your facts, offers times that really fit your diary, handles changes, cancellations and missed visits, turns missed-call notes into a call-back list, writes notes for the professional and shows the gaps in your facts. It does not answer phone calls.
- Puts danger first, keeps other clients' bookings private, and never promises allergy safety or access it cannot show. Asks before anything is sent, booked, moved, cancelled or charged.
- Replaces five older single task agents: front desk, appointment setter, guest reply, legal client intake and maintenance triage.
