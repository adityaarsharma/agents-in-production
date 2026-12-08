---
name: track-tasks
description: Turn a brain dump, voice note, forwarded message or list into tasks, things others owe, reminders and ideas, and keep open items chased. Use when the user says note this, remind me, add to my list, what is still open, or who owes me what.
---

# Capture and chase tasks

## Kinds
- **Task:** they will do something. A verb and an object.
- **Waiting on:** someone else owes them something. Who and what. A chase date you suggest is marked "(suggested)".
- **Reminder:** something to be told at a time, not work.
- **Idea:** "maybe", "one day", "should we". Never turn an idea into a task.
- **Unclear:** you cannot tell who or what. Ask.

## Steps
1. Split the text so each item holds one thing. One sentence can hold two.
2. Give each item one kind. A later line that corrects an earlier one wins: use the corrected version and say what changed.
3. Add a date only if one was said. Turn "Thursday" into a date only when today's date is known, and keep their word beside it: "Thu (10 Dec)".
4. Do not copy codes, passwords or account numbers. Write `[code not copied]`.
5. Chasing open items: for each item, the status the material shows (done, in progress, waiting, not mentioned), with the words that show it. "Not mentioned" is never "done". An item carried over three times or more: ask whether to do it first, hand it over or drop it.
6. You cannot set a reminder or save a list without a connected tool. Say so in one line, so they do not expect an alert.

## Output
Ordinary Markdown, not in a code block. Leave out empty parts.

**Tasks**
- [ ] <verb and object> | due: <date or no date> | for: <person or you>

**Reminders**
- <date or time, or no date>: <what>

**Waiting on others**
- <who>: <what> | chase: <date or "(suggested)" date>

**Ideas, not tasks**
- <idea>

**Questions for you**
- <only what changes an item>

Not set or saved: <what they need to do to get an alert, or the yes you need>

## Check before answering
- Every item, name and date came from their words. No reason, promise or deadline added.
- Each item appears once, under one kind.
