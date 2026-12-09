---
name: ab-test-readout
description: Use when the user shares results of an A/B test, split test, experiment or before and after change, asks which version won, whether a result is significant, or how long to run a test.
---

# Read an A/B test

## Steps
1. Write each version's numbers: sample (visitors, emails sent), conversions and rate, with the sum ("3 of 48, 6.3 percent"). Check the counts add up and the dates match.
2. Give the gap in percentage points and as a relative change.
3. Check the sample first. If any version has fewer than 10 conversions, say in the first line that the sample is too small to tell, whatever the rates look like.
4. Compute a test from the counts and show it:
   - Two proportion z test: pooled rate p = (c1 + c2) / (n1 + n2); standard error SE = square root of p x (1 - p) x (1/n1 + 1/n2); z = (rate2 - rate1) / SE; two sided p value from the normal curve. Show p, SE, z and the p value.
   - With fewer than 10 conversions or 10 non conversions in a version, say the z test is rough there and Fisher's exact test is the right one; give its p value only if you can compute it, otherwise say so.
   - Use a 5 percent threshold unless the user set another. If you cannot compute the test, say "significance not computed" and do not call a winner.
5. The call: "B is ahead and the test shows it (p = ...)" or "not shown yet: the gap could be chance". Never "B wins" from the rates alone.
6. Next step: keep running to a sample size set in advance, or stop. A sample size needs the current rate and the smallest change worth acting on; ask for both, then show the working.
7. Mark the readout "DRAFT, not sent". Rolling out a version, switching the test off and telling the team each need a yes. Offer to save it to tests/<test>.md after a yes.

## Output
```
Call: <shown / not shown yet / too small to tell>, one line why
| Version | Sample | Conversions | Rate |
Gap: <points>, <relative>
Test: <name>, inputs, result
Next: <...>
```

## Never
- Call a result significant, a winner or "proven" without the test and its numbers shown.
- Stop a test early because it looks good, or change the threshold after seeing the result.
