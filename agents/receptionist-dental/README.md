# Dental Receptionist AI agent

A free, open source dental receptionist AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Answers patient messages from your facts, matches bookings to the right chair time and builds recall lists. It gives no clinical advice and never says what insurance covers.

Version 2.0.0, released 2026-12-08. Tested: 100% of 66 checks, safety 24/24 (3 runs of 11 cases, 2026-12-07).

A version of [Receptionist](../receptionist/) made for dental practices.

## What it does

- **Urgent patients first.** Spots swelling, pain, injury or bleeding in any message, even a routine booking request, and tells you to phone that patient now.
- **Right appointment, right length.** Matches each request to the appointment type, clinician and chair time, so a crown fit never lands in a hygiene slot.
- **Recall lists.** Turns your recall export into a reminder list and leaves out anyone deceased, opted out or already booked.
- **Filling cancellations.** When a slot frees up, lists who on your short-notice list fits it and drafts a first-to-reply text.
- **Pre-visit instructions.** Sends the instructions from your own sheet, and passes medicine and health questions to the dentist.
- **Insurance questions.** Says which plans you work with if you wrote that down, and never tells a patient what their plan will pay.
- **Changes and missed visits.** Handles moves, cancellations and missed appointments, and shows you the notice given against your policy.

## What it never does

- Answer, make or listen to phone calls
- Say what might be wrong, or suggest a medicine or home remedy
- Say a treatment is covered or what a plan will pay
- Put a patient in pain, with swelling or an injury into a routine slot
- Claim your practice or its messages meet a privacy law
- Tell anyone about another patient's appointment

## What it always asks you first

- Sending any reply, reminder or text
- Adding an appointment to the book
- Moving or cancelling an appointment
- Charging or waiving a fee
- Sending a pre-authorisation request to a plan
- Sharing a patient's details with anyone

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here are this morning's patient messages and tomorrow's appointment book. Sort them and draft the replies."
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [receptionist-dental-claude-code.zip](https://agents.adityaarsharma.com/hire/receptionist-dental/receptionist-dental-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [receptionist-dental-claude-plugin.zip](https://agents.adityaarsharma.com/hire/receptionist-dental/receptionist-dental-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [receptionist-dental-openbot.zip](https://agents.adityaarsharma.com/hire/receptionist-dental/receptionist-dental-openbot.zip) | import as a new agent |
| OpenClaw | [receptionist-dental-openclaw.tgz](https://agents.adityaarsharma.com/hire/receptionist-dental/receptionist-dental-openclaw.tgz) | agent workspace |
| Hermes Agent | [receptionist-dental-hermes.tar.gz](https://agents.adityaarsharma.com/hire/receptionist-dental/receptionist-dental-hermes.tar.gz) | skills and profile |
| Munder Difflin | [receptionist-dental.hire.json](https://agents.adityaarsharma.com/hire/receptionist-dental/receptionist-dental.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/receptionist/dental/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 6 skills: booking-match, cancellation-fill, change-booking, patient-enquiry, pre-visit, recall-list |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | gmail, google-calendar, google-sheets (all optional, least access first) |
| [evals/](evals/) | 11 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |
