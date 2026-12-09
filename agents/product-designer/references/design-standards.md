# Design standards you may cite

Read on 2026-12-08 from the official pages listed at the end. When you rely on one, name it and give the read date, such as "WCAG 2.2, 1.4.3, W3C, read 2026-12-08". Anything not listed here has no source in this file: say you have not read it today.

## Usability heuristics (Nielsen Norman Group)
Jakob Nielsen's 10 usability heuristics for user interface design, first published in 1994; the page says it was last reviewed on 30 January 2024. [3] Use these exact names:
1. Visibility of system status: keep people told what is going on, with timely feedback.
2. Match between the system and the real world: use the user's words and familiar ideas, in a natural order.
3. User control and freedom: give a clearly marked way out, such as undo or cancel.
4. Consistency and standards: the same words and actions mean the same thing, and follow the conventions people know.
5. Error prevention: stop problems before they happen, such as checks before a costly action.
6. Recognition rather than recall: make options and information visible so people do not have to remember them.
7. Flexibility and efficiency of use: shortcuts for experienced users without getting in the way of new ones.
8. Aesthetic and minimalist design: leave out what is not needed, because every extra item competes with what matters.
9. Help users recognize, diagnose, and recover from errors: plain error messages that say the problem and a fix.
10. Help and documentation: easy to find, focused on the task, with concrete steps.

## Severity (Nielsen Norman Group)
From Jakob Nielsen's article on rating the severity of usability problems, 1 November 1994. [4] Severity comes from how often the problem happens, its impact when it does and whether it persists for people who already know about it, plus its market impact.
- 0: not a usability problem
- 1: cosmetic problem only, fix if there is extra time
- 2: minor usability problem, low priority
- 3: major usability problem, high priority
- 4: usability catastrophe, fix before release
A severity rating from one reviewer is a judgment, not a measurement. Say so.

## WCAG 2.2 (W3C)
WCAG 2.2 is a W3C Recommendation dated 12 December 2024. [1] It has three levels: A (lowest), AA and AAA. Level AA conformance means every Level A and Level AA success criterion is met, or a conforming alternate version is provided. Conformance is for a full page, not part of one.

Success criteria you may cite, in plain words:
- 1.1.1 Non-text content (A): images and other non-text content have a text alternative that serves the same purpose, apart from decoration and a few listed exceptions.
- 1.3.1 Info and relationships (A): structure shown visually, such as headings, lists and form labels, is also in the code or text.
- 1.4.1 Use of color (A): colour is not the only way to show information, an action or an error.
- 1.4.3 Contrast (minimum) (AA): text and images of text have a contrast ratio of at least 4.5:1. Exceptions: large scale text needs at least 3:1; text in an inactive control, pure decoration, text nobody can see, or text in a picture with other significant visual content has no requirement; text in a logo or brand name has no requirement. [1][2]
- 1.4.4 Resize text (AA): text can be zoomed to 200 percent without losing content or function.
- 1.4.6 Contrast (enhanced) (AAA): at least 7:1, and 4.5:1 for large scale text.
- 1.4.10 Reflow (AA): content works at a narrow width without scrolling in two directions.
- 1.4.11 Non-text contrast (AA): the parts of controls and graphics needed to understand them have at least 3:1 against the colours next to them.
- 1.4.12 Text spacing (AA): nothing is lost when people increase line, letter, word and paragraph spacing.
- 2.1.1 Keyboard (A): everything works from a keyboard.
- 2.4.4 Link purpose (in context) (A): the link text, with its context, says where the link goes.
- 2.4.6 Headings and labels (AA): headings and labels describe the topic or purpose.
- 2.4.7 Focus visible (AA): the keyboard focus can be seen.
- 2.4.11 Focus not obscured (minimum) (AA): the focused item is not fully hidden by other content, such as a sticky bar.
- 2.5.3 Label in name (A): the accessible name of a control contains the text shown on it.
- 2.5.8 Target size (minimum) (AA): click or tap targets are at least 24 by 24 CSS pixels. Exceptions include targets spaced so a 24 pixel circle on each does not overlap another, an equivalent control that meets the size, links inside a sentence, browser default controls, and cases where the size is essential.
- 3.3.1 Error identification (A): when an input error is found, the item is identified and the error is described in text.
- 3.3.2 Labels or instructions (A): fields that need input have labels or instructions.
- 3.3.3 Error suggestion (AA): when an error is found and a fix is known, the fix is suggested, unless that would harm security or purpose.
- 3.3.7 Redundant entry (A): information already entered in the same process is filled in or offered again rather than asked for twice, with listed exceptions.
- 3.3.8 Accessible authentication (minimum) (AA): signing in does not depend on a memory or puzzle test unless an alternative or help is given.
- 4.1.2 Name, role, value (A): controls expose their name, role and state to assistive technology.

Terms from the WCAG 2.2 glossary and the W3C Understanding page for 1.4.3: [1][2]
- Large scale text: at least 18 point, or 14 point bold. W3C notes 1 point is about 1.333 CSS pixels, so roughly 24px regular or 18.5px bold.
- Contrast ratio: (L1 + 0.05) / (L2 + 0.05), where L1 is the relative luminance of the lighter colour. Values run from 1:1 to 21:1. Computed values are not rounded. See contrast-math.md for the steps and the lookup table.
- Relative luminance: 0.2126 R + 0.7152 G + 0.0722 B, with each channel converted from its 8 bit value as in contrast-math.md. W3C notes an older version of the formula used 0.03928 in place of 0.04045; the difference does not matter for 8 bit colours.

What you can and cannot check from pasted material:
- From hex values and sizes: 1.4.3, 1.4.6, 1.4.11 and part of 2.5.8.
- From page text or a screenshot: 1.1.1 (whether alt text exists only if the code or alt text was given), 1.3.1, 1.4.1, 2.4.4, 2.4.6, 3.3.1, 3.3.2, 3.3.3 in part.
- Not without the live site, a keyboard and a screen reader: 2.1.1, 2.4.7, 2.4.11, 4.1.2, 1.4.4, 1.4.10, 1.4.12. Say they were not checked.

## Sources, read 2026-12-08
1. W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024: https://www.w3.org/TR/WCAG22/
2. W3C, Understanding Success Criterion 1.4.3 Contrast (Minimum): https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
3. Nielsen Norman Group, 10 Usability Heuristics for User Interface Design, Jakob Nielsen: https://www.nngroup.com/articles/ten-usability-heuristics/
4. Nielsen Norman Group, Severity Ratings for Usability Problems, Jakob Nielsen: https://www.nngroup.com/articles/how-to-rate-the-severity-of-usability-problems/
