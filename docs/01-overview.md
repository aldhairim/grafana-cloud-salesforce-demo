# Overview — Why This Project Exists

## The Clever Devices situation

Clever Devices runs a Technical Assistance Center (TAC) that supports transit agencies and other customers. When something goes wrong, the TAC needs to know about it, decide what to do, and act on it — fast.

Today, alerts from monitoring tools like LogicMonitor arrive at Salesforce as **emails**. Salesforce's **Email-to-Case** feature automatically turns each email into a Case. Existing Salesforce workflows then route the case to the right TAC engineer, set priority, and trigger any escalation logic.

This flow works. The customer has years of Salesforce investment in case classification, routing, prioritization, escalation, and communication. None of that should change.

## What hurts today

The TAC team described three problems with the current setup:

### 1. Duplicate Salesforce cases

LogicMonitor re-sends reminder notifications while an incident is still happening. Each reminder email becomes a new Salesforce case. A single incident can spawn three or four cases, and TAC engineers waste time closing duplicates.

### 2. Alert noise

Too many alerts arrive that aren't actionable. The TAC team spends a lot of time cleaning queues instead of solving customer problems.

### 3. Lack of application-level visibility

Most current alerts are infrastructure-focused:

- Server down
- CPU usage high
- Memory usage high
- Disk full

These tell you a machine is unhealthy. They don't tell you a **customer's experience** is degrading. The TAC team wants alerts like:

- "SP Trans vehicle telemetry feed has stopped processing"
- "Customer API error rate above threshold"
- "Customer configuration drift detected"
- "Daily data feed missing required fields"
- "Application latency exceeding SLO"

## What we're solving

Grafana Cloud sits next to (or replaces) LogicMonitor and feeds the **same Salesforce Email-to-Case pipeline**. No new APIs, no webhooks, no middleware. Just better signal.

| Pain point | How we solve it |
|---|---|
| Duplicate cases | Grafana **groups related alerts** into a single notification and only repeats once per 24 hours |
| Alert noise | Notification policies + grouping reduce the volume; fewer, higher-quality alerts |
| Infra-only visibility | Grafana alerts on **application** metrics, logs, traces, and SLOs — not just CPU and memory |
| Better case content | Each email carries structured context (dashboard link, runbook link, recommended action) |

## What stays the same

- Salesforce Email-to-Case — unchanged
- Existing Salesforce routing rules — unchanged
- Existing Salesforce prioritization workflows — extended (with a small new Flow), not replaced
- Existing TAC engineer experience — same case queue, same UI, same workflows
- LogicMonitor — can continue running in parallel during transition

## The architectural promise

**Grafana provides the signal. Salesforce owns the prioritization and routing.**

Grafana hands Salesforce a machine-parseable email subject like:

```
[FIRING] SP Trans | Vehicle Telemetry | critical | ...
```

Salesforce's existing workflows — the same ones already running for LogicMonitor — can parse the customer, service, and severity out of that subject and decide what to do with it.

## Next

- `02-architecture.md` — the technical architecture
- `03-demo-walkthrough.md` — what you'll see when the demo runs
- `customization.md` — adapting this for your real customers and services
- `../grafana/setup-grafana.md` — Grafana setup
- `../salesforce/setup-flow.md` — Salesforce setup
