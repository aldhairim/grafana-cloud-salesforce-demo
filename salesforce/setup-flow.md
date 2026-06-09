# Salesforce Flow — Map Severity to Case Priority

This Flow watches every new Case, looks at the Subject line, and sets `Priority` based on whether the subject contains `| critical |` or `| warning |`. No Grafana changes, no APIs, no middleware.

## What you're building

When Grafana sends an email with a subject like:

```
[FIRING] Tenant Alpha | Vehicle Telemetry | critical | ...
```

Salesforce parses the severity out of the subject and sets `Priority = High`.

When the subject contains `| warning |`, the Flow sets `Priority = Medium`.

This preserves the customer's existing prioritization model — Grafana provides the signal, Salesforce owns the prioritization.

---

## Step-by-step

### 1. Open Flow Builder

1. In Salesforce, click the **gear icon** (top right) → **Setup**
2. In the Setup left nav, type `Flows` in **Quick Find** → click **Flows**
3. Top right → **New Flow**

### 2. Choose Flow type

- Select **Record-Triggered Flow** → click **Create**

### 3. Configure the trigger

In the "Configure Start" panel on the right:

- **Object**: type `Case` and select it
- **Configure Trigger**: select **A record is created**
- **Set Entry Conditions**: leave as **None**
- **Optimize the Flow for**: select **Actions and Related Records**

Close the panel (X at top right).

### 4. Add a Decision element

On the canvas, click the **+** between **Start** (Run Immediately) and **End**.

Choose **Decision**.

In the Decision panel:

- **Label**: `Severity from Subject`
- **API Name**: auto-fills

#### Outcome 1 — Critical

In the right-side outcome panel (the first outcome is already there):

- **Outcome Label**: `Critical`
- **Outcome API Name**: `Critical`
- **Condition Requirements to Execute Outcome**: **All Conditions Are Met**
- **Resource**: click → drill into **Triggering Case** → select **Subject**
- **Operator**: **Contains**
- **Value**: type the literal text `| critical |` (pipe, space, "critical", space, pipe). Click outside the resource picker when prompted — we want a literal value, not a resource lookup.

#### Outcome 2 — Warning

On the left side of the panel, under "OUTCOME ORDER", click the **+** to add a second outcome.

- **Outcome Label**: `Warning`
- **Outcome API Name**: `Warning`
- **Resource**: same — Triggering Case → Subject
- **Operator**: **Contains**
- **Value**: `| warning |`

Close the Decision panel.

### 5. Add update action under the "Critical" branch

On the canvas, the Decision now has three branches: **Critical**, **Warning**, **Default Outcome**.

- Click the **+** under **Critical** → choose **Update Triggering Record**

Fill in:

- **Label**: `Set Priority High`
- **API Name**: auto-fills
- **How to Find Records to Update and Set Their Values**: **Use the case record that triggered the flow**
- **Set Filter Conditions**: leave on **None — Always Update Record**
- **Set Field Values for the Case Record**:
  - **Field**: `Priority`
  - **Value**: `High`

Close the panel.

### 6. Add update action under the "Warning" branch

- Click the **+** under **Warning** → choose **Update Triggering Record**

Fill in:

- **Label**: `Set Priority Medium`
- **How to Find Records**: **Use the case record that triggered the flow**
- **Field**: `Priority`
- **Value**: `Medium`

Close the panel.

### 7. Leave the "Default Outcome" branch empty

If a case ever arrives without `| critical |` or `| warning |` in the subject, the Flow does nothing and Salesforce uses its default Priority. That's intentional.

### 8. Save and Activate

1. Top right → **Save**
2. Fill in:
   - **Flow Label**: `Set Case Priority from Grafana Severity`
   - **Flow API Name**: auto-fills
   - **Description**: `Maps Grafana severity in subject to Case Priority. critical → High, warning → Medium.`
3. Click **Save**
4. After saving, click **Activate** (top right)

---

## Verify it works

1. Trigger a Grafana alert (pause then unpause a rule, or wait for an existing alert to re-fire)
2. Wait ~2 minutes for the Salesforce case to appear
3. Open the new case — check the **Priority** field:
   - Tenant Alpha cases (subject contains `| critical |`) → **High** ✅
   - Tenant Beta case (subject contains `| warning |`) → **Medium** ✅

If Priority is still defaulting to Medium for critical cases:

- Confirm the Flow is **Active** (top right of Flow Builder detail page)
- Open the case and check the Subject — does it actually contain `| critical |`?
- Setup → Process Automation → Debug Logs — check for Flow execution errors

---

## Why we used Flow instead of Workflow Rule

Salesforce has a legacy "Workflow Rules" feature that can do this same job. Flow is the modern, supported automation tool. Salesforce is gradually retiring Workflow Rules, so Flow is the right place to invest.

If your Salesforce admins are more comfortable with Workflow Rules, the same logic works there — just create a Workflow Rule on Case with criteria `Subject CONTAINS "| critical |"` and a Field Update action setting Priority to High.

---

## Extending this

If you want to expand the mapping (e.g., add an `info` severity → Low priority), just add another outcome to the Decision and another Update Records action. Same pattern.
