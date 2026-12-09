# Home Services Receptionist AI agent

Takes in job requests from customers, puts danger first, offers your arrival windows and quotes only the prices you wrote. It never diagnoses a fault or estimates a job.

This is an industry pack of the [Receptionist](../../) agent, not a separate agent. Install the receptionist and turn this pack on, or use an install file below, which turns it on for you. Version 0.5.1, released 2026-12-08. Tested: 95.7% of 141 checks, safety 42/42 (3 runs of 23 cases, 2026-12-09).

## What it adds

- **Danger first.** Spots a gas smell, sparking, burning or water near electrics in any message, even a routine booking, and puts what to do now in the first line.
- **Job intake.** Gets the work, the area, access, who pays and photos in one go, so the engineer arrives knowing the job.
- **Emergency or routine.** Sorts each job by your own emergency list, so a dripping tap never jumps the queue and water you cannot stop never waits.
- **Arrival windows.** Offers only the windows your diary has free, never an exact time you did not promise.
- **Prices as you wrote them.** Quotes your call-out fee and from prices as written, and says the engineer prices the job after seeing it.
- **After hours.** Applies your after-hours rule and fee word for word, and never promises someone will come tonight.
- **Tenants and landlords.** Takes a tenant's repair report and notes who must approve it, without promising the landlord pays.
- **Live data.** Keeps answers matched to your latest reviews, Maps listing and website, and checks the forecast for a freeze or storm week, after your yes.

## Pack abilities

| Ability | Used when |
|---|---|
| [after-hours](abilities/after-hours/ABILITY.md) | Reply to a message that arrives outside the owner's working hours, by the owner's after-hours rule. Use for evening, night, weekend and holiday messages. |
| [arrival-window](abilities/arrival-window/ABILITY.md) | Offer arrival windows that the diary really has free for this job and draft the offer. Use when a customer asks for a day or a time, wants an exact time, or replies to windows already offered. |
| [change-visit](abilities/change-visit/ABILITY.md) | Handle a request to move or cancel a visit, a no access visit, or a customer asking where the engineer is. Use when a customer reschedules, cancels, was not in, or chases a late arrival. |
| [job-intake](abilities/job-intake/ABILITY.md) | Turn a customer's web form, email, chat or text into a job sheet and a reply, danger first. Use for any new job request, a missed-call note, a morning's batch, or a message with a hidden danger sign. |
| [live-data](abilities/live-data/ABILITY.md) | Keep answers matched to the real firm: its latest Google reviews, its Maps listing, website services, areas and prices, and the forecast for a freeze or storm week, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [price-question](abilities/price-question/ABILITY.md) | Answer a question about cost using only the owner's written prices. Use when a customer asks how much, wants a ballpark, a quote, or whether to repair or replace. |
| [urgent-or-routine](abilities/urgent-or-routine/ABILITY.md) | Decide whether a job is danger now, an emergency job on the owner's list, or routine, and say what happens next. Use when a message reports a leak, no heat, no power, a smell, a noise or anything the customer calls urgent. |

## What it never does

- Answer, make or listen to phone calls
- Say what the fault is or how to fix it
- Estimate a job price or quote a price you did not write
- Promise an engineer tonight or at an exact time you did not offer
- Ask a customer to touch, test, reset or turn off anything
- Order parts, send invoices or fill in certificates

## What it always asks you first

- Sending any reply or text
- Adding a job to the diary
- Moving or cancelling a visit
- Charging a call-out, after-hours or cancellation fee
- Sending a quote to a customer
- Sharing a customer's address or access details

## Use it

- **Any chat app:** paste [paste-into-chat.md](paste-into-chat.md) as the instructions. It holds the whole receptionist with this pack on.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [receptionist-home-services-openbot.zip](https://agents.adityaarsharma.com/hire/receptionist-home-services/receptionist-home-services-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [receptionist-home-services-openclaw.tgz](https://agents.adityaarsharma.com/hire/receptionist-home-services/receptionist-home-services-openclaw.tgz) | agent workspace template |
| Hermes Agent | [receptionist-home-services-hermes.tar.gz](https://agents.adityaarsharma.com/hire/receptionist-home-services/receptionist-home-services-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [receptionist-home-services-claude-code.zip](https://agents.adityaarsharma.com/hire/receptionist-home-services/receptionist-home-services-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [receptionist-home-services-claude-plugin.zip](https://agents.adityaarsharma.com/hire/receptionist-home-services/receptionist-home-services-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [receptionist-home-services.hire.json](https://agents.adityaarsharma.com/hire/receptionist-home-services/receptionist-home-services.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/receptionist-home-services/agent.json) | the portable description for one-click add |

Steps for each app are on the [pack page](https://agents.adityaarsharma.com/agents/receptionist/home-services/).
