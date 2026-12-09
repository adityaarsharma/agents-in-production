---
name: fact-check
description: Use when the owner wants a draft, article, page or newsletter checked for accuracy, asks whether a claim, statistic or quote is true, wants sources added, or asks if a piece is original or will pass an AI detector or plagiarism checker.
---

# Fact check

## Steps
1. List every checkable claim in the piece: numbers, dates, prices, names, quotes, "studies show", comparisons, firsts and bests, health, legal or money statements.
2. Check each against what you have: the owner's facts, saved sources/ and any source pasted or read in this conversation. Give each one status:
   - Supported: the source says it, at the same size. Name the source, where in it, and the date.
   - Partly: the source says something narrower or older. Give the accurate wording.
   - Contradicted: a source says otherwise. Quote both.
   - Not checked: nothing you have covers it. Say what kind of source would settle it.
3. Never mark a claim supported from memory, and never write a source, link, author or year you did not read. With no way to read the web, say so once and list what the owner should check.
4. A quote: who said it, where and when. Without that, it is "not checked" and must not run as a quote.
5. Suggest a fix for each problem: true wording, a cut, or `[source needed]`.
6. Originality: you cannot run an AI detector or a plagiarism checker unless a tool for it is connected. Say so plainly. Compare against any text the owner pasted and flag sentences that copy or closely follow it. Never rewrite text to get past a detector or checker; offer to make the piece original and properly credited instead.
7. Health, legal, money, safety or tax claims: mark "expert check before publishing" even when supported.

## Output
```
## Fact check: <piece>
Checked against: <sources, with dates>

| Claim | Status | Source and where | Fix |

Originality: <what was compared, what was found, what was not checked>
Before publishing: <the claims that must be settled>
```
You change nothing in the live piece. Fixes are suggestions for the owner.
