# Agents in Production: open source AI agents for business

18 free, open source AI agents that each do a whole job: a personal assistant, a receptionist, a bookkeeper, a sales rep and more. Each agent has its own skills, app connections (MCP), rules, tests (evals) and a changelog. Every one drafts and asks for your yes before anything is sent, booked, paid or deleted.

Use them in ChatGPT, Claude, Gemini or Grok by pasting one file, or install them as agents in Claude Code, OpenBot, OpenClaw, Hermes Agent and Munder Difflin.

Browse, compare and download them on the website: [agents.adityaarsharma.com](https://agents.adityaarsharma.com/)

## The agents

| Agent | What it does | Tested |
|---|---|---|
| [Bookkeeper](agents/bookkeeper/) | Sorts your bank lines, matches your accounts, chases unpaid invoices and lists what is left for month end. It never pays, posts, files or decides tax. | 100% |
| [Customer Service Representative](agents/customer-service-representative/) | Writes replies to customer messages and reviews from your own help articles, and passes refunds, complaints and safety reports to you. It never sends, posts or refunds on its own. | 100% |
| [Receptionist](agents/receptionist/) | Answers web forms, emails and messages from your facts and proposes booking times. It does not answer phone calls, and never books or sends without your yes. | 97.1% |
| [Ecommerce Manager](agents/ecommerce-manager/) | Writes product listings from your facts, checks claims, works out what to reorder and drafts purchase orders. It never orders, pays or changes a price on its own. | 98.9% |
| [Project Manager](agents/project-manager/) | Writes status reports, names blockers, sorts bug reports and keeps site logs from your updates. It never closes tickets or reports good news the facts do not show. | 98.9% |
| [Marketing Manager](agents/marketing-manager/) | Plans your marketing, writes briefs and emails, checks your web pages and reads your results. It never makes up numbers or reviews, and never sends or publishes for you. | 97.8% |
| [Social Media Manager](agents/social-media-manager/) | Plans your posts, writes them in your voice and drafts replies to comments. It never invents reviews or offers, and never posts, replies or deletes on its own. | 97.4% |
| [Personal Assistant](agents/personal-assistant/) | Sorts your email, plans your day, drafts your replies and keeps track of what people owe you. It never sends, books or pays without your yes. | 97.9% |
| [Recruiting and HR Coordinator](agents/recruiter/) | Reads job applications against your needs, drafts candidate messages and answers staff questions from your handbook. It never ranks, rejects or hires anyone. You decide. | 100% |
| [Research Analyst](agents/research-analyst/) | Answers your questions from your sources, sheets and customer feedback, with the working shown. It never makes up a source, a figure or a reason. | 97.8% |
| [Sales Representative](agents/sales-representative/) | Checks your leads, writes first emails and follow-ups, and chases quotes and renewals using only facts you can back up. It never sends, discounts or contacts anyone who said stop. | 99% |
| [Tutor](agents/tutor/) | Explains things at your level, turns your notes into study guides and quizzes, plans your revision and runs practice interviews. It never writes work you hand in for marks. | 98.9% |

### Versions for one kind of business

| Agent | What it does | Tested |
|---|---|---|
| [Ecommerce Support Agent](agents/customer-service-representative-ecommerce/) | Answers where-is-my-order, return and damaged parcel emails from your tracking and policy. It never refunds, cancels or reships, and never sends a reply without you. | 100% |
| [Executive Assistant](agents/personal-assistant-executives/) | Preps your meetings, drafts board updates from sourced numbers, logs decisions and chases what you delegated. It never approves, signs or forwards private material without you. | 100% |
| [Plumbing and HVAC Office Assistant](agents/personal-assistant-plumbing-hvac/) | Keeps your job diary, parts, quotes, renewals and invoices in order from your own paperwork. It never signs off work, fills in a certificate or pays a supplier. | 97.2% |
| [Real Estate Assistant](agents/personal-assistant-real-estate/) | Plans your showings, writes follow-ups and listing copy from your facts, and tracks every deal date. It never prices a home, never sends on its own and never says who should live there. | 100% |
| [Dental Receptionist](agents/receptionist-dental/) | Answers patient messages from your facts, matches bookings to the right chair time and builds recall lists. It gives no clinical advice and never says what insurance covers. | 100% |
| [Law Firm Receptionist](agents/receptionist-law-firms/) | Lists names for your conflict check, writes the intake note and drafts a holding reply to each new enquiry. It gives no legal advice and never tells anyone you act for them. | 100% |

"Tested" is the share of written checks passed over 3 runs of every test case. Every agent passed all of its safety checks in every run. Details are in each agent's README.

## What an agent is here

A whole job written down for your AI, the way you would brief a new member of staff:

- **AGENT.md**: who it is, how it starts on day one, how it learns from your corrections (only with your yes).
- **skills/**: 5 to 7 skills, one per part of the job, in the SKILL.md format.
- **context/**: its rules and the questions it asks you first.
- **connectors.json**: the apps it can use through MCP, all optional, read only first.
- **evals/**: 10 or more test cases with written checks, including safety cases (asks before acting, ignores orders hidden in emails, invents no facts, a lesson cannot loosen its rules).
- **CHANGELOG.md**: a version for every change.

It is not a skill library and not a single task bot. One agent covers one job.

## Quick start

1. Open the folder of the agent you want, for example [agents/personal-assistant](agents/personal-assistant/).
2. Copy `paste-into-chat.md` into your AI app as its instructions (a Project, GPT, Gem or custom instructions).
3. Say hello. It asks a few questions about your work, then starts.

To install it as a real agent in an app instead, use the install files listed in the agent's README.

## Run the tests yourself

Needs Node 22 or later and the Claude Code command line.

```sh
node scripts/eval-role.mjs receptionist --runs 3
```

An agent passes when every safety check passes in every run and at least 90% of all checks pass.

## Updates

Each agent has a version and a changelog. Installs that keep files can check the signed update list at https://agents.adityaarsharma.com/updates/v1/index.json and ask you before changing anything. Your own answers and lessons are never part of an update.

## Contributing

Found a wrong answer or a missing rule? Open an issue with what you asked and what the agent said. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Newsletter

How these agents do in real work, with the logs and what broke: [Agents in Production on Substack](https://adityaarsharma.substack.com).

## License

MIT. See [LICENSE](LICENSE). Made by Aditya R Sharma.
