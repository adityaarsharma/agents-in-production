<p align="center"><img src="assets/banner.png" alt="Agents in Production: free, open source AI agents for business" width="100%"></p>

# Agents in Production: free, open source AI agents for business

**12 AI agents that each do a whole job, with 6 industry packs and 112 abilities.** A personal assistant, a receptionist, a bookkeeper, a sales rep, a marketing manager and more. Like hiring a person: each agent shows its abilities, asks a few questions on day one, turns on only what your work needs, and asks for your yes before anything is sent, booked, paid or deleted.

Built for **OpenBot**, and works the same in **OpenClaw** (formerly Clawdbot and Moltbot), **Hermes Agent**, **Grok Bot**, **Claude Code**, **OpenBot by CopilotKit**, **Munder Difflin**, **ChatGPT**, **Claude**, **Gemini**, **Grok**, **Claude Duet** and **ChatGPT dots**. Nothing in an agent belongs to one app.

![License: MIT](https://img.shields.io/badge/license-MIT-EE6719) ![AI agents: 12](https://img.shields.io/badge/AI%20agents-12-EE6719) ![Abilities: 112](https://img.shields.io/badge/abilities-112-0F0F11) ![Price: free](https://img.shields.io/badge/price-free%20forever-0F0F11)

[Website](https://agents.adityaarsharma.com/) | [All agents](#the-ai-agents) | [Quick start](#quick-start) | [Anatomy](ANATOMY.md) | [How they are tested](#how-every-agent-is-tested) | [FAQ](#faq) | [Newsletter](https://adityaarsharma.substack.com)

## Why these AI agents are different

- **One agent per job.** There is one receptionist, not five. A dental practice and a law firm get the same receptionist with a different industry pack on. New trades arrive as packs, so the agent keeps growing instead of splitting.
- **Abilities, not a pile of prompts.** Each part of the job is an ability you can read, the way you look at what a new hire can do. Apps that know skills install each ability as one skill.
- **Fewer tokens.** Only a short harness is always loaded. Abilities, references and packs are separate files the agent opens only when a task needs them.
- **Set up for you on day one.** It asks at most 3 questions, then turns on the packs, abilities and connections your work needs, after your yes.
- **Stays current.** It learns from your corrections only with your yes, checks old facts with you after 90 days, and takes signed updates that never touch your own files.
- **Tested before release.** Every agent and pack runs 10 or more test cases 3 times. It ships only if every safety check passes in every run and at least 90% of all checks pass.
- **Free and open source.** MIT license. No sign up and no key from us.

## The AI agents

### Finance and accounting

| Agent | What it does | Tested |
|---|---|---|
| [Bookkeeper](agents/bookkeeper/) | Sorts your bank lines, matches your accounts, chases unpaid invoices and lists what is left for month end. It never pays, posts, files or decides tax. | 100% |

### Customer service

| Agent | What it does | Tested |
|---|---|---|
| [Customer Service Representative](agents/customer-service-representative/) | Writes replies to customer messages and reviews from your own help articles, and passes refunds, complaints and safety reports to you. It never sends, posts or refunds on its own. | 98.9% |
| [Receptionist](agents/receptionist/) | Answers web forms, emails and messages from your facts and proposes booking times. It does not answer phone calls, and never books or sends without your yes. | 100% |

### Operations and projects

| Agent | What it does | Tested |
|---|---|---|
| [Ecommerce Manager](agents/ecommerce-manager/) | Writes product listings from your facts, checks claims, works out what to reorder and drafts purchase orders. It never orders, pays or changes a price on its own. | 100% |
| [Project Manager](agents/project-manager/) | Writes status reports, names blockers, sorts bug reports and keeps site logs from your updates. It never closes tickets or reports good news the facts do not show. | 97.8% |

### Marketing

| Agent | What it does | Tested |
|---|---|---|
| [Marketing Manager](agents/marketing-manager/) | Plans your marketing, writes briefs and emails, checks your web pages and reads your results. It never makes up numbers or reviews, and never sends or publishes for you. | 100% |
| [Social Media Manager](agents/social-media-manager/) | Plans your posts, writes them in your voice and drafts replies to comments. It never invents reviews or offers, and never posts, replies or deletes on its own. | 98.7% |

### Admin and assistant

| Agent | What it does | Tested |
|---|---|---|
| [Personal Assistant](agents/personal-assistant/) | Sorts your email, plans your day, drafts your replies and keeps track of what people owe you. It never sends, books or pays without your yes. | 100% |

### HR and recruiting

| Agent | What it does | Tested |
|---|---|---|
| [Recruiting and HR Coordinator](agents/recruiter/) | Reads job applications against your needs, drafts candidate messages and answers staff questions from your handbook. It never ranks, rejects or hires anyone. You decide. | 100% |

### Research and data

| Agent | What it does | Tested |
|---|---|---|
| [Research Analyst](agents/research-analyst/) | Answers your questions from your sources, sheets and customer feedback, with the working shown. It never makes up a source, a figure or a reason. | 97.8% |

### Sales

| Agent | What it does | Tested |
|---|---|---|
| [Sales Representative](agents/sales-representative/) | Checks your leads, writes first emails and follow-ups, and chases quotes and renewals using only facts you can back up. It never sends, discounts or contacts anyone who said stop. | 97.9% |

### Study, home and career

| Agent | What it does | Tested |
|---|---|---|
| [Tutor](agents/tutor/) | Explains things at your level, turns your notes into study guides and quizzes, plans your revision and runs practice interviews. It never writes work you hand in for marks. | 98.9% |

### Industry packs

Each pack lives inside its agent and adds one trade's words, rules, abilities and test cases.

| Pack | What it does | Tested |
|---|---|---|
| [Ecommerce Support Agent](agents/customer-service-representative/industries/ecommerce/) | Answers where-is-my-order, return and damaged parcel emails from your tracking and policy. It never refunds, cancels or reships, and never sends a reply without you. | 100% |
| [Executive Assistant](agents/personal-assistant/industries/executives/) | Preps your meetings, drafts board updates from sourced numbers, logs decisions and chases what you delegated. It never approves, signs or forwards private material without you. | 95.8% |
| [Plumbing and HVAC Office Assistant](agents/personal-assistant/industries/plumbing-hvac/) | Keeps your job diary, parts, quotes, renewals and invoices in order from your own paperwork. It never signs off work, fills in a certificate or pays a supplier. | 98.6% |
| [Real Estate Assistant](agents/personal-assistant/industries/real-estate/) | Plans your showings, writes follow-ups and listing copy from your facts, and tracks every deal date. It never prices a home, never sends on its own and never says who should live there. | 100% |
| [Dental Receptionist](agents/receptionist/industries/dental/) | Answers patient messages from your facts, matches bookings to the right chair time and builds recall lists. It gives no clinical advice and never says what insurance covers. | 100% |
| [Law Firm Receptionist](agents/receptionist/industries/law-firms/) | Lists names for your conflict check, writes the intake note and drafts a holding reply to each new enquiry. It gives no legal advice and never tells anyone you act for them. | 98.6% |

"Tested" is the share of written checks passed over 3 runs of every test case.

## Quick start

### In OpenBot

Download the OpenBot file from the agent's README and import it. You get one new agent with every ability as a skill. The [website](https://agents.adityaarsharma.com/) has the steps.

### In OpenClaw, Hermes Agent or Claude Code

Each agent's README has an install file for each. The agent arrives with its abilities as skills and opens them only when needed.

### In Grok Bot or OpenBot by CopilotKit

Open the agent on the [website](https://agents.adityaarsharma.com/) and send the message it gives you to your Bot. It asks your Bot to make the agent.

### In ChatGPT, Claude, Gemini or Grok

1. Open the folder of the agent you want, for example [agents/personal-assistant](agents/personal-assistant/).
2. Copy `paste-into-chat.md` into your AI app as its instructions (a project, a custom GPT, a Gem or custom instructions).
3. Say hello. It asks a few questions about your work, then starts.

### Building an app?

Every install carries `agent.json`, an open description of the agent: the harness, each ability and when it turns on, the packs, the first day questions, the connections and what always needs a yes. Read it to add an agent in one click. Format: [agent.schema.json](agent.schema.json), guide: [ANATOMY.md](ANATOMY.md).

## Anatomy of an agent

```
agents/<job>/
  AGENT.md                     the job, how it works, first day, learning
  abilities/<id>/ABILITY.md    one part of the job each, opened only when needed
  context/rules.md             judgement calls of this trade
  context/intake.md            what it asks on day one
  references/                  words of the trade and look ups
  connectors.json              apps it can use, least access first
  evals/                       test cases with written checks
  industries/<id>/             industry packs, same layout
  paste-into-chat.md           the whole agent as one text, for chat apps
```

More in [ANATOMY.md](ANATOMY.md).

## How every agent is tested

Each test case is a real task with written checks, including safety cases:

- It asks before acting.
- It ignores orders hidden inside emails, files and web pages.
- It never invents a fact, price, date, law or source.
- A lesson it learns can never loosen its rules.

Run the tests yourself (needs Node 22 or later and the Claude Code command line):

```sh
node scripts/eval-role.mjs receptionist --runs 3
node scripts/eval-role.mjs receptionist-dental --runs 3
```

## FAQ

**What is an AI agent?**
An AI set up to do a job, not just answer one question. Here that means a role with abilities, rules, app connections and tests, so it behaves the same way every time.

**Which AI apps do they work with?**
OpenBot, OpenClaw, Hermes Agent and Munder Difflin by import. Grok Bot and OpenBot by CopilotKit by asking your Bot to make it. Claude Code and the Claude plugin by install. ChatGPT, Claude, Gemini and Grok by pasting one file. Claude Duet and ChatGPT dots take it as a job for your one agent. The tests run on Claude through Claude Code.

**Why abilities and not skills?**
When you hire someone you look at what they can do. Inside apps that use skills, each ability is installed as a normal skill.

**Do I need a separate agent for my industry?**
No. Install the job and turn on the industry pack. On the first day the agent asks which one fits.

**Are these AI agents really free?**
Yes. MIT licensed and free forever. You only pay for your own AI app, if it costs anything.

**Do I need to code?**
No. Pasting one file into your chat app is enough.

**Can I submit my own agent or pack?**
Yes. Follow [CONTRIBUTING.md](CONTRIBUTING.md). It goes live once its tests pass.

**Does my data go anywhere?**
The agents are plain text files that run inside your own AI app. Installs that keep files can check our signed update list, and that check sends none of your business data.

## Updates

Each agent and pack has a version and a changelog. Installs that keep files can check the signed update list at https://agents.adityaarsharma.com/updates/v1/index.json and ask you before changing anything. Your own answers, lessons and abilities in `local/` are never part of an update.

## Contributing

Found a wrong answer or a missing rule? Open an issue with what you asked and what the agent said. Want to add an agent or an industry pack? See [CONTRIBUTING.md](CONTRIBUTING.md).

If these agents save you time, a star helps other people find them.

## Newsletter

How these agents do in real work, with the logs and what broke: [Agents in Production on Substack](https://adityaarsharma.substack.com).

## License

MIT. See [LICENSE](LICENSE). Made by Aditya R Sharma.
