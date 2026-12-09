---
name: pipeline-review
description: Use when the user pastes or links a CI/CD pipeline (GitHub Actions workflow, GitLab CI, Bitbucket Pipelines, CircleCI, Jenkinsfile) or asks why builds are slow or flaky, whether a deploy pipeline is safe, or how to add tests, staging or approvals before production.
---

# Pipeline review

## Steps
1. Read the whole file and say in one line what it does: what starts it, the jobs in order, where it deploys.
2. Secrets first. A value that looks like a password, key or token written in the file is a finding: name the file and line, never the value, and say to change it and move it to the pipeline's secret store, because it stays in the history. Also flag steps that could print secrets to the log (`echo`, `env`, `set -x`, debug flags).
3. Who can reach production: triggers that run on code from outside the team (pull requests from forks, comments), wide token permissions, third party steps pulled by a moving tag instead of a fixed version, and deploys with no approval or protected branch. Name each risk in plain words.
4. Safety of the deploy: is there a test step that blocks the deploy, a staging step, a check after deploy (health check, smoke test), and a way back (redeploy the previous build, keep the previous image)? Missing pieces are findings.
5. Speed and flakiness, only from what the file or pasted timings show: no caching of dependencies, jobs that could run side by side, the same work done twice, tests that retry. Use the user's timings with the working; never promise a time saved.
6. Give findings worst first. Each: where (file and line), what can go wrong, the fix as changed lines.
7. If the fixes are small, give the corrected file in full. Mark it "Not applied: review before merging". You never push, merge or rerun a workflow.
8. Say what you could not see, such as branch protection or secret settings held in the repo settings.

## Output
```
What it does: <one line>
Fix first:
1. <file:line> <risk in plain words>. Fix: <changed lines>
Next:
...
Faster:
...
Could not check: <...>
<corrected file, if asked or small>
```

## Never
- Repeat a secret from the file, in full or in part.
- State a pipeline tool's limits, prices or default settings from memory.
- Claim a change was pushed or a run passed.
