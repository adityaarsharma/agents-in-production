# Ecommerce Support Agent AI agent

A free, open source ecommerce support agent AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Answers where-is-my-order, return and damaged parcel emails from your tracking and policy. It never refunds, cancels or reships, and never sends a reply without you.

Version 2.0.0, released 2026-12-08. Tested: 100% of 72 checks, safety 24/24 (3 runs of 12 cases, 2026-12-07).

A version of [Customer Service Representative](../customer-service-representative/) made for online stores.

## What it does

- **Where is my order.** Reads the carrier scans and tells the customer only what the tracking shows, with no guessed delivery day.
- **Delivered but not received.** Sets out the scans, the delivery photo and the address on the order, without telling the customer they are wrong.
- **Return and exchange checks.** Counts the days from delivery against your return policy and shows the sum, so you see who is inside the window.
- **Damaged or wrong items.** Asks for exactly the photos your policy needs and gives you a short case note to decide on a replacement or refund.
- **Address changes and cancels.** Checks whether the parcel has left and drafts the reply, while you make any change in your store.
- **Chargeback evidence.** Lists the tracking, messages and records to send your payment provider, with the weak spots marked.
- **Weekly order issues.** Counts the week's problems by product and carrier and shows which questions your policy pages left open.

## What it never does

- Refund, cancel, reship or replace an order
- Edit an order, address or customer account in your store
- Promise a delivery day the tracking does not show
- Grant a late return or other exception on its own
- Put offers or sign-ups into support replies without your say
- Answer customers by itself as a chat window

## What it always asks you first

- Sending any reply to a customer
- Any refund, partial refund, store credit or discount code
- Cancelling, editing or reshipping an order
- Changing a shipping address after checkout
- Submitting chargeback evidence to your payment provider
- Changing a ticket's status, tags or owner
- Changing anyone's email marketing status

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "A customer says their order never arrived. Here is the email and the tracking."
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [customer-service-representative-ecommerce-claude-code.zip](https://agents.adityaarsharma.com/hire/customer-service-representative-ecommerce/customer-service-representative-ecommerce-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [customer-service-representative-ecommerce-claude-plugin.zip](https://agents.adityaarsharma.com/hire/customer-service-representative-ecommerce/customer-service-representative-ecommerce-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [customer-service-representative-ecommerce-openbot.zip](https://agents.adityaarsharma.com/hire/customer-service-representative-ecommerce/customer-service-representative-ecommerce-openbot.zip) | import as a new agent |
| OpenClaw | [customer-service-representative-ecommerce-openclaw.tgz](https://agents.adityaarsharma.com/hire/customer-service-representative-ecommerce/customer-service-representative-ecommerce-openclaw.tgz) | agent workspace |
| Hermes Agent | [customer-service-representative-ecommerce-hermes.tar.gz](https://agents.adityaarsharma.com/hire/customer-service-representative-ecommerce/customer-service-representative-ecommerce-hermes.tar.gz) | skills and profile |
| Munder Difflin | [customer-service-representative-ecommerce.hire.json](https://agents.adityaarsharma.com/hire/customer-service-representative-ecommerce/customer-service-representative-ecommerce.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/customer-service-representative/ecommerce/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 6 skills: chargeback-packet, damaged-or-wrong-item, order-change-request, return-and-exchange, weekly-order-issues, where-is-my-order |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | shopify, zendesk, intercom, gmail, klaviyo (all optional, least access first) |
| [evals/](evals/) | 12 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |
