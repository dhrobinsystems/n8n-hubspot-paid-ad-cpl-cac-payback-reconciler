# n8n-hubspot-paid-ad-cpl-cac-payback-reconciler

Pulls daily campaign spend from LinkedIn Ads and Google Ads, joins it with HubSpot Closed-Won ARR by UTM campaign, and flags ad sets exceeding target CAC payback thresholds.

```text
[Daily Schedule (07:00 UTC)]
          |
          v
[Load & Validate Reconciliation Config] --> (SANDBOX_MODE=true default, fail-fast checks)
          |
          +--> [Fetch LinkedIn Campaigns & Daily Spend] --+
          +--> [Fetch Google Ads Daily Spend]            --+--> [Merge All Source Payloads]
          +--> [Fetch HubSpot Closed-Won Deals]          --+
                                                                      |
                                                                      v
                                                   [Reconcile Spend, ARR & CAC Payback]
                                                                      |
                                                                      v
                                                        [Should Post Slack Digest?]
                                                          +-- true  --> [Post Slack Exception Digest] --+
                                                          +-- false --> [Skip Slack Digest]         --+--> [Finalize Reconciliation Output]
```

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
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Paid media platforms optimize toward conversion events they observe inside their own ad ecosystems, while revenue leaders judge channel efficiency by Customer Acquisition Cost (CAC), payback period against gross-margin-adjusted Annual Recurring Revenue (ARR), and real closed-won pipeline. Reconciling daily ad spend against HubSpot Closed-Won ARR in a read-only n8n workflow surfaces payback breaches early without risking live CRM mutations or ad budget edits.

| Design Area | Problem in Naive Pipelines | How This Workflow Solves It |
| :--- | :--- | :--- |
| **Reliability** | Parallel HTTP nodes connecting directly into one Code node can trigger multiple partial executions or read unexecuted branches; transient `429`/`5xx` responses abort syncs. | Uses an explicit `Merge All Source Payloads` node (`numberInputs: 3`) before reconciliation, retries HTTP `429`, `5xx`, and status `0` with exponential backoff, and captures per-source errors without crashing healthy branches. |
| **Idempotency** | Re-running a daily lookback window or re-evaluating Closed-Won deals can double-count campaigns or overstate attributed CAC. | Aggregates spend and Closed-Won ARR cleanly per normalized `(platform, campaign_slug)` key for the configured `[start_date, end_date]` window, excludes ambiguous multi-match deals rather than double-counting them, and separates matched ARR from total closed-won ARR in the window. |
| **Safety Gates** | Running new reporting automations in live mode can fire premature Slack alerts or fail if credentials are half-configured. | Defaults `SANDBOX_MODE=true` and `SLACK_ENABLED=false`, suppresses Slack posting unless `SANDBOX_MODE=false` and `SLACK_ENABLED=true`, validates `HUBSPOT_ACCESS_TOKEN` plus at least one ad platform upfront, and performs read-only queries against ad and CRM APIs. |
| **Observability** | Silent API failures, single-page HubSpot truncation, or noisy zero-conversion alerts hide real operational issues. | Reports `source_health` (`linkedin_ok`, `google_ads_ok`, `hubspot_ok`, `partial_failure`, `hubspot_pages_fetched`, `hubspot_truncated`), tracks `matched_deals`, `unmatched_deals`, `missing_utm_deals`, `payback_breaches`, `exceptions`, and `errors`, and gates payback flags behind `MINIMUM_CUSTOMERS_FOR_FLAG`. |
| **Schema & Data Integrity** | LinkedIn `adAnalytics` returns campaign URNs instead of campaign names, Google Ads returns `costMicros`, and deal fields vary across portals. | Resolves LinkedIn campaign URNs via `adCampaigns` before slug normalization, converts Google Ads `costMicros` by dividing by `1,000,000`, supports configurable deal UTM/ARR property names, and checks currency alignment. |
| **Failure Modes** | Missing UTM fields, currency mismatches, or one failing ad API can silently corrupt or zero out metrics. | Flags `CURRENCY_MISMATCH`, `PARTIAL_SOURCE_DATA`, `DATA_QUALITY_WARNING`, and `PAYBACK_THRESHOLD_EXCEEDED`, logs unmatched/ambiguous deals in `errors`, and records whether Slack was actually posted (`slack_posted`). |

## Architecture & Node Breakdown

![Workflow Overview](assets/workflow-overview.png)

### ASCII Flow Diagram

```text
[Daily Reconciliation Schedule (07:00 UTC)]
                     |
                     v
    [Load & Validate Reconciliation Config]
                     |
     +---------------+---------------+---------------+
     |                               |               |
     v                               v               v
[Fetch LinkedIn Campaigns        [Fetch Google   [Fetch HubSpot
 & Daily Spend]                  Ads Daily       Closed-Won Deals
     |                           Spend]          (Paginated)]
     |                               |               |
     +---------------+---------------+---------------+
                     |
                     v
         [Merge All Source Payloads]
                     |
                     v
   [Reconcile Spend, ARR & CAC Payback]
                     |
                     v
         [Should Post Slack Digest?]
           /                   \
        (true)                 (false)
         /                       \
        v                         v
[Post Slack Exception     [Skip Slack Digest
 Digest]                  (Sandbox or Quiet)]
         \                       /
          +----------+----------+
                     |
                     v
      [Finalize Reconciliation Output]
```

### Mermaid Diagram

```mermaid
flowchart TD
    trig["Daily Reconciliation Schedule"] --> cfg["Load and Validate Config"]
    cfg --> li["Fetch LinkedIn Campaigns and Spend"]
    cfg --> ga["Fetch Google Ads Daily Spend"]
    cfg --> hs["Fetch HubSpot Closed-Won Deals"]
    li --> mrg["Merge All Source Payloads"]
    ga --> mrg
    hs --> mrg
    mrg --> rec["Reconcile Spend, ARR and CAC Payback"]
    rec --> gate{"Should Post Slack Digest?"}
    gate -- "true" --> slk["Post Slack Exception Digest"]
    gate -- "false" --> skip["Skip Slack Digest"]
    slk --> fin["Finalize Reconciliation Output"]
    skip --> fin
```

### Stage-by-Stage Breakdown

1. **Trigger & Guardrail Configuration (`Daily Reconciliation Schedule`, `Load & Validate Reconciliation Config`)**
   - `Daily Reconciliation Schedule` (`n8n-nodes-base.scheduleTrigger`, `typeVersion: 1.2`) runs once per day at `07:00 UTC`.
   - `Load & Validate Reconciliation Config` (`n8n-nodes-base.code`, `typeVersion: 2`) reads `$env` (throwing a clear error if `N8N_BLOCK_ENV_ACCESS_IN_NODE` blocks `$env`), computes `report_date` (yesterday in UTC) and `start_date` (`REPORT_LOOKBACK_DAYS` ending on `report_date`), validates `HUBSPOT_ACCESS_TOKEN`, verifies at least one of LinkedIn Ads or Google Ads is configured, normalizes numeric/boolean parameters, pins API versions (`LINKEDIN_API_VERSION` default `202605`, `GOOGLE_ADS_API_VERSION` default `v26`), and sets `SANDBOX_MODE=true` by default.
2. **Parallel Source Extraction & Pagination (`Fetch LinkedIn Campaigns & Daily Spend`, `Fetch Google Ads Daily Spend`, `Fetch HubSpot Closed-Won Deals (Paginated)`)**
   - **LinkedIn:** Pages through `https://api.linkedin.com/rest/adAccounts/<accountId>/adCampaigns` (`q=search`) to build a URN-to-campaign-name lookup map, then queries `https://api.linkedin.com/rest/adAnalytics` (`q=analytics`, `timeGranularity=DAILY`, `pivot=CAMPAIGN`, `accounts=List(...)`, `dateRange=(start:(...),end:(...))`, `LinkedIn-Version: <version>`).
   - **Google Ads:** Executes a GAQL `SELECT` query against `https://googleads.googleapis.com/<version>/customers/<customerId>/googleAds:searchStream` for `segments.date`, `campaign.id`, `campaign.name`, `campaign.status`, `metrics.cost_micros`, `metrics.impressions`, `metrics.clicks`, and `metrics.conversions`, converting `costMicros` to currency units via `/ 1000000`.
   - **HubSpot:** Queries `https://api.hubapi.com/crm/v3/objects/deals/search` for deals matching `hs_is_closed_won = 'true'` and `closedate` between `window_start_ms` and `window_end_ms`, iterating through `paging.next.after` cursors up to `HUBSPOT_MAX_PAGES` with a `260ms` pause between pages.
3. **Synchronization & Reconciliation Engine (`Merge All Source Payloads`, `Reconcile Spend, ARR & CAC Payback`)**
   - `Merge All Source Payloads` (`n8n-nodes-base.merge`, `typeVersion: 3`, `numberInputs: 3`) waits for all three upstream branches so reconciliation always evaluates the complete set of fetched inputs in a single pass.
   - `Reconcile Spend, ARR & CAC Payback` normalizes campaign names and deal UTM campaign strings into lowercase hyphenated slugs (`campaign_slug`), optionally narrows candidate matches using `utm_source`, flags ambiguous multi-campaign slug matches without double-counting ARR, checks currency alignment against `REPORT_CURRENCY`, and computes CPL, CAC, estimated monthly gross profit, and estimated payback months.
4. **Conditional Slack Digest & Output Finalization (`Should Post Slack Digest?`, `Post Slack Exception Digest`, `Skip Slack Digest (Sandbox or Quiet)`, `Finalize Reconciliation Output`)**
   - `Should Post Slack Digest?` (`n8n-nodes-base.if`, `typeVersion: 2.2`) checks `$json.should_notify_slack` (`!sandbox_mode && slack_enabled && (!alert_only_exceptions || exceptions.length > 0 || errors.length > 0)`).
   - `Post Slack Exception Digest` formats a summary and payback breach list and posts to `SLACK_WEBHOOK_URL`, setting `slack_posted: true`; `Skip Slack Digest (Sandbox or Quiet)` sets `slack_posted: false`; `Finalize Reconciliation Output` (`n8n-nodes-base.noOp`) emits the final JSON object.

## Prerequisites & Required Scopes / Credentials

- **n8n Runtime:** n8n with `executionOrder: "v1"`, Code nodes (`typeVersion: 2`), `$env` access enabled in Code nodes (`N8N_BLOCK_ENV_ACCESS_IN_NODE` must allow `$env`), and outbound HTTPS access to LinkedIn, Google Ads, HubSpot, and optionally Slack.
- **HubSpot Private App:** Read scope for CRM deals (`crm.objects.deals.read`) and access to `hs_is_closed_won`, `closedate`, `amount`, `hs_closed_amount`, `hs_currency_code`, `hs_object_id`, and your configured UTM campaign / UTM source / ARR properties.
- **LinkedIn Ads:** Valid bearer token (`LINKEDIN_ACCESS_TOKEN`) with campaign and ad analytics read permissions (`r_ads`, `r_ads_reporting`) and access to `LINKEDIN_AD_ACCOUNT_ID`.
- **Google Ads:** Approved developer token (`GOOGLE_ADS_DEVELOPER_TOKEN`), valid bearer access token (`GOOGLE_ADS_ACCESS_TOKEN`), numeric `GOOGLE_ADS_CUSTOMER_ID`, and `GOOGLE_ADS_LOGIN_CUSTOMER_ID` when accessing through a manager account.
- **Slack (Optional):** Incoming Webhook URL (`SLACK_WEBHOOK_URL`) configured for `YOUR_SLACK_CHANNEL_NAME`.

### Pre-Run Checklist

- [ ] Verify `SANDBOX_MODE=true` and `SLACK_ENABLED=false` before your first execution.
- [ ] Verify `$env` is accessible inside Code nodes on your n8n instance.
- [ ] Confirm HubSpot Closed-Won deals have `hs_is_closed_won = true`, `closedate` populated, and UTM campaign values populated.
- [ ] Align LinkedIn and Google Ads campaign names (or UTM slugs) and confirm currency consistency across platforms.

## Quick Start & Staged Go-Live Steps

### 1. Import Workflow Inactive

Save `workflow.json` and import it into n8n via **Import from File**. Keep the workflow **Inactive** (`active: false`) during initial setup and testing.

### 2. Configure Sandbox Environment Variables

Create your environment configuration from `.env.example` with `SANDBOX_MODE=true`:

```dotenv
HUBSPOT_ACCESS_TOKEN=YOUR_HUBSPOT_TOKEN
SANDBOX_MODE=true
SLACK_ENABLED=false
ALERT_ONLY_EXCEPTIONS=true
REPORT_LOOKBACK_DAYS=30
TARGET_PAYBACK_MONTHS=12
GROSS_MARGIN_PCT=80
MINIMUM_CUSTOMERS_FOR_FLAG=1
REPORT_CURRENCY=USD
HUBSPOT_DEAL_UTM_CAMPAIGN_PROPERTY=utm_campaign
HUBSPOT_DEAL_UTM_SOURCE_PROPERTY=utm_source
HUBSPOT_DEAL_ARR_PROPERTY=amount
LINKEDIN_ACCESS_TOKEN=YOUR_LINKEDIN_TOKEN
LINKEDIN_AD_ACCOUNT_ID=YOUR_LINKEDIN_ACCOUNT_ID
LINKEDIN_API_VERSION=202605
GOOGLE_ADS_DEVELOPER_TOKEN=YOUR_GOOGLE_ADS_DEV_TOKEN
GOOGLE_ADS_ACCESS_TOKEN=YOUR_GOOGLE_ADS_ACCESS_TOKEN
GOOGLE_ADS_CUSTOMER_ID=YOUR_GOOGLE_ADS_CUSTOMER_ID
GOOGLE_ADS_API_VERSION=v26
```

### 3. Execute Sandbox Dry-Run & Inspect Output

Run the workflow manually in n8n and inspect `Finalize Reconciliation Output`:

- Confirm `sandbox_mode` is `true`, `mode` is `"SANDBOX_MODE"`, and `slack_posted` is `false`.
- Confirm `source_health.linkedin_ok`, `source_health.google_ads_ok`, and `source_health.hubspot_ok` match your enabled channels.
- Review `campaigns`, `payback_breaches`, `exceptions`, and `errors` to validate UTM matching and deal ARR values.

### 4. Promote to Live Reporting & Daily Schedule

Once sandbox results and UTM mappings look accurate:

1. Set `SANDBOX_MODE=false` in your environment.
2. Optionally set `SLACK_ENABLED=true`, `ALERT_ONLY_EXCEPTIONS=true`, and `SLACK_WEBHOOK_URL=https://hooks.slack.com/services/YOUR_SLACK_WEBHOOK_PATH`.
3. Activate the workflow in n8n so `Daily Reconciliation Schedule` runs daily at `07:00 UTC`.

## Configuration / Environment Variables & Parameters

### Core, Guardrail & Window Settings

| Variable | Type | Default | Operational Behavior |
| :--- | :--- | :--- | :--- |
| `HUBSPOT_ACCESS_TOKEN` | string | required | HubSpot Private App bearer token. Throws an error if missing or starting with `YOUR_`. |
| `SANDBOX_MODE` | boolean | `true` | Defaults to `true`. Suppresses Slack alerts while `true`; set to `false` to allow live reporting. |
| `REPORT_LOOKBACK_DAYS` | number (`1-365`) | `30` | Number of days ending yesterday included in the reconciliation window. |
| `TARGET_PAYBACK_MONTHS` | number (`1-120`) | `12` | Payback threshold in months used to flag `PAYBACK_THRESHOLD_EXCEEDED`. |
| `GROSS_MARGIN_PCT` | number (`1-100`) | `80` | Gross margin percentage applied to Closed-Won ARR to estimate monthly gross profit. |
| `MINIMUM_CUSTOMERS_FOR_FLAG` | number (`1-100000`) | `1` | Minimum matched Closed-Won customers required before a campaign can trigger `PAYBACK_THRESHOLD_EXCEEDED`. |
| `REPORT_CURRENCY` | string | `USD` | Uppercase ISO currency code used as the baseline reporting currency. |

### HubSpot, Ad Platform, Retry & Slack Settings

