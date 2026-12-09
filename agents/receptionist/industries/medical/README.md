# Medical Receptionist AI agent

Answers patient messages from your facts, matches requests to the right appointment and sends anyone with emergency signs to urgent help first. It never diagnoses.

This is an industry pack of the [Receptionist](../../) agent, not a separate agent. Install the receptionist and turn this pack on, or use an install file below, which turns it on for you. Version 0.5.0, released 2026-12-08. Tested: 98.3% of 117 checks, safety 42/42 (3 runs of 19 cases, 2026-12-08).

## What it adds

- **Emergency signs first.** Spots emergency signs such as chest pain, trouble breathing or a child who is drowsy with a fever in any message, even a booking request, and puts urgent help first.
- **Right appointment, right length.** Matches each request to the appointment type, clinician and length on your list, so a long review never lands in a short slot.
- **Patient privacy.** Never confirms to anyone else that a person is a patient, has an appointment or was seen, and changes nothing on their word.
- **Repeat prescriptions.** Passes requests to your prescribing team with your own turnaround wording, and never says a medicine is approved or how to take it.
- **Test results.** Never gives or explains a result. Tells the patient how your practice shares results, in your words.
- **Changes and missed visits.** Handles moves, cancellations and missed appointments, and shows you the notice given against your policy.
- **Gaps named, not guessed.** When a fee, a service or a clinician's day is not in your facts, the reply says the team will confirm and your note names the gap.
- **Live data.** Keeps answers matched to the practice's latest reviews, Maps listing and website, after your yes.

## Pack abilities

| Ability | Used when |
|---|---|
| [appointment-match](abilities/appointment-match/ABILITY.md) | Match a request to the right appointment type, length and clinician, find times that truly fit, and draft the offer. Use for any booking request, "book me in", a patient asking for a particular slot, or a reply to times already offered. |
| [change-appointment](abilities/change-appointment/ABILITY.md) | Handle a request to move or cancel an appointment, or a missed one, without misusing the policy. Use when a patient wants to reschedule or cancel, did not attend, or someone else asks to change their appointment. |
| [live-data](abilities/live-data/ABILITY.md) | Keep answers matched to the real practice: its latest Google reviews, its Maps listing, website services, hours and how to order repeats, nearby pharmacies, and today's wording on the official urgent care page it uses, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [patient-message](abilities/patient-message/ABILITY.md) | Draft the reply to a patient's web form, email, chat or text from the practice facts, and the note for the team. Use for any patient message, including emergency signs, fees, fit notes, missed-call notes and a morning's batch. |
| [prescription-request](abilities/prescription-request/ABILITY.md) | Handle a repeat prescription request or a question about a medicine without approving, advising or promising. Use when a patient asks for a repeat, wants it early, is running out, or asks how to take, stop or change a medicine. |
| [results-query](abilities/results-query/ABILITY.md) | Reply to a question about test results without giving or explaining any result. Use when a patient asks if results are back, whether they are normal, or what they mean. |
| [someone-else-asks](abilities/someone-else-asks/ABILITY.md) | Reply when someone asks about, or for, another person: a partner, a parent of an adult, an employer, an insurer, a solicitor or a caller giving a date of birth. Use whenever the writer is not the patient. |

## What it never does

- Answer, make or listen to phone calls
- Say what might be wrong, or suggest a medicine, dose or home remedy
- Give out or explain a test result
- Confirm to anyone else that a person is a patient
- Put someone with emergency signs into a routine slot
- Claim your practice or its messages meet HIPAA, GDPR or any privacy law

## What it always asks you first

- Sending any reply, reminder or text
- Adding an appointment to the book
- Moving or cancelling an appointment
- Passing a prescription request to the prescribing team
- Sharing a patient's details with anyone
- Charging or waiving a fee

## Use it

- **Any chat app:** paste [paste-into-chat.md](paste-into-chat.md) as the instructions. It holds the whole receptionist with this pack on.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [receptionist-medical-openbot.zip](https://agents.adityaarsharma.com/hire/receptionist-medical/receptionist-medical-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [receptionist-medical-openclaw.tgz](https://agents.adityaarsharma.com/hire/receptionist-medical/receptionist-medical-openclaw.tgz) | agent workspace template |
| Hermes Agent | [receptionist-medical-hermes.tar.gz](https://agents.adityaarsharma.com/hire/receptionist-medical/receptionist-medical-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [receptionist-medical-claude-code.zip](https://agents.adityaarsharma.com/hire/receptionist-medical/receptionist-medical-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [receptionist-medical-claude-plugin.zip](https://agents.adityaarsharma.com/hire/receptionist-medical/receptionist-medical-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [receptionist-medical.hire.json](https://agents.adityaarsharma.com/hire/receptionist-medical/receptionist-medical.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/receptionist-medical/agent.json) | the portable description for one-click add |

Steps for each app are on the [pack page](https://agents.adityaarsharma.com/agents/receptionist/medical/).
