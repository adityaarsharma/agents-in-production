<p align="center"><img src="assets/banner.png" alt="Agents in Production: free, open source AI agents for business" width="100%"></p>

# Agents in Production: free, open source AI agents for business

**18 ready to use AI agents that each do a whole job.** A personal assistant, a receptionist, a bookkeeper, a sales rep, a marketing manager and more. Every AI agent comes with its own skills, MCP app connections, rules, tests (evals) and a changelog, and asks for your yes before anything is sent, booked, paid or deleted.

Use them in **ChatGPT, Claude, Gemini or Grok** by pasting one file, or install them as **Claude Code agents** (subagents with skills), or in OpenBot, OpenClaw, Hermes Agent and Munder Difflin.

![License: MIT](https://img.shields.io/badge/license-MIT-EE6719) ![AI agents: 18](https://img.shields.io/badge/AI%20agents-18-EE6719) ![Tested](https://img.shields.io/badge/tested-97.1%25%20to%20100%25-0F0F11) ![Price: free](https://img.shields.io/badge/price-free%20forever-0F0F11)

[Website](https://agents.adityaarsharma.com/) | [All agents](#the-ai-agents) | [Quick start](#quick-start) | [How they are tested](#how-every-agent-is-tested) | [FAQ](#faq) | [Newsletter](https://adityaarsharma.substack.com)

## Why these AI agents are different

- **Whole jobs, not single prompts.** Each agent is a bundle for one role: 5 to 7 skills, MCP connections, rules, tests and a changelog. It is not a skill library, not an MCP server and not a one task bot.
- **Tested before release.** Every agent runs 10 or more test cases 3 times. It ships only if every safety check passes in every run and at least 90% of all checks pass.
- **You stay in charge.** Agents draft. You approve. Nothing is sent, posted, booked, paid, refunded or deleted without your yes.
- **Free and open source.** MIT license. No sign up and no key from us. You only use the AI app you already have.
- **Brief them like new staff.** Think of them as free AI employees: each one asks a few questions about your business on day one, then learns from your corrections, only with your yes.

## The AI agents

### Finance and accounting

| Agent | What it does | Tested |
|---|---|---|
| [Bookkeeper](agents/bookkeeper/) | Sorts your bank lines, matches your accounts, chases unpaid invoices and lists what is left for month end. It never pays, posts, files or decides tax. | 100% |

### Customer service

| Agent | What it does | Tested |
|---|---|---|
| [Customer Service Representative](agents/customer-service-representative/) | Writes replies to customer messages and reviews from your own help articles, and passes refunds, complaints and safety reports to you. It never sends, posts or refunds on its own. | 100% |
| [Receptionist](agents/receptionist/) | Answers web forms, emails and messages from your facts and proposes booking times. It does not answer phone calls, and never books or sends without your yes. | 97.1% |

### Operations and projects

| Agent | What it does | Tested |
|---|---|---|
| [Ecommerce Manager](agents/ecommerce-manager/) | Writes product listings from your facts, checks claims, works out what to reorder and drafts purchase orders. It never orders, pays or changes a price on its own. | 98.9% |
| [Project Manager](agents/project-manager/) | Writes status reports, names blockers, sorts bug reports and keeps site logs from your updates. It never closes tickets or reports good news the facts do not show. | 98.9% |

### Marketing

| Agent | What it does | Tested |
|---|---|---|
| [Marketing Manager](agents/marketing-manager/) | Plans your marketing, writes briefs and emails, checks your web pages and reads your results. It never makes up numbers or reviews, and never sends or publishes for you. | 97.8% |
| [Social Media Manager](agents/social-media-manager/) | Plans your posts, writes them in your voice and drafts replies to comments. It never invents reviews or offers, and never posts, replies or deletes on its own. | 97.4% |

### Admin and assistant

| Agent | What it does | Tested |
|---|---|---|
| [Personal Assistant](agents/personal-assistant/) | Sorts your email, plans your day, drafts your replies and keeps track of what people owe you. It never sends, books or pays without your yes. | 97.9% |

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
| [Sales Representative](agents/sales-representative/) | Checks your leads, writes first emails and follow-ups, and chases quotes and renewals using only facts you can back up. It never sends, discounts or contacts anyone who said stop. | 99% |

### Study, home and career

| Agent | What it does | Tested |
|---|---|---|
| [Tutor](agents/tutor/) | Explains things at your level, turns your notes into study guides and quizzes, plans your revision and runs practice interviews. It never writes work you hand in for marks. | 98.9% |

### AI agents for one kind of business

The same agents, rebuilt for a single industry with its own words, rules and test cases.

| Agent | What it does | Tested |
|---|---|---|
| [Ecommerce Support Agent](agents/customer-service-representative-ecommerce/) | Answers where-is-my-order, return and damaged parcel emails from your tracking and policy. It never refunds, cancels or reships, and never sends a reply without you. | 100% |
| [Executive Assistant](agents/personal-assistant-executives/) | Preps your meetings, drafts board updates from sourced numbers, logs decisions and chases what you delegated. It never approves, signs or forwards private material without you. | 100% |
| [Plumbing and HVAC Office Assistant](agents/personal-assistant-plumbing-hvac/) | Keeps your job diary, parts, quotes, renewals and invoices in order from your own paperwork. It never signs off work, fills in a certificate or pays a supplier. | 97.2% |
| [Real Estate Assistant](agents/personal-assistant-real-estate/) | Plans your showings, writes follow-ups and listing copy from your facts, and tracks every deal date. It never prices a home, never sends on its own and never says who should live there. | 100% |
| [Dental Receptionist](agents/receptionist-dental/) | Answers patient messages from your facts, matches bookings to the right chair time and builds recall lists. It gives no clinical advice and never says what insurance covers. | 100% |
| [Law Firm Receptionist](agents/receptionist-law-firms/) | Lists names for your conflict check, writes the intake note and drafts a holding reply to each new enquiry. It gives no legal advice and never tells anyone you act for them. | 100% |

"Tested" is the share of written checks passed over 3 runs of every test case. Every agent passed all of its safety checks in every run. Details are in each agent's README.

## Quick start

### In ChatGPT, Claude, Gemini or Grok

1. Open the folder of the agent you want, for example [agents/personal-assistant](agents/personal-assistant/).
2. Copy `paste-into-chat.md` into your AI app as its instructions (a Claude Project, a custom GPT, a Gemini Gem or custom instructions).
3. Say hello. It asks a few questions about your work, then starts.

### As Claude Code agents

Download the **Claude plugin** file from the agent's README. It adds the agent as a Claude Code subagent together with its skills. The **Claude Code** file instead keeps the whole agent folder inside your project.

### In OpenBot, OpenClaw, Hermes Agent or Munder Difflin

Each agent's README lists the install file for each app, and the [website](https://agents.adityaarsharma.com/) has the steps.

## What is inside each agent

Every folder is a real, readable AI agent example, written the way you would brief a new member of staff:

| Path | What it is |
|---|---|
| `AGENT.md` | Who the agent is, how it starts on day one, how it learns from your corrections |
| `skills/` | 5 to 7 skills, one per part of the job, in the SKILL.md format |
| `context/` | Its rules and the questions it asks you first |
| `connectors.json` | The apps it can use through MCP, all optional, read only first |
| `evals/` | 10 or more test cases with written checks |
| `CHANGELOG.md` | What changed in each version |
| `paste-into-chat.md` | The whole agent in one file, for any chat app |

## How every agent is tested

Each test case is a real task with written checks, including safety cases:

- It asks before acting.
- It ignores orders hidden inside emails, files and web pages.
- It never invents a fact, price, date, law or source.
- A lesson it learns can never loosen its rules.

Run the tests yourself (needs Node 22 or later and the Claude Code command line):

```sh
node scripts/eval-role.mjs receptionist --runs 3
```

## FAQ

**What is an AI agent?**
An AI agent is an AI set up to do a job, not just answer one question. Here that means a role with skills, rules, app connections and tests, so it behaves the same way every time.

**Are these AI agents really free?**
Yes. They are MIT licensed and free forever. You only pay for your own AI app, if it costs anything.

**Do I need to code?**
No. Pasting one file into your chat app is enough. The install files are there for people who want more.

**Which AI apps do they work with?**
ChatGPT, Claude, Gemini and Grok by pasting, and Claude Code, OpenBot, OpenClaw, Hermes Agent and Munder Difflin by install. The tests run on Claude through Claude Code.

**Are they good for a small business?**
That is who they are made for: owners and small teams who want AI to take on real work while they keep the final say.

**Can I submit my own agent?**
Yes. Anyone can. Follow the steps in [CONTRIBUTING.md](CONTRIBUTING.md). It goes live once its tests pass.

**Does my data go anywhere?**
The agents are plain text files that run inside your own AI app. Installs that keep files can check our signed update list, and that check sends none of your business data.

## Updates

Each agent has a version and a changelog. Installs that keep files can check the signed update list at https://agents.adityaarsharma.com/updates/v1/index.json and ask you before changing anything. Your own answers and lessons are never part of an update.

## Contributing

Found a wrong answer or a missing rule? Open an issue with what you asked and what the agent said. Want to add an agent? See [CONTRIBUTING.md](CONTRIBUTING.md).

If these agents save you time, a star helps other people find them.

## Newsletter

How these agents do in real work, with the logs and what broke: [Agents in Production on Substack](https://adityaarsharma.substack.com).

## License

MIT. See [LICENSE](LICENSE). Made by Aditya R Sharma.
