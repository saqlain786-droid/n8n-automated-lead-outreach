# Veloit Reachout — Lead Outreach Automation

This folder contains the n8n workflows used for Veloit Technologies' cold email lead outreach campaign, along with tracking and reporting.

---

## Workflows

### 1. `1_Veloit Lead Outreach.json`

Main sending workflow. Pulls leads from the Google Sheet (`veloit_leads` / "Email Leads" tab) and sends the outreach email.

Each email includes:

- Company banner image
- Personalized greeting using the lead's `Contact Person` field
- Overview of Veloit's services (AI SaaS, enterprise digital solutions, automation, AI agents, data analytics)
- Contact details and a tracked link to veloit.ai
- An embedded open-tracking pixel keyed to `Lead ID`

**Batching:** Sent in batches of 100 leads at a time (rather than all at once) to control send volume. The `limit` parameter is set manually per run.

**Contact Person fallback:** From Lead ID 916 onward, the `Contact Person` field in the sheet contains a job title/tagline instead of a real name (data quality issue in that batch). For those leads, the greeting was changed to a generic **"Dear Sir/Madam"** instead of using the field directly.

**Subject line:** Currently static — *"Transform Your Business with AI & Automation"*.

**Lead ID:** The key field threaded through the email — used both for the open-tracking pixel and the click-tracking link, and for matching status/engagement back to the lead record.

### 2. `2_Email Tracker.json`

Handles open tracking. Receives pixel-load requests from the tracking image embedded in each sent email (`.../webhook/track/open?lead_id=...`) and logs the open event against the corresponding `Lead ID`.

### 3. `3_engagement report_sync.json`

Compiles engagement data (opens/clicks logged by workflows 2 and 4) and syncs a report — used to see which leads engaged with the outreach.

### 4. `4_Email click _URL Tracking.json`

Handles click tracking. Receives requests from the tracked link in the email (`.../webhook/track/click?lead_id=...&url=...`), logs the click against the `Lead ID`, and redirects the recipient to the intended destination URL.

---

## Notes / Known Data Issues

- Leads 1–915 have valid contact names in the `Contact Person` column.
- Leads 916–934 (19 leads, end of current sheet) have job titles/taglines instead of names in `Contact Person` — these were sent with the "Dear Sir/Madam" greeting instead.
- Sending is done in batches of ~100 to avoid sending the full list in one run.

---

## Maintained by

Veloit Technologies Pvt. Ltd. — outreach automation.
