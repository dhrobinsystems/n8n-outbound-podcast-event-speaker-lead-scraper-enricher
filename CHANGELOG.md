# Changelog

All notable changes to `n8n-outbound-podcast-event-speaker-lead-scraper-enricher` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [v1.0.0] - 2026-12-01

### Added
- Importable n8n workflow (`workflow.json`) with scheduled and webhook triggers, config/safety gate normalization, podcast RSS and conference agenda extraction, deduplication, and batch caps.
- Sandbox enrichment fixture path (`SANDBOX_MODE`) and rate-limited Apollo People Match integration (`APOLLO_RATE_LIMIT_MS`).
- Personalized "heard your session on X" outbound draft generator gated by `DRY_RUN` and contact/domain validation checks.
- Run summary aggregation, Slack reporting, and normalized error handling.
- Full engineering documentation in `README.md`, `DISCLAIMER.md`, `LICENSE`, `.env.example`, `.gitignore`, and `examples/sample-output.md`.