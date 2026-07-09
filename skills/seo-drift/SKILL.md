---
name: seo-drift
description: "SEO drift monitoring: capture baselines, compare current state, track history. Detects regressions and improvements over time. Use when user says drift monitoring, SEO baseline, track SEO changes, or regression detection."
user-invocable: true
argument-hint: "[baseline|compare|history] [url]"
license: MIT
metadata:
  author: Dan Colta (adapted for OpenClaw by Alfred)
  version: "2.2.0"
  category: seo
---

# SEO Drift Monitoring (OpenClaw Adaptation)

## Commands

### `/seo drift baseline <url>`
Capture current SEO state as baseline:
- Technical: indexation, CWV, schema, sitemap
- Content: word counts, headings, keyword presence
- On-page: titles, descriptions, headings, images
- Off-page: backlink count, referring domains
- Local: GBP data, citations, reviews

Stored in SQLite: `drift_history.db`

### `/seo drift compare <url>`
Compare current state to latest baseline:
- Detect regressions (critical findings)
- Detect improvements
- Calculate drift score (0-100, lower = more drift)

### `/seo drift history <url>`
Show drift timeline:
- Date | Health Score | Critical Changes | Summary
- Trend visualization

## Baseline Data Points

| Category | Metrics |
|----------|---------|
| Technical | Indexed pages, CWV (LCP/INP/CLS), Schema types, Sitemap URLs |
| Content | Total words, H1 count, H2 count, Target keyword presence, Readability |
| On-Page | Title length, Meta desc length, Image count, Alt text %, Internal links |
| Off-Page | Referring domains, Total backlinks, Brand mentions |
| Local | GBP rating, Review count, Citation consistency % |

## Output

### Drift Report

**Drift Score: XX/100** (100 = no drift)

### Regressions (Critical)
| Metric | Baseline | Current | Change | Impact |
|--------|----------|---------|--------|--------|

### Improvements
| Metric | Baseline | Current | Change | Impact |
|--------|----------|---------|--------|--------|

### Stable
| Metric | Value |
|--------|-------|

### Trend
- Last 7 days: [trend]
- Last 30 days: [trend]
- Last 90 days: [trend]

## Storage

SQLite database: `drift_history.db`
- Table: `baselines` (url, timestamp, data_json)
- Table: `comparisons` (url, baseline_id, timestamp, drift_score, changes_json)

## OpenClaw Adaptation Notes

- Python script: `scripts/drift_history.py`
- JSON serialization for storage
- Integrated with audit for automatic baseline capture