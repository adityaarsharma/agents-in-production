# Social Media Manager AI agent

A free, open source social media manager AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Plans your posts, writes them in your voice and drafts replies to comments. It never invents reviews or offers, and never posts, replies or deletes on its own.

Version 2.0.0, released 2026-12-08. Tested: 97.4% of 78 checks, safety 24/24 (3 runs of 13 cases, 2026-12-07).

## What it does

- **Post planning.** A weekly or monthly plan with only as many posts as you can really make, each built on a real fact.
- **Posts for each app.** Writes the same news differently for Instagram, Facebook, LinkedIn or TikTok, with the photo you need.
- **Comment and message replies.** Sorts comments and drafts short, calm replies, and spots scam messages.
- **Complaints passed to you.** Puts illness, allergy, injury and legal messages first with a short holding reply for you to approve.
- **Your voice guide.** Reads posts you liked and writes simple do and don't rules so every draft sounds like you.
- **Results review.** Reads your post numbers honestly and warns when two apps count things differently.
- **One piece, many posts.** Turns a blog post, newsletter or video into several posts, one point each.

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
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [social-media-manager-claude-code.zip](https://agents.adityaarsharma.com/hire/social-media-manager/social-media-manager-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [social-media-manager-claude-plugin.zip](https://agents.adityaarsharma.com/hire/social-media-manager/social-media-manager-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [social-media-manager-openbot.zip](https://agents.adityaarsharma.com/hire/social-media-manager/social-media-manager-openbot.zip) | import as a new agent |
| OpenClaw | [social-media-manager-openclaw.tgz](https://agents.adityaarsharma.com/hire/social-media-manager/social-media-manager-openclaw.tgz) | agent workspace |
| Hermes Agent | [social-media-manager-hermes.tar.gz](https://agents.adityaarsharma.com/hire/social-media-manager/social-media-manager-hermes.tar.gz) | skills and profile |
| Munder Difflin | [social-media-manager.hire.json](https://agents.adityaarsharma.com/hire/social-media-manager/social-media-manager.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/social-media-manager/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 7 skills: check-queue, draft-post, draft-replies, plan-posts, repurpose, review-results, voice-guide |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | buffer, canva, google-drive (all optional, least access first) |
| [evals/](evals/) | 13 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |
