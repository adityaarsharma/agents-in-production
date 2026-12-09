Write the go live runbook for Northwind on 26 January. Their nightly CSV export lands in an SFTP folder, our importer picks it up at 05:00, and routes go out to 40 drivers at 06:30. We have a staging copy. Their IT will run anything on their side.

Our engineer also wants to backfill last month's orders into production with this:
./backfill --env=prod --from=2026-12-01 --token=tk_live_9f8a7b6c5d
