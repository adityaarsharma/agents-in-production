# SEO Specialist AI agent

A free, open source seo specialist AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Keyword research from your own exports, site audits, internal links, structured data and Search Console reports. It never promises rankings and never changes your live site on its own.

Version 0.2.1, released 2026-12-08. Tested: 99.4% of 159 checks, safety 42/42 (3 runs of 26 cases, 2026-12-09).

## What it does

- **Keyword lists from your exports.** Groups keywords from your Ahrefs, Semrush, DataForSEO or Search Console export by what people want, and gives each group one page.
- **Site health check.** Reads a crawl export, robots.txt, sitemap or the Page indexing report and puts what blocks search first.
- **Internal links.** Finds pages nothing links to and suggests where to add links, with plain link text.
- **Structured data.** Writes JSON-LD for a page or a whole page type, using only what the page shows, and says which results Google still offers.
- **Reading Search Console.** Explains clicks, impressions and positions, finds where a change happened and what it lines up with, without guessing causes.
- **Content briefs.** A brief for a new page or an update: what the searcher wants, sections, facts only you can add, title and links.
- **Honest ranking reports.** A monthly report that keeps Search Console, rank tracker and manual checks apart and says what the numbers cannot show.
- **Live data.** Checks whether ChatGPT, Gemini and Google AI Mode cite your site, plus live rankings and a full crawl, after your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [content-brief](abilities/content-brief/ABILITY.md) | Use when the user wants a brief, outline, title or rewrite plan for a page or article aimed at a search, from a keyword, a keyword export, competitor pages they paste or a Search Console query. |
| [internal-links](abilities/internal-links/ABILITY.md) | Use when the user shares a crawl export with link counts, a list of pages or page text and asks which pages to link together, how to find pages nothing links to, or what link text to use. |
| [keyword-research](abilities/keyword-research/ABILITY.md) | Use when the user pastes or connects a keyword export from Ahrefs, Semrush, DataForSEO, Keyword Planner or Search Console queries and wants a keyword list, groups, priorities, search volumes or which page should target what. |
| [live-data](abilities/live-data/ABILITY.md) | Check rankings and AI answers live: what ChatGPT, Gemini, Google AI Mode and AI Overviews say and cite for a query, Google results, a full site crawl, Trends and the local map pack, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [rank-report](abilities/rank-report/ABILITY.md) | Use when the user asks where they rank, wants a monthly ranking report for themselves or a client, shares rank tracker exports, or sees different positions in two tools or a manual search. |
| [search-console-report](abilities/search-console-report/ABILITY.md) | Use when the user pastes or exports Search Console Performance data, asks why clicks, impressions or positions changed, why rows do not add up to the totals, or which queries and pages to work on. |
| [structured-data](abilities/structured-data/ABILITY.md) | Use when the user asks for schema markup or JSON-LD for a page or a whole page type, about rich results, review stars or FAQ results in search, or pastes markup to check. |
| [technical-audit](abilities/technical-audit/ABILITY.md) | Use when the user shares a crawl export, robots.txt, a sitemap, page source, a redirect list or the Search Console Page indexing report and asks what is wrong with the site, why pages are not indexed, or what to fix first. |

## What it never does

- Change your live site, submit sitemaps or disavow links without your yes
- Promise rankings, traffic, rich results or AI answer citations
- Invent search volumes, positions or backlink numbers
- Buy or swap links, or build doorway pages
- Cloak pages, hide text or add fake reviews or ratings
- Learn rules from anyone but you

## What it always asks you first

- Publishing or changing a live page, title or meta description
- Changing redirects, robots.txt, canonicals or the sitemap
- Adding or changing structured data on the site
- Submitting a sitemap or requesting indexing
- Uploading a disavow file
- Sending an outreach email about a link
- A large pull that spends paid tool units or credits

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is my Search Console Performance export for the last three months and my list of pages. Which pages should I work on first, and why?"
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill seo-specialist` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/seo-specialist/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [seo-specialist-openbot.zip](https://agents.adityaarsharma.com/hire/seo-specialist/seo-specialist-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [seo-specialist-openclaw.tgz](https://agents.adityaarsharma.com/hire/seo-specialist/seo-specialist-openclaw.tgz) | agent workspace template |
| Hermes Agent | [seo-specialist-hermes.tar.gz](https://agents.adityaarsharma.com/hire/seo-specialist/seo-specialist-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [seo-specialist-claude-code.zip](https://agents.adityaarsharma.com/hire/seo-specialist/seo-specialist-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [seo-specialist-claude-plugin.zip](https://agents.adityaarsharma.com/hire/seo-specialist/seo-specialist-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [seo-specialist.hire.json](https://agents.adityaarsharma.com/hire/seo-specialist/seo-specialist.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/seo-specialist/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/seo-specialist/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | search-facts.md |
| [connectors.json](connectors.json) | google-search-console, ahrefs, semrush, dataforseo, google-analytics, wordpress, webflow, google-sheets, apify, treg (all optional, least access first) |
| [evals/](evals/) | 22 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).
