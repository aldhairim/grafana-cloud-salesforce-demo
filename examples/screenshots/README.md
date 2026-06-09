# Screenshots

Drop screenshots here that illustrate the demo flow. Useful captures:

## Grafana side

1. **Folder view** — the `Acme Corp` folder with the 4 alert rules in Firing state
2. **Alert rule detail** — one rule expanded showing labels and annotations
3. **Contact point** — the Salesforce Email-to-Case contact point with subject and message templates visible
4. **Notification policy** — the policy tree showing the nested route for `customer =~ .+`
5. **Alert state history** — graph showing the firing pattern

## Salesforce side

1. **Case queue** — showing the 2 Cases (not 4) after the demo runs
2. **Case detail — Tenant Alpha** — Priority = High, full Description visible
3. **Case detail — Tenant Beta** — Priority = Medium, severity preserved
4. **Flow detail** — the active Flow with the Decision element and the two Update branches
5. **Email-to-Case routing address** — the routing address that Grafana sends to

## Naming convention

Use a clear prefix so screenshots stay in order:

- `01-grafana-folder.png`
- `02-grafana-rule-detail.png`
- `03-grafana-contact-point.png`
- `04-grafana-policy.png`
- `05-salesforce-queue.png`
- `06-salesforce-sptrans-case.png`
- `07-salesforce-lametro-case.png`
- `08-salesforce-flow.png`

## How to capture

- macOS: `Cmd-Shift-4` then drag to select a region; the screenshot saves to Desktop
- Crop to just the relevant UI — don't capture the whole screen
- Avoid capturing real customer data; use the demo customers (Tenant Alpha, Tenant Beta) as shown
