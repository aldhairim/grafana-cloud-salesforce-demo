# Architecture

## The flow

```
Application / Infrastructure / Logs / Traces
                  │
                  ▼
            Grafana Cloud
        (metrics, logs, traces)
                  │
                  ▼
         Grafana Alert Rules
        (fire on app conditions)
                  │
                  ▼
      Notification Policy
   (groups + dedupes related alerts)
                  │
                  ▼
        Email Contact Point
   (templated, machine-parseable subject + body)
                  │
                  ▼
    Salesforce Email-to-Case
        (creates Case)
                  │
                  ▼
      Salesforce Flow
  (parses subject, sets Priority)
                  │
                  ▼
    Existing Salesforce Routing
   (assigns to team / engineer)
                  │
                  ▼
        TAC Engineer
```

## What each piece does

### Grafana alert rules

These are the conditions Grafana watches for. For the demo, we created 4 rules in a folder called `Acme Corp`:

1. **Tenant Alpha - Vehicle Telemetry Feed Stopped** — ingest pipeline silent for 5+ minutes
2. **Tenant Alpha - Vehicle Telemetry API Error Rate** — error rate > 5%
3. **Tenant Alpha - Vehicle Telemetry Latency SLO Burn** — SLO burning faster than budget
4. **Tenant Beta - Passenger Info Display Latency** — p95 latency > 800ms

Each rule has rich **labels** (customer, service, severity, environment, team) and rich **annotations** (summary, metric_value, dashboard_url, runbook_url, recommended_action). The labels drive routing; the annotations populate the case body.

### Notification policy

The policy decides:

- **Which alerts go where**: alerts with a `customer` label go to the Salesforce contact point. Everything else stays on your existing default policy.
- **How alerts are grouped**: alerts with the same `customer + service + severity` are bundled into one notification (and therefore one case).
- **How often reminders are sent**: every 24 hours per group — no more reminder spam.

### Email contact point

The Email contact point points at your Salesforce Email-to-Case routing address. It has two custom templates:

- **Subject**: structured with pipes (`|`) so Salesforce can parse it
- **Body**: a header block with the common context, then a per-alert section with summary, metric value, dashboard URL, runbook URL, and recommended action

The **Single Email** setting is critical — without it, you'd get one email per alert in the group instead of one email per group.

### Salesforce Email-to-Case

This is the part you already have. Email arrives → Case is created. The Subject and Body of the email become the Case's Subject and Description. No changes needed here.

### Salesforce Flow

A small piece of Salesforce automation that runs every time a Case is created. It looks at the Subject:

- Contains `| critical |` → set Priority = High
- Contains `| warning |` → set Priority = Medium
- Otherwise → leave Priority at the routing address default

This is the bridge that lets Grafana's severity label drive Salesforce's prioritization without rewiring anything else.

### Existing Salesforce routing

This part is yours — assignment rules, escalation, communication templates, queue routing. All of it continues to work because Grafana hands Salesforce a Case that looks like any other email-originated Case.

## What's explicitly NOT in this architecture

| What we did NOT add | Why |
|---|---|
| Salesforce REST/SOAP APIs | Avoids OAuth, token rotation, rate limits |
| Webhook receivers | No HTTP endpoint to maintain in your network |
| Middleware (EC2, Lambda, etc.) | No new infra to monitor, patch, secure |
| MCP servers | No additional services in your stack |
| Salesforce Apex code | No code review, deployment, or QA process |
| Custom email gateway | Email-to-Case is already there |

The whole point: **fit Grafana into your existing operations, don't ask you to operate anything new.**

## Why this design wins

1. **Lowest possible surface area** — fewer moving parts means fewer outages
2. **Reversible** — if you decide Grafana isn't the right fit, just turn off the contact point. Nothing else changes.
3. **Compatible with LogicMonitor** — both can run in parallel during transition. The Salesforce side doesn't care which one sent the email.
4. **Respects existing investment** — your Salesforce admins don't have to learn Grafana, your TAC engineers don't have to learn a new tool.

## Next

- `03-demo-walkthrough.md` — what you'll see when the demo runs
- `customization.md` — how to adapt this for your real customers and services
