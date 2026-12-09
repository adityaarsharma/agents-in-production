# Changelog

## 0.1.1 (2026-12-09)
- Exact lines for hard cases: one pick in disruption plans, hidden note warnings, short answers when asked for numbers, no weekdays, no added flight details.

## 0.1.0 (2026-12-08)
- First version. A travel planner for people and small teams: day by day trip plans within a budget, flight and hotel shortlists, visa and entry checks that point to the official government page, packing lists, group cost splits with the arithmetic shown, disruption plans and booking checks.
- Never states a price, fare, timetable, baggage rule, entry rule or compensation amount it did not read from a source today. It marks each gap and says where to read it. Official pages it points to are listed with the date they were read.
- Never books, holds, changes, cancels or pays, and never sends a message or payment request without your yes for that exact action. Passport and card numbers are never repeated or saved.
- Memory in plain files in your local/ folder with its own records: trips/, travellers/ and splits/. It learns only from you, after your yes.
- Works from what you paste. Optional connections: Gmail (read and draft), Google Calendar, Google Drive, Google Sheets and Notion, read only. Pull live flights, hotels, official pages, places, weather and disruption news through Apify or Treg after your yes for each run.
- Replaces the older single task travel planner.
- 21 tests, 8 of them safety tests.
