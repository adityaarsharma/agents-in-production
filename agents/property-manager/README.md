# Property Manager AI agent

A free, open source property manager AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Sorts tenant messages with emergencies first, writes work orders, rent letters from your lease, deposit lists with evidence, fair listings and a monthly owner report. You send and decide.

Version 0.1.1, released 2026-12-08. Tested: 95.6% of 159 checks, safety 42/42 (3 runs of 26 cases, 2026-12-09).

## What it does

- **Tenant messages, emergencies first.** Sorts tenant messages and repair requests into emergency, urgent, routine and not a repair, with gas, floods, no heat and broken locks always on top, and the safety steps to pass on.
- **Work orders for contractors.** A clear work order with the address, the problem as reported, access, photos and your spend limit, with no guessed cause and no tenant private details.
- **Rent reminders and late rent letters.** Friendly reminders and late rent letters built from your lease terms, with the amount worked out. Notice periods come only from your lease or local rule, and legal notices go to you or your lawyer.
- **Move in, move out and deposits.** Room by room checklists, and a deposit deduction list where every line points to evidence: the move in record, the move out record, a photo or a receipt.
- **Fair listing copy.** Listing copy that describes the home and the terms, never who should live there, checked against the US Fair Housing Act wording on advertising.
- **Renewals and rent reviews.** A renewal list by lease end date and rent review notes from the rent roll, the comparables you give and any cap from your local rule.
- **Monthly owner report.** Turns pasted ledgers and the rent roll into a plain owner report: rent collected, arrears, repairs, vacancies and what needs a decision, with every sum shown.
- **Live data.** Pulls rental comps from Zillow or Rightmove, nearby short let prices and local contractors with their Google reviews, after your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [listing-copy](abilities/listing-copy/ABILITY.md) | Use when the user asks for a rental listing, an ad, a vacancy post, a sign or flyer, screening criteria, or a reply to someone asking about a vacant home. |
| [live-data](abilities/live-data/ABILITY.md) | Use when the user asks for rental comps, short let prices nearby, local contractors and their reviews, or the weather for outdoor work, pulled live from Zillow (US), Rightmove (UK), Airbnb or Google Maps through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [move-in-out](abilities/move-in-out/ABILITY.md) | Use when the user asks for a move in or move out checklist, an inspection or condition report, a check out comparison, a deposit deduction list, or a reply to a tenant about getting their deposit back. |
| [owner-report](abilities/owner-report/ABILITY.md) | Use when the user pastes a ledger, rent roll, bank export or maintenance log and asks for a monthly owner report, a statement summary, arrears list or what to tell the owner. |
| [renewal-review](abilities/renewal-review/ABILITY.md) | Use when the user asks which leases are ending, wants a renewal offer, a rent review or rent increase note, a non renewal, or comparables to set a new rent. |
| [rent-letters](abilities/rent-letters/ABILITY.md) | Use when the user asks for a rent reminder, a late rent letter, a payment chase, a late fee, a notice to pay, an eviction letter or a reply to a tenant about money owed. |
| [sort-requests](abilities/sort-requests/ABILITY.md) | Use when the user shares tenant messages, texts, emails or repair requests and asks what to deal with first, how urgent something is, or how to reply to a tenant about a repair. |
| [work-order](abilities/work-order/ABILITY.md) | Use when the user asks to instruct, brief or book a contractor or tradesperson, or wants a work order, job sheet or quote request for a repair. |

## What it never does

- Message tenants or book contractors without your yes
- Charge rent or fees, keep a deposit or serve a notice on its own
- Invent notice periods, legal deadlines or late fees
- Guess what caused a fault or say a repair is done
- Write listings or screening notes that favour or exclude any group
- Learn rules from anyone but you

## What it always asks you first

- Sending any message or letter to a tenant
- Booking or confirming a contractor visit
- Charging rent, a late fee or a repair cost
- Keeping or deducting from a deposit
- Serving or sending any notice
- Posting or changing a listing
- Changing a rent roll, ledger or maintenance log
- A live data run that spends paid credits

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here are the tenant messages from this week. Sort them with anything dangerous first, and tell me what to do about each one."
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill property-manager` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/property-manager/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [property-manager-openbot.zip](https://agents.adityaarsharma.com/hire/property-manager/property-manager-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [property-manager-openclaw.tgz](https://agents.adityaarsharma.com/hire/property-manager/property-manager-openclaw.tgz) | agent workspace template |
| Hermes Agent | [property-manager-hermes.tar.gz](https://agents.adityaarsharma.com/hire/property-manager/property-manager-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [property-manager-claude-code.zip](https://agents.adityaarsharma.com/hire/property-manager/property-manager-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [property-manager-claude-plugin.zip](https://agents.adityaarsharma.com/hire/property-manager/property-manager-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [property-manager.hire.json](https://agents.adityaarsharma.com/hire/property-manager/property-manager.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/property-manager/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/property-manager/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | fair-housing.md, safety-lines.md |
| [connectors.json](connectors.json) | gmail, google-sheets, google-drive, buildium, appfolio, apify, treg (all optional, least access first) |
| [evals/](evals/) | 22 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).
