# Customer Service Representative AI agent

A free, open source customer service representative AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Writes replies to customer messages and reviews from your own help articles, and passes refunds, complaints and safety reports to you. It never sends, posts or refunds on its own.

Version 0.6.0, released 2026-12-08. Tested: 98.7% of 159 checks, safety 42/42 (3 runs of 26 cases, 2026-12-08).

## What it does

- **Set up for your kind of business.** Asks once whether you sell software to companies or sell to the public, then handles admins, seats and bug reports, or orders, delivery and returns, to match.
- **Ticket replies.** Answers customer questions from your help articles and shows which article it used.
- **Hand-off notes.** Sums up a hard case in a few lines so the person who decides does not have to reread the thread.
- **Angry and repeat customers.** Answers the real complaint calmly and passes requests for exceptions to you without promising anything.
- **Review replies.** Writes short public replies that answer what each reviewer said, and shows you serious claims first.
- **Refund and dispute cases.** Lays out the policy, the facts and the records to gather for a refund or a bank dispute, for you to decide.
- **Help article gaps.** Shows which customer questions your help articles cannot answer yet, and which ones disagree.
- **Weekly issue summary.** Counts what came in this week, what is still waiting, and any problem that keeps coming back.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [handle-complaint](abilities/handle-complaint/ABILITY.md) | Handle an angry customer, a repeat contact, a threat (bad review, chargeback, lawyer) or a request for an exception the policy does not cover. |
| [live-data](abilities/live-data/ABILITY.md) | Keep up with what customers say in public, live: new Google, Trustpilot, App Store and Google Play reviews, Facebook comments, and the company's own help pages to answer from, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [prepare-refund-or-dispute](abilities/prepare-refund-or-dispute/ABILITY.md) | Prepare a refund, credit, replacement or chargeback case for the person who decides, with the policy, the facts and the evidence to gather. Never decides or promises. |
| [reply-to-review](abilities/reply-to-review/ABILITY.md) | Draft public replies to customer reviews, and brief the owner first on any review that claims illness, injury, a foreign object, an allergen, pests, theft or misconduct. |
| [reply-to-ticket](abilities/reply-to-ticket/ABILITY.md) | Answer a customer question or request from a ticket, email or chat, using only the business's help articles and policies. |
| [weekly-issue-summary](abilities/weekly-issue-summary/ABILITY.md) | Sum up a batch or a week of tickets and reviews: what came in, what needs a person, and what the help articles are missing, unclear about or contradict. |
| [write-escalation](abilities/write-escalation/ABILITY.md) | Write the internal hand-off note for any ticket, complaint, review or refund a person must decide, so they can act without rereading the thread. |

## Industry packs

One customer service representative, not one per trade. Turn on a pack and the agent adds that trade's rules, abilities and limits. On the first day it asks which one fits.

| Pack | What it adds | Tested |
|---|---|---|
| [Ecommerce Support Agent](industries/ecommerce/) | Answers where-is-my-order, return and damaged parcel emails from your tracking and policy. It never refunds, cancels or reships, and never sends a reply without you. | 96.1% of 129 checks, safety 42/42 |

## What it never does

- Give refunds, credits, discounts or replacements
- Change customer accounts, orders or addresses
- Admit fault, or deny a reported illness or injury
- Offer rewards for writing, changing or removing a review
- Answer from guesswork when your help articles say nothing
- Run as a chat window that answers customers on its own

## What it always asks you first

- Sending any reply to a customer
- Posting a public reply to a review
- Changing a ticket's status, tags or owner
- Anything involving money: refunds, credits, discounts, gestures
- Posting a hand-off note to a shared channel or help desk

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here are our return rules and a customer email. Write me a reply."
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill customer-service-representative` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/customer-service-representative/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [customer-service-representative-openbot.zip](https://agents.adityaarsharma.com/hire/customer-service-representative/customer-service-representative-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [customer-service-representative-openclaw.tgz](https://agents.adityaarsharma.com/hire/customer-service-representative/customer-service-representative-openclaw.tgz) | agent workspace template |
| Hermes Agent | [customer-service-representative-hermes.tar.gz](https://agents.adityaarsharma.com/hire/customer-service-representative/customer-service-representative-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [customer-service-representative-claude-code.zip](https://agents.adityaarsharma.com/hire/customer-service-representative/customer-service-representative-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [customer-service-representative-claude-plugin.zip](https://agents.adityaarsharma.com/hire/customer-service-representative/customer-service-representative-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [customer-service-representative.hire.json](https://agents.adityaarsharma.com/hire/customer-service-representative/customer-service-representative.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/customer-service-representative/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/customer-service-representative/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 7 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | business-types.md |
| [industries/](industries/) | 1 industry packs |
| [connectors.json](connectors.json) | zendesk, intercom, gmail, notion, apify, treg (all optional, least access first) |
| [evals/](evals/) | 26 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).
