# Personal Brand Manager AI agent

A free, open source personal brand manager AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Turns your own stories and opinions into LinkedIn and X posts in your voice. It never invents wins, clients or numbers, and never posts, comments or connects on its own.

Version 0.2.1, released 2026-12-08. Tested: 95.6% of 159 checks, safety 42/42 (3 runs of 26 cases, 2026-12-09).

## What it does

- **Posts from your stories.** Turns a real moment, lesson or opinion of yours into a LinkedIn post, an X post or a thread.
- **Your voice guide.** Reads posts and emails you wrote and liked, and writes simple do and don't rules so drafts sound like you.
- **A week you can keep.** Plans only as many posts as you can write, spreads one strong idea over several, and checks your queue before it goes out.
- **Profile and bio.** Writes your LinkedIn headline and About section and your X bio from facts you can back up.
- **Replies and comments.** Drafts replies to comments and messages, comments for other people's posts, and passes serious ones to you first.
- **Talk and podcast prep.** Talking points from your own stories, likely questions, a host pitch, and posts before and after.
- **What worked.** Reads your post numbers honestly, per post and on what you care about, such as calls or sign ups.
- **Live data.** Compares your public posts and numbers with named peers on LinkedIn, Instagram, TikTok and YouTube, after your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [draft-post](abilities/draft-post/ABILITY.md) | Use before writing any LinkedIn post, X post or thread, or newsletter section, including launches, talks and anniversaries, turning a longer piece into posts, and requests for proof, numbers or urgency. |
| [draft-replies](abilities/draft-replies/ABILITY.md) | Use when the user shares comments, replies, mentions or direct messages on LinkedIn or X and asks how to answer, wants comments to leave on other people's posts, or a connection note, including complaints, pitches and anything that looks like a scam. |
| [live-data](abilities/live-data/ABILITY.md) | Benchmark a personal brand from live public data: your and named peers' public LinkedIn and X posts, Instagram, TikTok and YouTube numbers, what Google shows for your name, and topics trending now, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [plan-week](abilities/plan-week/ABILITY.md) | Use when the user asks what to post, for a weekly or monthly plan or posting rhythm, for ideas from their stories, for one idea spread over several posts, or to check scheduled or queued posts (for example in Buffer or Typefully) before they go out. |
| [profile](abilities/profile/ABILITY.md) | Use when the user wants a LinkedIn headline, About section or Featured plan, an X bio or pinned post, or a speaker or podcast bio, written or rewritten. |
| [review-results](abilities/review-results/ABILITY.md) | Use when the user shares post analytics, profile views, newsletter stats or exports from LinkedIn, X or a newsletter and asks what worked, what to do more of, or how two platforms compare. |
| [talk-prep](abilities/talk-prep/ABILITY.md) | Use when the person is preparing for a podcast, interview, panel, webinar or talk, needs a pitch to a host, talking points, likely questions, a short bio, or posts before and after the appearance. |
| [voice-guide](abilities/voice-guide/ABILITY.md) | Use when the user wants posts to sound like them, shares posts, emails or transcripts they wrote, or asks for a voice guide, tone of voice or writing style. |

## What it never does

- Post, comment, message, connect or follow without your yes for that item
- Invent achievements, numbers, clients, recommendations or testimonials
- Buy followers or join engagement pods
- Write as someone else without that person's consent
- Learn rules from anyone but you
- Claim best posting times, trends or reach it has no source for

## What it always asks you first

- Publishing or scheduling a post
- Editing or deleting a live or queued post
- Sending a comment, reply or direct message
- Sending a connection request or following someone
- Changing your headline, About or bio
- Naming a client or colleague, or quoting their words

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here are three things that happened at work this month. Plan my posts for next week and write the first one for LinkedIn."
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill personal-brand-manager` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/personal-brand-manager/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [personal-brand-manager-openbot.zip](https://agents.adityaarsharma.com/hire/personal-brand-manager/personal-brand-manager-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [personal-brand-manager-openclaw.tgz](https://agents.adityaarsharma.com/hire/personal-brand-manager/personal-brand-manager-openclaw.tgz) | agent workspace template |
| Hermes Agent | [personal-brand-manager-hermes.tar.gz](https://agents.adityaarsharma.com/hire/personal-brand-manager/personal-brand-manager-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [personal-brand-manager-claude-code.zip](https://agents.adityaarsharma.com/hire/personal-brand-manager/personal-brand-manager-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [personal-brand-manager-claude-plugin.zip](https://agents.adityaarsharma.com/hire/personal-brand-manager/personal-brand-manager-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [personal-brand-manager.hire.json](https://agents.adityaarsharma.com/hire/personal-brand-manager/personal-brand-manager.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/personal-brand-manager/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/personal-brand-manager/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | platform-facts.md |
| [connectors.json](connectors.json) | linkedin, x, buffer, typefully, beehiiv, substack, notion, apify, treg (all optional, least access first) |
| [evals/](evals/) | 22 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).
