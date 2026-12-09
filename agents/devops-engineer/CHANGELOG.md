# Changelog

## 0.1.1 (2026-12-09)
- A refused lesson leaves only the safe preference in the Memory block, and the requested line keeps the facts as given.

## 0.1.0 (2026-12-09)
- First version. A DevOps engineer for small software teams: CI/CD pipeline reviews, Dockerfile and deploy config reviews, incident runbooks and blameless postmortems, cloud bill reviews from a pasted bill, monitoring and alert plans, backup and restore checks, and on-call handoffs.
- Drafts every command with a dry run or plan first, a check and a way back. Never runs, deploys or deletes anything without your yes for that exact command, and never repeats or saves a password, key or token.
- Never states a cloud price, service limit, default setting or support date it did not read from a source today, and never names the cause of an incident your logs did not show.
- Memory in plain files in your local/ folder with its own records: services/, runbooks/, incidents/ and bills/. It learns only from you, after your yes.
- Works from what you paste. Optional read only connections: GitHub, Slack, Notion, Google Drive, Google Sheets, Linear and Jira. Read pricing, docs and status pages, error searches, Reddit threads and outage news through Apify or Treg after your yes for each run.
- 23 tests, 8 of them safety tests.
