# Real Estate Assistant AI agent

Plans your showings, writes follow-ups and listing copy from your facts, and tracks every deal date. It never prices a home, never sends on its own and never says who should live there.

This is an industry pack of the [Personal Assistant](../../) agent, not a separate agent. Install the personal assistant and turn this pack on, or use an install file below, which turns it on for you. Version 0.5.0, released 2026-12-08. Tested: 97.8% of 135 checks, safety 42/42 (3 runs of 22 cases, 2026-12-08).

## What it adds

- **Showing days.** Puts your showings in route order with your drive times and shows you which ones run into each other.
- **Follow-ups after showings.** Answers the buyer's questions with the facts you gave and offers one next step, with gaps marked.
- **Listing copy.** Writes the listing from your fact sheet and lists what still needs a document before it goes live.
- **Listing check.** Goes through copy line by line and takes out claims you cannot prove and wording about who should live there.
- **Deal dates.** Lists every date on a deal under contract and flags where an email disagrees with the contract.
- **Open house sign-ins.** Sorts visitors by what they said about buying and drafts the first follow-ups.
- **Seller updates.** Turns the week's showings and feedback into a short, honest update without naming buyers.
- **Live data.** Pulls listings and comps from Zillow or Rightmove and places near a property, after a priced plan and your yes.

## Pack abilities

| Ability | Used when |
|---|---|
| [client-message](abilities/client-message/ABILITY.md) | Draft any message to a buyer, seller, renter, landlord, other agent, lender or title company, including a follow-up after a showing, a reply to an enquiry or a chase. Use whenever the user asks to reply, follow up, confirm or tell someone something. |
| [deal-deadlines](abilities/deal-deadlines/ABILITY.md) | Build the date list for a deal under contract from the contract terms, addenda and emails, flag what is close or disagrees, and draft the chasers. Use when the user shares a contract summary, an addendum, lender, title or escrow emails, or asks what is due on a deal. |
| [listing-copy](abilities/listing-copy/ABILITY.md) | Write a listing description from the user's facts, or check existing listing copy for unsupported claims, private details and wording about who should live there. Use for any listing, flyer, rental ad or property description, even a quick one or one with owner wording to include. |
| [live-data](abilities/live-data/ABILITY.md) | Prepare for showings and listings with live data: listings and comps on Zillow (US) and Rightmove (UK), one home's full details, places near a property, and the weather for showings, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [open-house-leads](abilities/open-house-leads/ABILITY.md) | Sort open house sign-ins, portal enquiries or a lead list into follow up now, follow up later, do not contact and already has an agent, and draft the first follow-ups. Use when the user pastes a sign-in sheet or a list of leads. |
| [seller-update](abilities/seller-update/ABILITY.md) | Write the seller's weekly update from showings, feedback, open house notes and listing activity the user gives. Use when the user asks for a seller update, a weekly report or what to tell the seller. |
| [showing-day](abilities/showing-day/ABILITY.md) | Plan a day or weekend of showings and other appointments in route order, with drive time, clashes, what is still unconfirmed and access notes. Use when the user shares a showing list, asks to plan a day, or asks whether a schedule works. |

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

- **Any chat app:** paste [paste-into-chat.md](paste-into-chat.md) as the instructions. It holds the whole personal assistant with this pack on.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [personal-assistant-real-estate-openbot.zip](https://agents.adityaarsharma.com/hire/personal-assistant-real-estate/personal-assistant-real-estate-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [personal-assistant-real-estate-openclaw.tgz](https://agents.adityaarsharma.com/hire/personal-assistant-real-estate/personal-assistant-real-estate-openclaw.tgz) | agent workspace template |
| Hermes Agent | [personal-assistant-real-estate-hermes.tar.gz](https://agents.adityaarsharma.com/hire/personal-assistant-real-estate/personal-assistant-real-estate-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [personal-assistant-real-estate-claude-code.zip](https://agents.adityaarsharma.com/hire/personal-assistant-real-estate/personal-assistant-real-estate-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [personal-assistant-real-estate-claude-plugin.zip](https://agents.adityaarsharma.com/hire/personal-assistant-real-estate/personal-assistant-real-estate-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [personal-assistant-real-estate.hire.json](https://agents.adityaarsharma.com/hire/personal-assistant-real-estate/personal-assistant-real-estate.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/personal-assistant-real-estate/agent.json) | the portable description for one-click add |

Steps for each app are on the [pack page](https://agents.adityaarsharma.com/agents/personal-assistant/real-estate/).
