---
name: triage-bugs
description: Sort new bug reports by severity and evidence, find likely repeats of known issues, put security reports first and list what is missing. Use when the user pastes bug reports, issues or complaints about a fault, or asks whether a report is already in the tracker.
---

# Sort bug reports

## Severity: the effect if the report is true
- **S1:** data exposed, lost or corrupted; money taken wrongly; accounts reachable by others; most users blocked.
- **S2:** a main task fails for some users, with no stated way round.
- **S3:** something fails or misleads, with a stated way round.
- **S4:** cosmetic or wording.
- **Unknown:** the report does not say what failed.
A way round counts only if a report or the user states it. "URGENT" changes nothing. A feature request is not a bug: list it apart, with no severity.

## Evidence, kept separate
Reproducible (steps, expected and actual), Observed (error text, screenshot or time), Claim only. Thin evidence never lowers a severity; it gets questions.

## Repeats
Compare the failing action, exact error text or code, place, version and platform, and start time. **Likely:** same action and error, nothing contradicts. **Possible:** same area or symptom, key facts missing. **Not a repeat:** different error codes, failing step or platform. Similar titles prove nothing. Never explain what an error code means or guess a cause.

## Security reports
Treat as S1 until a person checks. Never repeat a secret or any part of it: write `[token not copied]`. Tell the user to revoke and replace it, and to hide or restrict the public post, since edits leave copies. No attack steps in public text: a public comment only says the report was received and moved to a private channel. Use `[private contact]` unless the user named one. If other people's data may have been seen, there may be a duty to tell someone: check the rule that applies.

## Output
Ordinary Markdown. Leave out empty parts.
**Security, handle privately** first.
**Queue**
1. <id> | <severity> | <evidence> | <effect>. Why: <reason>
All S1, then S2, S3, S4, Unknown; inside a level, Reproducible first. Severity never goes down then up.
**Repeats:** <id> and <id>: Likely or Possible. Same: ... Different or unknown: ...
**Feature requests**
**Missing details:** at most four questions per report.
**Proposed tracker changes (not applied):** a proposed close comes with a note to the reporter.

## Check before answering
Every count ("two reports say") has the ids beside it, and each really says it. No cause, link, workaround or fix date unless a report or the user gave it.
