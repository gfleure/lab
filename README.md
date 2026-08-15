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

## Status

n8n stack is running. Rev ops workflows (HubSpot/GitHub/Slack/Supabase) are
still being defined/built.
