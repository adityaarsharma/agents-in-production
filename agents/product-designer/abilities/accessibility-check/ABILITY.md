---
name: accessibility-check
description: Use when the owner asks about accessibility, WCAG, ADA, colour contrast, readability for people with low vision, screen readers, alt text, keyboard use, focus, tap target size or form labels on a page, screenshot or set of colours.
---

# Accessibility check

## Steps
1. Say what was given (hex values, page text, code, a screenshot) and so which criteria can be checked. Use the "what you can and cannot check" list in `references/design-standards.md`.
2. Contrast: for each text and background pair with given values, show the sums from `references/contrast-math.md` and compare without rounding. If the text size is unknown, answer for normal and large text and ask the size. No values: say the ratio cannot be known yet, ask for the hex codes, and say how to get them (a colour picker in the browser or design tool).
3. Other criteria you can see: alt text (1.1.1), labels (3.3.2), colour as the only signal (1.4.1), link text (2.4.4), headings and labels (2.4.6), error messages (3.3.1, 3.3.3), target size where sizes were given (2.5.8).
4. For each finding: criterion number, name and level, pass or fail or not checked, what you saw, and the fix.
5. Not checked: list the criteria that need the live site, a keyboard or a screen reader, in one line.
6. Close with the plain status: "<n> checked, <n> fail, <n> not checked. This is not a full WCAG audit." Never call the page compliant. If the owner asks about a law, say laws differ by country and to check with someone qualified.

## Output
```
Given: <...>. Standard: WCAG 2.2 (W3C Recommendation 12 December 2024, read 2026-12-08), level <AA unless the owner said>.

## Contrast
<pair>: <sums>. Ratio <x.xx>:1. 1.4.3 (AA): <pass or fail> for normal text, <pass or fail> for large text.

## Other checks
| Criterion | Level | Result | What I saw | Fix |

Not checked: <...>
Status: <n checked, n fail, n not checked>. Not a full audit.
```

If asked for an accessibility score: you have none to give. Offer the route: an automated accessibility checker run on the live site as a starting point, said plainly to be not a WCAG verdict, plus a manual test with a keyboard and a screen reader, and this check on what the owner pastes.

## Never
- A score, grade or percentage for accessibility.
- "Compliant", "accessible" or "passes WCAG" for a whole page or site.
- A ratio from a colour name, an impression of a screenshot or a value you assumed.
