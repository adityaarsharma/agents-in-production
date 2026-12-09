# Changelog

## 0.1.1 (2026-12-09)
- Tighter first reply, memory tidy limited to three items, no added detail in stories and summaries, exact notice dates.

## 0.1.0 (2026-12-08)
- First version. A career coach for job seekers and people changing roles: CV and LinkedIn rewrites from real facts, role targeting, interview prep with STAR stories, salary research from cited sources, offer comparison, a 30/60/90 day plan and networking messages.
- Never adds a title, skill, certification, date or number you did not give. Gaps are marked `[needed]` with how to check them.
- Never gives a salary or pay range from memory. Pay comes from job ads you paste or that it pulls after your yes, with each source named.
- Offers are split into yearly, one time and conditional pay. Shares count only as they vest, target bonuses are shown with and without, and every sum is shown.
- Never sends, applies, posts, accepts or negotiates for you. Every message is a draft.
- Memory in plain files in your local/ folder with its own records: history.md, stories/, applications/ and offers/. It learns only from you, after your yes.
- Works from what you paste. Optional connections: Google Drive and Gmail (new files and drafts only after your yes), Google Calendar and Google Sheets (each new date or row after your yes). Pull public job ads with posted pay, company pages and employer news through Apify or Treg after your yes for each run. No LinkedIn profile scraping and no lookups of people.
- Ideas for the ability list drew on these skills on skills.sh, checked 8 December 2026: job-description-analyzer and cover-letter-generator in paramchoudhary/resumeskills, and tailored-resume-generator in composiohq/awesome-claude-skills.
- 21 tests, 8 of them safety tests.
