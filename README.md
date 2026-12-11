# n8n workflows

AI support workflows built in n8n (n8n Cloud, version 3.5.6) on the Jira Service Management queue of lakant.io (project IDAD).
IDAD holds test tickets: lakant.io never had clients, so nothing here has handled customer traffic.

## Workflows

| File | What it does | Status |
|---|---|---|
| `workflows/support-triage-1-jira-idad.json` | New IDAD ticket -> Claude triage (severity, area, provider, missing info, draft reply, Tier 2 repro pack) -> labels and internal Jira comments | Published 2026-12-11, tested on 4 tickets |

## Import

1. In n8n: **Create workflow > ... > Import from File**, pick the JSON.
2. Create two credentials and select them in the nodes: **Jira SW Cloud API** (Atlassian email, API token, site URL) and **Anthropic** (API key).
3. Publish. n8n registers a Jira webhook on `jira:issue_created`, filtered on `project = IDAD`.

No secrets are stored in this repo: the JSON names the credentials but holds no keys.

## Design choices

- All AI output goes to **internal** Jira comments (`sd.public.comment` internal) and labels. A person sends every reply.
- Confidence below 0.6 adds the label `needs-human-review`.
- Areas follow the Jira request types of IDAD; operating rules come from the Support KB of the Dust SupportTriage agent (ticket date = data date, one-month default window, weights sum to 100%).

Test history: `docs/test-log.md`.
