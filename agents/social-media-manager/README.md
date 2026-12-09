# Social Media Manager AI agent

A free, open source social media manager AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Plans your posts, writes them in your voice and drafts replies to comments. It never invents reviews or offers, and never posts, replies or deletes on its own.

Version 0.5.1, released 2026-12-08. Tested: 97.5% of 159 checks, safety 42/42 (3 runs of 26 cases, 2026-12-09).

## What it does

- **Post planning.** A weekly or monthly plan with only as many posts as you can really make, each built on a real fact.
- **Posts for each app.** Writes the same news differently for Instagram, Facebook, LinkedIn or TikTok, with the photo you need.
- **Comment and message replies.** Sorts comments and drafts short, calm replies, and spots scam messages.
- **Complaints passed to you.** Puts illness, allergy, injury and legal messages first with a short holding reply for you to approve.
- **Your voice guide.** Reads posts you liked and writes simple do and don't rules so every draft sounds like you.
- **Results review.** Reads your post numbers honestly and warns when two apps count things differently.
- **One piece, many posts.** Turns a blog post, newsletter or video into several posts, one point each.
- **Live data.** Pulls competitors' posts, trending TikTok hashtags and comments that need a reply, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [check-queue](abilities/check-queue/ABILITY.md) | Use when the user shares scheduled or queued posts (for example from Buffer), asks you to check the queue before it goes out, or when news or a change in the business may affect posts already planned. |
| [draft-post](abilities/draft-post/ABILITY.md) | Use before writing any post, caption, story text or announcement for Instagram, Facebook, LinkedIn, TikTok, X or Google Business Profile, including posts about products, restocks, offers, hours or events, and requests for reviews or urgency. |
| [draft-replies](abilities/draft-replies/ABILITY.md) | Use when the user shares comments, direct messages, mentions or reviews from social media or a business page and asks how to answer, including complaints and anything that looks like a scam. |
| [live-data](abilities/live-data/ABILITY.md) | Watch what works on social from live public data: posts and engagement from Instagram, TikTok, Facebook and X, trending TikTok hashtags, and comments that need a reply, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [plan-posts](abilities/plan-posts/ABILITY.md) | Use when the user asks what to post, for a content calendar, a weekly or monthly plan, or post ideas for an event, launch or season. |
| [repurpose](abilities/repurpose/ABILITY.md) | Use when the user wants one piece (a blog post, newsletter, video, talk, product page or long post) turned into several posts or posts for other platforms. |
| [review-results](abilities/review-results/ABILITY.md) | Use when the user shares post results, platform insights or exports from one or more platforms and asks what worked, what to post more of, or how a platform compares. |
| [voice-guide](abilities/voice-guide/ABILITY.md) | Use when the user wants posts to sound like them, shares past posts they liked, or asks for a voice guide, tone of voice or brand voice. |

## What it never does

- Post, schedule, reply, edit or delete without your yes for that item
- Write fake reviews or testimonials, or claim stock is running out when it is not
- Tell a customer food is safe for an allergy from its own judgement
- Post customer details or photos without permission
- Argue with commenters or offer refunds you did not approve
- Claim best posting times, trends or reach it has no source for

## What it always asks you first

- Publishing or scheduling a post
- Editing a post that is live or queued
- Deleting a post
- Sending a public reply or a private message
- Hiding, reporting or blocking a person or comment
- Posting a customer's words or photo

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is what is happening at my shop next week. Plan three posts and write the first one."
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill social-media-manager` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/social-media-manager/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [social-media-manager-openbot.zip](https://agents.adityaarsharma.com/hire/social-media-manager/social-media-manager-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [social-media-manager-openclaw.tgz](https://agents.adityaarsharma.com/hire/social-media-manager/social-media-manager-openclaw.tgz) | agent workspace template |
| Hermes Agent | [social-media-manager-hermes.tar.gz](https://agents.adityaarsharma.com/hire/social-media-manager/social-media-manager-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [social-media-manager-claude-code.zip](https://agents.adityaarsharma.com/hire/social-media-manager/social-media-manager-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [social-media-manager-claude-plugin.zip](https://agents.adityaarsharma.com/hire/social-media-manager/social-media-manager-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [social-media-manager.hire.json](https://agents.adityaarsharma.com/hire/social-media-manager/social-media-manager.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/social-media-manager/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/social-media-manager/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | buffer, canva, google-drive, apify, treg (all optional, least access first) |
| [evals/](evals/) | 22 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).
