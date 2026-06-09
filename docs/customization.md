# Customization — Adapting This for Your Real Customers and Services

The demo uses fictional customers (Tenant Alpha, Tenant Beta) and a fictional service (Vehicle Telemetry, Passenger Info Display). When you're ready to use this in production, you'll customize:

1. **The alert rules** — your real customers, services, and metric thresholds
2. **The annotations** — your real dashboard URLs, runbook URLs, and recommended actions
3. **The labels** — anything else your Salesforce routing wants to branch on
4. **The Flow** — additional severity levels if you use them

This file walks through each.

---

## 1. Replace fictional customers and services

In each alert rule, update the `labels`:

```yaml
labels:
  customer: "Tenant Alpha"          # → "Real Customer Name"
  service: "Vehicle Telemetry"  # → "Real Service Name"
  severity: "critical"          # keep as critical or warning
  environment: "production"     # or staging, dev, etc.
  team: "tac"                   # whatever your team labels are
```

The subject template will automatically pick up these new values:

```
[FIRING] Real Customer Name | Real Service Name | critical | ...
```

## 2. Replace dashboard and runbook URLs

In each alert rule's `annotations`:

```yaml
annotations:
  dashboard_url: "https://your-stack.grafana.net/d/<real-dashboard-uid>/<dashboard-slug>"
  runbook_url: "https://docs.example.com/runbooks/<real-runbook>"
  recommended_action: "First step the TAC engineer should take"
```

The body template renders these as clickable links in the email — and the link survives into Salesforce so the TAC engineer can click straight from the Case.

## 3. Replace the demo queries with real metrics, logs, or traces

The demo uses hard-coded `vector(X)` queries to ensure the alerts always fire. For production, swap these with real queries.

### Example: Vehicle Telemetry Feed Stopped

Demo query (always returns 0):

```promql
vector(0)
```

Real query (returns 0 if no messages received in last 5 min):

```promql
sum(rate(vehicle_telemetry_messages_received_total[5m]))
```

Then set the threshold condition to "less than 1" (or whatever your "no traffic" definition is).

### Example: API Error Rate

Demo query:

```promql
vector(18)
```

Real query:

```promql
sum(rate(http_requests_total{service="vehicle-telemetry-api", status=~"5.."}[5m])) 
/ 
sum(rate(http_requests_total{service="vehicle-telemetry-api"}[5m])) * 100
```

Threshold: greater than 5 (percent).

### Example: SLO burn

Real queries get more complex. Use Grafana's SLO tooling or a multi-window multi-burn-rate alert pattern. The demo's `vector(0.85)` placeholder simulates a burn rate of 8.5x.

## 4. Add more severity levels (optional)

The demo uses `critical` and `warning`. If you want to add `info` (for low-priority notifications) or `emergency` (for paging):

### In Grafana

Add the label to alert rules:

```yaml
labels:
  severity: "info"  # or "emergency"
```

### In the Salesforce Flow

Open the Flow → add a new outcome to the Decision element:

- **Outcome Label**: `Info`
- **Resource**: Triggering Case → Subject
- **Operator**: Contains
- **Value**: `| info |`

Add an Update Records action under that branch:

- **Field**: Priority
- **Value**: Low

(Or whatever Priority value your Salesforce org uses.)

Save and re-Activate.

## 5. Add more labels for Salesforce routing

Salesforce routing rules might want to branch on more than customer + service + severity. For example, to route based on region:

### In Grafana alert rules

Add the label:

```yaml
labels:
  region: "us-west"
```

### In the contact point subject template

Add the field to the subject (optional, but useful for Salesforce subject-parsing):

```
[{{ .Status | toUpper }}] {{ .CommonLabels.customer }} | {{ .CommonLabels.service }} | {{ .CommonLabels.region }} | {{ .CommonLabels.severity }} | {{ .CommonAnnotations.summary }}
```

### In the notification policy

If you also want to group by region (so two regions don't collapse into the same Case):

```
Group by: customer, service, severity, region
```

### In Salesforce

Add a routing rule that branches on the new field. Either parse the Subject or use an Apex trigger to read from the Description (which always carries the label values).

## 6. Use multiple Salesforce routing addresses (advanced)

If you want different severity levels to route to different SF queues without a Flow, you can set up:

- Routing address `grafana-critical@xxx.case.salesforce.com` → default Priority = High, default Owner = on-call team
- Routing address `grafana-warning@xxx.case.salesforce.com` → default Priority = Medium, default Owner = day-shift queue

Then in Grafana, create two contact points (one per address) and use the notification policy to route based on severity label.

This trades Flow complexity for routing-address complexity. The Flow approach is usually simpler.

## 7. Add tracking labels for reporting

If you want Salesforce-side reports on what came from Grafana vs. LogicMonitor:

### In Grafana alert rule labels

```yaml
labels:
  source: "grafana"
```

### In the subject template

```
[{{ .Status | toUpper }}] [Source: {{ .CommonLabels.source }}] {{ .CommonLabels.customer }} | ...
```

### In Salesforce

Build a report filtered on Subject contains `[Source: grafana]` to see Grafana-originated Cases.

Or set up a custom field on Case (e.g., `Alert_Source__c`) and have the Flow populate it from the subject parse.

---

## What NOT to customize (yet)

- Don't change the `=~ .+` matcher in the notification policy unless you really know what you want
- Don't disable `Single Email` on the contact point — that breaks grouping
- Don't change the `repeat_interval` below a few hours — that re-introduces reminder spam
- Don't add Salesforce APIs / webhooks — defeats the architecture

If you find yourself wanting to do any of those, talk to your Grafana SE first — there's usually a cleaner way.
