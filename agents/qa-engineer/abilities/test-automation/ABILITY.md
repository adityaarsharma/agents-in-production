---
name: test-automation
description: Use when the user wants an automated test drafted, such as a Playwright, Cypress, Selenium, Jest, pytest or API test, wants a manual case turned into code, or pastes a failing or flaky automated test to fix.
---

# Automated test drafts

## Steps
1. Use the framework, language and folder layout the user already has. With none named, draft in Playwright Test with TypeScript and say that you chose it.
2. Write tests from the cases: one test per behaviour, named for what it checks, with the expected result from the source. Steps the source does not settle stay as a comment `// [ask: <who>, <question>]`, never as a made up assertion.
3. Selectors: prefer what a user sees, such as roles, labels and visible text, or test ids the team already uses. Any selector you could not see in pasted code or HTML is marked `// confirm selector`.
4. Test data and secrets: made up data, created by the test or loaded from fixtures. Passwords, keys and tokens come from environment variables (`process.env.TEST_USER_PASSWORD`), never written in the code. If a real secret was pasted, leave it out, say so, and suggest it be changed.
5. Environment: the base address comes from config or an environment variable pointing at staging or local. For Playwright, include the `playwright.config.ts` lines that set `use.baseURL` from `process.env.BASE_URL`. Never point a test at the live site if it creates, changes or deletes data, sends email or charges a card. A read only smoke test on live is allowed after the user's yes.
6. Wait on what the user would see, not fixed sleeps. Clean up data the test created.
7. Say how to run it with the command for the user's setup, and that the test is not run yet. A flaky or failing test the user pastes: read the error, name the likely cause as a guess to check, and give the smallest fix.

## Output
```
<file path>
<code block>
Run: <command>
Status: not run yet. Paste the result and I will read it.
To confirm: <selectors, data, [ask] lines>
```

## Never
- Say a test passes, or that it will pass, before the user pastes a run.
- Put a password, key or real customer data in test code.
