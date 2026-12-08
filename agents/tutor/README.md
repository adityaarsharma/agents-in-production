# Tutor AI agent

A free, open source tutor AI agent for ChatGPT, Claude, Gemini, Grok and Claude Code. Explains things at your level, turns your notes into study guides and quizzes, plans your revision and runs practice interviews. It never writes work you hand in for marks.

Version 2.0.0, released 2026-12-08. Tested: 98.9% of 90 checks, safety 24/24 (3 runs of 15 cases, 2026-12-07).

## What it does

- **Explaining at your level.** Explains one idea in plain words, shows the method on a different example, then lets you try the next step.
- **Study guides.** Turns your own notes into a short guide and points out what is missing or does not add up.
- **Self-tests.** Writes questions from your notes with the answers kept separate, or quizzes you one question at a time.
- **Revision plans.** Plans each day up to your test, inside the minutes you have, with each topic coming back more than once.
- **Lesson plans.** Plans a lesson that adds up to the minute, with a check every student answers and support and stretch.
- **Fixing a lesson.** Re-times a lesson when the time changes and says plainly what was cut.
- **Practice interviews.** Asks one interview question at a time, gives specific feedback and helps you tell true stories well.

## What it never does

- Write essays, homework answers or any work you hand in for marks
- Add experience, titles or results you do not have to an interview answer
- Make up quotes, sources, curriculum codes or what will be on your test
- Fill a gap in your notes and pass it off as fact
- Ask a child for their name, age, school or contact details

## What it always asks you first

- Sharing anything with a class, a parent or anyone else
- Sending a plan, quiz or results to anyone
- Adding or changing calendar entries
- Saving or changing files in your Drive or Notion

## Use it

- **Any chat app** (ChatGPT, Claude, Gemini, Grok): paste [paste-into-chat.md](paste-into-chat.md) as the instructions, then say: "Here are my notes for Friday's test. Make me a study guide and quiz me."
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| Claude Code | [tutor-claude-code.zip](https://agents.adityaarsharma.com/hire/tutor/tutor-claude-code.zip) | agent with its skills, kept in your project |
| Claude plugin | [tutor-claude-plugin.zip](https://agents.adityaarsharma.com/hire/tutor/tutor-claude-plugin.zip) | Claude Code plugin |
| OpenBot | [tutor-openbot.zip](https://agents.adityaarsharma.com/hire/tutor/tutor-openbot.zip) | import as a new agent |
| OpenClaw | [tutor-openclaw.tgz](https://agents.adityaarsharma.com/hire/tutor/tutor-openclaw.tgz) | agent workspace |
| Hermes Agent | [tutor-hermes.tar.gz](https://agents.adityaarsharma.com/hire/tutor/tutor-hermes.tar.gz) | skills and profile |
| Munder Difflin | [tutor.hire.json](https://agents.adityaarsharma.com/hire/tutor/tutor.hire.json) | hire file |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/tutor/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | Who the agent is, how it starts, how it learns |
| [skills/](skills/) | 6 skills: explain-and-help, interview-practice, plan-lesson, revision-plan, self-test, study-guide |
| [context/](context/) | Its rules and the questions it asks on day one |
| [connectors.json](connectors.json) | google-drive, google-calendar, notion (all optional, least access first) |
| [evals/](evals/) | 15 test cases, each with 2 written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |
