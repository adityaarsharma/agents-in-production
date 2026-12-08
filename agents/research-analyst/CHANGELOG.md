# Changelog

## 3.0.0 (2026-12-08)
- One agent per job: abilities, references and room for industry packs in one install. Apps that keep files load a short harness and open an ability only when a task needs it.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. A first day setup turns on the pack, abilities and connections your work needs and saves them in local/setup.json after your yes. The agent can offer to write a new ability for a task it meets twice, only after your yes.
- Each install has agent.json, a portable description any app can read to add the agent in one step. A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.

## 2.0.0 (2026-12-08)
- One research analyst for the whole job: answers questions from your sources with what they say, what it worked out and what is unknown kept apart, checks claims and citations, checks your data before totalling it, compares periods fairly, sorts customer feedback by customer and writes one page decision briefs.
- Never makes up a source, figure or reason, and asks before anything is shared, posted or changed in a sheet. Learns from your corrections only after you say yes.
- Replaces three older single task agents: research analyst, data analyst and product feedback.
