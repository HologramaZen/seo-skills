---
name: seo-google
description: "Google SEO APIs integration: Search Console, PageSpeed Insights, CrUX, Indexing API, GA4. Requires credentials. Use when user says GSC, Search Console, PageSpeed, CrUX, Indexing API, or Google Analytics."
user-invocable: true
argument-hint: "[command] [url]"
license: MIT
metadata:
  author: AgriciDaniel (adapted for OpenClaw by Alfred)
  version: "2.2.0"
  category: seo
---

# Google SEO APIs Integration (OpenClaw Adaptation)

## Prerequisites

Google API credentials must be configured:
- Service account with Search Console, PageSpeed, GA4 access
- Or OAuth credentials for user-level access
- Credentials stored securely (referenced via environment variables)

Run `python3 scripts/google_auth.py --check` to verify.

## Commands

### `/seo google gsc <url>`
Search Console data:
- Query performance (clicks, impressions, CTR, position)
- Page-level indexation status
- URL Inspection API (live test)
- Sitemap status

### `/seo google pagespeed <url>`
PageSpeed Insights:
- Lab data (Lighthouse)
- Field data (CrUX) — real user CWV
- Opportunities & diagnostics

### `/seo google crux <url>`
CrUX API:
- 75th percentile CWV (LCP, INP, CLS)
- 25-week trend (CrUX History)
- Origin-level + page-level
- LCP subparts (TTFB, load delay, load time, render delay)

### `/seo google index <url>`
Indexing API:
- Submit URL for indexing
- Check indexation status
- Batch submission (up to 200/day)

### `/seo google ga4 <property-id>`
GA4 data:
- Organic traffic trends
- Landing page performance
- User engagement metrics
- Conversion events from organic

### `/seo google report full --domain <domain> --data <audit-dir>`
Generate professional PDF report using WeasyPrint:
- Executive summary
- Charts (CWV gauges, query bars, index donut)
- Prioritized recommendations with effort estimates
- Implementation roadmap

## Tiered Credential System

| Tier | Credentials | APIs Unlocked |
|------|-------------|---------------|
| 0 | API key | PageSpeed Insights, CrUX, CrUX History (25-week trends) |
| 1 | + OAuth/Service Account | Search Console (queries, URL Inspection, sitemaps), Indexing API |
| 2 | + GA4 property | GA4 organic traffic, top landing pages, device/country breakdown |
| 3 | + Ads developer token | Keyword Planner search volume & competition |

All credentials live under `~/.config/claude-seo/` with `0o600` permissions.

## Output

Structured JSON + markdown reports per command.

## OpenClaw Adaptation Notes

- Python scripts in `scripts/` use Google API client libraries
- Credentials loaded from environment / secure config
- Sub-agent delegation via `sessions_spawn` when Google APIs detected
- PDF generation via WeasyPrint + matplotlib charts