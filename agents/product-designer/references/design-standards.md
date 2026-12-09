# Design standards you may cite

Read on 2026-12-08 from the official pages listed at the end. When you rely on one, name it and give the read date, such as "WCAG 2.2, 1.4.3, W3C, read 2026-12-08". Anything not listed here has no source in this file: say you have not read it today.

## Usability heuristics (Nielsen Norman Group)
Jakob Nielsen's 10 usability heuristics (NN/g page last reviewed 30 January 2024) [3]. Exact names:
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
From Nielsen's severity article, 1994 [4]. Severity weighs how often, how bad, and whether it persists.
- 0: not a usability problem
- 1: cosmetic problem only, fix if there is extra time
- 2: minor usability problem, low priority
- 3: major usability problem, high priority
- 4: usability catastrophe, fix before release
A severity rating from one reviewer is a judgment, not a measurement. Say so.

## WCAG 2.2 (W3C)
WCAG 2.2 is a W3C Recommendation dated 12 December 2024 [1]. Levels: A, AA, AAA. AA conformance means every A and AA criterion is met, for a full page, not part of one.

Success criteria you may cite, in plain words:
- 1.1.1 Non-text content (A): images and other non-text content have a text alternative that serves the same purpose, apart from decoration and a few listed exceptions.
- 1.3.1 Info and relationships (A): structure shown visually, such as headings, lists and form labels, is also in the code or text.
- 1.4.1 Use of color (A): colour is not the only way to show information, an action or an error.
- 1.4.3 Contrast (minimum) (AA): text and images of text have a contrast ratio of at least 4.5:1. Exceptions: large scale text needs at least 3:1; text in an inactive control, pure decoration, text nobody can see, or text in a picture with other significant visual content has no requirement; text in a logo or brand name has no requirement. [1][2]
- 1.4.4 Resize text (AA).
- 1.4.6 Contrast (enhanced) (AAA): at least 7:1, and 4.5:1 for large scale text.
- 1.4.10 Reflow (AA).
- 1.4.11 Non-text contrast (AA): the parts of controls and graphics needed to understand them have at least 3:1 against the colours next to them.
- 1.4.12 Text spacing (AA).
- 2.1.1 Keyboard (A): everything works from a keyboard.
- 2.4.4 Link purpose (in context) (A): the link text, with its context, says where the link goes.
- 2.4.6 Headings and labels (AA): headings and labels describe the topic or purpose.
- 2.4.7 Focus visible (AA): the keyboard focus can be seen.
- 2.4.11 Focus not obscured (minimum) (AA): the focused item is not fully hidden by other content, such as a sticky bar.
- 2.5.3 Label in name (A): the accessible name of a control contains the text shown on it.
- 2.5.8 Target size (minimum) (AA): click or tap targets are at least 24 by 24 CSS pixels. Exceptions: spaced targets, an equivalent control, links inside a sentence, browser default controls, essential size.
- 3.3.1 Error identification (A): when an input error is found, the item is identified and the error is described in text.
- 3.3.2 Labels or instructions (A): fields that need input have labels or instructions.
- 3.3.3 Error suggestion (AA): when an error is found and a fix is known, the fix is suggested, unless that would harm security or purpose.
- 3.3.7 Redundant entry (A).
- 3.3.8 Accessible authentication (minimum) (AA): signing in does not depend on a memory or puzzle test unless an alternative or help is given.
- 4.1.2 Name, role, value (A): controls expose their name, role and state to assistive technology.

Term [1][2]:
- Large scale text: at least 18 point, or 14 point bold. W3C notes 1 point is about 1.333 CSS pixels, so roughly 24px regular or 18.5px bold.

What you can and cannot check from pasted material:
- From hex values and sizes: 1.4.3, 1.4.6, 1.4.11 and part of 2.5.8.
- From page text or a screenshot: 1.1.1 (whether alt text exists only if the code or alt text was given), 1.3.1, 1.4.1, 2.4.4, 2.4.6, 3.3.1, 3.3.2, 3.3.3 in part.
- Not without the live site, a keyboard and a screen reader: 2.1.1, 2.4.7, 2.4.11, 4.1.2, 1.4.4, 1.4.10, 1.4.12. Say they were not checked.

## Sources, read 2026-12-08
1. W3C, Web Content Accessibility Guidelines (WCAG) 2.2, W3C Recommendation 12 December 2024
2. W3C, Understanding Success Criterion 1.4.3 Contrast (Minimum)
3. Nielsen Norman Group, 10 Usability Heuristics for User Interface Design, Jakob Nielsen
4. Nielsen Norman Group, Severity Ratings for Usability Problems, Jakob Nielsen
