# VCIO Ops — Monitoring

## Scheduled workflows (GitHub Actions)

| Workflow | File | Cadence | Probes |
|---|---|---|---|
| VPS Health Check | `.github/workflows/health-check.yml` | */5 min | n8n-main `/login`, n8n-main Intake webhook, rustdesk-relay VPS (IP direct) |
| healthz-monitor | `.github/workflows/healthz-monitor.yml` | */5 min | n8n-main `/healthz` (expects HTTP 200 + `status: ok`) |

Alert channel: GitHub's failed-workflow notifications, sent to the repo owner.
These run on GitHub's infrastructure, NOT on the Hostinger VPSes — that is the
point. An outage of both VPSes simultaneously still produces an alert here.
Do not move these into n8n: the monitor would die with the thing it watches.

## The 60-day inactivity constraint

GitHub automatically disables scheduled workflows after 60 days of repository
inactivity (no pushes). This repo hosts workflows only and receives no feature
commits, so the timer must be reset deliberately.

- Last reset: 2026-12-25 (the commit that added this doc).
- Next expiry if nothing is pushed: ~2027-02-23.
- If a workflow shows "disabled" on the Actions tab: re-enable it there, then
  push any commit to restart the 60-day clock.
- Long-term fix (decision pending): an automated heartbeat commit (~every 30
  days) from outside GitHub so the repo never goes quiet.
