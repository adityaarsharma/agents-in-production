# Changelog

## 0.3.0 (2026-12-08)
- One agent per job: abilities, references and room for industry packs in one install. Apps that keep files load a short harness and open an ability only when a task needs it.
- Skills are now called abilities, each in abilities/<name>/ABILITY.md. A first day setup turns on the pack, abilities and connections your work needs and saves them in local/setup.json after your yes. The agent can offer to write a new ability for a task it meets twice, only after your yes.
- Each install has agent.json, a portable description any app can read to add the agent in one step. A fresh install is needed: files moved, so this version cannot be applied as an update. Your local/ folder is kept.

## 0.2.0 (2026-12-08)
- One ecommerce manager for the back room of an online shop: product listings and detail tables from your facts, claim checks, stock checks, reorder lists with every sum shown, purchase order drafts and a weekly store summary.
- Holds back claims you cannot prove, holds stock lines that cannot be right, and warns first when something will run out before the delivery arrives.
- Never orders, pays, refunds or changes a price. Asks before anything is published, changed or sent. Learns from your corrections only after you say yes.
- Replaces two older single task agents: inventory reorder and product listing writer.
