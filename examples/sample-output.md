# Sample Output (`SANDBOX_MODE=true`)

Sanitized output emitted at `Finalize Reconciliation Output` during a sandbox test run:

```json
{
  "run_id": "recon_2026-11-29T07-00-00-000Z",
  "generated_at": "2026-11-29T07:00:01.840Z",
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
  "campaigns": [
    {
      "platform": "linkedin",
      "campaign_name": "zzz_TEST_RevOps_Pipeline_Q4",
      "campaign_slug": "zzz-test-revops-pipeline-q4",
      "currency": "USD",
      "spend": 4000,
      "impressions": 48500,
      "clicks": 610,
      "platform_conversions": 25,
      "cpl": 160,
      "closed_won_customers": 1,
      "closed_won_arr": 24000,
      "cac": 4000,
      "estimated_monthly_gross_profit": 1600,
      "estimated_payback_months": 2.5,
      "target_payback_months": 12,
      "exceeds_payback_threshold": false,
      "flags": [],
      "warnings": []
    },
    {
      "platform": "google_ads",
      "campaign_name": "zzz_TEST_Search_HighIntent_Broad",
      "campaign_slug": "zzz-test-search-highintent-broad",
      "currency": "USD",
      "spend": 2400,
      "impressions": 19200,
      "clicks": 430,
      "platform_conversions": 16,
      "cpl": 150,
      "closed_won_customers": 1,
      "closed_won_arr": 12000,
      "cac": 2400,
      "estimated_monthly_gross_profit": 800,
      "estimated_payback_months": 3,
      "target_payback_months": 12,
      "exceeds_payback_threshold": false,
      "flags": [],
      "warnings": []
    }
  ],
  "payback_breaches": [],
  "exceptions": [],
  "errors": [
    "Unmatched UTM campaign 'zzz-test-unmapped-campaign' on deal 90000000003."
  ],
  "should_notify_slack": false,
  "slack_posted": false
}