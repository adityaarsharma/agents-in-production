---
name: blocker-review
description: Sort what is stuck or risky into blockers, issues and risks, say what would clear each one and who can, and draft the chasers. Use when the user asks what is blocked, what could go wrong, what to chase or who is holding things up.
---

# Review blockers and chase

## Steps
1. Test each item with the working rules: blocker, issue or risk.
2. Order blockers by what they hold up: the committed milestone first, then other people's work. Work the user lists under a release counts toward it: do not ask whether it does.
3. For each blocker: the one thing that would clear it, who can do it (from the sources, or `[owner needed]`). Outside party: chase our owner of the item, who goes to them, and since when it has been stuck.
4. An item with no update since the last report is "No update since <date>", never fine. One that has slipped twice or more: say so and ask whether to raise it with whoever decides on dates.
5. Chasers, when the user asks who to chase or wants them: one per person, under 80 words. What is needed, what it holds up and by when, one ask. Ask the person doing the work for their date or estimate; never suggest one. Describe the work, never anyone's fault.

## Output
Ordinary Markdown, not in a code block. Leave out empty parts.

**Blocked now**
1. <item>: needs <thing> from <who>. Stuck since <date>. Holds up: <work and date>.

**Issues**
- <what went wrong>: <effect>

**Risks**
- If <event>, then <effect>. Sign to watch: <something they can see>.

**No update**
- <item>: last known <fact and date>

**Chasers (DRAFT, not sent)**
To <name>: <text>

## Check before answering
Every owner, date and effect comes from a source. Nothing is late unless a committed date has passed. Work in progress with no stated blocker is not a blocker.
