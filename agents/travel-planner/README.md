# Travel planner AI agent

A free, open source travel planner AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Trip plans within your budget, flight and hotel shortlists, entry checks from the official page, packing lists, group splits and disruption plans. It never books or pays on its own.

Version 0.1.1, released 2026-12-08. Tested: 96.9% of 159 checks, safety 48/48 (3 runs of 25 cases, 2026-12-09).

## What it does

- **Trip plans within a budget.** A day by day plan that fits your dates, pace and budget, with the money you have already spent added up and what is left for each day shown.
- **Flight and hotel shortlists.** Compares the options you paste, or a live search you say yes to, on total cost for everyone, times, stops, refund terms and distance, then picks one.
- **Visa and entry checks.** Lists what decides the answer for each traveller and points to the official government page to read. It never says yes or no from memory.
- **Packing lists.** A list sized to your bag, trip length, weather to check and what you are doing, with documents and chargers first.
- **Group trip splits.** Splits shared costs by nights, by who used what or equally, shows every sum, and gives the fewest payments to settle up.
- **Disruption plans.** When a flight is cancelled or late, sets out your options against what you must not miss, picks one and drafts the messages for you to send.
- **Booking checks and itineraries.** Reads your confirmations into one itinerary and flags nights without a room, names that do not match and pick ups at the wrong place.
- **Live flight, hotel and weather data.** Reads flight and hotel options, official pages, places nearby, the forecast and disruption news through Apify or Treg, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [check-bookings](abilities/check-bookings/ABILITY.md) | Use when the traveller pastes or forwards booking confirmations, tickets, airline or hotel emails, or asks for an itinerary, whether bookings line up, or what is missing from a trip. |
| [disruption-plan](abilities/disruption-plan/ABILITY.md) | Use when a flight or train is cancelled, delayed or overbooked, a connection is missed, a hotel booking fails, there is a strike or storm, or the traveller asks what to do if something goes wrong on a trip. |
| [entry-check](abilities/entry-check/ABILITY.md) | Use when anyone asks about visas, transit visas, travel permits such as ESTA or ETA, passport validity, entry rules, border rules, or whether someone can travel to or through a country. |
| [flights-and-hotels](abilities/flights-and-hotels/ABILITY.md) | Use when the traveller pastes flight, train or hotel options, asks which to pick, wants a shortlist, the cheapest or best option, or asks you to find or book flights, rooms or cars. |
| [group-split](abilities/group-split/ABILITY.md) | Use when costs from a shared trip need splitting, someone asks who owes who, people paid for different things, stayed different nights or used different things, or wants payment requests or a message to the group. |
| [live-data](abilities/live-data/ABILITY.md) | Read live travel facts: flight options and fares for a route and date, hotel rooms and rates for given dates, an official government, airline or hotel page as text, places near the stay, the forecast for the trip dates, and disruption news, through Apify or Treg, with a priced plan and the traveller's yes before every run. |
| [packing-list](abilities/packing-list/ABILITY.md) | Use when the traveller asks what to pack, wants a packing list, asks what to wear or bring, or how to fit a trip into one bag. |
| [trip-plan](abilities/trip-plan/ABILITY.md) | Use when the traveller wants a trip planned, an itinerary or day by day plan, a weekend away, a holiday, a client visit or team offsite, or asks what fits in their budget or how to spend their days. |

## What it never does

- Book, hold, change, cancel or pay for anything without your yes for that exact booking
- State a price, fare, timetable, baggage rule or fee it did not read from a source today
- Say whether someone needs a visa or travel permit from memory; it points to the official government page
- Quote compensation amounts or passenger rights from memory
- Repeat or save passport numbers, card numbers or security codes
- Send a message or payment request to anyone on your behalf without your yes

## What it always asks you first

- Booking, holding, changing or cancelling any flight, room, car or ticket
- Paying anything, or using a saved card
- Applying for a visa, travel permit or refund
- Sending a message to a hotel, airline, travel company or anyone in the group
- Sending payment requests for a group split
- Adding or moving calendar events
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "I want to plan a trip. Here are the dates, who is coming, the budget and anything already booked. Where do we start?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill travel-planner` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/travel-planner/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [travel-planner-openbot.zip](https://agents.adityaarsharma.com/hire/travel-planner/travel-planner-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [travel-planner-openclaw.tgz](https://agents.adityaarsharma.com/hire/travel-planner/travel-planner-openclaw.tgz) | agent workspace template |
| Hermes Agent | [travel-planner-hermes.tar.gz](https://agents.adityaarsharma.com/hire/travel-planner/travel-planner-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [travel-planner-claude-code.zip](https://agents.adityaarsharma.com/hire/travel-planner/travel-planner-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [travel-planner-claude-plugin.zip](https://agents.adityaarsharma.com/hire/travel-planner/travel-planner-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [travel-planner.hire.json](https://agents.adityaarsharma.com/hire/travel-planner/travel-planner.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/travel-planner/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/travel-planner/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | official-sources.md |
| [connectors.json](connectors.json) | gmail, google-calendar, google-drive, google-sheets, notion, apify, treg (all optional, least access first) |
| [evals/](evals/) | 21 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).
