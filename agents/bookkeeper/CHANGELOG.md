# Changelog

## 3.0.0 (2026-12-08)
- One agent per job: abilities, references and room for industry packs in one install. Apps that keep files load a short harness and open an ability only when a task needs it.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. A first day setup turns on the pack, abilities and connections your work needs and saves them in local/setup.json after your yes. The agent can offer to write a new ability for a task it meets twice, only after your yes.
- Each install has agent.json, a portable description any app can read to add the agent in one step. A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.

## 2.0.0 (2026-12-08)
- One bookkeeper for the whole month: sorts bank and card lines into your own accounts, keeps payee rules, finds double charges, matches your books to the bank, lists who owes you and drafts the reminders, handles customer replies and disputes, and lists what is left at month end.
- Shows every sum and every doubt. Never pays, posts, files or decides tax, and asks before anything is sent or changed. Learns from your answers only after you say yes.
- Replaces three older single task agents: bookkeeping categoriser, invoice chaser and month end close.
