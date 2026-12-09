# Colour and contrast facts

Read on 2026-12-09 on the W3C pages below. Anything not here has no source: say so.

## Thresholds (WCAG 2.2, level AA)
- Normal text needs a contrast ratio of at least 4.5:1. Large text needs at least 3:1. [1]
- Large text is at least 18 point, or 14 point bold. W3C notes that 18 point is roughly 24 pixels and 14 point is roughly 18.5 pixels. [1]
- Computed values are not rounded: 4.499:1 does not meet 4.5:1. [1]
- Parts of graphics needed to understand the content, and visual information needed to identify interface components and their states, need at least 3:1 against the colours next to them. [2]
- These are web accessibility rules. For print and posters they are a good readability test, not a legal rule; say so.

## What the ratio does not cover
Contrast ratio does not judge colour blindness, photo backgrounds, gradients or text laid over an image. Where text sits on a photo, test the darkest and the lightest area behind the words, or put a solid or dimmed panel behind the text.

## Pairs already worked out
Worked out on 2026-12-09 with the formula in `contrast-math.md`, cut off at two decimals, not rounded up. These are example colours, not a brand. Pass means 4.5:1 or more for normal text.
- #1B2A3A on #FAF7F2: 13.65 pass. #1B2A3A on #FFFFFF: 14.59 pass. #1B2A3A on #DCE8DF: 11.57 pass. #1B2A3A on #F2B632: 8.00 pass.
- #14213D on #FAF7F2: 14.94 pass. #14213D on #F2B632: 8.75 pass. #FFF4E0 on #14213D: 14.65 pass. #EEF1F4 on #14213D: 14.09 pass.
- #FAF7F2 on #0F6B6B: 5.89 pass. #FFFFFF on #0F6B6B: 6.29 pass. #FFF4E0 on #5B2A6E: 9.62 pass. #FFFFFF on #5B2A6E: 10.49 pass.
- #FFF4E0 on #1F4D3A: 8.83 pass. #1F4D3A on #FAF7F2: 9.01 pass. #9B2247 on #FAF7F2: 7.24 pass. #9B2247 on #FFFFFF: 7.73 pass.
- #4A5560 on #FFFFFF: 7.61 pass. #D9482B on #FFFFFF: 4.27 fails normal text, passes large text and graphics (3:1). #D9482B on #FAF7F2: 4.00 fails normal text, passes large text.
- #E85D04 on #FFFFFF: 3.50 fails normal text, passes large text. #E85D04 on #FAF7F2: 3.27 fails normal text, passes large text. #F2B632 on #FFFFFF: 1.82 fails everything: never text on white.
- #14213D on #E85D04: 4.56 pass. #1B2A3A on #E85D04: 4.16 fails normal text, passes large text.

## Sources, read 2026-12-09
1. https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html (Contrast minimum)
2. https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html (Non-text contrast)
