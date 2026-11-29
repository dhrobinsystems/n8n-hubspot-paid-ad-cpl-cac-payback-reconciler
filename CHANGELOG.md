# Changelog

All notable changes to `n8n-hubspot-paid-ad-cpl-cac-payback-reconciler` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-11-29

### Added
- Daily `07:00 UTC` schedule trigger and configuration validator (`Load & Validate Reconciliation Config`) enforcing `SANDBOX_MODE=true` by default and requiring `HUBSPOT_ACCESS_TOKEN` plus at least one ad channel.
- LinkedIn Ads campaign name lookup (`adCampaigns`) and daily `adAnalytics` extraction with versioned parameters and retry backoff.
- Google Ads daily campaign metrics extraction via GAQL `searchStream` with `costMicros` conversion and retry backoff.
- Paginated HubSpot Closed-Won deal search (`hs_is_closed_won=true`) over the configured UTC lookback window.
- Explicit `Merge` node (`Merge All Source Payloads`) synchronizing LinkedIn, Google Ads, and HubSpot branches before reconciliation.
- Campaign UTM reconciliation engine calculating CPL, CAC, estimated monthly gross profit, estimated payback months, currency mismatch flags, and `PAYBACK_THRESHOLD_EXCEEDED` flags.
- Sandbox-gated and exception-aware Slack digest delivery (`Should Post Slack Digest?` and `Post Slack Exception Digest`) and structured final output (`Finalize Reconciliation Output`).
- Full documentation suite (`README.md`, `DISCLAIMER.md`, `LICENSE`, `CHANGELOG.md`, `.env.example`, `.gitignore`, and `examples/sample-output.md`).