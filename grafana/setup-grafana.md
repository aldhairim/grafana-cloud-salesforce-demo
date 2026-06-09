# Grafana Cloud Setup — Step by Step

This walkthrough configures the Grafana side of the demo. You'll create a folder, four alert rules, one contact point, and one notification policy. Total time: ~15 minutes.

## Prerequisites

- A Grafana Cloud account
- The Salesforce Email-to-Case routing address from your Salesforce admin (something like `your-org@xxx.case.salesforce.com`)
- Access to alerting in Grafana Cloud

---

## 1. Create the alert rules folder

1. In Grafana, left nav → **Alerts & IRM → Alerting → Alert rules**
2. Top right → **+ New folder**
3. Name it `Clever Devices` (or anything you'd like) → **Create**

Note the folder UID — you'll need it if you're importing rules via the API.

---

## 2. Create the contact point

1. Left nav → **Alerts & IRM → Alerting → Contact points**
2. Top right → **+ Add contact point**
3. Fill in:
   - **Name**: `Salesforce Email-to-Case`
   - **Integration**: `Email`
   - **Addresses**: paste your Salesforce Email-to-Case routing address
4. Expand **Optional Email settings**:
   - **Single email**: toggle **ON**
     *(Critical — this collapses grouped alerts into one outbound email instead of one per alert)*
   - **Subject**: paste the subject template from `contact-point-templates.md`
   - **Message**: paste the message template from `contact-point-templates.md`
5. Click **Test** at the top right to send a test email — confirm Salesforce creates a case
6. Click **Save contact point**

---

## 3. Create the notification policy

1. Left nav → **Notification policies**
2. Find the **Default policy** card → click **+ New child policy** (or `+ Add route`)
3. Fill in the new child policy:

   **Label matchers**:
   - Click `+ Add matcher`
   - Label: `customer`
   - Operator: `=~` (regex match)
   - Value: `.+`

   **Contact point**: `Salesforce Email-to-Case`

   **Override grouping**: toggle **ON**
   - **Group by**: add `customer`, `service`, `severity` (three separate labels)

   **Override general timings**: toggle **ON**
   - **Group wait**: `1m`
   - **Group interval**: `5m`
   - **Repeat interval**: `24h`

   **Continue matching subsequent siblings**: leave **OFF**

4. Click **Save policy**

---

## 4. Create the alert rules

For each rule in `alert-rules.json`, create one alert rule in the **Clever Devices** folder.

You have two options:

### Option A — Create rules manually in the UI (recommended for learning)

For each of the 4 rules:

1. **Alert rules** → **Clever Devices** folder → **+ New alert rule**
2. **Name**: e.g. `SP Trans - Vehicle Telemetry Feed Stopped`
3. **Define query and alert condition**:
   - **A**: data source = Prometheus, expression = `vector(0)` (for the feed-stopped rule; see the JSON for other rules' values)
   - **C** (threshold): `WHEN last() OF A IS BELOW 1` (or your rule's condition)
4. **Set alert evaluation behavior**:
   - **Folder**: Clever Devices
   - **Evaluation group**: `Clever Devices Demo` (60s interval)
   - **For**: `0s`
5. **Labels**:
   - `customer`: SP Trans (or LA Metro for rule 4)
   - `service`: Vehicle Telemetry (or Passenger Info Display)
   - `severity`: critical (or warning)
   - `environment`: production
   - `team`: tac
6. **Annotations**:
   - `summary`: (from JSON)
   - `metric_value`: (from JSON)
   - `dashboard_url`: (from JSON — swap `<YOUR_STACK>` for your subdomain)
   - `runbook_url`: (from JSON)
   - `recommended_action`: (from JSON)
7. **Save rule and exit**

Repeat for all 4 rules.

### Option B — Import via API (faster, for SRE / DevOps)

Use the provisioning API to POST the rule group:

```bash
# Set your token and URL
export GRAFANA_TOKEN="<your-service-account-token>"
export GRAFANA_URL="https://<your-stack>.grafana.net"
export FOLDER_UID="<your-folder-uid>"

# Edit alert-rules.json: replace <YOUR_FOLDER_UID> and <YOUR_STACK> placeholders

# POST the group
curl -X PUT \
  -H "Authorization: Bearer $GRAFANA_TOKEN" \
  -H "Content-Type: application/json" \
  -d @alert-rules.json \
  "$GRAFANA_URL/api/v1/provisioning/folder/$FOLDER_UID/rule-groups/Clever%20Devices%20Demo"
```

---

## 5. Verify it works

1. Within ~1 minute, all 4 rules should show as **Firing** in the Clever Devices folder
2. Within another 1–2 minutes (group wait), you should see **2 cases** appear in Salesforce:
   - SP Trans / Vehicle Telemetry / critical (3 alerts grouped into 1 case)
   - LA Metro / Passenger Info Display / warning (1 alert, 1 case)

If you don't see cases:
- Check the contact point — click **Test** to send a manual test email
- Check the notification policy matcher (`customer =~ .+`) is correct
- Check that **Single email** is ON
- Check Salesforce Email-to-Case is configured for that routing address

---

## What to do next

After Grafana is set up, configure the Salesforce side:
- `../salesforce/email-to-case-prereqs.md` — what to confirm in Salesforce
- `../salesforce/setup-flow.md` — the Flow that maps severity to Case Priority
