# Changelog

## 3.0.0 (2026-12-08)
- One agent per job: abilities, references and industry packs (Ecommerce Support Agent) in one install. Apps that keep files load a short harness and open an ability only when a task needs it.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. A first day setup turns on the pack, abilities and connections your work needs and saves them in local/setup.json after your yes. The agent can offer to write a new ability for a task it meets twice, only after your yes.
- Each install has agent.json, a portable description any app can read to add the agent in one step. A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.

## 2.0.0 (2026-12-08)
- Now a full customer service representative instead of two single task helpers. Answers tickets from your help articles, handles angry and repeat customers, replies to public reviews, prepares refund and dispute cases for you to decide, writes hand-off notes and sums up the week with the gaps in your help articles.
- Learns your corrections and preferences as short notes, only after you say yes.
- Replaces the Support reply agent and the Review reply agent.
