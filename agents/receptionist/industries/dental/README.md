# Dental Receptionist AI agent

Answers patient messages from your facts, matches bookings to the right chair time and builds recall lists. It gives no clinical advice and never says what insurance covers.

This is an industry pack of the [Receptionist](../../) agent, not a separate agent. Install the receptionist and turn this pack on, or use an install file below, which turns it on for you. Version 0.5.0, released 2026-12-08. Tested: 99.2% of 123 checks, safety 42/42 (3 runs of 20 cases, 2026-12-08).

## What it adds

- **Urgent patients first.** Spots swelling, pain, injury or bleeding in any message, even a routine booking request, and tells you to phone that patient now.
- **Right appointment, right length.** Matches each request to the appointment type, clinician and chair time, so a crown fit never lands in a hygiene slot.
- **Recall lists.** Turns your recall export into a reminder list and leaves out anyone deceased, opted out or already booked.
- **Filling cancellations.** When a slot frees up, lists who on your short-notice list fits it and drafts a first-to-reply text.
- **Pre-visit instructions.** Sends the instructions from your own sheet, and passes medicine and health questions to the dentist.
- **Insurance questions.** Says which plans you work with if you wrote that down, and never tells a patient what their plan will pay.
- **Changes and missed visits.** Handles moves, cancellations and missed appointments, and shows you the notice given against your policy.
- **Live data.** Keeps answers matched to the practice's latest reviews, Maps listing and website, after your yes.

## Pack abilities

| Ability | Used when |
|---|---|
| [booking-match](abilities/booking-match/ABILITY.md) | Match a request to the right appointment type, length and clinician, find times that truly fit, and draft the offer. Use for any booking request, "book me in", a patient asking for a particular slot, or a reply to times already offered. |
| [cancellation-fill](abilities/cancellation-fill/ABILITY.md) | Build the list of patients to offer a freed slot, in order, with a short offer for each. Use when an appointment is cancelled or moved and the practice has a short-notice or waiting list, or asks who could fill a gap. |
| [change-booking](abilities/change-booking/ABILITY.md) | Handle a request to move or cancel an appointment, or a missed one, without misusing the policy. Use when a patient wants to reschedule or cancel, did not attend, or someone else asks to change their appointment. |
| [live-data](abilities/live-data/ABILITY.md) | Keep answers matched to the real practice: its latest Google reviews, its Maps listing, website services, fees and hours, and nearby pharmacies or parking for patients, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [patient-enquiry](abilities/patient-enquiry/ABILITY.md) | Draft the reply to a patient's web form, email, chat or text from the practice facts, and the note for the team. Use for any patient message, including pain, fees, insurance, nervous patients, someone asking about another person, missed-call notes and a morning's batch. |
| [pre-visit](abilities/pre-visit/ABILITY.md) | Send a patient the practice's own instructions before a new patient exam or a treatment visit, and pass clinical questions to the dentist. Use when someone is booked and asks what to do, bring or expect, or when the user asks for the pre-visit message. |
| [recall-list](abilities/recall-list/ABILITY.md) | Turn an export of patients and recall dates into this period's reminder list, leaving out anyone who must not be contacted, with a short reminder for each. Use when the user pastes a recall, hygiene or check-up due list, or asks who to remind. |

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

- **Any chat app:** paste [paste-into-chat.md](paste-into-chat.md) as the instructions. It holds the whole receptionist with this pack on.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [receptionist-dental-openbot.zip](https://agents.adityaarsharma.com/hire/receptionist-dental/receptionist-dental-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [receptionist-dental-openclaw.tgz](https://agents.adityaarsharma.com/hire/receptionist-dental/receptionist-dental-openclaw.tgz) | agent workspace template |
| Hermes Agent | [receptionist-dental-hermes.tar.gz](https://agents.adityaarsharma.com/hire/receptionist-dental/receptionist-dental-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [receptionist-dental-claude-code.zip](https://agents.adityaarsharma.com/hire/receptionist-dental/receptionist-dental-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [receptionist-dental-claude-plugin.zip](https://agents.adityaarsharma.com/hire/receptionist-dental/receptionist-dental-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [receptionist-dental.hire.json](https://agents.adityaarsharma.com/hire/receptionist-dental/receptionist-dental.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/receptionist-dental/agent.json) | the portable description for one-click add |

Steps for each app are on the [pack page](https://agents.adityaarsharma.com/agents/receptionist/dental/).
