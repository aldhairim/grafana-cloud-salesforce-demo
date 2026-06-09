# Acme Corp — Grafana Cloud + Salesforce Email-to-Case Demo

This repository documents and provides the artifacts to recreate a working demo that integrates **Grafana Cloud alerting** with **Salesforce Email-to-Case**, designed for Acme Corp' Technical Assistance Center (TAC).

## What it does

```
Grafana Alert
  → Email Contact Point (templated)
  → Salesforce Email-to-Case
  → Salesforce Flow (severity → Priority)
  → Existing Salesforce routing
  → TAC Engineer
```

Grafana fires an alert. Grafana sends a templated email to your existing Salesforce Email-to-Case routing address. Salesforce creates a Case, sets the Priority based on the severity in the subject, and routes it to the right engineer using **your existing workflows**.

No Salesforce APIs. No webhooks. No middleware. Same email pattern you already use for LogicMonitor.

## What problems it solves

| Problem | How |
|---|---|
| **Duplicate Salesforce cases** from monitoring tools that re-send reminders | Grafana groups related alerts and only re-sends once per 24h |
| **Alert noise** flooding TAC queues | Notification policies + grouping reduce volume |
| **Infrastructure-only alerts** that don't tell you about customer experience | App-level alerts on metrics, logs, traces, and SLOs |
| **Generic cases** with no useful context | Templated email body with dashboard, runbook, and recommended action |
| **Flattened priority** ("everything's critical") | Severity flows end-to-end; Salesforce sets Priority based on it |

## Repository structure

```
grafana-cloud-salesforce-demo/
├── README.md                          ← you are here
├── docs/
│   ├── 01-overview.md                 The customer problem and why this design
│   ├── 02-architecture.md             Technical architecture, what each piece does
│   ├── 03-demo-walkthrough.md         What to expect when alerts fire
│   └── customization.md               Adapt for your real customers and services
├── grafana/
│   ├── alert-rules.json               4 sample alert rules (importable)
│   ├── notification-policy.md         Routing and grouping config
│   ├── contact-point-templates.md     Subject + body templates
│   └── setup-grafana.md               UI walkthrough
├── salesforce/
│   ├── email-to-case-prereqs.md       What needs to exist in Salesforce
│   ├── setup-flow.md                  Build the severity-to-priority Flow
│   └── flow-metadata-export.md        Export the Flow as XML (optional)
└── examples/
    ├── example-cases.md               Sample Salesforce Case content
    └── screenshots/                   Drop screenshots here
```

## Where to start

If you're new to this project, read in this order:

1. **`docs/01-overview.md`** — what problem this solves and why
2. **`docs/02-architecture.md`** — the technical design
3. **`docs/03-demo-walkthrough.md`** — what the demo looks like running

Then to recreate it in your own environment:

4. **`grafana/setup-grafana.md`** — Grafana side
5. **`salesforce/email-to-case-prereqs.md`** — Salesforce prerequisites
6. **`salesforce/setup-flow.md`** — Build the Salesforce Flow

To adapt for your real customers and services:

7. **`docs/customization.md`** — swap fictional examples for your real ones

## How long does setup take

- Grafana side: **~15 minutes** (folder + contact point + policy + 4 rules)
- Salesforce side: **~10 minutes** (verify Email-to-Case, build the Flow)
- Verification: **~5 minutes** (fire test alerts, confirm Cases appear)

Total: **~30 minutes** from zero to a working demo.

## Key design principles

1. **No new infrastructure to operate.** Email-to-Case is built into Salesforce; Grafana Cloud is managed. There's nothing to deploy, patch, monitor, or page on.

2. **Reversible.** If you decide Grafana isn't the right fit, disable the contact point. Everything else continues working.

3. **LogicMonitor-compatible.** Both can run in parallel during transition. The Salesforce side doesn't care which one sent the email.

4. **Respects existing Salesforce investment.** Your routing rules, assignment workflows, case classification, escalation paths, and communication templates all continue to work unchanged.

5. **Application-focused alerts.** Not just "server down" — "vehicle telemetry feed stopped processing for Tenant Alpha."

## Demo scenario at a glance

The demo simulates a multi-symptom incident on Tenant Alpha's Vehicle Telemetry service plus a separate latency issue on Tenant Beta's Passenger Info Display. The expected outcome in Salesforce:

| Case | Customer | Service | Severity | Grouped alerts | Priority |
|---|---|---|---|---|---|
| Case A | Tenant Alpha | Vehicle Telemetry | critical | 3 | **High** |
| Case B | Tenant Beta | Passenger Info Display | warning | 1 | **Medium** |

**Two cases, not four.** Same customer + service + severity get bundled. Severity drives Priority via a small Salesforce Flow.

## Questions?

Talk to your Grafana SE. The architecture is intentionally simple, but the customization options (more severity levels, multiple routing addresses, custom labels) are flexible. Don't reinvent if the answer is already in `docs/customization.md`.
