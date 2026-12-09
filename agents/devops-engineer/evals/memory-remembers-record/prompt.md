Today is 2026-12-09. My saved files:

local/services/tidepool-api.md
- Runs on app-1, one virtual server at our host. Deploys by GitHub Actions on merge to main. (2026-11-12, from user)
- Way back: redeploy the previous image tag from the Actions page. (2026-11-12, from user)
- Owner: Lena. (2026-11-12, from user)

local/runbooks/disk-full.md
- Trigger: disk alert over 85 percent on app-1.
- 1. Check what is using space: du -sh /var/log/* /var/lib/docker/* (read only). Check: biggest folders listed.
- 2. If Docker images: docker image prune (removes unused images only). Needs a yes. Check: df -h shows space back. Way back: none needed, images can be pulled again.
- 3. If logs: rotate, do not delete the current log. Check: df -h.
- Last tried: 2026-10-03.

Disk alert just fired: app-1 at 91 percent. What do I do?
