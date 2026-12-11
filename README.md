# n8n workflows

AI support workflows built in n8n (n8n Cloud, version 3.5.6) on the Jira Service Management queue of lakant.io (project IDAD).
IDAD holds test tickets: lakant.io never had clients, so nothing here has handled customer traffic.

## Workflows

| File | What it does | Status |
|---|---|---|
| `workflows/support-triage-1-jira-idad.json` | New IDAD ticket -> Claude triage (severity, area, provider, missing info, draft reply, Tier 2 repro pack) -> labels and internal Jira comments | Published 2026-12-11, tested on 4 tickets |
| `workflows/support-triage-2-proactive-health-check.json` | Weekdays 08:31 -> checks each index delivery (late series, weights sum, constituent count) -> opens a `proactive` IDAD ticket per new problem, one per index and check; workflow 1 then triages it | Not published (simulated feed), tested 2026-12-11 |
| `workflows/support-triage-3-weekly-product-digest.json` | Mondays 08:47 -> IDAD tickets of the last 7 days with workflow 1's labels -> Claude groups them into recurring pain points (2+ tickets, same cause) with one ask for Product each -> GitHub issue labelled `product-feedback` | Not published, tested 2026-12-11 (issue #1) |

## Import

1. In n8n: **Create workflow > ... > Import from File**, pick the JSON.
2. Create the credentials and select them in the nodes: **Jira SW Cloud API** (Atlassian email, API token, site URL), **Anthropic** (API key) and, for workflow 3, **GitHub** (OAuth2).
3. Workflow 1: publish. n8n registers a Jira webhook on `jira:issue_created`, filtered on `project = IDAD`.
4. Workflow 2: run it by hand. Its delivery feed is a simulated Code node (lakant.io is dormant); replace it with the delivery-status API before publishing the schedule.

No secrets are stored in this repo: the JSON names the credentials but holds no keys.

## Design choices

- All AI output goes to **internal** Jira comments (`sd.public.comment` internal) and labels. A person sends every reply.
- Confidence below 0.6 adds the label `needs-human-review`.
- Areas follow the Jira request types of IDAD; operating rules come from the Support KB of the Dust SupportTriage agent (ticket date = data date, one-month default window, weights sum to 100%).

- Workflow 2 opens tickets through the service desk API, so they enter the same queue as client tickets and get the same triage. A dedup label per index and check (`proactive-<check>-<index code>`) stops a lasting problem from opening a ticket every morning.

- Workflow 3 takes its counts from workflow 1's labels, not from the model; Claude only groups tickets and writes the asks. It also reports where the triage looks wrong, which feeds back into workflow 1's prompt.

Test history: `docs/test-log.md`.
