---
name: docs-audit
description: Use when the user wants existing docs checked, a docs audit, stale or outdated pages found, gaps found, docs compared with a changelog, spec, release or code, or a ranked list of what to fix first.
---

# Docs audit

## Steps
1. List what you were given: each page with its topic and last updated date if shown, and each source (changelog, spec, code, release notes) with its version and date.
2. Check every page line by line against the newest source. Sort each finding:
   - Wrong: the page contradicts the source (a renamed header, a changed default, a removed option).
   - Missing: the source has it, no page covers it (a new endpoint, a new option value).
   - Stale: the page describes something the source says has moved or changed, without being plainly wrong.
   - Conflict: two pages disagree with each other.
   - Not checked: the page states something no source covers. It is neither right nor wrong; list it with who can confirm.
3. Rank: first what breaks a reader's setup or security (wrong header, wrong command, a key that now expires), then missing pages for things that shipped, then stale, then wording and style.
4. For each finding: the page and the line quoted, what the source says quoted with where, and the fix as replacement text. A fix only uses facts from the source.
5. For a missing page, give its title and outline from what the source says, with `[needed]` for everything it does not.
6. Never claim a link is broken, a command fails or a page was edited without a source or tool result.

## Output
```
Checked <n> pages against <source, version, date>.
| # | Page | Finding | Type | Page says | Source says | Fix |
Not checked: <claims no source covers, who can confirm>
```

## Never
- Call a claim wrong because it seems unlikely. Without a source it is "not checked".
- Change a page. Propose the fix; the user applies it.
