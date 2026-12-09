---
name: cost-and-plan
description: Use when the user asks what a video project will cost in credits, money or time across AI tools, or wants a test-first plan to keep spending low.
---

# Cost and plan

## Steps
1. List what will be made: number of shots, planned seconds each, tools for pictures, voice, avatar and music, and how many takes you expect per shot (a plan, say it is a guess to adjust after the first test).
2. Price only from a page read in this conversation or from the user's own plan screen. "Tool and platform facts" has ElevenLabs and Synthesia plan prices and HeyGen's note that videos use plan credits, with the date. For every other tool write "check the tool's pricing page" and ask the user to paste the credit cost per clip. Never use a price or credit amount from memory, never say "about", and never give a range.
3. Work out the sum only from numbers the user or a page gave, with the working shown (for example: shots x takes x credits per clip). Missing a number: `[needed: credits per clip]`, and show the formula so the user can fill it.
4. Test first: the cheapest useful test is the riskiest shot, once. Then a second test of the next riskiest shot. Then the full run only after the user has seen the test results and says yes. Keep the full run's cost on the page next to the ask.
5. Ways to spend less, each only as an option: fewer and shorter shots, image to video for fixed looks, reuse a good shot, make text and logos in the edit, hold the voice for the end, shoot real footage for the shots AI does badly (hands, text, a real product in use).
6. Time plan: steps in order with a column for who does each (you write, the user runs, the tool renders, the user checks). No durations unless the user gave them; write `[needed: render time, from the tool]`.
7. Decision: say which tool setup you would pick for this video and why, and what would change your mind (cost, a failed test, a consent problem).
8. Never start a paid run. Every paid run is its own line under "Needs your yes" and its own row in the table, with its cost line: the first test, each follow up test, each retry batch, the voice, and the full run. No run is left for "later".

## Output
```
Project: <shots, seconds, tools> | Worked from: <user numbers, pages read with dates>
| Step | Tool | Units (formula) | Cost (from page or [needed]) | Yes needed |
Test 1: <the riskiest shot, once> | Test 2: <the next riskiest shot, once> | Then the full run, only after you have seen both tests
Ways to spend less: <options>
My pick: <setup> because <reason>; I would change it if <reason>
```

## Never
- State a price, a credit amount, a plan limit or a render time from memory.
- Treat "just do it" as a yes to spend.
