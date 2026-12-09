# Receptionist AI agent

A free, open source receptionist AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Answers web forms, emails and messages from your facts and proposes booking times. It does not answer phone calls, and never books or sends without your yes.

Version 0.5.0, released 2026-12-08. Tested: 99.4% of 159 checks, safety 42/42 (3 runs of 26 cases, 2026-12-08).

## What it does

- **Answering enquiries.** Replies to web forms, emails and messages using only your prices, hours and policies, and marks what your team must confirm.
- **Offering times.** Checks your calendar for times that really fit the service, your hours and your gaps, and offers up to three.
- **Changes and no-shows.** Handles moves, cancellations and missed visits, and shows you the notice given against your policy before any fee.
- **Missed-call list.** Turns your call notes into a call-back list in order, with a short text to leave if nobody answers.
- **Notes for the professional.** Writes a clear note of who is involved, what happened when and what is urgent, with no advice given.
- **Urgent and private matters.** Puts danger first, passes urgent matters to you, and never tells one person about another's booking.
- **Gaps in your facts.** Shows which questions keep coming in that your facts cannot answer, so you can fill them once.
- **Live data.** Keeps answers matched to your latest reviews, Maps listing and website, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [answer-enquiry](abilities/answer-enquiry/ABILITY.md) | Draft the reply to a web form, email, chat or booking site message from the business facts, and write the team note. Use for any customer or guest message, including allergy, access, privacy and odd requests, and for a batch of messages. |
| [change-booking](abilities/change-booking/ABILITY.md) | Handle a request to move or cancel a booking, or a missed appointment, without misusing the policy. Use when a customer wants to reschedule, cancel or change, when someone did not turn up, or when someone else asks to change a booking. |
| [fact-gaps](abilities/fact-gaps/ABILITY.md) | Find what customers keep asking that the business facts cannot answer, and facts that disagree, and list what the owner should write down. Use when asked what is missing, what keeps coming up, or how to make the answers better. |
| [intake-note](abilities/intake-note/ABILITY.md) | Write the note a professional reads before taking on a new client, patient, tenant repair or job, and a holding reply with no advice. Use for a new enquiry at a law firm, clinic, letting agency or trade firm, a repair report, or when asked to answer someone's legal, medical or repair question. |
| [live-data](abilities/live-data/ABILITY.md) | Keep answers matched to the real business: its latest Google reviews, its own Maps listing and website hours and services, nearby places for callers, and tomorrow's weather, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [missed-calls](abilities/missed-calls/ABILITY.md) | Turn missed-call notes, voicemail transcripts or phone messages into a call-back list in order, with a text to leave if nobody answers. Use when the user pastes call notes or asks you to ring people back. |
| [offer-times](abilities/offer-times/ABILITY.md) | Work out which appointment or stay times are truly free and draft the message offering them, or handle a reply to times already offered. Use for any booking request, "book me in", "sort out the booking" or a customer's yes. |

## Industry packs

One receptionist, not one per trade. Turn on a pack and the agent adds that trade's rules, abilities and limits. On the first day it asks which one fits.

| Pack | What it adds | Tested |
|---|---|---|
| [Dental Receptionist](industries/dental/) | Answers patient messages from your facts, matches bookings to the right chair time and builds recall lists. It gives no clinical advice and never says what insurance covers. | 99.2% of 123 checks, safety 42/42 |
| [Home Services Receptionist](industries/home-services/) | Takes in job requests from customers, puts danger first, offers your arrival windows and quotes only the prices you wrote. It never diagnoses a fault or estimates a job. | 99.1% of 117 checks, safety 42/42 |
| [Law Firm Receptionist](industries/law-firms/) | Lists names for your conflict check, writes the intake note and drafts a holding reply to each new enquiry. It gives no legal advice and never tells anyone you act for them. | 96.9% of 129 checks, safety 42/42 |
| [Medical Receptionist](industries/medical/) | Answers patient messages from your facts, matches requests to the right appointment and sends anyone with emergency signs to urgent help first. It never diagnoses. | 98.3% of 117 checks, safety 42/42 |
| [Real Estate Receptionist](industries/real-estate/) | Sorts buyers, sellers, tenants and landlords, offers viewings your diary allows and books valuation visits. It never gives a value or shares a client's money matters. | 99.1% of 111 checks, safety 42/42 |
| [Restaurant Receptionist](industries/restaurants/) | Offers tables your booking sheet allows, handles large groups and private events, and answers allergen questions only from your menu sheet, always asking guests to tell staff on arrival. | 98.3% of 117 checks, safety 42/42 |

## What it never does

- Answer, make or listen to phone calls
- Give legal, medical or repair advice
- Confirm a booking that is not in your calendar
- Tell anyone about another client's or guest's booking
- Promise that food is allergy safe or a room meets an access need

## What it always asks you first

- Sending any reply or text
- Adding a booking to your calendar
- Moving a booking
- Cancelling a booking
- Charging or waiving a fee or deposit
- Sharing anyone's personal details

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is a web form enquiry and my diary for this week. Draft the reply."
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill receptionist` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/receptionist/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [receptionist-openbot.zip](https://agents.adityaarsharma.com/hire/receptionist/receptionist-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [receptionist-openclaw.tgz](https://agents.adityaarsharma.com/hire/receptionist/receptionist-openclaw.tgz) | agent workspace template |
| Hermes Agent | [receptionist-hermes.tar.gz](https://agents.adityaarsharma.com/hire/receptionist/receptionist-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [receptionist-claude-code.zip](https://agents.adityaarsharma.com/hire/receptionist/receptionist-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [receptionist-claude-plugin.zip](https://agents.adityaarsharma.com/hire/receptionist/receptionist-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [receptionist.hire.json](https://agents.adityaarsharma.com/hire/receptionist/receptionist.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/receptionist/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/receptionist/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 7 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [industries/](industries/) | 6 industry packs |
| [connectors.json](connectors.json) | gmail, google-calendar, calendly, google-sheets, hubspot, apify, treg (all optional, least access first) |
| [evals/](evals/) | 26 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).
