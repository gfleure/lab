# lab

A rev ops automation system tying together HubSpot, n8n, GitHub, Slack, and Supabase.

## Overview

This project connects the following systems:

- **HubSpot** — CRM source of truth for contacts/deals/pipeline
- **n8n** — workflow orchestration between the other systems
- **GitHub** — dev workflow integration
- **Slack** — notifications / human-in-the-loop actions
- **Supabase** — data store

## n8n stack

`compose.yml` runs the self-hosted n8n stack (originally installed via n8n's
`get-n8n.sh`), including:

- **n8n** — the workflow engine / UI, on `localhost:5678`
- **runners** — executes Code nodes
- **sandbox-api / sandbox-runner-1 / sandbox-certs** — sandboxed Docker-in-Docker
  code execution service backing n8n's AI features
- **searxng** — internal-only web search used by n8n's AI features

### Running it

```bash
cp .env.example .env   # fill in real values — .env is gitignored
docker compose up -d
```

Then open `http://localhost:5678`.

Third-party credentials (HubSpot, Slack, GitHub, Supabase) are added through
n8n's own encrypted credential store in the UI, not via `.env`.

## Workflows

Exported n8n workflow JSON lives in `n8n/workflows/` for version control.
The live copy in the running n8n instance is the source of truth; these are
backups/history, re-importable via n8n's UI or REST API.

- **`hubspot-deal-stage-to-slack.json`** — polls HubSpot deals every 5
  minutes (`Schedule Trigger` → `HTTP Request` to the HubSpot v3 deals API),
  diffs each deal's stage against the last-seen value (kept in n8n's
  workflow static data — no external store needed), and posts a message to
  the `#tiger-team-deals` Slack channel for any real stage change. Skips a
  deal's first-ever sighting so it doesn't flood Slack on a fresh run.
  - HubSpot auth: private app token (`crm.objects.deals.read` scope only —
    read-only by design), sent as a Bearer header via a generic
    `HTTP Header Auth` credential (the classic n8n HubSpot node uses an
    older HubSpot API shape and was dropped in favor of calling the v3 API
    directly).
  - Slack auth: bot token with `chat:write`, via n8n's native Slack node.

## Status

n8n stack is running. First rev ops workflow (HubSpot deal stage → Slack)
is built and active. GitHub/Supabase integrations not started yet.
