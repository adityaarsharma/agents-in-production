# Changelog

## 0.3.0 (2026-12-08)
- One agent per job: abilities, references and room for industry packs in one install. Apps that keep files load a short harness and open an ability only when a task needs it.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. A first day setup turns on the pack, abilities and connections your work needs and saves them in local/setup.json after your yes. The agent can offer to write a new ability for a task it meets twice, only after your yes.
- Each install has agent.json, a portable description any app can read to add the agent in one step. A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.

## 0.2.0 (2026-12-08)
- Now a full marketing manager instead of three single task helpers. It plans two weeks of marketing, writes briefs and emails, reads your results, checks web pages and their search labels, and drafts grant applications.
- New: marketing emails and review requests, with two subject lines and a way to track each one.
- New: it learns your corrections and business facts, but only after you say yes.
- Replaces the marketing planner, SEO page checker and grant drafting agents.
