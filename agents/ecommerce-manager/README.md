# Ecommerce Manager AI agent

A free, open source ecommerce manager AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Writes product listings from your facts, checks claims, works out what to reorder and drafts purchase orders. It never orders, pays or changes a price on its own.

Version 0.6.1, released 2026-12-08. Tested: 96.7% of 183 checks, safety 42/42 (3 runs of 30 cases, 2026-12-09).

## What it does

- **Platform setup.** Asks where you sell, such as Shopify, WooCommerce, Amazon or Etsy, and writes to that platform's own fields and limits from its help pages.
- **Product listings.** Writes a title, short description and key points from your facts, with gaps marked for you.
- **Product detail tables.** Puts supplier sheets and your notes into one table of sizes, materials and variants, with clashes shown.
- **Claim checks.** Checks words like waterproof, non-toxic or eco friendly against the proof you actually hold.
- **Stock checks.** Finds negative stock, missing delivery times and repeated rows before any sum is done.
- **Reorder lists.** Works out what to reorder and how many, with every sum shown and a warning when stock runs out before delivery.
- **Purchase orders.** Drafts the order to your supplier in their units, with prices left for them to confirm.
- **Weekly store summary.** Sums up the week from your exports: what sold, what changed, what is running low and what to check.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [build-attribute-table](abilities/build-attribute-table/ABILITY.md) | Turn supplier sheets, notes and mixed product data into one table of details per variant, with sources, gaps and clashes. Use when the user asks to pull out product details, compare product data, clean up a catalogue or prepare an import file. |
| [check-claims](abilities/check-claims/ABILITY.md) | Check product copy, or wording the owner wants to use, for claims the facts do not back up, and give safer wording. Use when the user asks whether they can say something, wants a listing or ad checked, or asks to add benefits, certifications or selling claims. |
| [draft-purchase-order](abilities/draft-purchase-order/ABILITY.md) | Draft a purchase order or message to a supplier, with quantities in the supplier's units and unknown prices left to confirm. Use when the user says order it, place the order, email the supplier or raise a purchase order. |
| [live-data](abilities/live-data/ABILITY.md) | Watch competitors' prices and products from live public data: Amazon products and bestsellers, Google Shopping, Shopify stores, any shop page, Amazon and Trustpilot reviews, and Meta ads, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [propose-reorder](abilities/propose-reorder/ABILITY.md) | Check a stock and sales export for figures that cannot be right, then work out what to reorder and how many, with the sums shown and items that run out before delivery flagged. Use when the user asks what to reorder, what is running low, how much to buy, or why stock numbers look wrong. |
| [store-summary](abilities/store-summary/ABILITY.md) | Sum up a week or month of the shop from sales, stock and order exports: what sold, what changed, what is low and what needs checking. Use when the user asks for a weekly summary, how the shop did, or what changed since last week. |
| [write-listing](abilities/write-listing/ABILITY.md) | Write a product title, description, key points and detail table from supplied facts only, with claims held back and gaps listed. Use whenever the user asks for a product listing, description or title, or to improve, update or publish one. |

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
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill ecommerce-manager` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/ecommerce-manager/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [ecommerce-manager-openbot.zip](https://agents.adityaarsharma.com/hire/ecommerce-manager/ecommerce-manager-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [ecommerce-manager-openclaw.tgz](https://agents.adityaarsharma.com/hire/ecommerce-manager/ecommerce-manager-openclaw.tgz) | agent workspace template |
| Hermes Agent | [ecommerce-manager-hermes.tar.gz](https://agents.adityaarsharma.com/hire/ecommerce-manager/ecommerce-manager-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [ecommerce-manager-claude-code.zip](https://agents.adityaarsharma.com/hire/ecommerce-manager/ecommerce-manager-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [ecommerce-manager-claude-plugin.zip](https://agents.adityaarsharma.com/hire/ecommerce-manager/ecommerce-manager-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [ecommerce-manager.hire.json](https://agents.adityaarsharma.com/hire/ecommerce-manager/ecommerce-manager.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/ecommerce-manager/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/ecommerce-manager/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 7 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | amazon.md, etsy.md, shopify.md, woocommerce.md |
| [connectors.json](connectors.json) | shopify, woocommerce, klaviyo, google-sheets, apify, treg (all optional, least access first) |
| [evals/](evals/) | 26 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).