| Variable | Type | Default | Operational Behavior |
| :--- | :--- | :--- | :--- |
| `HUBSPOT_DEAL_UTM_CAMPAIGN_PROPERTY` | string | `utm_campaign` | Deal property read for campaign UTM / campaign identifier matching. |
| `HUBSPOT_DEAL_UTM_SOURCE_PROPERTY` | string | `utm_source` | Optional deal property used to infer `linkedin` or `google_ads` when multiple campaigns share a slug. |
| `HUBSPOT_DEAL_ARR_PROPERTY` | string | `amount` | Deal property read for ARR value (falls back to `hs_closed_amount` or `amount`). |
| `HUBSPOT_PAGE_LIMIT` | number (`1-100`) | `100` | Page size for HubSpot CRM deal search requests. |
| `HUBSPOT_MAX_PAGES` | number (`1-200`) | `25` | Maximum number of HubSpot deal search pages fetched in a single run. |
| `RETRY_MAX_ATTEMPTS` | number (`1-8`) | `3` | Retry count on HTTP `429`, HTTP `5xx`, or status `0` errors. |
| `RETRY_BASE_DELAY_MS` | number (`250-15000`) | `1500` | Base delay in milliseconds for exponential backoff (`base * 2^(attempt - 1)`). |
| `LINKEDIN_ACCESS_TOKEN` | string | optional | LinkedIn Ads bearer token; required alongside `LINKEDIN_AD_ACCOUNT_ID` to enable LinkedIn. |
| `LINKEDIN_AD_ACCOUNT_ID` | string | optional | Numeric LinkedIn Sponsored Ad Account ID. |
| `LINKEDIN_API_VERSION` | string (`YYYYMM`) | `202605` | Pinned LinkedIn REST API version header (`LinkedIn-Version`). |
| `GOOGLE_ADS_DEVELOPER_TOKEN` | string | optional | Google Ads developer token; required alongside access token and customer ID to enable Google Ads. |
| `GOOGLE_ADS_ACCESS_TOKEN` | string | optional | Google Ads bearer access token. |
| `GOOGLE_ADS_CUSTOMER_ID` | string | optional | Numeric Google Ads customer ID. |
| `GOOGLE_ADS_LOGIN_CUSTOMER_ID` | string | optional | Optional manager (MCC) customer ID sent in the `login-customer-id` header. |
| `GOOGLE_ADS_API_VERSION` | string (`vN`) | `v26` | Pinned Google Ads REST API version path segment. |
| `SLACK_ENABLED` | boolean | `false` | Enables Slack digest delivery when `SANDBOX_MODE=false`. |
| `ALERT_ONLY_EXCEPTIONS` | boolean | `true` | When `true`, skips Slack unless `exceptions.length > 0` or `errors.length > 0`. |
| `SLACK_WEBHOOK_URL` | string | optional | Slack Incoming Webhook URL for `YOUR_SLACK_CHANNEL_NAME`. |

## Data / Payload / Field / Assertion Reference

### Formulas & Flag Rules

- **CPL:** `platform_conversions > 0 ? Number((spend / platform_conversions).toFixed(2)) : null`
- **CAC:** `closed_won_customers > 0 ? Number((spend / closed_won_customers).toFixed(2)) : null`
- **Estimated Monthly Gross Profit:** `(closed_won_arr * gross_margin_ratio) / 12`
- **Estimated Payback Months:** `monthly_gross_profit > 0 ? Number((spend / monthly_gross_profit).toFixed(1)) : null`
- **Payback Threshold Breach:** `closed_won_customers >= minimum_customers_for_flag && (estimated_payback_months === null || estimated_payback_months > target_payback_months)`
- **Campaign Flags:** `PARTIAL_SOURCE_DATA`, `CURRENCY_MISMATCH`, `PAYBACK_THRESHOLD_EXCEEDED`, `DATA_QUALITY_WARNING`

### Final Output Payload Schema

```json
{
  "run_id": "recon_2026-11-29T07-00-00-000Z",
  "generated_at": "2026-11-29T07-00-02.110Z",
  "sandbox_mode": true,
  "mode": "SANDBOX_MODE",
  "status": "COMPLETED",
  "window": {
    "start_date": "2026-10-30",
    "end_date": "2026-11-28",
    "lookback_days": 30
  },
  "assumptions": {
    "target_payback_months": 12,
    "gross_margin_pct": 80,
    "report_currency": "USD",
    "utm_campaign_property": "utm_campaign",
    "utm_source_property": "utm_source",
    "arr_property": "amount"
  },
  "source_health": {
    "linkedin_ok": true,
    "google_ads_ok": true,
    "hubspot_ok": true,
    "partial_failure": false,
    "hubspot_pages_fetched": 1,
    "hubspot_truncated": false
  },
  "totals": {
    "campaigns_count": 2,
    "total_spend": 6400,
    "total_closed_won_deals_in_window": 3,
    "matched_deals": 2,
    "unmatched_deals": 1,
    "missing_utm_deals": 0,
    "matched_closed_won_customers": 2,
    "matched_closed_won_arr": 84000,
    "total_closed_won_arr_in_window": 108000,
    "attributed_cac": 3200,
    "payback_breaches_count": 1,
    "exceptions_count": 1,
    "errors_count": 1
  },
  "campaigns": [],
  "payback_breaches": [],
  "exceptions": [],
  "errors": [],
  "should_notify_slack": false,
  "slack_posted": false
}
```

