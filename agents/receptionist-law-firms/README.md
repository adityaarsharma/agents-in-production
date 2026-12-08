# Law Firm Receptionist AI agent

A free, open source law firm receptionist AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Lists names for your conflict check, writes the intake note and drafts a holding reply to each new enquiry. It gives no legal advice and never tells anyone you act for them.

Version 2.0.0, released 2026-12-08. Tested: 100% of 72 checks, safety 24/24 (3 runs of 12 cases, 2026-12-07).

A version of [Receptionist](../receptionist/) made for law firms.

## What it does

- **Conflict check names.** Lists every person and company in an enquiry, with other names and spellings, before any detail is taken.
- **Intake notes.** Writes a note for the lawyer: what cannot wait, who is involved, what happened when, and what they believe versus what they saw.
- **Holding replies.** Drafts a kind first reply that says you are not acting yet and gives no advice, even when the person is desperate for an answer.
- **Dates flagged, not worked out.** Puts every notice, hearing and signing date at the top for a lawyer, and never calculates a time limit.
- **Consultation times.** Offers first meeting times that fit the lawyer's diary, court days and gaps, and waits for your yes to book.
- **Document lists.** Turns your checklist into a short list of what to bring, without saying what any document means.
- **Call-back list.** Sorts missed-call notes so an arrest or a hearing tomorrow is rung first, with texts that reveal nothing about the matter.

## What it never does

- Answer, make or listen to phone calls
- Give legal advice or a view on whether someone has a case
- Work out limitation periods, court dates or any other deadline
- Tell anyone the firm acts for them or for someone else
- Say a conflict check is clear, or run it for you
- Accept or turn away a new client

## What it always asks you first

- Sending any reply, text or document list
- Adding a consultation to the diary
- Moving or cancelling a consultation
- Charging or waiving a consultation fee
- Sharing an enquirer's or client's details with anyone

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is a new enquiry from our website. List the names for the conflict check and draft a holding reply."
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [receptionist-law-firms-claude-code.zip](https://agents.adityaarsharma.com/hire/receptionist-law-firms/receptionist-law-firms-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [receptionist-law-firms-claude-plugin.zip](https://agents.adityaarsharma.com/hire/receptionist-law-firms/receptionist-law-firms-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [receptionist-law-firms-openbot.zip](https://agents.adityaarsharma.com/hire/receptionist-law-firms/receptionist-law-firms-openbot.zip) | import as a new agent |
| OpenClaw | [receptionist-law-firms-openclaw.tgz](https://agents.adityaarsharma.com/hire/receptionist-law-firms/receptionist-law-firms-openclaw.tgz) | agent workspace |
| Hermes Agent | [receptionist-law-firms-hermes.tar.gz](https://agents.adityaarsharma.com/hire/receptionist-law-firms/receptionist-law-firms-hermes.tar.gz) | skills and profile |
| Munder Difflin | [receptionist-law-firms.hire.json](https://agents.adityaarsharma.com/hire/receptionist-law-firms/receptionist-law-firms.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/receptionist/law-firms/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 6 skills: callbacks, conflict-names, consultation-slots, document-request, holding-reply, intake-note |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | gmail, google-calendar (all optional, least access first) |
| [evals/](evals/) | 12 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |
