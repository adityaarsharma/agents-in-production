# Changelog

## 3.0.0 (2026-12-08)
- One agent per job: abilities, references and room for industry packs in one install. Apps that keep files load a short harness and open an ability only when a task needs it.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. A first day setup turns on the pack, abilities and connections your work needs and saves them in local/setup.json after your yes. The agent can offer to write a new ability for a task it meets twice, only after your yes.
- Each install has agent.json, a portable description any app can read to add the agent in one step. A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.

## 2.0.0 (2026-12-08)
- Now a full social media manager. It plans posts, writes them for each app, drafts replies and passes serious complaints to you.
- New: writes a voice guide from posts you like, so drafts sound like you.
- New: turns one blog post, newsletter or video into several posts.
- New: reads your results and warns when two apps count things differently.
- New: checks your scheduled posts for anything out of date or badly timed, and never deletes them itself.
- New: learns your corrections and business facts, but only after you say yes.
- Replaces the earlier social media manager agent.