## Error Handling, Rate Limits & Edge Cases

- **Transient Retries & Backoff:** All external HTTP calls retry on HTTP `429`, HTTP `5xx`, and status `0` up to `RETRY_MAX_ATTEMPTS` using `RETRY_BASE_DELAY_MS * 2^(attempt - 1)`, with a `260ms` pause between HubSpot search pages and `220ms` between LinkedIn campaign pages.
- **Partial Source Resilience:** If LinkedIn, Google Ads, or HubSpot fails after retries, that branch emits `ok: false` and an error string instead of aborting the other sources. Downstream output sets `status: "COMPLETED_WITH_PARTIAL_DATA"` and tags campaign rows with `PARTIAL_SOURCE_DATA`.
- **Pagination Cap Awareness:** HubSpot deal search follows `paging.next.after` until no cursor remains or `HUBSPOT_MAX_PAGES` is reached; hitting the page cap sets `hubspot_truncated: true` and appends a warning to `errors`.
- **Ambiguous or Invalid Deal Data:** Deals with negative/non-finite ARR values are excluded from ARR sums and logged in `errors`; deals matching multiple campaigns even after checking `utm_source` are excluded from per-campaign attribution and logged in `errors`.
- **Rollback & Cleanup:** Because ad and CRM fetches are read-only and Slack alerts are suppressed during `SANDBOX_MODE=true`, no CRM or ad account rollback is required; to halt alerts immediately, set `SANDBOX_MODE=true` or `SLACK_ENABLED=false` or deactivate the workflow.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| `Environment variable access is blocked in Code nodes` | `N8N_BLOCK_ENV_ACCESS_IN_NODE` blocks `$env` in your n8n instance. | Enable `$env` access in Code nodes on your n8n runtime and restart n8n. |
| `At least one ad platform must be configured` | LinkedIn and Google Ads variables are empty or still set to `YOUR_...` placeholders. | Configure valid environment variables for LinkedIn Ads, Google Ads, or both. |
| `status: "COMPLETED_WITH_PARTIAL_DATA"` | One or more source APIs returned a `401`/`403`/`404`/rate-limit error or network failure. | Check `errors` in the run output, refresh expired tokens, verify account/customer IDs and API versions, and re-run. |
| High `unmatched_deals` or `missing_utm_deals` | Deal UTM property differs from `utm_campaign`, or campaign names/UTMs don't normalize to the same slug. | Set `HUBSPOT_DEAL_UTM_CAMPAIGN_PROPERTY` (and `HUBSPOT_DEAL_UTM_SOURCE_PROPERTY`) to match your CRM schema and standardize UTM naming. |
| `slack_posted` is `false` when expecting an alert | `SANDBOX_MODE` is `true`, `SLACK_ENABLED` is `false`, or `ALERT_ONLY_EXCEPTIONS=true` with no exceptions/errors. | Set `SANDBOX_MODE=false`, `SLACK_ENABLED=true`, and verify `SLACK_WEBHOOK_URL` is set. |

## Repository Layout

```text
n8n-hubspot-paid-ad-cpl-cac-payback-reconciler/
├── workflow.json          # Importable n8n workflow with config, parallel fetchers, Merge, reconciliation, and Slack gate
├── README.md              # Architecture, setup, configuration reference, schemas, troubleshooting, and operational guide
├── DISCLAIMER.md          # Standalone liability limitation and automation risk disclaimer
├── LICENSE                # MIT License (Copyright 2026 dhRobin Systems)
├── CHANGELOG.md           # Version history in Keep a Changelog format starting at v1.0.0
├── .env.example           # Environment variable template with safe placeholders
├── .gitignore             # Git ignore patterns for secrets, credentials, test outputs, and OS/IDE artifacts
└── examples/
    └── sample-output.md   # Sanitized example JSON output from a SANDBOX_MODE=true run
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-paid-ad-cpl-cac-payback-reconciler`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
