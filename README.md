# Media Monitoring Tool – Alert System (n8n)

An n8n workflow that searches news coverage for keywords you submit through a form. It supports two modes:

- **Search once**: runs a single search and emails the results.
- **Start automated monitoring**: saves a monitor to Google Sheets, then re-checks on a schedule and emails only *new* articles until the monitor's end date.

Articles are found with the [Firecrawl](https://www.firecrawl.dev/) Search API (news source), and all data and logs are stored in Google Sheets.

## How it works

### 1. Form trigger (`WF02 – Media Search Form`)

| Field | Purpose |
|---|---|
| Search keywords | The search string |
| Publication date | Date filter for one-time searches |
| Region | Global, U.S or U.K |
| Email recipient | Where results or alerts are sent |
| What would you like to do? | `Search once` or `Start automated monitoring` |
| Start / Stop monitoring date and time | Monitoring window |
| Alert frequency | Minutes between checks (defaults to 15) |
| Slack channel | Stored with the monitor |

### 2. One-time search path

`Build Search Query` → `Firecrawl – Search Articles` → `Normalize Article Results` → `SAVE COVERAGE TEST` (appends to the `logs` tab) → `Summary Notification` → Gmail → completion form.

### 3. Automated monitoring: setup path

`Build Monitoring Record` (generates a `MON-<timestamp>` ID) → `Save Monitoring Preferences` (appends to the `Monitoring_data` tab) → confirmation email → form ending.

### 4. Automated monitoring: scheduled path

A `Schedule Trigger` runs every 15 minutes:

1. `Read Active Monitoring Preferences` loads the monitors.
2. `Is Monitoring Due?` checks which monitors are inside their window and due for a run.
3. `Firecrawl – Scheduled Search` fetches the last day of news per monitor.
4. `Read Logged Articles` + `Keep Only New Articles` remove anything already logged.
5. `Save New Coverage` appends new articles to `logs`.
6. `Build Alert Emails` → `Send Coverage Alert` emails the new coverage.
7. In parallel, `Find Ended Monitors` → `Deactivate Ended Monitors` sets `Active` to false once the end time has passed.

## Requirements

- n8n (self-hosted or cloud) with Form Trigger, Google Sheets, Gmail, and HTTP Request nodes
- A [Firecrawl](https://www.firecrawl.dev/) API key
- A Google account (Sheets + Gmail OAuth2)

## Setup

1. **Create the Google Sheet** with two tabs:

   **`Monitoring_data`** (one row per monitor)

   `Monitor_ID | Search_Keywords | Start_At | End_At | Alert_Frequency_Minutes | Email_Recipient | Slack_Channel | Active | Region`

   **`logs`** (one row per article)

   `Headline | Article_URL | Snippet | Published_Date | Source | Monitor_ID | Search_Keywords | Start_At | End_At | Alert_Frequency_Minutes | Email_Recipient | Slack_Channel | Active | Region | Last_Run_At`

2. **Import the workflow**: n8n → Workflows → ⋯ → *Import from File* → `workflows/media-monitoring-alert-system.json`.

3. **Create credentials in n8n and attach them to the nodes:**
   - Google Sheets OAuth2 (all Google Sheets nodes)
   - Gmail OAuth2 (the three Gmail nodes)
   - Firecrawl: `Firecrawl – Search Articles` uses an **HTTP Header Auth** credential (`Authorization: Bearer <your key>`), while `Firecrawl – Scheduled Search` uses a **Firecrawl API** credential. Both need your key.

4. **Point every Google Sheets node at your sheet.** The export contains the placeholder `YOUR_GOOGLE_SHEET_ID`, so re-select your document and tab in each node.

5. **Test the one-time search first**, then the monitoring setup, then activate the workflow so the schedule runs.

## Notes

- The schedule runs every 15 minutes; the per-monitor "Alert frequency" decides which monitors are actually due on each run.
- Deduplication is based on articles already in the `logs` tab, so keep that tab intact.
- No credentials, API keys, or sample data are included in this repository.

## License

MIT
