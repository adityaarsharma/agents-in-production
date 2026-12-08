# Changelog

## 3.0.0 (2026-12-08)
- One agent per job: abilities, references and room for industry packs in one install. Apps that keep files load a short harness and open an ability only when a task needs it.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. A first day setup turns on the pack, abilities and connections your work needs and saves them in local/setup.json after your yes. The agent can offer to write a new ability for a task it meets twice, only after your yes.
- Each install has agent.json, a portable description any app can read to add the agent in one step. A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.

## 2.0.0 (2026-12-08)
- Now a full sales representative instead of five single task helpers. Checks whether leads are worth your time, writes first emails and follow-ups, answers prospect replies, chases sent quotes, lists renewals coming up and proposes the CRM updates, all from facts you can stand behind.
- Learns your corrections and preferences as short notes, only after you say yes.
- Replaces the Lead research, Sales outreach, Quote follow-up, Renewal reminder and Real estate follow-up agents. Listing descriptions from the real estate agent move to the real estate variant.
