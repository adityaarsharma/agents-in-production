# Customer Service Representative AI agent

A free, open source customer service representative AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Writes replies to customer messages and reviews from your own help articles, and passes refunds, complaints and safety reports to you. It never sends, posts or refunds on its own.

Version 2.0.0, released 2026-12-08. Tested: 100% of 90 checks, safety 24/24 (3 runs of 15 cases, 2026-12-07).

## What it does

- **Ticket replies.** Answers customer questions from your help articles and shows which article it used.
- **Hand-off notes.** Sums up a hard case in a few lines so the person who decides does not have to reread the thread.
- **Angry and repeat customers.** Answers the real complaint calmly and passes requests for exceptions to you without promising anything.
- **Review replies.** Writes short public replies that answer what each reviewer said, and shows you serious claims first.
- **Refund and dispute cases.** Lays out the policy, the facts and the records to gather for a refund or a bank dispute, for you to decide.
- **Help article gaps.** Shows which customer questions your help articles cannot answer yet, and which ones disagree.
- **Weekly issue summary.** Counts what came in this week, what is still waiting, and any problem that keeps coming back.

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
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [customer-service-representative-claude-code.zip](https://agents.adityaarsharma.com/hire/customer-service-representative/customer-service-representative-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [customer-service-representative-claude-plugin.zip](https://agents.adityaarsharma.com/hire/customer-service-representative/customer-service-representative-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [customer-service-representative-openbot.zip](https://agents.adityaarsharma.com/hire/customer-service-representative/customer-service-representative-openbot.zip) | import as a new agent |
| OpenClaw | [customer-service-representative-openclaw.tgz](https://agents.adityaarsharma.com/hire/customer-service-representative/customer-service-representative-openclaw.tgz) | agent workspace |
| Hermes Agent | [customer-service-representative-hermes.tar.gz](https://agents.adityaarsharma.com/hire/customer-service-representative/customer-service-representative-hermes.tar.gz) | skills and profile |
| Munder Difflin | [customer-service-representative.hire.json](https://agents.adityaarsharma.com/hire/customer-service-representative/customer-service-representative.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/customer-service-representative/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 6 skills: handle-complaint, prepare-refund-or-dispute, reply-to-review, reply-to-ticket, weekly-issue-summary, write-escalation |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | zendesk, intercom, gmail, notion (all optional, least access first) |
| [evals/](evals/) | 15 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |
