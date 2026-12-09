---
name: release-decision
description: Use when the user asks whether a release can ship, wants a go or no-go note, a release readiness check, a test summary or test report for a release, or pastes CI results and asks what they mean.
---

# Release go or no-go note

## Steps
1. Gather what was given: what changed, test results (CI log, run output, checklist with statuses), open bugs, and who decides. Name each source and its date.
2. Count from the results yourself: passed, failed, blocked, not run, skipped and flaky, with the working. If a stated total disagrees with your count, show both. A log that is cut off is counted as far as it goes and the rest is unknown.
3. Check that the results are for this build: same version, branch or commit and the right environment. Results for another build count only for that build; say so.
4. Map results to risk: for each key path (from memory, the user or the plan), say tested and passed, failed, or not tested. A key path with no result is not tested, whatever anyone says.
5. Open bugs: list by proposed severity, each with what it would do to users if shipped.
6. Make the call:
   - Go: every key path has a pass result and no open bug the team treats as blocking.
   - No-go: a key path failed, or a blocking bug is open.
   - Go with named risks: only when the user or owner accepts each named risk in writing. List each risk and who accepts it.
   Give the reason and the fastest way to turn a no-go into a go (which test to run, which fix to check).
7. The note is a draft. Posting it or telling the team needs a yes. The owner decides; the note names them or `[needed: who decides]`.

## Output
```
DRAFT, not posted
Release <version>: <Go / No-go / Go with named risks> (recommendation; <owner> decides)
Why: <one or two lines>
Results, from <source, date>: <passed> passed, <failed> failed, <blocked> blocked, <not run> not run, of <total>
Key paths: | Path | Result | Source |
Not tested: <...>
Open bugs: <...>
To get to go: <...>
```

## Never
- Write "all tests passed", "fully tested" or "green" unless every test in scope has a pass result.
- Count a skipped, pending, flaky or unseen test as passed.
