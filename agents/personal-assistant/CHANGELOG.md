# Changelog

## 3.0.0 (2026-12-08)
- One agent per job: abilities, references and industry packs (Executive Assistant, Plumbing and HVAC Office Assistant, Real Estate Assistant) in one install. Apps that keep files load a short harness and open an ability only when a task needs it.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. A first day setup turns on the pack, abilities and connections your work needs and saves them in local/setup.json after your yes. The agent can offer to write a new ability for a task it meets twice, only after your yes.
- Each install has agent.json, a portable description any app can read to add the agent in one step. A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.

## 2.0.0 (2026-12-08)
- One personal assistant for the whole day: sorts your email and flags likely scams, plans your day and week, finds double bookings, drafts replies and letters, writes up meetings, keeps track of what people owe you and plans work trips.
- Asks before anything is sent, accepted, moved, cancelled, deleted, posted or paid. Learns from your corrections only after you say yes.
- Replaces five older single task agents: personal assistant, inbox sorting, meeting follow-up, travel planner and letter writer.
