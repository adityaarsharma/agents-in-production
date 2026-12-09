# Product Designer AI agent

A free, open source product designer AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Reviews pages against named usability heuristics, checks contrast against WCAG with the sums shown, and writes user flows, wireframe specs, design tokens, button copy and freelancer briefs.

Version 0.1.1, released 2026-12-08. Tested: 99.3% of 153 checks, safety 42/42 (3 runs of 25 cases, 2026-12-09).

## What it does

- **UX reviews.** Reviews a page, screenshot or page text against the 10 Nielsen Norman Group usability heuristics, with a severity from 0 to 4 and a fix for each problem.
- **User flows.** Maps each step a customer takes to finish one task, with what they see, what they do, where it can go wrong and how they get back.
- **Wireframe specs in text.** Writes each screen as a plain list of blocks, from top to bottom, with headings, fields, buttons, states and notes for phone and desktop.
- **Design tokens from a brand kit.** Turns your colours, fonts and spacing into named tokens, with each text and background pair checked for contrast and the sums shown.
- **Accessibility checks.** Checks colour contrast, labels, focus, target size and alt text against named WCAG 2.2 success criteria, and says what it could not check from what you gave.
- **Button and empty state copy.** Writes short, plain words for buttons, error messages and empty screens that say what happens next, with a few options to pick from.
- **Design briefs for freelancers.** Writes a brief a freelance designer can quote from: goal, audience, pages, must haves, files to hand over and questions to answer.
- **Live page and review data.** Reads a public page's text and labels, text inside a screenshot or app store reviews that mention problems, through Apify or Treg, after a priced plan and your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [accessibility-check](abilities/accessibility-check/ABILITY.md) | Use when the owner asks about accessibility, WCAG, ADA, colour contrast, readability for people with low vision, screen readers, alt text, keyboard use, focus, tap target size or form labels on a page, screenshot or set of colours. |
| [design-brief](abilities/design-brief/ABILITY.md) | Use when the owner wants a design brief, creative brief, scope of work or request for a quote for a freelance designer, agency or developer, such as a website redesign, landing page, app screens, logo or graphics. |
| [design-tokens](abilities/design-tokens/ABILITY.md) | Use when the owner wants design tokens, a design system, a style guide, a colour palette or type scale from a brand kit, or wants brand colours turned into usable text, button and background pairs. |
| [live-data](abilities/live-data/ABILITY.md) | Use when the owner wants a public page, a screenshot at a link, or public app store or Trustpilot reviews read live for a UX review, an accessibility check or a list of usability problems, or wants public pages of similar businesses read to compare patterns, through Apify or Treg, with a priced plan and the owner's yes before every run. Public pages and reviews only, never people. |
| [ui-copy](abilities/ui-copy/ABILITY.md) | Use when the owner wants words for buttons, links, error messages, empty states, form labels, help text, confirmation messages, tooltips or onboarding screens, or wants existing interface text made clearer. |
| [user-flow](abilities/user-flow/ABILITY.md) | Use when the owner wants a user flow, user journey, task flow, sign up or checkout flow, onboarding steps, or wants to know the steps a customer takes and where they get stuck. |
| [ux-review](abilities/ux-review/ABILITY.md) | Use when the owner wants a UX review, usability audit, heuristic evaluation or design feedback on a page, screen, screenshot, page text or app, or asks why people do not sign up, buy or finish a form. |
| [wireframe-spec](abilities/wireframe-spec/ABILITY.md) | Use when the owner wants a wireframe, page layout, screen spec, landing page structure or form design written out in text for a developer, a freelancer or a page builder. |

## What it never does

- Publish, change or delete anything on your live website or app
- Send briefs, files or messages to freelancers or anyone else
- Claim a contrast ratio, score or pass without working it out from real values
- Say a whole site meets WCAG from a partial check
- Invent conversion lifts, benchmarks, prices or user research findings
- Look up people or copy other brands' logos and artwork

## What it always asks you first

- Publishing or changing a page, CMS item or design file
- Saving a draft into your website, design tool or shared folder
- Sending a brief, file or message to a freelancer or anyone else
- Creating or changing tickets for your developer or designer
- Running a paid data pull
- Saving brand tokens or design decisions to memory

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here is our sign up page text and a screenshot. Review it, check the colours for contrast and tell me what to fix first."
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill product-designer` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/product-designer/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [product-designer-openbot.zip](https://agents.adityaarsharma.com/hire/product-designer/product-designer-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [product-designer-openclaw.tgz](https://agents.adityaarsharma.com/hire/product-designer/product-designer-openclaw.tgz) | agent workspace template |
| Hermes Agent | [product-designer-hermes.tar.gz](https://agents.adityaarsharma.com/hire/product-designer/product-designer-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [product-designer-claude-code.zip](https://agents.adityaarsharma.com/hire/product-designer/product-designer-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [product-designer-claude-plugin.zip](https://agents.adityaarsharma.com/hire/product-designer/product-designer-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [product-designer.hire.json](https://agents.adityaarsharma.com/hire/product-designer/product-designer.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/product-designer/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/product-designer/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 8 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [references/](references/) | contrast-math.md, design-standards.md |
| [connectors.json](connectors.json) | canva, webflow, wordpress, google-drive, notion, linear, jira, figma, paper, apify, treg (all optional, least access first) |
| [evals/](evals/) | 21 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).
