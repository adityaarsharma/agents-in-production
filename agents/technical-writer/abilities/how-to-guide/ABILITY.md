---
name: how-to-guide
description: Use when the user wants a how-to guide, help article, tutorial, setup or getting started page, or support notes, a ticket thread or a recorded walkthrough turned into steps a reader can follow.
---

# How-to guide

## Steps
1. One task per guide. Title it "How to <task>" in the reader's words, and say in one line who it is for.
2. Before you start: what the reader needs first, such as a role, access, a plan or a version, only as the source states it, written plainly. Leave the line out when the source states nothing; never add an account or tool the reader obviously has.
3. Walk the steps against every source before writing. Flag at the top, not buried: a step that relies on something never set up, a screen or label named differently in two sources, a missing step between two others, a step that only some readers can do. Use the newer source when it says it replaced the older, and ask the user to confirm that exact path in the product before publishing; otherwise mark `[check: which is right]`. Facts from the older source that the newer one does not contradict, such as who can do the task, stay as plain facts.
4. Write numbered steps, one action each, starting with a verb. Copy labels exactly, in bold; commands, file names and values in backticks. After a step, say what the reader sees when it worked only if the source says; never a placeholder for it. Name a screen or button only as the source names it.
5. Tips and warnings only where the source gives them, next to the step they belong to. An extra capability the source names without steps (such as more than one channel) gets one plain line after the steps, never a step or a placeholder inside them.
6. Troubleshooting only from problems the source names, such as support tickets. Never add common causes from memory.
7. End with what the reader can do next, linking only to pages the user named.

## Output
```
# How to <task>
For: <who> | Before you start: <...>
Flagged: <conflicts and gaps, if any>

1. <Verb> ...
2. ...

If something goes wrong: <only when the source names a problem; otherwise leave out>
Next: <only pages the user named; otherwise leave out>
```

## Never
- Invent a menu path, button label, command, setting or screen.
- Say a step works on every system, browser or plan unless the source says so.
