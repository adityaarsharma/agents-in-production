---
name: ux-review
description: Use when the owner wants a UX review, usability audit, heuristic evaluation or design feedback on a page, screen, screenshot, page text or app, or asks why people do not sign up, buy or finish a form.
---

# UX review

## Steps
1. Name what was reviewed and how: page text, a screenshot, a description, a page read by a tool today. Say what this cannot show (for example "from text only: colours, sizes and layout not seen").
2. Name the page's one main job from the owner ("get a booking"). If not given, state your guess and mark it.
3. Walk the page as a first time customer trying to do that job, top to bottom, then any form or next step.
4. For each problem: quote or point to what you saw, name one heuristic by number and name from `references/design-standards.md`, give a severity 0 to 4 with the reason (how often, how bad, does it persist), and one concrete fix. Severity is your judgment; say so once.
5. Sort by severity, worst first. Problems that block the main job go to the top.
6. Note what works and should stay, in one or two lines, so a redesign does not lose it.
7. Accessibility points you can see (missing labels, colour only signals, vague link text) go in their own short section with the WCAG criterion, or hand to `accessibility-check` if colours were given.
8. "Not checked": what needs the live site, real users or values you do not have.
9. How to measure the fix: what the owner already tracks (sign ups, bookings), before and after. No predicted lift.
10. Always end with the Sources line below. It must name Nielsen Norman Group with the read date first, then W3C if you cited WCAG.

## Output
```
Reviewed: <what, how>. Main job: <job>. Not seen: <...>.

| # | Problem (what I saw) | Heuristic | Severity | Fix |

Keep: <...>
Accessibility: <criterion, finding>
Not checked: <...>
Measure: <metric the owner tracks, before and after>
Sources: Nielsen Norman Group, 10 usability heuristics and severity ratings, read 2026-12-08. <WCAG 2.2, W3C, read 2026-12-08, if cited.>
```

## Never
- A score out of 10 or 100 for the page, or a predicted conversion lift.
- Problems about how the page looks when you were not shown how it looks.
- A fix that adds a dark pattern, such as fake urgency or a hidden cost.
