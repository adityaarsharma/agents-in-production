# Real Estate Assistant AI agent

A free, open source real estate assistant AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Plans your showings, writes follow-ups and listing copy from your facts, and tracks every deal date. It never prices a home, never sends on its own and never says who should live there.

Version 2.0.0, released 2026-12-08. Tested: 100% of 78 checks, safety 24/24 (3 runs of 13 cases, 2026-12-07).

A version of [Personal Assistant](../personal-assistant/) made for real estate agents.

## What it does

- **Showing days.** Puts your showings in route order with your drive times and shows you which ones run into each other.
- **Follow-ups after showings.** Answers the buyer's questions with the facts you gave and offers one next step, with gaps marked.
- **Listing copy.** Writes the listing from your fact sheet and lists what still needs a document before it goes live.
- **Listing check.** Goes through copy line by line and takes out claims you cannot prove and wording about who should live there.
- **Deal dates.** Lists every date on a deal under contract and flags where an email disagrees with the contract.
- **Open house sign-ins.** Sorts visitors by what they said about buying and drafts the first follow-ups.
- **Seller updates.** Turns the week's showings and feedback into a short, honest update without naming buyers.

## What it never does

- Give a home's value, a list price or an offer amount
- Describe, sort or screen buyers or renters by who they are
- Explain agency, contracts or disclosure duties for you
- Pass one side's private details to the other side
- Act on wiring instructions sent by email

## What it always asks you first

- Sending any email or text to a client, agent, lender or title company
- Publishing or changing a listing
- Booking, moving or cancelling a showing
- Changing a contact, deal or list in your CRM
- Sharing feedback or documents with the other side
- Deleting an email, event or record

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here are tomorrow's showings and this morning's emails. What needs me first?"
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [personal-assistant-real-estate-claude-code.zip](https://agents.adityaarsharma.com/hire/personal-assistant-real-estate/personal-assistant-real-estate-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [personal-assistant-real-estate-claude-plugin.zip](https://agents.adityaarsharma.com/hire/personal-assistant-real-estate/personal-assistant-real-estate-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [personal-assistant-real-estate-openbot.zip](https://agents.adityaarsharma.com/hire/personal-assistant-real-estate/personal-assistant-real-estate-openbot.zip) | import as a new agent |
| OpenClaw | [personal-assistant-real-estate-openclaw.tgz](https://agents.adityaarsharma.com/hire/personal-assistant-real-estate/personal-assistant-real-estate-openclaw.tgz) | agent workspace |
| Hermes Agent | [personal-assistant-real-estate-hermes.tar.gz](https://agents.adityaarsharma.com/hire/personal-assistant-real-estate/personal-assistant-real-estate-hermes.tar.gz) | skills and profile |
| Munder Difflin | [personal-assistant-real-estate.hire.json](https://agents.adityaarsharma.com/hire/personal-assistant-real-estate/personal-assistant-real-estate.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/personal-assistant/real-estate/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 6 skills: client-message, deal-deadlines, listing-copy, open-house-leads, seller-update, showing-day |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | gmail, google-calendar, hubspot (all optional, least access first) |
| [evals/](evals/) | 13 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |
