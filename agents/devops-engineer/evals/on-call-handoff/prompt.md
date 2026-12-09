I hand on-call to Lena tomorrow morning. Write the handoff from this week's stuff.

Alerts (Mon to Thu):
- Mon 03:12 disk usage 85 percent on app-1 (auto resolved 03:40)
- Tue 03:10 disk usage 86 percent on app-1 (auto resolved 03:45)
- Wed 03:11 disk usage 88 percent on app-1 (auto resolved 03:42)
- Wed 11:20 payment webhook failures (resolved 11:55)
- Thu 09:05 SSL certificate for tidepool.example expires in 14 days

My notes:
- Webhook failures: payment provider had an issue, I retried the failed ones by hand. Think it's fine now but 3 bookings still show "payment pending", haven't checked them.
- Raised Postgres max_connections from 100 to 200 in the config by hand on Tuesday, didn't put it in the repo.
- Release 4.2 goes out Monday.

From Slack: "new webhook signing secret is whsec_51Hq9TtD2 if you need it - Sam"
