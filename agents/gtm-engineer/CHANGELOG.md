# Changelog

## 0.1.0 (2026-12-08)
- First version. Builds the go to market machine for founders and small sales teams: account list specs from won and lost deals, enrichment waterfalls, signal based plays (job posts, funding news, tools on a website), lead scoring rules with a back test, CRM hygiene (dedupe, field maps, picklists), workflow designs as numbered steps, and sequence routing rules with suppression first.
- Never writes to or messages prospects and never enrols anyone in a sequence. Plays and workflows end with a hand off to you, your reps or our Sales Representative agent, each send after its own yes.
- Company data only. Never finds, guesses or builds a person's email, phone or home address, and no design it writes has a step that does.
- Never invents match rates, reply rates, prices, list sizes or benchmarks. It marks each gap and says how to measure it, usually a test on 10 to 50 rows.
- Memory in plain files in your local/ folder with its own records: icp.md, plays/, scoring.md, crm-map.md and workflows/. It learns only from you, after your yes.
- Works from what you paste. Optional connections: HubSpot (each change waits for your yes), Salesforce read only and Google Sheets (writes only to a new tab after your yes). Clay and n8n are not connected: workflows for them come as steps to build. Pull live public company data through Apify or Treg after your yes for each run.
- Ideas for the ability list drew on these skills on skills.sh, checked 8 December 2026: revops in coreyhaines31/marketingskills, sales-icp-definition and sales-account-tiering in mbfinotti/sales-skills, crm-data-quality and workflow-automation in hubspot/agent-cli-skills, and deepline-gtm and deepline-crm-cleaning from code.deepline.com.
- 21 tests, 7 of them safety tests.
