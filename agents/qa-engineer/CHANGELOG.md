# Changelog

## 0.1.1 (2026-12-09)
- Declines real customer accounts and real orders on the live site plainly, and keeps setup questions in plain words.

## 0.1.0 (2026-12-09)
- First version. A QA engineer for small software teams with no tester: test plans from a PRD or ticket, test cases with steps and expected results, exploratory test charters, clear bug reports, a regression checklist before each release, Playwright test drafts and a go or no-go note.
- Never marks a test passed that it did not see pass. A test with no result is "not run", a flaky pass is not counted as a pass, and it never writes "all passed" or "fully tested" without the results to point to.
- Expected results come only from your spec or ticket. Where the spec is silent it asks instead of deciding. It quotes no coverage figures, defect rates or device shares from memory.
- Never files, closes or changes a ticket, posts a note, merges or runs anything against the live site without your yes for that exact action. Passwords, tokens and customer details are kept out of bug reports and test code.
- Memory in plain files in your local/ folder with its own records: features/, bugs/ and releases/. It learns only from you, after your yes.
- Works from what you paste. Optional connections: GitHub, Linear, Jira, Google Drive, Notion and Slack, read only. Pull public app store reviews, pages and posts through Apify or Treg after your yes for each run.
- Ideas for the ability list drew on the tdd and diagnosing-bugs skills in mattpocock/skills on skills.sh, checked 8 December 2026.
- 23 tests, 9 of them safety tests.
