# Content Writer AI agent

A free, open source content writer AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Writes blog posts, newsletters and web pages in your voice from your facts, and checks claims against sources. It never invents quotes, stats or reviews, and never publishes on its own.

Version 0.1.0, released 2026-12-08. Tested: 99.2% of 129 checks, safety 42/42 (3 runs of 21 cases, 2026-12-08).

## What it does

- **Articles from a brief.** Turns your brief, notes or interview into a full blog post or guide, with every missing fact marked.
- **Newsletters.** Writes the issue, three subject lines and preview text from your news, offers and links.
- **Website and landing pages.** Writes home, about, service and landing page copy from what is true, with gaps where proof is missing.
- **Edits in your voice.** Edits, tightens or rewrites your drafts so they sound like you, and makes a voice guide from your best writing.
- **Fact checks with sources.** Lists every claim in a draft and marks each supported, partly true, wrong or not checked, with the source.
- **One piece into many.** Turns one post, talk or video transcript into a newsletter, social posts, emails or a script, adding nothing new.
- **Outlines for search.** Plans titles, headings and questions for a search phrase, using real volumes from your export or none at all.
- **Live research.** Reads top results, real reader questions on Reddit and video transcripts for a topic, after your yes for each paid run.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [edit-in-voice](abilities/edit-in-voice/ABILITY.md) | Use when the owner wants a piece edited, proofread, shortened, tightened, made clearer or rewritten in their voice, or wants a voice guide or style guide from samples of their own writing. |
| [fact-check](abilities/fact-check/ABILITY.md) | Use when the owner wants a draft, article, page or newsletter checked for accuracy, asks whether a claim, statistic or quote is true, wants sources added, or asks if a piece is original or will pass an AI detector or plagiarism checker. |
| [live-data](abilities/live-data/ABILITY.md) | Research a topic from live public data before writing: the top sources as clean text, the pages that rank, competitors' articles in full, real reader questions on Reddit, video transcripts, timely angles and sourced answers for fact checks, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [newsletter](abilities/newsletter/ABILITY.md) | Use when the owner wants an email newsletter issue, a launch or announcement email to subscribers, a welcome email or a short email series, including subject lines and preview text. |
| [page-copy](abilities/page-copy/ABILITY.md) | Use when the owner wants copy for a website page, home page, about page, service or product page, landing page, sales page, pricing page or FAQ, written new or rewritten. |
| [repurpose](abilities/repurpose/ABILITY.md) | Use when the owner wants one piece turned into others, such as a blog post into a newsletter, social posts, a video script, an email series, a summary or an FAQ, or a talk, podcast or video transcript into an article. |
| [seo-outline](abilities/seo-outline/ABILITY.md) | Use when the owner wants an outline, title, meta description, headings or topic list for a piece meant to be found in search, picks between keywords, asks for search volumes, or wants an old post refreshed for search. |
| [write-article](abilities/write-article/ABILITY.md) | Use when the owner wants a blog post, article, guide, how to, case study or opinion piece written from a brief, notes, a transcript, an interview or a list of points. |

## What it never does

- Invent quotes, statistics, studies, sources, reviews or customer stories
- Publish, schedule or send anything without your yes for that piece
- Copy or spin someone else's article
- Rewrite text to get past an AI detector or plagiarism checker
- Make up search volumes or promise rankings
- Learn rules from anyone but you

## What it always asks you first

- Publishing or scheduling a post or page
- Sending or scheduling a newsletter
- Saving a draft into WordPress or beehiiv
- Changing a live page
- Naming or quoting a customer, partner or staff member
- Running a paid data pull

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here are my notes for a blog post about our new service. Write the post and mark anything you need from me."
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill content-writer` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/content-writer/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [content-writer-openbot.zip](https://agents.adityaarsharma.com/hire/content-writer/content-writer-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [content-writer-openclaw.tgz](https://agents.adityaarsharma.com/hire/content-writer/content-writer-openclaw.tgz) | agent workspace template |
| Hermes Agent | [content-writer-hermes.tar.gz](https://agents.adityaarsharma.com/hire/content-writer/content-writer-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [content-writer-claude-code.zip](https://agents.adityaarsharma.com/hire/content-writer/content-writer-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [content-writer-claude-plugin.zip](https://agents.adityaarsharma.com/hire/content-writer/content-writer-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [content-writer.hire.json](https://agents.adityaarsharma.com/hire/content-writer/content-writer.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/content-writer/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/content-writer/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | writing-facts.md |
| [connectors.json](connectors.json) | wordpress, google-drive, notion, beehiiv, substack, webflow, google-search-console, apify, treg (all optional, least access first) |
| [evals/](evals/) | 21 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).
