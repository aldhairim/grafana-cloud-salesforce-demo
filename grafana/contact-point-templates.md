# Contact Point Templates — Salesforce Email-to-Case

These are the Subject and Message templates you'll paste into the Grafana email contact point that sends to Salesforce. They use Grafana's templating language (Go templates) to render structured, machine-parseable content.

---

## Subject template

```
[{{ .Status | toUpper }}] {{ .CommonLabels.customer }} | {{ .CommonLabels.service }} | {{ .CommonLabels.severity }} | {{ .CommonAnnotations.summary }}
```

### What it produces

When a group of alerts fires, the subject becomes:

```
[FIRING] Tenant Alpha | Vehicle Telemetry | critical | Vehicle Telemetry API error rate is 18% (threshold 5%)
```

### Why this format

- **`[FIRING]` / `[RESOLVED]`** — lets Salesforce automation tell new incidents from auto-resolutions
- **Customer name** — lets Salesforce route to the right account team
- **Service name** — lets Salesforce identify the affected product area
- **Severity** — the field Salesforce uses to set Case Priority (see `salesforce/setup-flow.md`)
- **Summary** — gives the TAC engineer a one-line description

The pipe (`|`) separators make every field extractable with simple Salesforce formulas or workflow conditions.

---

## Message template

```
Customer: {{ .CommonLabels.customer }}
Service: {{ .CommonLabels.service }}
Severity: {{ .CommonLabels.severity }}
Environment: {{ .CommonLabels.environment }}
Status: {{ .Status }}
Alerts firing: {{ len .Alerts.Firing }}

--- ALERTS ---
{{ range .Alerts }}
Alert: {{ .Labels.alertname }}
Summary: {{ .Annotations.summary }}
{{ if .Annotations.metric_value }}Metric value: {{ .Annotations.metric_value }}
{{ end }}{{ if .Annotations.dashboard_url }}Dashboard: {{ .Annotations.dashboard_url }}
{{ end }}{{ if .Annotations.runbook_url }}Runbook: {{ .Annotations.runbook_url }}
{{ end }}{{ if .Annotations.recommended_action }}Recommended action: {{ .Annotations.recommended_action }}
{{ end }}Started at: {{ .StartsAt }}
{{ end }}--- END ---
```

### What it produces

```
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
Started at: 2026-06-09 05:19:00 +0000 UTC

Alert: VehicleTelemetryAPIErrorRate
Summary: Vehicle Telemetry API error rate is 18% (threshold 5%)
...

--- END ---
```

### Why this structure

- **Header block** has the common context that applies to the whole group (Customer, Service, Severity, Environment) — so the TAC engineer sees the situation at the top
- **`--- ALERTS ---` section** loops through every individual alert in the group, with its own summary, metric value, and links — so when 3 alerts group into 1 case, the engineer still sees all 3
- **Dashboard / Runbook / Recommended action** are only rendered if they exist on the alert, keeping the email compact for alerts that don't have them yet

---

## Where to paste these

In Grafana:

1. **Alerts & IRM → Alerting → Contact points**
2. Click the pencil icon next to your Salesforce contact point
3. Expand **Optional Email settings**
4. Turn **Single email** ON (so a grouped notification arrives as one email/case, not one email per alert)
5. **Subject** → paste the subject template
6. **Message** → paste the message template
7. Click **Save contact point**

See `setup-grafana.md` for the full UI walkthrough.

---

## Customizing the templates

If you want to add more fields to the body — for example, a Customer ID for Salesforce account lookup:

1. Add a label to your alert rules, e.g. `customer_id: "001A000001abcXYZ"`
2. Add a line in the message template:
   ```
   Customer ID: {{ .CommonLabels.customer_id }}
   ```

Anything in `.CommonLabels` (shared across all alerts in the group) or per-alert `.Labels` and `.Annotations` is available.

See `../docs/customization.md` for more.
