# Sample Output (`examples/sample-output.md`)

Below is a sanitized sample output from a dry-run execution of `n8n-outbound-podcast-event-speaker-lead-scraper-enricher` using synthetic/placeholder data (`example.invalid` and `zzz_TEST_`).

## 1. Sample Draft Queue Payload (`dry_run: true` Preview)

```json
{
  "run_id": "run_1764570000000",
  "dedup_key": "jordan taylor::scaling revops across multi-product teams",
  "full_name": "Jordan Taylor",
  "company_name": "zzz_TEST_Northstar_Systems",
  "company_domain": "zzz_test_northstar.example.invalid",
  "verified_email": "jordan.taylor@zzz_test_northstar.example.invalid",
  "source_type": "podcast_rss",
  "source_name": "[https://feeds.example.invalid/revops-radio.xml](https://feeds.example.invalid/revops-radio.xml)",
  "session_title": "Scaling RevOps Across Multi-Product Teams",
  "draft_status": "dry_run_preview",
  "outbound_draft": {
    "to": "jordan.taylor@zzz_test_northstar.example.invalid",
    "subject": "Heard your session on Scaling RevOps Across Multi-Product Teams ([https://feeds.example.invalid/revops-radio.xml](https://feeds.example.invalid/revops-radio.xml))",
    "body": "Hi Jordan,\n\nI caught your session on \"Scaling RevOps Across Multi-Product Teams\" featured in [https://feeds.example.invalid/revops-radio.xml](https://feeds.example.invalid/revops-radio.xml) and wanted to reach out directly.\nGiven your perspective at zzz_TEST_Northstar_Systems, I put together a brief note on how teams streamline post-event and outbound workflows without adding manual CRM overhead.\n\nOpen to a quick note or sharing a short teardown if helpful?\n\nBest,",
    "personalization_hook": "Heard your session on Scaling RevOps Across Multi-Product Teams"
  }
}