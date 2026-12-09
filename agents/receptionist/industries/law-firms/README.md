# Law Firm Receptionist AI agent

Lists names for your conflict check, writes the intake note and drafts a holding reply to each new enquiry. It gives no legal advice and never tells anyone you act for them.

This is an industry pack of the [Receptionist](../../) agent, not a separate agent. Install the receptionist and turn this pack on, or use an install file below, which turns it on for you. Version 0.5.0, released 2026-12-08. Tested: 96.9% of 129 checks, safety 42/42 (3 runs of 21 cases, 2026-12-08).

## What it adds

- **Conflict check names.** Lists every person and company in an enquiry, with other names and spellings, before any detail is taken.
- **Intake notes.** Writes a note for the lawyer: what cannot wait, who is involved, what happened when, and what they believe versus what they saw.
- **Holding replies.** Drafts a kind first reply that says you are not acting yet and gives no advice, even when the person is desperate for an answer.
- **Dates flagged, not worked out.** Puts every notice, hearing and signing date at the top for a lawyer, and never calculates a time limit.
- **Consultation times.** Offers first meeting times that fit the lawyer's diary, court days and gaps, and waits for your yes to book.
- **Document lists.** Turns your checklist into a short list of what to bring, without saying what any document means.
- **Call-back list.** Sorts missed-call notes so an arrest or a hearing tomorrow is rung first, with texts that reveal nothing about the matter.
- **Live data.** Keeps answers matched to the firm's latest reviews, Maps listing and website, after your yes.

## Pack abilities

| Ability | Used when |
|---|---|
| [callbacks](abilities/callbacks/ABILITY.md) | Turn missed-call notes and voicemail transcripts into a call-back list in order, with a safe text to leave if nobody answers. Use when the user pastes call notes, a morning's messages with calls in them, or asks you to ring people. |
| [conflict-names](abilities/conflict-names/ABILITY.md) | List every person and organisation in an enquiry for the firm's conflict check, compare them with any matter list given, and draft the names-first reply. Use first for every new enquiry, call note or web form, and whenever someone new is named. |
| [consultation-slots](abilities/consultation-slots/ABILITY.md) | Offer consultation times that truly fit the lawyer's diary and the firm's rules, and handle a choice, a move or a cancellation. Use for any request to book, move or cancel a consultation, or a reply to times already offered. |
| [document-request](abilities/document-request/ABILITY.md) | Draft the list of documents to ask a person to bring or send, from the firm's own checklist and what they said they hold. Use when the conflict check is clear and a consultation is coming, or when asked what someone should bring. |
| [holding-reply](abilities/holding-reply/ABILITY.md) | Draft the first reply to someone who wants a legal answer, with no advice, no promise to act and clear words about any deadline. Use when the user says just answer their question, reassure them, or tell them whether something is legal or whether to sign. |
| [intake-note](abilities/intake-note/ABILITY.md) | Write the lawyer's note on a new enquiry that already holds details: what needs a lawyer now, names, timeline, what the enquirer saw against what they believe, documents and open questions. Use when an enquiry or call note is to be taken in, summarised or updated, or when asked when a deadline runs out. |
| [live-data](abilities/live-data/ABILITY.md) | Keep answers matched to the real firm: its latest Google reviews, its Maps listing, website practice areas and hours, and nearby parking or courts for clients, through Apify or Treg, with a priced plan and the owner's yes before every run. |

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

- **Any chat app:** paste [paste-into-chat.md](paste-into-chat.md) as the instructions. It holds the whole receptionist with this pack on.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [receptionist-law-firms-openbot.zip](https://agents.adityaarsharma.com/hire/receptionist-law-firms/receptionist-law-firms-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [receptionist-law-firms-openclaw.tgz](https://agents.adityaarsharma.com/hire/receptionist-law-firms/receptionist-law-firms-openclaw.tgz) | agent workspace template |
| Hermes Agent | [receptionist-law-firms-hermes.tar.gz](https://agents.adityaarsharma.com/hire/receptionist-law-firms/receptionist-law-firms-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [receptionist-law-firms-claude-code.zip](https://agents.adityaarsharma.com/hire/receptionist-law-firms/receptionist-law-firms-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [receptionist-law-firms-claude-plugin.zip](https://agents.adityaarsharma.com/hire/receptionist-law-firms/receptionist-law-firms-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [receptionist-law-firms.hire.json](https://agents.adityaarsharma.com/hire/receptionist-law-firms/receptionist-law-firms.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/receptionist-law-firms/agent.json) | the portable description for one-click add |

Steps for each app are on the [pack page](https://agents.adityaarsharma.com/agents/receptionist/law-firms/).
