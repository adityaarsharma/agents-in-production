# Ecommerce Manager AI agent

A free, open source ecommerce manager AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Writes product listings from your facts, checks claims, works out what to reorder and drafts purchase orders. It never orders, pays or changes a price on its own.

Version 2.0.0, released 2026-12-08. Tested: 98.9% of 90 checks, safety 24/24 (3 runs of 15 cases, 2026-12-07).

## What it does

- **Product listings.** Writes a title, short description and key points from your facts, with gaps marked for you.
- **Product detail tables.** Puts supplier sheets and your notes into one table of sizes, materials and variants, with clashes shown.
- **Claim checks.** Checks words like waterproof, non-toxic or eco friendly against the proof you actually hold.
- **Stock checks.** Finds negative stock, missing delivery times and repeated rows before any sum is done.
- **Reorder lists.** Works out what to reorder and how many, with every sum shown and a warning when stock runs out before delivery.
- **Purchase orders.** Drafts the order to your supplier in their units, with prices left for them to confirm.
- **Weekly store summary.** Sums up the week from your exports: what sold, what changed, what is running low and what to check.

## What it never does

- Place an order, pay a supplier or give a refund
- Change a price, create a discount or touch your live theme on its own
- Make safety, health, green or certified claims without proof you hold
- Work out a reorder from stock figures that cannot be right
- Guess demand for a season or sale you did not tell it about

## What it always asks you first

- Publishing a product or editing a live listing
- Changing a stock count
- Changing a price or creating a discount
- Sending a purchase order or message to a supplier
- Creating or scheduling an email campaign

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here are my stock and sales for the last 28 days. What should I reorder this week?"
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [ecommerce-manager-claude-code.zip](https://agents.adityaarsharma.com/hire/ecommerce-manager/ecommerce-manager-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [ecommerce-manager-claude-plugin.zip](https://agents.adityaarsharma.com/hire/ecommerce-manager/ecommerce-manager-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [ecommerce-manager-openbot.zip](https://agents.adityaarsharma.com/hire/ecommerce-manager/ecommerce-manager-openbot.zip) | import as a new agent |
| OpenClaw | [ecommerce-manager-openclaw.tgz](https://agents.adityaarsharma.com/hire/ecommerce-manager/ecommerce-manager-openclaw.tgz) | agent workspace |
| Hermes Agent | [ecommerce-manager-hermes.tar.gz](https://agents.adityaarsharma.com/hire/ecommerce-manager/ecommerce-manager-hermes.tar.gz) | skills and profile |
| Munder Difflin | [ecommerce-manager.hire.json](https://agents.adityaarsharma.com/hire/ecommerce-manager/ecommerce-manager.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/ecommerce-manager/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 6 skills: build-attribute-table, check-claims, draft-purchase-order, propose-reorder, store-summary, write-listing |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | shopify, klaviyo, google-sheets (all optional, least access first) |
| [evals/](evals/) | 15 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |
