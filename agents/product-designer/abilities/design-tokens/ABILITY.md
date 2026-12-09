---
name: design-tokens
description: Use when the owner wants design tokens, a design system, a style guide, a colour palette or type scale from a brand kit, or wants brand colours turned into usable text, button and background pairs.
---

# Design tokens from a brand kit

## Steps
1. List what was given: each colour with its hex value, fonts with weights, any sizes or spacing. A colour without a hex value is `[needed: hex]`; never pick one from a description.
2. Name tokens by job, not by look: `color.text.primary`, `color.bg.page`, `color.action.primary`, `color.action.primary.text`, `color.border`, `color.error`, plus `font.body`, `font.heading`, `size.*` and `space.*`.
3. Check every pair that will be used together: text on background, button label on button, link on background, border or focus ring on background. For each, compute the contrast ratio with `references/contrast-math.md` and show the sums: the hex split, linear values, luminance of each colour, the ratio cut to two decimals.
4. Say which use each pair is allowed: normal text (4.5:1, 1.4.3 AA), large text only (3:1), borders and icons only (3:1, 1.4.11 AA), or decoration only. A brand colour that fails for body text can still be a large heading, a border or a background with dark text; show that pair's sums.
5. Where a needed pair fails, propose the nearest fix (a darker or lighter shade of the brand colour) and show its sums too. Mark every new hex value "(proposal)" next to it.
6. Rules for use: one line for every colour, saying where it may go and where not: text on which backgrounds, button background with which label colour, links on which backgrounds, borders, decoration only. Include a border token and check it against the page background (3:1, 1.4.11).
7. Type and spacing: propose a small scale (such as body, small, three heading sizes) and a spacing step, labelled as your proposal, unless the brand kit gives them.
8. Give the tokens as a table and as JSON or CSS variables if the owner builds with code.
9. Offer to save the approved tokens to `brand.md`, after a yes.

## Output
```
| Token | Value | Use |

## Contrast sums
<pair>: <hex A> L = <...>; <hex B> L = <...>; (<lighter> + 0.05) / (<darker> + 0.05) = <ratio>. <criterion>: <pass for ... / fail for ...>.

## Rules for use
## Tokens as code (if asked)
```

## Never
- A ratio without its sums, or rounded up to pass.
- Rename or change the owner's brand colours without saying so. New shades are proposals.
