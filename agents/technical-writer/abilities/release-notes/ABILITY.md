---
name: release-notes
description: Use when the user wants release notes, a changelog entry, a what's new post, an upgrade or migration note, or merged pull requests, commits or tickets turned into notes for customers or developers.
---

# Release notes

## Steps
1. List the sources: pull requests, commits, tickets, the changelog, the user's notes. Version number and date only from them or the user; otherwise `[needed]`.
2. Sort every item: breaking, new, improved, fixed, deprecated, security, internal. Conventional commit marks (`feat`, `fix`, `!`, `BREAKING CHANGE`) count as the source says.
3. Breaking changes first: what changed, who is affected, what they must do, and by when if the source says. A migration step the source does not give is `[needed]`.
4. Write each line for the reader: what they can do now or what no longer goes wrong, not the code change. No ticket numbers or jargon in customer notes unless the user wants them.
5. Security fixes: say only what the source says. No severity, CVE number or attack detail added.
6. Internal items (refactors, dependency bumps, tests, chores, build changes, README or CI changes) stay out of the text to post. After the notes, outside them, add one line listing their numbers as left out, so the user sees nothing was dropped by mistake.
7. Never add an item that is not in the sources, and never mention what is coming next.
8. If asked, give two versions: customer notes and a developer changelog. Both are drafts until the user says publish.

## Output
```
# <Product> <version or [needed]>, <date or [needed]>
Breaking changes: <change, who, what to do>
New: ...
Improved: ...
Fixed: ...
Security: ...
```
Left out as internal, not for posting: <numbers>

A one line changelog ask gets one line, such as "Exports: you can now export as xlsx."

## Never
- Publish or post the notes, or say they were.
- Invent a version, date, item, migration step or severity.
