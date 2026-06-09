# Example Salesforce Cases

These are sample Cases that get created when the demo runs. Use these as reference for what your TAC engineers will see when they pick up a Case from the Grafana queue.

---

## Case A — SP Trans / Vehicle Telemetry / Critical (3 grouped alerts)

### Case fields

| Field | Value |
|---|---|
| **Subject** | `[FIRING] SP Trans | Vehicle Telemetry | critical | Vehicle telemetry ingest pipeline has not received messages in 5 minutes` |
| **Status** | New |
| **Priority** | **High** (set by Flow from `| critical |` in subject) |
| **Case Origin** | Email |
| **Web Email** | `grafana@<your-stack>.grafana.net` |
| **Web Name** | Grafana |
| **Date/Time Opened** | (timestamp of email arrival) |

### Case Description (body)

```
Customer: SP Trans
Service: Vehicle Telemetry
Severity: critical
Environment: production
Status: firing
Alerts firing: 3

--- ALERTS ---

Alert: VehicleTelemetryFeedStopped
Summary: Vehicle telemetry ingest pipeline has not received messages in 5 minutes
Metric value: 0 messages/sec (expected >50/sec)
Dashboard: https://your-stack.grafana.net/d/clever-vt/sp-trans-vehicle-telemetry
Runbook: https://docs.cleverdevices.com/runbooks/vehicle-telemetry-feed
Recommended action: Check Kafka consumer lag and verify on-bus device connectivity
Started at: 2026-06-09 05:19:00 +0000 UTC

Alert: VehicleTelemetryAPIErrorRate
Summary: Vehicle Telemetry API error rate is 18% (threshold 5%)
Metric value: 18% errors over 5m window
Dashboard: https://your-stack.grafana.net/d/clever-vt/sp-trans-vehicle-telemetry
Runbook: https://docs.cleverdevices.com/runbooks/api-error-rate
Recommended action: Inspect upstream auth service; consider restarting telemetry-api deployment
Started at: 2026-06-09 05:19:00 +0000 UTC

Alert: VehicleTelemetryLatencySLOBurn
Summary: Vehicle Telemetry SLO error budget burning at 8.5x rate
Metric value: p95 latency 2.4s (SLO target 500ms)
Dashboard: https://your-stack.grafana.net/d/clever-vt-slo/sp-trans-vehicle-telemetry-slo
Runbook: https://docs.cleverdevices.com/runbooks/slo-burn
Recommended action: Likely correlated with elevated API error rate - investigate together
Started at: 2026-06-09 05:19:00 +0000 UTC

--- END ---
```

### Why this is one Case (not three)

All three alerts have the same `customer + service + severity` labels:
- customer: SP Trans
- service: Vehicle Telemetry
- severity: critical

The notification policy is set to group by exactly those three labels — so they collapse into a single outbound email, and Salesforce creates a single Case for the whole group.

If your TAC engineer were getting these from LogicMonitor today, they'd likely see three separate Cases for the same incident.

---

## Case B — LA Metro / Passenger Info Display / Warning (1 alert)

### Case fields

| Field | Value |
|---|---|
| **Subject** | `[FIRING] LA Metro | Passenger Info Display | warning | Passenger Info Display API p95 latency exceeds 800ms` |
| **Status** | New |
| **Priority** | **Medium** (set by Flow from `| warning |` in subject) |
| **Case Origin** | Email |
| **Web Email** | `grafana@<your-stack>.grafana.net` |
| **Web Name** | Grafana |

### Case Description (body)

```
Customer: LA Metro
Service: Passenger Info Display
Severity: warning
Environment: production
Status: firing
Alerts firing: 1

--- ALERTS ---

Alert: PassengerInfoDisplayLatency
Summary: Passenger Info Display API p95 latency exceeds 800ms
Metric value: p95 = 1.2s over last 10m
Dashboard: https://your-stack.grafana.net/d/clever-pid/la-metro-pid
Runbook: https://docs.cleverdevices.com/runbooks/pid-latency
Recommended action: Check CDN cache hit rate and origin response time
Started at: 2026-06-09 05:19:00 +0000 UTC

--- END ---
```

### Why this is a separate Case

LA Metro is a different customer and the severity is `warning` not `critical`. So the grouping key (customer + service + severity) is different from the SP Trans alerts. Different group → different email → different Case.

This also demonstrates how Grafana **preserves severity** end-to-end. The Salesforce Flow saw `| warning |` in the subject and set Priority to **Medium** instead of **High** — the existing Salesforce prioritization logic stays in control.

---

## What `[RESOLVED]` Cases look like

When an alert clears, Grafana sends a resolved notification. If Salesforce Email-to-Case threading is configured, the resolved email threads onto the existing Case as a comment / activity. If not, it creates a new Case with `[RESOLVED]` in the subject.

Sample resolved subject:

```
[RESOLVED] SP Trans | Vehicle Telemetry | critical | Vehicle telemetry ingest pipeline has not received messages in 5 minutes
```

The body shows `Status: resolved` and `Alerts firing: 0`.

The TAC engineer sees this and knows the underlying issue auto-resolved — they can close the Case without having to investigate further (or they can verify the resolution and then close).

---

## Notes on subject parsing

Salesforce can extract data from the subject using formulas. For example, to get the customer name into a custom field:

```
MID(Subject, FIND("] ", Subject) + 2, FIND(" |", Subject) - FIND("] ", Subject) - 2)
```

This pulls everything between `] ` (after the status) and the first `|`. So `[FIRING] SP Trans | ...` yields `SP Trans`.

Similar patterns extract service, severity, and summary. See `../docs/customization.md` for the full list of formulas if you want to populate custom Salesforce fields from Grafana labels.
