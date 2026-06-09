# Notification Policy — Routing and Grouping for Salesforce

This is the policy that controls **which alerts go to Salesforce**, **how they're grouped into single cases**, and **how often reminder notifications are sent**.

## What it looks like in Grafana

Under your existing default notification policy, you add a **nested child policy** with these settings:

| Setting | Value | Why |
|---|---|---|
| Label matcher | `customer =~ .+` | Only alerts that have a `customer` label get routed here. Everything else falls through to the default policy. |
| Contact point | `Salesforce Email-to-Case` | The email contact point we configured with the subject + message templates. |
| Group by | `customer`, `service`, `severity` | Alerts with the same customer + service + severity get bundled into one Salesforce case. |
| Group wait | `1m` | Wait 1 minute after the first alert in a group fires before sending — lets related alerts bunch up. |
| Group interval | `5m` | If new alerts join the same group, wait 5 minutes before sending an update. |
| Repeat interval | `24h` | If the same group is still firing, only re-send the notification once per 24 hours. |
| Continue matching subsequent siblings | OFF | Once an alert matches this policy, stop. Don't also route it elsewhere. |

## Why this design

### Grouping by customer + service + severity

If a Vehicle Telemetry incident causes multiple symptoms (feed stopped, API errors, latency spike), they all share `customer=Tenant Alpha`, `service=Vehicle Telemetry`, `severity=critical` — so they collapse into a single Salesforce case. Your TAC engineer sees one case with all the related signal, not three separate cases for the same incident.

### Repeat interval = 24 hours

This is the key setting that replaces LogicMonitor's reminder-spam pattern. As long as an alert is still firing, Grafana won't re-send the notification until 24 hours have passed. No duplicate cases for the same ongoing incident.

When the incident resolves, you get a `[RESOLVED]` follow-up email that threads onto the existing case via Salesforce Email-to-Case threading.

### Label matcher `customer =~ .+`

This means "any alert that has a `customer` label" routes through this policy. The regex `.+` matches any non-empty value. Alerts without a `customer` label (e.g., infrastructure alerts, integration alerts) fall through to your existing default policy and are unaffected.

## Equivalent configuration (for reference)

This is roughly what the policy looks like in Grafana's underlying provisioning format (you don't need to edit this — the UI handles it):

```yaml
routes:
  - object_matchers:
      - ["customer", "=~", ".+"]
    receiver: Salesforce Email-to-Case
    group_by:
      - customer
      - service
      - severity
    group_wait: 1m
    group_interval: 5m
    repeat_interval: 24h
    continue: false
```

## Where to set this up

See `setup-grafana.md` for the UI walkthrough — section "Add nested notification policy".
