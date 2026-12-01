# n8n-outbound-podcast-event-speaker-lead-scraper-enricher

Extracts guest speakers and panelists from niche industry conference agendas and podcast RSS feeds, resolves their corporate domains and verified emails via Apollo, and queues personalized "heard your session on X" outbound drafts.

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [Disclaimer & Liability Limitation](#disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Manual speaker harvesting from event schedules and podcast feeds is slow, prone to duplicate outreach, and often results in generic cold emails. This workflow standardizes extraction, enrichment, and outbound draft queuing behind deterministic safety gates and rate controls.

| Concern / Failure Mode | Problem in Ad-Hoc Automations | Solution in This Workflow |
| --- | --- | --- |
| **Reliability** | Transient HTTP timeouts or upstream HTML/XML hiccups abort an entire multi-feed batch. | HTTP fetch and API call nodes configure retry with backoff (`maxTries: 3`) and `continueErrorOutput` routing to a dedicated error normalizer. |
| **Idempotency** | Re-running a daily job or webhook payload creates duplicate speaker records and repeat drafts. | Speaker records are normalized and deduplicated by `dedup_key` (`normalized_name::normalized_session_prefix`) and capped by `MAX_SPEAKERS_PER_RUN`. |
| **Safety Gates** | Unverified scripts can burn enrichment credits or fire live outbound webhooks on first run. | Enforces `SANDBOX_MODE` (synthetic fixture data without external enrichment) and `DRY_RUN` (draft preview without external webhook mutation) defaulting to `true`. |
| **Observability** | Silent failures hide how many speakers matched emails or got skipped. | Aggregates run metrics (`total_candidates_evaluated`, `queued_drafts`, `dry_run_previews`, `skipped_incomplete`) and posts a structured Slack summary. |
| **Schema & Data Integrity** | Raw feed HTML tags, missing domains, or unverified emails corrupt downstream outreach queues. | Strips markup, normalizes casing/whitespace, checks domain and email presence before queueing, and emits a consistent draft payload schema. |
| **Failure Modes** | Burst requests to enrichment APIs trigger HTTP 429 rate limits and cascading retries. | Inserts a configurable `Apollo Rate-Limit Throttle` wait step (`APOLLO_RATE_LIMIT_MS`) ahead of external enrichment requests. |

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### ASCII Flow Diagram

```text
[Daily Schedule / Webhook Trigger]
               |
               v
[Normalize Config & Safety Gates] (DRY_RUN, SANDBOX_MODE, caps, feeds)
               |
               v
[Fan Out RSS & Agenda Sources]
               |
               v
[Fetch RSS or Agenda Page] --(error)--> [Capture & Normalize Errors]
               |
               v
[Extract Speakers & Sessions] (RSS <item> + agenda attributes)
               |
               v
[Normalize & Deduplicate Speakers] (dedup_key + max_speakers_per_run)
               |
               v
       [Sandbox Mode Check]
        /                \
 (sandbox=true)     (sandbox=false)
      /                    \
     v                      v
[Sandbox Fixture]   [Apollo Throttle] -> [Apollo People Match] -> [Map Output]
      \                    /                                         |
       +------------------+------------------------------------------+
                          |
                          v
                 [Merge Enriched Candidates]
                          |
                          v
            [Build Personalized Outbound Draft] ("heard your session on X")
                          |
                          v
             [Live Draft Gate (Not Dry Run)]
                 /                    \
       (ready & !dry_run)       (dry_run or incomplete)
              /                            \
             v                              v
[Queue Draft via Webhook]         [Build Run Observability Summary]
             \                              /
              +------------+---------------+
                           |
                           v
                 [Post Run Summary to Slack]
```

### Mermaid Flow Diagram

```mermaid
flowchart TD
    A["Daily Speaker & RSS Trigger"] --> C["Normalize Config & Safety Gates"]
    B["Manual / Webhook Run Trigger"] --> C
    C --> D["Fan Out RSS & Agenda Sources"]
    D --> E["Fetch RSS or Agenda Page"]
    E --> F["Extract Speakers & Sessions"]
    E -->|"HTTP Error"| P["Capture & Normalize Errors"]
    F --> G["Normalize & Deduplicate Speakers"]
    G --> H{"Sandbox Mode Check"}
    H -->|"true"| I["Sandbox Enrichment Fixture"]
    H -->|"false"| J["Apollo Rate-Limit Throttle"]
    J --> K["Apollo People Match & Domain"]
    K --> L["Map Apollo Enrichment Output"]
    K -->|"API Error"| P
    I --> M["Merge Enriched Candidates"]
    L --> M
    M --> N["Build Personalized Outbound Draft"]
    N --> O{"Live Draft Gate"}
    O -->|"Ready and Live"| Q["Queue Outbound Draft via Webhook"]
    O -->|"Dry Run or Skipped"| R["Build Run Observability Summary"]
    Q --> R
    Q -->|"Webhook Error"| P
    R --> S["Post Run Summary to Slack"]
```

### Pipeline Stage Breakdown

1. **Triggers (`Daily Speaker & RSS Trigger`, `Manual / Webhook Run Trigger`):** Supports scheduled daily polling (`hoursInterval: 24`) and on-demand execution via `POST /webhook/speaker-lead-scraper-trigger`.
2. **Config & Safety Gate Normalization (`Normalize Config & Safety Gates`):** Reads environment variables and optional webhook body overrides, parses JSON lists for `PODCAST_RSS_FEEDS_JSON` and `CONFERENCE_AGENDAS_JSON`, and forces safe defaults (`DRY_RUN=true`, `SANDBOX_MODE=true`) when unset.
3. **Source Fan-Out & Fetching (`Fan Out RSS & Agenda Sources`, `Fetch RSS or Agenda Page`):** Expands configured podcast RSS feeds and conference agenda URLs into parallel/sequential HTTP items with a 15-second timeout and 3-attempt retry policy.
4. **Extraction, Normalization & Deduplication (`Extract Speakers & Sessions`, `Normalize & Deduplicate Speakers`):** Parses RSS `<item>` blocks (`<title>` and `<description>` / `<itunes:summary>`) and conference speaker markup attributes, cleans text, removes duplicate `dedup_key` entries within the batch, and applies `max_speakers_per_run`.
5. **Rate-Limited Enrichment & Sandbox Routing (`Sandbox Mode Check`, `Sandbox Enrichment Fixture`, `Apollo Rate-Limit Throttle`, `Apollo People Match & Domain`, `Map Apollo Enrichment Output`):** Routes test/sandbox runs to synthetic fixtures (`zzz_TEST_`) without external API calls, while production runs wait `APOLLO_RATE_LIMIT_MS` before calling Apollo People Match (`https://api.apollo.io/api/v1/people/match`).
6. **Draft Generation, Gating & Observability (`Merge Enriched Candidates`, `Build Personalized Outbound Draft`, `Live Draft Gate (Not Dry Run)`, `Queue Outbound Draft via Webhook`, `Build Run Observability Summary`, `Post Run Summary to Slack`):** Constructs the personalized "heard your session on X" draft, blocks external webhook writes when `DRY_RUN=true` or required contact/domain fields are missing, compiles run metrics, and posts a summary to Slack.

## Prerequisites & Required Scopes / Credentials

- **n8n Runtime:** Self-hosted or cloud n8n instance with `n8n-nodes-base` (Code node v2, HTTP Request node v4.2, IF node v2.2, Wait node v1.1, Schedule Trigger v1.2, Webhook node v2, Slack node v2.2).
- **Apollo Credential (`YOUR_APOLLO_CREDENTIAL`):** Configured as an n8n `httpHeaderAuth` credential sending your Apollo API key header (`x-api-key` or `Authorization` per your Apollo workspace setup) with permission to query `/api/v1/people/match`.
- **Slack Credential (`YOUR_SLACK_CREDENTIAL`):** Configured as an n8n `slackApi` bot credential with `chat:write` scope and membership in `SLACK_ALERT_CHANNEL`.
- **Draft Queue Destination:** An internal or downstream endpoint URL (`DRAFT_QUEUE_WEBHOOK_URL`) that accepts JSON draft objects and stores them in your review queue, CRM task/engagement table, or outreach sequencer as drafts.

### Pre-Run Checklist

- [ ] Confirm `DRY_RUN=true` and `SANDBOX_MODE=true` for initial validation.
- [ ] Replace `YOUR_APOLLO_CREDENTIAL_ID` / `YOUR_APOLLO_CREDENTIAL` and `YOUR_SLACK_CREDENTIAL_ID` / `YOUR_SLACK_CREDENTIAL` in n8n after importing `workflow.json`.
- [ ] Verify that `PODCAST_RSS_FEEDS_JSON` and `CONFERENCE_AGENDAS_JSON` contain valid JSON arrays.
- [ ] Ensure your outbound process complies with opt-out, CAN-SPAM, GDPR, and CASL rules before sending any live messages.

## Quick Start & Staged Go-Live Steps

### Stage 1: Import and Run in Sandbox + Dry-Run Mode

1. Copy `.env.example` to `.env` and keep `SANDBOX_MODE=true` and `DRY_RUN=true`.
2. Import `workflow.json` into n8n (`Workflows` -> `Import from File`).
3. Trigger a test run via webhook or manual execution with a sample payload:

```bash
curl -X POST "https://your-n8n-instance.example/webhook/speaker-lead-scraper-trigger" \
  -H "Content-Type: application/json" \
  -d '{
    "dry_run": true,
    "sandbox_mode": true,
    "max_speakers_per_run": 10
  }'
```

4. Inspect the `Build Personalized Outbound Draft` and `Build Run Observability Summary` outputs to confirm `draft_status: "dry_run_preview"` and zero external draft webhook calls.

### Stage 2: Enable Live Apollo Enrichment with Dry-Run Drafts

1. Attach your real Apollo header credential (`YOUR_APOLLO_CREDENTIAL`) to `Apollo People Match & Domain`.
2. Set `SANDBOX_MODE=false` and `DRY_RUN=true` in your environment or request body.
3. Run against a small feed list (`max_speakers_per_run: 5`) and verify that `company_domain` and `verified_email` populate cleanly while external draft queue writes remain paused (`dry_run_preview`).

### Stage 3: Staged Production Cutover

1. Confirm `DRAFT_QUEUE_WEBHOOK_URL` points to a staging or draft-only queue (not an auto-sending emailer).
2. Set `SANDBOX_MODE=false` and `DRY_RUN=false`.
3. Monitor the Slack summary (`Post Run Summary to Slack`) and n8n execution logs across the first several scheduled runs before raising `MAX_SPEAKERS_PER_RUN`.

## Configuration / Environment Variables & Parameters

| Variable / Parameter | Type | Default | Operational Behavior |
| --- | --- | --- | --- |
| `DRY_RUN` | boolean (`"true"` / `"false"`) | `"true"` | When `"true"`, generates draft previews (`dry_run_preview`) and skips `POST` calls to `DRAFT_QUEUE_WEBHOOK_URL`. |
| `SANDBOX_MODE` | boolean (`"true"` / `"false"`) | `"true"` | When `"true"`, skips live Apollo API calls and populates synthetic enrichment data (`zzz_TEST_`). |
| `MAX_SPEAKERS_PER_RUN` | number | `25` | Caps the number of deduplicated speaker records processed per workflow run. |
| `APOLLO_RATE_LIMIT_MS` | number (ms) | `400` | Minimum wait duration (enforced at `>= 100ms`) before each Apollo enrichment call. |
| `PODCAST_RSS_FEEDS_JSON` | JSON array string | `["https://feeds.example.invalid/revops-radio.xml"]` | List of podcast RSS feed URLs parsed for `<item>` entries and guest mentions. |
| `CONFERENCE_AGENDAS_JSON` | JSON array string | `[{"url":"https://conference.example.invalid/agenda","event_name":"Revenue Summit 2026"}]` | List of conference agenda objects (`url`, `event_name`) or URL strings scraped for speaker/session records. |
| `DRAFT_QUEUE_WEBHOOK_URL` | string (URL) | `https://your-n8n-instance.example/webhook/outbound-draft-queue` | Target webhook endpoint receiving queued outbound drafts when `DRY_RUN` is `"false"` and enrichment is complete. |
| `SLACK_ALERT_CHANNEL` | string | `"ops-outbound-alerts"` | Slack channel name receiving the post-run observability summary. |
| `STATE_STORE_PATH` | string (path) | `"/tmp/speaker_lead_seen_keys.json"` | Normalized state reference path passed in run configuration metadata. |

## Data / Payload / Field / Assertion Reference

### Candidate Speaker & Session Schema (Post-Normalization)

```json
{
  "run_id": "run_1764570000000",
  "source_type": "podcast_rss",
  "source_name": "https://feeds.example.invalid/revops-radio.xml",
  "source_url": "https://feeds.example.invalid/revops-radio.xml",
  "session_title": "Scaling RevOps Across Multi-Product Teams",
  "full_name": "Jordan Taylor",
  "first_name": "Jordan",
  "last_name": "Taylor",
  "company_name": "Northstar Cloud",
  "company_domain": "northstar.example.invalid",
  "dedup_key": "jordan taylor::scaling revops across multi-product teams"
}
```

### Queued Outbound Draft Payload

```json
{
  "run_id": "run_1764570000000",
  "dedup_key": "jordan taylor::scaling revops across multi-product teams",
  "full_name": "Jordan Taylor",
  "company_name": "Northstar Cloud",
  "company_domain": "northstar.example.invalid",
  "verified_email": "jordan.taylor@northstar.example.invalid",
  "source_type": "podcast_rss",
  "source_name": "RevOps Radio",
  "session_title": "Scaling RevOps Across Multi-Product Teams",
  "draft_status": "queued_draft",
  "outbound_draft": {
    "to": "jordan.taylor@northstar.example.invalid",
    "subject": "Heard your session on Scaling RevOps Across Multi-Product Teams (RevOps Radio)",
    "body": "Hi Jordan,\n\nI caught your session on \"Scaling RevOps Across Multi-Product Teams\" featured in RevOps Radio and wanted to reach out directly.\nGiven your perspective at Northstar Cloud, I put together a brief note on how teams streamline post-event and outbound workflows without adding manual CRM overhead.\n\nOpen to a quick note or sharing a short teardown if helpful?\n\nBest,",
    "personalization_hook": "Heard your session on Scaling RevOps Across Multi-Product Teams"
  }
}
```

### Key Validation Assertions

- `full_name` must contain at least two whitespace-separated alphabetic tokens after sanitization.
- `ready_for_draft` evaluates to `true` only when both `company_domain` (contains `.`) and `verified_email` (contains `@`) are non-empty.
- External draft queue writes occur only when `ready_for_draft === true` AND `dry_run === false`.

## Error Handling, Rate Limits & Edge Cases

- **HTTP 429 / 5xx on RSS, Agenda, or Apollo Requests:** `Fetch RSS or Agenda Page`, `Apollo People Match & Domain`, and `Queue Outbound Draft via Webhook` are configured with `retryOnFail: true`, `maxTries: 3`, and retry intervals (`2000ms` to `3000ms`). Persistent failures route to `Capture & Normalize Errors` via `onError: "continueErrorOutput"` rather than crashing the entire run.
- **Empty or Malformed Feeds:** If a feed or page returns an empty body, `Extract Speakers & Sessions` flags `skip_record: true` with `parse_status: "empty_body"`, and `Normalize & Deduplicate Speakers` filters it out cleanly.
- **Unmatched Speakers or Missing Corporate Domains:** Candidates without a resolvable domain or email remain in the run summary with `ready_for_draft: false` and an explicit `skip_reason` (`missing_domain` or `missing_verified_email`), preventing malformed draft payloads.
- **Concurrency & Duplicate Triggers:** Overlapping manual and scheduled runs should be avoided or serialized via `MAX_SPEAKERS_PER_RUN` and downstream idempotent upsert keys on `dedup_key` in your draft queue receiver.
- **Rollback & Safe Pause:** Set `DRY_RUN=true` (and optionally `SANDBOX_MODE=true`) at any time to immediately halt external draft queue writes while keeping extraction and reporting active.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| Zero speakers extracted from a conference agenda page | Page renders agenda dynamically via client-side JavaScript or uses custom HTML markup instead of `data-speaker-name` / `data-session-title` / `data-company` attributes. | Expose structured speaker/session attributes or JSON/HTML blocks in your agenda source, or adapt `Extract Speakers & Sessions` to match your target agenda markup. |
| Apollo returns empty `person` or missing `email` | Speaker name/company lacks a clear match in Apollo or is outside your plan's data coverage. | Provide `company_domain` or `company_name` where available in the agenda source, and inspect `skip_reason: "missing_verified_email"` in downstream logs. |
| No requests reach `DRAFT_QUEUE_WEBHOOK_URL` | `DRY_RUN` is still `"true"`, or `ready_for_draft` is `false` due to missing email/domain. | Verify `dry_run: false` in the normalized config node and check that candidates have both `company_domain` and `verified_email`. |
| Slack summary node fails to post | Bot token lacks `chat:write` scope or is not added to `SLACK_ALERT_CHANNEL`. | Invite the Slack app to the channel, verify `YOUR_SLACK_CREDENTIAL` scopes, and confirm `SLACK_ALERT_CHANNEL` name. |
| JSON parse error in `Normalize Config & Safety Gates` | Malformed JSON string in `PODCAST_RSS_FEEDS_JSON` or `CONFERENCE_AGENDAS_JSON`. | Validate JSON syntax (double quotes, valid arrays) before setting environment variables or webhook parameters. |

## Repository Layout

```text
n8n-outbound-podcast-event-speaker-lead-scraper-enricher/
├── .env.example
├── .gitignore
├── CHANGELOG.md
├── DISCLAIMER.md
├── LICENSE
├── README.md
├── examples/
│   └── sample-output.md
└── workflow.json
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-outbound-podcast-event-speaker-lead-scraper-enricher`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
