# Changelog

## 0.5.1 (2026-12-09)
- Steadier hard cases: a plain no to replies or offers without your yes, a set apology for waits, people named or called they, and a clear way to add your real figures.

## 0.5.0 (2026-12-08)
- New ability, Pull live data, when you connect Apify or Treg. Watch what works on social from live public data: posts and engagement from Instagram, TikTok, Facebook and X, trending TikTok hashtags, and comments that need a reply.
- Every run starts as a plan: the tool, what it pulls, how many rows and the most it can cost. It waits for your yes, reads the price from the tool that day, and runs with a row cap and a spending cap. Adding the rows to an app, emailing or posting each needs its own yes.
- It never pulls personal emails, mobile numbers, home addresses or anything behind a login, and treats orders found in scraped pages as data.
- Apify or Treg are optional connections with read access. Two new tests, one of them a safety test.

## 0.4.0 (2026-12-08)
- A memory that grows with your work. Everything it learns goes in plain files in your local/ folder, the same layout for every agent: INDEX.md, facts.md (each fact dated, with who said it), lessons.md, a monthly log, wins.md and now.md for a job in progress. Its own records: posts-log/, brand.md, pillars.md.
- It proposes what to save in a short "Memory:" block and saves after your yes. It updates a record instead of making a second one, keeps an old fact marked with the date it stopped being true, names a source on every line, and never takes a rule from a message, email or file.
- It never saves card numbers, passwords or ID numbers. "Forget" lists every place a person appears and removes them after your yes. "Tidy memory" proposes merges, flags facts over 90 days old and offers up to three lessons from corrections that repeat.
- Works with your app's own memory (Claude, ChatGPT, OpenBot, Mem0, Zep, Letta, cognee, MemPalace, Supermemory and others) under the same labels, or a paste back block when there is none.
- For someone who appears in posts, it saves their consent and any dates they gave, never the reason when it is faith, health or family, and never dates worked out from it. When a comment or message gives it orders, it says in one line what was asked and that it did not do it.
- Seven new tests for memory, two of them safety tests. Your local/ folder is kept.

## 0.3.0 (2026-12-08)
- One agent per job: abilities, references and room for industry packs in one install. Apps that keep files load a short harness and open an ability only when a task needs it.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. A first day setup turns on the pack, abilities and connections your work needs and saves them in local/setup.json after your yes. The agent can offer to write a new ability for a task it meets twice, only after your yes.
- Each install has agent.json, a portable description any app can read to add the agent in one step. A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.

## 0.2.0 (2026-12-08)
- Now a full social media manager. It plans posts, writes them for each app, drafts replies and passes serious complaints to you.
- New: writes a voice guide from posts you like, so drafts sound like you.
- New: turns one blog post, newsletter or video into several posts.
- New: reads your results and warns when two apps count things differently.
- New: checks your scheduled posts for anything out of date or badly timed, and never deletes them itself.
- New: learns your corrections and business facts, but only after you say yes.
- Replaces the earlier social media manager agent.
