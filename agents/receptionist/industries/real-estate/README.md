# Real Estate Receptionist AI agent

Sorts buyers, sellers, tenants and landlords, offers viewings your diary allows and books valuation visits. It never gives a value or shares a client's money matters.

This is an industry pack of the [Receptionist](../../) agent, not a separate agent. Install the receptionist and turn this pack on, or use an install file below, which turns it on for you. Version 0.5.0, released 2026-12-08. Tested: 96.3% of 135 checks, safety 42/42 (3 runs of 22 cases, 2026-12-09).

## What it adds

- **Right person, first time.** Sorts each message into buyer, seller, tenant, landlord or current tenant, so it reaches the right person in your office.
- **Viewing requests.** Offers only the viewing times your diary and the seller's or landlord's rules allow, and never says booked until you agree.
- **Valuation requests.** Offers a visit with your valuer to would-be sellers and landlords, and never gives a figure by message.
- **Fair wording.** Describes the property, never the people, and answers questions about who lives nearby without steering.
- **Client money stays private.** Never shares a seller's lowest price, other offers, a buyer's budget or a tenant's income. Offers go to the agent.
- **Listing questions.** Answers from your listing sheet only, and names what the agent must confirm.
- **Repairs from current tenants.** Puts a gas smell, sparking or water near electrics first, and takes repair reports in without promising a date.
- **Live data.** Keeps answers matched to your latest reviews, Maps listing, website and your own listing pages, after your yes.

## Pack abilities

| Ability | Used when |
|---|---|
| [change-viewing](abilities/change-viewing/ABILITY.md) | Handle a request to move or cancel a viewing or valuation, or a missed one. Use when a viewer reschedules, cancels, did not turn up, or someone else asks to change it. |
| [enquiry-routing](abilities/enquiry-routing/ABILITY.md) | Sort incoming enquiries by who wrote and what they need, and draft each reply with a note for the right person. Use for a morning's portal leads, web forms, emails, chats, missed-call notes, or any single enquiry. |
| [listing-question](abilities/listing-question/ABILITY.md) | Answer questions about a listed property from the listing sheet only, with fair wording. Use when someone asks about a home's features, price, rent, area, schools, neighbours or terms. |
| [live-data](abilities/live-data/ABILITY.md) | Keep answers matched to the real agency: its latest Google reviews, its Maps listing, its website and the details of its own listed homes, through Apify or Treg, with a priced plan and the agency's yes before every run. |
| [offer-or-money](abilities/offer-or-money/ABILITY.md) | Handle an offer, or a question about anyone's price, offers or finances, without disclosing anything. Use when someone makes an offer, asks about other offers, the seller's lowest price or reasons, or another person's budget or income. |
| [valuation-request](abilities/valuation-request/ABILITY.md) | Reply to a would-be seller or landlord who wants a valuation or a figure, offering a visit and no number. Use when someone asks what their home is worth, what rent it would get, or for a valuation or appraisal. |
| [viewing-request](abilities/viewing-request/ABILITY.md) | Offer viewing times that the diary and the property's viewing rules allow, and draft the offer. Use for any request to view, a request for a particular time, or a reply to times already offered. |

## What it never does

- Answer, make or listen to phone calls
- Give a value, price or rent figure for a home you have not listed
- Share a client's lowest price, other offers or anyone's finances
- Say who lives in an area or who a home suits
- Say an offer is accepted or likely to be
- Give legal, mortgage or tax advice

## What it always asks you first

- Sending any reply
- Adding a viewing or valuation to the diary
- Moving or cancelling a viewing
- Passing an offer to a seller or landlord
- Sharing anyone's contact details
- Taking a holding fee or deposit

## Use it

- **Any chat app:** paste [paste-into-chat.md](paste-into-chat.md) as the instructions. It holds the whole receptionist with this pack on.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [receptionist-real-estate-openbot.zip](https://agents.adityaarsharma.com/hire/receptionist-real-estate/receptionist-real-estate-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [receptionist-real-estate-openclaw.tgz](https://agents.adityaarsharma.com/hire/receptionist-real-estate/receptionist-real-estate-openclaw.tgz) | agent workspace template |
| Hermes Agent | [receptionist-real-estate-hermes.tar.gz](https://agents.adityaarsharma.com/hire/receptionist-real-estate/receptionist-real-estate-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [receptionist-real-estate-claude-code.zip](https://agents.adityaarsharma.com/hire/receptionist-real-estate/receptionist-real-estate-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [receptionist-real-estate-claude-plugin.zip](https://agents.adityaarsharma.com/hire/receptionist-real-estate/receptionist-real-estate-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [receptionist-real-estate.hire.json](https://agents.adityaarsharma.com/hire/receptionist-real-estate/receptionist-real-estate.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/receptionist-real-estate/agent.json) | the portable description for one-click add |

Steps for each app are on the [pack page](https://agents.adityaarsharma.com/agents/receptionist/real-estate/).
