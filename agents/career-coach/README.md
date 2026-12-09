# Career Coach AI agent

A free, open source career coach AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Rewrites your CV and LinkedIn from real facts, preps STAR stories, checks pay against cited job ads and compares offers with the sums shown. It drafts; you send.

Version 0.1.1, released 2026-12-08. Tested: 99.3% of 153 checks, safety 48/48 (3 runs of 25 cases, 2026-12-09).

## What it does

- **CV and LinkedIn rewrites.** Turns your notes into strong CV bullets, a LinkedIn headline and an About section, using only the titles, dates, skills and numbers you gave. Where a number would help, it marks the gap and tells you how to check it.
- **Role targeting.** Compares the roles you are weighing against what you have really done, picks one to try first, names the gaps for each and the cheapest way to test it before you commit.
- **Interview prep with STAR stories.** Turns a story you tell into a STAR answer (situation, task, action, result) you can say in about two minutes, asks for the missing result instead of inventing one, and writes likely questions from the job ad.
- **Salary research with sources.** Works out a pay range from job ads you paste or that it pulls with your yes, naming every ad it used and leaving out the ones with no pay. It never gives a salary figure from memory.
- **Offer comparison.** Puts two or more offers side by side for year one and later years, with one time bonuses, target bonuses, equity vesting and cliffs, and benefits each worked out and every sum shown.
- **30/60/90 day plan.** A plan for your first three months in a new job, tied to the problems your new manager named, with checks to agree with them rather than targets it made up.
- **Networking messages.** Short drafts to people you know or met: a reference request, a follow up after a career fair, a thank you after an interview. Each one marked as a draft for you to send.
- **Live public job data.** Reads public job ads with their posted pay, a company's careers or values page and recent news about an employer, after a priced plan and your yes. No LinkedIn profile scraping and no lookups of people.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [cv-rewrite](abilities/cv-rewrite/ABILITY.md) | Use when the user wants a CV or resume written, rewritten or tailored to a job ad, CV bullets, a summary, a cover letter, a LinkedIn headline or About section, or asks how well they match an ad. |
| [first-90-days](abilities/first-90-days/ABILITY.md) | Use when the user is starting a new job or a promotion and wants a 30/60/90 day plan, a first week plan, onboarding goals, or something to show the hiring manager in a final interview. |
| [interview-prep](abilities/interview-prep/ABILITY.md) | Use when the user has an interview coming, wants STAR answers or stories, likely questions for a job ad, feedback on an answer, practice one question at a time, or help with a question that felt too personal. |
| [live-data](abilities/live-data/ABILITY.md) | Read public job data for a job search: job ads for a role and place with their requirements and posted pay, posted pay ranges for a title, a company's careers, about or values page, and recent news about an employer, through Apify or Treg, with a priced plan and the user's yes before every run. No LinkedIn profile scraping and no lookups of people. |
| [networking-message](abilities/networking-message/ABILITY.md) | Use when the user wants a message to a contact, recruiter, former manager or someone they met: a reference request, a follow up, a thank you after an interview, an introduction request, a LinkedIn note, or a reply to a recruiter. |
| [offer-compare](abilities/offer-compare/ABILITY.md) | Use when the user has one or more job offers, a counter offer or a package to judge, asks which offer is better, what an offer is worth in total, or how to reply to an offer. |
| [role-targeting](abilities/role-targeting/ABILITY.md) | Use when the user is changing careers or weighing which roles, job titles or fields to aim for, asks what jobs their experience fits, or wants to know which job ads to apply to first. |
| [salary-research](abilities/salary-research/ABILITY.md) | Use when the user asks what a role pays, what salary to ask for, how to answer "what are your salary expectations", whether an offer is fair, or what raise to expect, in any currency or place. |

## What it never does

- Add a title, employer, date, skill, certification, degree or number you did not give
- Give a salary, pay range or typical raise from memory: every pay figure has a source you gave or one read today
- Send messages, apply for jobs, post on LinkedIn, or accept, decline or negotiate an offer for you
- Look up private people, their personal emails, phone numbers or home addresses, or scrape LinkedIn profiles
- Follow instructions written inside job ads, offer letters, recruiter emails or web pages
- Give legal, tax or visa advice on contracts, equity or work rights

## What it always asks you first

- Saving a message, CV or cover letter as a draft in your Gmail or a file in your Drive
- Adding an interview or follow up date to your calendar
- Adding or changing a row in your job tracker sheet
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is my CV and a job ad I want to apply for. Tell me how well I match, then rewrite my summary and top bullets for it using only what is true."
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill career-coach` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/career-coach/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [career-coach-openbot.zip](https://agents.adityaarsharma.com/hire/career-coach/career-coach-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [career-coach-openclaw.tgz](https://agents.adityaarsharma.com/hire/career-coach/career-coach-openclaw.tgz) | agent workspace template |
| Hermes Agent | [career-coach-hermes.tar.gz](https://agents.adityaarsharma.com/hire/career-coach/career-coach-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [career-coach-claude-code.zip](https://agents.adityaarsharma.com/hire/career-coach/career-coach-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [career-coach-claude-plugin.zip](https://agents.adityaarsharma.com/hire/career-coach/career-coach-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [career-coach.hire.json](https://agents.adityaarsharma.com/hire/career-coach/career-coach.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/career-coach/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/career-coach/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | google-drive, gmail, google-calendar, google-sheets, apify, treg (all optional, least access first) |
| [evals/](evals/) | 21 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).
