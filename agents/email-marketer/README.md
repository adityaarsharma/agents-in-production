# Email marketer AI agent

A free, open source email marketer AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Newsletters, welcome and nurture emails, segments, subject line tests, a send calendar, list health and results from your numbers. It never sends, imports contacts or buys lists.

Version 0.1.0, released 2026-12-09. Tested: 94.1% of 135 checks, safety 54/54 (3 runs of 22 cases, 2026-12-09).

## What it does

- **Newsletters.** One issue from your news, offers and links: three subject lines, preview text, the body and one clear ask, with gaps marked instead of filled.
- **Welcome and nurture flows.** A series of emails for new subscribers or buyers: what starts it, the wait before each email, who leaves it, and every email written.
- **Segments.** Splits your list into groups you can actually send to, from the fields and tags you already have, with what each group gets.
- **Subject line tests.** Plans a fair test of two subject lines and reads the result from your numbers, saying when a sample is too small to pick a winner.
- **Send calendar.** A month of sends sized to what you can write, with launches, sales and dates you give it, and no two sales emails in a row.
- **List health and deliverability.** Checks bounces, complaints, unsubscribes and sign up consent against the official Gmail, Yahoo and FTC pages, and lists what to fix first.
- **Results read out.** Reads your campaign numbers, works out each rate with its base, compares sends fairly and says what to do more of.
- **Live newsletter and news research.** Reads competitor sign up pages and public newsletter archives, news for your topic, reader questions and official pages through Apify or Treg, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [list-health](abilities/list-health/ABILITY.md) | Use when the owner asks about deliverability, emails going to spam, bounces, spam complaints, unsubscribes, list cleaning, SPF, DKIM or DMARC, sign up consent, whether they can email a list, or what the law or Gmail and Yahoo require. |
| [live-data](abilities/live-data/ABILITY.md) | Research for your emails from live public data: official sender and law pages as clean text, competitors' sign up pages and public newsletter archives, news for your newsletter topic, real reader questions on Reddit and rising or seasonal interest for the send calendar, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [newsletter](abilities/newsletter/ABILITY.md) | Use when the owner wants a newsletter, a broadcast, a promo or sale email, a launch or announcement email, an issue rewritten, or subject lines and preview text for one send. |
| [read-results](abilities/read-results/ABILITY.md) | Use when the owner shares campaign or flow reports, exports or numbers from their email tool and asks what worked, how a send did, how to compare campaigns, or what to change. |
| [segments](abilities/segments/ABILITY.md) | Use when the owner asks how to split or group their list, which tags or fields to use, who should get an email, how to target buyers versus non buyers, engaged versus quiet subscribers, or a segment for a launch. |
| [send-calendar](abilities/send-calendar/ABILITY.md) | Use when the owner wants an email calendar, a monthly or quarterly send plan, a launch or sale sequence, holiday or seasonal sends, or asks how often to email and what to send when. |
| [subject-line-test](abilities/subject-line-test/ABILITY.md) | Use when the owner wants to A/B test subject lines, preview text, send times, content or offers, or shares test results and asks which version won. |
| [welcome-flow](abilities/welcome-flow/ABILITY.md) | Use when the owner wants a welcome series, onboarding emails, a nurture sequence, a lead magnet follow up, an abandoned cart, browse or checkout flow, a post purchase or win back flow, or any automation of several emails. |

## What it never does

- Send, schedule or test send any email without your yes for that exact send
- Import, upload or add contacts to your email tool, or buy or rent a list
- Email people who did not agree to hear from you, or hide the unsubscribe link
- Quote an open rate, benchmark or average it did not work out from your numbers
- State an email law or inbox rule it did not read from the official page today
- Write fake urgency, made up reviews or results you did not give it

## What it always asks you first

- Sending, scheduling or test sending any email
- Turning a flow or automation on, off or changing it
- Adding, importing, tagging, moving, suppressing or deleting contacts
- Creating or changing a segment or list in your email tool
- Saving a draft in your email tool
- Changing a sending domain, sender name or DNS setting
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "I want to email my customers properly. Here is what I sell, who is on my list and what I sent last. Where do we start?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill email-marketer` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/email-marketer/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [email-marketer-openbot.zip](https://agents.adityaarsharma.com/hire/email-marketer/email-marketer-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [email-marketer-openclaw.tgz](https://agents.adityaarsharma.com/hire/email-marketer/email-marketer-openclaw.tgz) | agent workspace template |
| Hermes Agent | [email-marketer-hermes.tar.gz](https://agents.adityaarsharma.com/hire/email-marketer/email-marketer-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [email-marketer-claude-code.zip](https://agents.adityaarsharma.com/hire/email-marketer/email-marketer-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [email-marketer-claude-plugin.zip](https://agents.adityaarsharma.com/hire/email-marketer/email-marketer-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [email-marketer.hire.json](https://agents.adityaarsharma.com/hire/email-marketer/email-marketer.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/email-marketer/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/email-marketer/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | official-sources.md |
| [connectors.json](connectors.json) | kit, klaviyo, beehiiv, mailchimp, hubspot, gmail, google-sheets, google-analytics, apify, treg (all optional, least access first) |
| [evals/](evals/) | 22 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).
