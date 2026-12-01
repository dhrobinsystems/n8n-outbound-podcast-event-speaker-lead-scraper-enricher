```markdown
# Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-outbound-podcast-event-speaker-lead-scraper-enricher`) are for educational and architectural demonstration purposes.

## No Liability

The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows. This includes, without limitation, lost profits, lost data, business interruption, enrichment credit exhaustion, unapproved outbound messaging, or downstream CRM/queue state corruption.

## CRM Data, Lead Routing & Alerting Risks

CRM and outbound automation carry inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, stale selectors, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely with `SANDBOX_MODE=true` and `DRY_RUN=true` before running against live records or external endpoints.

## User Responsibility & Legal Compliance

You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), anti-spam and electronic outreach regulations, employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of Apollo, HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts or workflows to production environments, live CRM data, or live notification channels.

## Provided As-Is

All materials in this repository are provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and non-infringement.