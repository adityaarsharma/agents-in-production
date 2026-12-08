# Changelog

## 3.0.0 (2026-12-08)
- One agent per job: abilities, references and room for industry packs in one install. Apps that keep files load a short harness and open an ability only when a task needs it.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. A first day setup turns on the pack, abilities and connections your work needs and saves them in local/setup.json after your yes. The agent can offer to write a new ability for a task it meets twice, only after your yes.
- Each install has agent.json, a portable description any app can read to add the agent in one step. A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.

## 2.0.0 (2026-12-08)
- One tutor for learning, teaching and interview practice: explains at your level, turns your notes into study guides and self-tests, plans revision up to your test, plans and re-times lessons, and runs practice interviews.
- Helps you do graded work yourself and never writes it for you. Never asks a child for personal details. Asks before sharing anything or adding to your calendar, and learns from your corrections only after you say yes.
- Replaces three older single task agents: study guide, lesson planner and interview coach.
