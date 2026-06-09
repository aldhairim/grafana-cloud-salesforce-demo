# Exporting the Flow Metadata (Optional)

If you want to share the Flow definition as XML (for version control, code review, or copying to another Salesforce org), you can export it after building it via the UI.

## Why export

- Keep the Flow under version control alongside the Grafana configuration
- Migrate the Flow to another Salesforce org without rebuilding it click-by-click
- Code-review changes to the Flow before deploying

## How to export

### Option A — Manual export from Setup

1. In Salesforce, **Setup → Flows**
2. Find `Set Case Priority from Grafana Severity` → click the **dropdown arrow** next to it → **View Details**
3. Click **Export** (top right of the Flow detail page)
4. Save the resulting `.flow-meta.xml` file
5. Copy it into this directory as `flow-metadata.xml`

### Option B — Salesforce CLI (`sf` / `sfdx`)

If you have the Salesforce CLI installed and your org authorized:

```bash
sf project retrieve start \
  --metadata Flow:Set_Case_Priority_from_Grafana_Severity \
  --target-org <your-org-alias>
```

The Flow XML will be retrieved into `force-app/main/default/flows/`. Copy it here.

## Importing into another Salesforce org

To deploy the Flow to a different org:

```bash
sf project deploy start \
  --metadata Flow:Set_Case_Priority_from_Grafana_Severity \
  --target-org <destination-org-alias>
```

Or import via Setup → Flows → Import.

## Note on org-specific dependencies

The Flow only references the standard `Case` object and its `Subject` and `Priority` fields — no custom fields, no record types, no Apex. It should deploy cleanly to any Salesforce org that has Email-to-Case enabled.
