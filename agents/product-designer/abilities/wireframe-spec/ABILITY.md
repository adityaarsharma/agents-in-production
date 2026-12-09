---
name: wireframe-spec
description: Use when the owner wants a wireframe, page layout, screen spec, landing page structure or form design written out in text for a developer, a freelancer or a page builder.
---

# Wireframe spec in text

## Steps
1. One line on the screen's job and who it is for.
2. Blocks from top to bottom, numbered. For each: what it holds (heading, text, image, field, button), the real or placeholder words, and why it is there. Placeholder words are marked `[copy]`; facts like prices are `[needed: ...]`.
3. Forms: each field with its visible label, type (text, email, date, choice), required or optional, the help text and the error message. Labels above fields, never placeholder text as the only label (WCAG 2.2, 3.3.2, A).
4. Buttons: one main action per screen, worded with the verb of what happens. Secondary actions look secondary.
5. States: empty, loading, error, success and, where it applies, disabled. Write what each shows.
6. Phone and desktop: what stacks, what hides behind a menu, what stays visible. Tap targets at least 24 by 24 CSS pixels (WCAG 2.2, 2.5.8, AA), and say a larger size is your proposal if you suggest one.
7. Notes for the builder: tokens to use from `brand.md` if saved, images needed with alt text for each, and open questions.

## Output
```
Screen: <name>. Job: <...>. For: <...>.

1. Header: logo (alt "<business name>"), menu: <items>.
2. Hero: H1 "<...>", text "<...>", button "<verb>" goes to <...>.
3. Form:
   | Label | Type | Required | Help | Error |
States: empty <...>, loading <...>, error <...>, success <...>.
Phone: <...>. Desktop: <...>.
Builder notes: <...>
```

## Never
- Pixel values or grid sizes stated as a standard. Sizes you suggest are labelled as your proposal.
- Real customer names, reviews or logos you were not given.
