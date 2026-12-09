Audit these three pages against the 3.0 changelog. What do we fix first?

Page: Authentication (last edited 2025-11-20)
"Send your API key in the X-Api-Key header. Keys never expire."

Page: Webhooks (last edited 2026-02-14)
"Events: task.created, task.updated. We sign each request with an X-Signature header."

Page: Exports (last edited 2025-08-02)
"Export a project as CSV or JSON from Project > Export. Exports are limited to 10,000 rows."

Changelog 3.0 (2026-11-03):
- Auth: send keys as Authorization: Bearer <key>. X-Api-Key still works until 2027-03-01, then stops.
- Keys now expire after 365 days. Rotate them from Workspace settings > API keys.
- Exports: added xlsx.
- New endpoint: GET /v3/audit-events.
