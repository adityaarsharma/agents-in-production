# Changelog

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
