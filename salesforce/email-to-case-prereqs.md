# Salesforce Email-to-Case — Prerequisites

You almost certainly already have this set up — it's the same Email-to-Case path you use for LogicMonitor today. This file is here as a checklist in case you're setting up a new Salesforce org or a new routing address for the Grafana demo.

## What needs to be in place

1. **Email-to-Case is enabled** in your Salesforce org
2. A **routing address** is configured (the `xxx@xxx.case.salesforce.com` address you'll paste into the Grafana contact point)
3. The routing address is **verified** (Salesforce sends a confirmation email when you create it — click the link to verify)
4. The routing address has a **default Case Owner** (a user or queue that owns new cases) and a **default Case Priority** (typically Medium — the Flow we build later overrides this based on subject)

## How to check / configure

1. **Setup → Email-to-Case** (in Setup, search "Email-to-Case")
2. Confirm:
   - "Enable Email-to-Case" is checked
   - "Enable On-Demand Service" is checked (lets Salesforce receive emails without needing an on-prem agent)
3. Under **Routing Addresses**, find the address you want to use for Grafana
4. Click the address — confirm:
   - **Verified**: Yes
   - **Default Case Owner**: set
   - **Default Case Priority**: Medium (or whatever you want as the fallback)
   - **Default Case Origin**: typically `Email`

## Recommended: separate routing address for Grafana

If you want clean separation between LogicMonitor cases and Grafana cases (for reporting, dashboards, or to test without affecting prod):

1. Setup → Email-to-Case → Routing Addresses → **New**
2. Name it `Grafana Cloud Alerts`
3. Email Address: a name like `grafana-alerts` (Salesforce assigns the full address)
4. Verify the address (check the email at that address and click the link)
5. Use this new routing address as the destination in Grafana's contact point

This way you can build reports filtered by **Web Email** or **Routing Address** to see exactly what's coming from Grafana.

## What Salesforce auto-populates from each email

When a Grafana email arrives, Salesforce automatically sets:

| Field | Source | Example |
|---|---|---|
| **Subject** | Email subject | `[FIRING] Tenant Alpha | Vehicle Telemetry | critical | ...` |
| **Description** | Email body | The full templated body |
| **Web Email** | Sender address | `grafana@your-stack.grafana.net` |
| **Web Name** | Sender display name | `Grafana` |
| **Case Origin** | Routing config | `Email` |
| **Status** | Routing config | `New` |
| **Priority** | Routing default | `Medium` (overridden by the Flow we build) |
| **Owner** | Routing default | The user/queue you set |
| **Date/Time Opened** | Email received time | Current timestamp |

Any of these can be used by your existing routing, assignment, and prioritization rules.

## Next step

Once Email-to-Case is confirmed working, build the severity → priority Flow:
- See `setup-flow.md`
