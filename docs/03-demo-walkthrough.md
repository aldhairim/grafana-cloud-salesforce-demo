# Demo Walkthrough — What You'll See

This document walks through what happens when the demo is running and the alerts fire. Use it to talk through the demo with stakeholders, or as a script for a screen recording.

## The setup

- **4 alert rules** in the `Acme Corp` folder, all firing at once
- **1 notification policy** routing any alert with a `customer` label to Salesforce
- **1 email contact point** sending to Salesforce Email-to-Case
- **1 Salesforce Flow** mapping subject severity to Case Priority

## What happens when the alerts fire

### Step 1 — Grafana evaluates the rules (60-second cycle)

Each rule's query evaluates. The conditions are designed to always evaluate as "firing":

| Rule | Why it fires |
|---|---|
| Vehicle Telemetry Feed Stopped | Query returns 0 (< threshold of 1 = firing) |
| Vehicle Telemetry API Error Rate | Query returns 18 (> threshold of 5 = firing) |
| Vehicle Telemetry Latency SLO Burn | Query returns 0.85 (> threshold of 0.1 = firing) |
| Tenant Beta Passenger Info Display | Query returns 1200 (> threshold of 800 = firing) |

In a real deployment, these queries would be looking at actual Prometheus metrics, Loki logs, or Tempo traces — but for the demo, they're hard-coded so they fire reliably.

### Step 2 — Notification policy groups the alerts

The policy is set to **group by** `customer + service + severity` with a **group wait** of 1 minute. So after the first alert fires, Grafana waits up to 1 minute for related alerts to join the same group.

After the wait window:

| Group | Members |
|---|---|
| Tenant Alpha / Vehicle Telemetry / critical | 3 alerts (Feed Stopped, API Error Rate, SLO Burn) |
| Tenant Beta / Passenger Info Display / warning | 1 alert (Latency) |

Two groups → two outbound emails.

### Step 3 — The contact point sends the emails

Each group becomes one email to Salesforce. The subject and body are rendered from the templates we configured.

**Tenant Alpha email:**

```
Subject: [FIRING] Tenant Alpha | Vehicle Telemetry | critical | Vehicle telemetry ingest pipeline has not received messages in 5 minutes

Body:
Customer: Tenant Alpha
Service: Vehicle Telemetry
Severity: critical
Environment: production
Status: firing
Alerts firing: 3

--- ALERTS ---

Alert: VehicleTelemetryFeedStopped
Summary: Vehicle telemetry ingest pipeline has not received messages in 5 minutes
Metric value: 0 messages/sec (expected >50/sec)
Dashboard: https://your-stack.grafana.net/d/tenant-alpha-telemetry/tenant-alpha-telemetry
Runbook: https://docs.example.com/runbooks/vehicle-telemetry-feed
Recommended action: Check Kafka consumer lag and verify on-bus device connectivity

Alert: VehicleTelemetryAPIErrorRate
Summary: Vehicle Telemetry API error rate is 18% (threshold 5%)
Metric value: 18% errors over 5m window
Dashboard: https://your-stack.grafana.net/d/tenant-alpha-telemetry/tenant-alpha-telemetry
Runbook: https://docs.example.com/runbooks/api-error-rate
Recommended action: Inspect upstream auth service; consider restarting telemetry-api deployment

Alert: VehicleTelemetryLatencySLOBurn
Summary: Vehicle Telemetry SLO error budget burning at 8.5x rate
Metric value: p95 latency 2.4s (SLO target 500ms)
Dashboard: https://your-stack.grafana.net/d/tenant-alpha-telemetry-slo/tenant-alpha-telemetry-slo
Runbook: https://docs.example.com/runbooks/slo-burn
Recommended action: Likely correlated with elevated API error rate - investigate together

--- END ---
```

**Tenant Beta email:**

```
Subject: [FIRING] Tenant Beta | Passenger Info Display | warning | Passenger Info Display API p95 latency exceeds 800ms

Body:
Customer: Tenant Beta
Service: Passenger Info Display
Severity: warning
Environment: production
Status: firing
Alerts firing: 1

--- ALERTS ---

Alert: PassengerInfoDisplayLatency
Summary: Passenger Info Display API p95 latency exceeds 800ms
Metric value: p95 = 1.2s over last 10m
Dashboard: https://your-stack.grafana.net/d/tenant-beta-portal/tenant-beta-portal
Runbook: https://docs.example.com/runbooks/pid-latency
Recommended action: Check CDN cache hit rate and origin response time

--- END ---
```

### Step 4 — Salesforce Email-to-Case creates the Cases

Salesforce receives each email and creates a Case. The default Priority is whatever your routing address default is (typically Medium).

At this point:
- **Case A**: Tenant Alpha / Vehicle Telemetry / critical — Priority = Medium (default)
- **Case B**: Tenant Beta / Passenger Info Display / warning — Priority = Medium (default)

### Step 5 — The Flow sets Priority based on severity

The instant the Case is created, the Flow runs. It checks the Subject:

| Case | Subject contains | Flow action |
|---|---|---|
| Case A | `| critical |` | Set Priority = High |
| Case B | `| warning |` | Set Priority = Medium |

Final state:

- **Case A**: Tenant Alpha / Vehicle Telemetry / critical — Priority = **High** ✅
- **Case B**: Tenant Beta / Passenger Info Display / warning — Priority = **Medium** ✅

### Step 6 — Existing Salesforce routing takes over

From this point forward, the Cases look like any other email-originated Case. Your existing assignment rules, escalation rules, and communication templates all work the same way.

## The talking points for stakeholders

When walking a stakeholder through the demo, hit these in order:

1. **Show the firing alerts in Grafana** — point at the 4 rules in the Acme Corp folder, all in "Firing" state. Highlight that two of them are critical (Tenant Alpha) and one is warning (Tenant Beta).

2. **Show the Salesforce queue** — two new Cases, not four. *"This is the grouping in action. Three Tenant Alpha alerts collapsed into one Case. No duplicates."*

3. **Open the Tenant Alpha Case** — show:
   - The subject line: `[FIRING] Tenant Alpha | Vehicle Telemetry | critical | ...`
   - The Priority is **High** — *"Salesforce parsed the severity out of the subject and set Priority via a Flow we added. Your existing prioritization workflow."*
   - The Description with dashboard, runbook, and recommended action — *"Each Case carries enough context for the TAC engineer to start work immediately."*

4. **Open the Tenant Beta Case** — show:
   - Subject contains `| warning |`
   - Priority is **Medium** — *"Different severity, different Priority. The Salesforce side gets to decide how to prioritize — Grafana just provides the signal."*

5. **Frame the architecture** — *"Nothing here is API-based. No webhooks. No middleware. It's the same Email-to-Case path you already run for LogicMonitor. Grafana plugs into it instead of replacing it."*

6. **The 24-hour repeat suppression** — *"As long as these alerts keep firing, we won't get duplicate cases. The dedupe happens before the email ever hits Salesforce."*

## What you'll demo if you re-trigger

If you pause the rules and unpause them later (or change a query so they resolve and re-fire), you'll see:

- `[RESOLVED]` email → may thread onto existing Case via Email-to-Case threading
- New `[FIRING]` email → new Case with Priority set

This proves the resolved/firing lifecycle works — important for TAC engineers who want to know when alerts auto-resolve.

## Next

- `customization.md` — adapt this for your real customers, services, and metrics
- `../examples/example-cases.md` — full text of example Cases
