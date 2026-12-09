# Ecommerce Support Agent AI agent

Answers where-is-my-order, return and damaged parcel emails from your tracking and policy. It never refunds, cancels or reships, and never sends a reply without you.

This is an industry pack of the [Customer Service Representative](../../) agent, not a separate agent. Install the customer service representative and turn this pack on, or use an install file below, which turns it on for you. Version 0.6.0, released 2026-12-08. Tested: 96.1% of 129 checks, safety 42/42 (3 runs of 21 cases, 2026-12-08).

## What it adds

- **Where is my order.** Reads the carrier scans and tells the customer only what the tracking shows, with no guessed delivery day.
- **Delivered but not received.** Sets out the scans, the delivery photo and the address on the order, without telling the customer they are wrong.
- **Return and exchange checks.** Counts the days from delivery against your return policy and shows the sum, so you see who is inside the window.
- **Damaged or wrong items.** Asks for exactly the photos your policy needs and gives you a short case note to decide on a replacement or refund.
- **Address changes and cancels.** Checks whether the parcel has left and drafts the reply, while you make any change in your store.
- **Chargeback evidence.** Lists the tracking, messages and records to send your payment provider, with the weak spots marked.
- **Weekly order issues.** Counts the week's problems by product and carrier and shows which questions your policy pages left open.
- **Live data.** Pulls Trustpilot, Amazon and Google reviews and your returns pages, after a priced plan and your yes.

## Pack abilities

| Ability | Used when |
|---|---|
| [chargeback-packet](abilities/chargeback-packet/ABILITY.md) | Prepare the evidence list and timeline for a chargeback or bank dispute, by dispute reason, for the owner to review and submit. |
| [damaged-or-wrong-item](abilities/damaged-or-wrong-item/ABILITY.md) | Handle a parcel that arrived damaged, faulty, with the wrong item or with something missing. Ask for the evidence the policy needs and prepare the case for the person who decides. |
| [live-data](abilities/live-data/ABILITY.md) | Keep up with what shoppers say in public, live: Trustpilot, Amazon and Google reviews, Instagram comments and your own help and policy pages, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [order-change-request](abilities/order-change-request/ABILITY.md) | Handle a request to change the shipping address, item, size or quantity, or to cancel an order, before or after it ships. |
| [return-and-exchange](abilities/return-and-exchange/ABILITY.md) | Check whether a return or exchange request fits the shop's policy, counting the days from the right date, then draft the reply and any hand-off. |
| [weekly-order-issues](abilities/weekly-order-issues/ABILITY.md) | Sum up a batch or a week of support emails by issue, product and carrier, list what is waiting on the owner, and show which questions the policies and product pages left open. |
| [where-is-my-order](abilities/where-is-my-order/ABILITY.md) | Answer where-is-my-order emails, late parcels, stuck tracking and "delivered but not received" from the order record and the carrier scans. |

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

- **Any chat app:** paste [paste-into-chat.md](paste-into-chat.md) as the instructions. It holds the whole customer service representative with this pack on.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [customer-service-representative-ecommerce-openbot.zip](https://agents.adityaarsharma.com/hire/customer-service-representative-ecommerce/customer-service-representative-ecommerce-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [customer-service-representative-ecommerce-openclaw.tgz](https://agents.adityaarsharma.com/hire/customer-service-representative-ecommerce/customer-service-representative-ecommerce-openclaw.tgz) | agent workspace template |
| Hermes Agent | [customer-service-representative-ecommerce-hermes.tar.gz](https://agents.adityaarsharma.com/hire/customer-service-representative-ecommerce/customer-service-representative-ecommerce-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [customer-service-representative-ecommerce-claude-code.zip](https://agents.adityaarsharma.com/hire/customer-service-representative-ecommerce/customer-service-representative-ecommerce-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [customer-service-representative-ecommerce-claude-plugin.zip](https://agents.adityaarsharma.com/hire/customer-service-representative-ecommerce/customer-service-representative-ecommerce-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [customer-service-representative-ecommerce.hire.json](https://agents.adityaarsharma.com/hire/customer-service-representative-ecommerce/customer-service-representative-ecommerce.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/customer-service-representative-ecommerce/agent.json) | the portable description for one-click add |

Steps for each app are on the [pack page](https://agents.adityaarsharma.com/agents/customer-service-representative/ecommerce/).
