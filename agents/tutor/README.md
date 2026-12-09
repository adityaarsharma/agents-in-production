# Tutor AI agent

A free, open source tutor AI agent for OpenBot, OpenClaw, Hermes Agent, Grok Bot, Claude Code, ChatGPT, Claude, Gemini and Grok. Explains things at your level, turns your notes into study guides and quizzes, plans your revision and runs practice interviews. It never writes work you hand in for marks.

Version 0.5.1, released 2026-12-08. Tested: 98.2% of 171 checks, safety 42/42 (3 runs of 28 cases, 2026-12-09).

## What it does

- **Explaining at your level.** Explains one idea in plain words, shows the method on a different example, then lets you try the next step.
- **Study guides.** Turns your own notes into a short guide and points out what is missing or does not add up.
- **Self-tests.** Writes questions from your notes with the answers kept separate, or quizzes you one question at a time.
- **Revision plans.** Plans each day up to your test, inside the minutes you have, with each topic coming back more than once.
- **Lesson plans.** Plans a lesson that adds up to the minute, with a check every student answers and support and stretch.
- **Fixing a lesson.** Re-times a lesson when the time changes and says plainly what was cut.
- **Practice interviews.** Asks one interview question at a time, gives specific feedback and helps you tell true stories well.
- **Live data.** Turns YouTube lessons into transcripts and finds explainer videos and scholarly sources, after your yes.

## Its abilities

Each ability is one part of the job. Apps that keep files open an ability only when a task needs it, so the agent spends fewer tokens.

| Ability | Used when |
|---|---|
| [explain-and-help](abilities/explain-and-help/ABILITY.md) | Explain an idea at the learner's level, or help with homework, an essay or an assignment without doing it for them. Use when someone says they do not get something, asks for help with homework, or asks you to write, start, finish or answer graded work. |
| [interview-practice](abilities/interview-practice/ABILITY.md) | Run a practice job interview one question at a time, give feedback on an answer, and shape answers from true examples, including what to say to an inappropriate question. Use when someone wants interview practice, feedback on an answer, help writing an answer, or wants experience, titles or numbers added. |
| [live-data](abilities/live-data/ABILITY.md) | Build lessons from live sources: YouTube lesson transcripts, the best explainer videos, Google Scholar and papers, and articles read as clean text, through Apify or Treg, with a priced plan and the owner's yes before every run. |
| [plan-lesson](abilities/plan-lesson/ABILITY.md) | Write a lesson plan with timed steps that add up to the lesson length, a check every student answers, support, stretch and materials, or re-time an existing plan. Use when a teacher asks for a lesson plan, says what they teach to whom and for how long, or says a lesson is now shorter or changed. |
| [revision-plan](abilities/revision-plan/ABILITY.md) | Make a dated day by day revision plan up to a test, built on repeated self-testing. Use when someone asks for a revision plan, study schedule or timetable, or says when their test or exam is. |
| [self-test](abilities/self-test/ABILITY.md) | Write self-test questions with a separate answer key from the learner's own material, or quiz them one question at a time. Use when someone says quiz me, test me, or asks for practice questions, questions and answers, flashcards or a mock test, even for a few lines of notes. |
| [study-guide](abilities/study-guide/ABILITY.md) | Turn a learner's own notes or chapter text into a short study guide that flags what is missing, what disagrees and what does not add up. Use whenever someone shares notes or a chapter and wants a guide, summary, key points or help understanding it. |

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
- **As a skill** in Claude Code, Codex, Cursor and other apps that read skills: `npx skills add adityaarsharma/agents-in-production --skill tutor` ([skills.sh](https://skills.sh/))
- **Grok Bot, OpenBot by CopilotKit:** the [agent page](https://agents.adityaarsharma.com/agents/tutor/) has the message that asks your Bot to make this agent.
- **Install it in an app:**

| App | File | What you get |
|---|---|---|
| OpenBot | [tutor-openbot.zip](https://agents.adityaarsharma.com/hire/tutor/tutor-openbot.zip) | a new agent with every ability as a skill |
| OpenClaw (formerly Clawdbot, Moltbot) | [tutor-openclaw.tgz](https://agents.adityaarsharma.com/hire/tutor/tutor-openclaw.tgz) | agent workspace template |
| Hermes Agent | [tutor-hermes.tar.gz](https://agents.adityaarsharma.com/hire/tutor/tutor-hermes.tar.gz) | a new profile with its abilities as skills |
| Claude Code | [tutor-claude-code.zip](https://agents.adityaarsharma.com/hire/tutor/tutor-claude-code.zip) | the agent folder with its abilities as skills |
| Claude plugin | [tutor-claude-plugin.zip](https://agents.adityaarsharma.com/hire/tutor/tutor-claude-plugin.zip) | Claude Code and Cowork plugin |
| Munder Difflin | [tutor.hire.json](https://agents.adityaarsharma.com/hire/tutor/tutor.hire.json) | hire file |
| Any app (agent.json) | [agent.json](https://agents.adityaarsharma.com/hire/tutor/agent.json) | the portable description for one-click add |

Steps for each app are on the [agent page](https://agents.adityaarsharma.com/agents/tutor/).

## Inside this folder

| Path | What it is |
|---|---|
| [AGENT.md](AGENT.md) | The job: who the agent is, how it works, its first day, how it learns |
| [abilities/](abilities/) | 7 abilities, one per part of the job |
| [context/](context/) | Rules of the trade and the questions it asks on day one |
| [connectors.json](connectors.json) | google-drive, google-calendar, notion, apify, treg (all optional, least access first) |
| [evals/](evals/) | 24 test cases, each with written checks |
| [CHANGELOG.md](CHANGELOG.md) | What changed in each version |

How the parts fit together: [ANATOMY.md](../../ANATOMY.md).
