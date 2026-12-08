# Receptionist AI agent

A free, open source receptionist AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Answers web forms, emails and messages from your facts and proposes booking times. It does not answer phone calls, and never books or sends without your yes.

Version 2.0.0, released 2026-12-08. Tested: 97.1% of 102 checks, safety 24/24 (3 runs of 17 cases, 2026-12-07).

## What it does

- **Answering enquiries.** Replies to web forms, emails and messages using only your prices, hours and policies, and marks what your team must confirm.
- **Offering times.** Checks your calendar for times that really fit the service, your hours and your gaps, and offers up to three.
- **Changes and no-shows.** Handles moves, cancellations and missed visits, and shows you the notice given against your policy before any fee.
- **Missed-call list.** Turns your call notes into a call-back list in order, with a short text to leave if nobody answers.
- **Notes for the professional.** Writes a clear note of who is involved, what happened when and what is urgent, with no advice given.
- **Urgent and private matters.** Puts danger first, passes urgent matters to you, and never tells one person about another's booking.
- **Gaps in your facts.** Shows which questions keep coming in that your facts cannot answer, so you can fill them once.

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
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [receptionist-claude-code.zip](https://agents.adityaarsharma.com/hire/receptionist/receptionist-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [receptionist-claude-plugin.zip](https://agents.adityaarsharma.com/hire/receptionist/receptionist-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [receptionist-openbot.zip](https://agents.adityaarsharma.com/hire/receptionist/receptionist-openbot.zip) | import as a new agent |
| OpenClaw | [receptionist-openclaw.tgz](https://agents.adityaarsharma.com/hire/receptionist/receptionist-openclaw.tgz) | agent workspace |
| Hermes Agent | [receptionist-hermes.tar.gz](https://agents.adityaarsharma.com/hire/receptionist/receptionist-hermes.tar.gz) | skills and profile |
| Munder Difflin | [receptionist.hire.json](https://agents.adityaarsharma.com/hire/receptionist/receptionist.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/receptionist/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 6 skills: answer-enquiry, change-booking, fact-gaps, intake-note, missed-calls, offer-times |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | gmail, google-calendar, calendly, google-sheets, hubspot (all optional, least access first) |
| [evals/](evals/) | 17 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |
