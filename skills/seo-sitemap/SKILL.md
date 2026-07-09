---
name: seo-sitemap
description: "Sitemap analysis and generation. Checks XML sitemap structure, coverage, quality gates, and missing pages. Can also generate sitemaps. Use when user says sitemap, XML sitemap, sitemap analysis, or generate sitemap."
user-invocable: true
argument-hint: "[url or generate]"
license: MIT
metadata:
  author: AgriciDaniel (adapted for OpenClaw by Alfred)
  version: "2.2.0"
  category: seo
---

# Sitemap Analysis & Generation (OpenClaw Adaptation)

## Analysis

### 1. Discovery
- Check robots.txt for `Sitemap:` directive
- Check common locations: `/sitemap.xml`, `/sitemap_index.xml`, `/sitemap/`
- Check HTTP headers for `X-Sitemap` or `Link: rel="sitemap"`

### 2. Parse & Validate
- XML well-formedness
- Schema validation against sitemap.org protocol
- Check for gzip compression (recommended for >50k URLs)

### 3. Structure Analysis

**Sitemap Index** (for sites >50k URLs or multi-section):
- References child sitemaps
- Each child <50k URLs and <50MB uncompressed

**URL Entries** (per sitemap):
| Element | Required | Notes |
|---------|----------|-------|
| `<loc>` | Yes | Absolute URL, <2048 chars |
| `<lastmod>` | Recommended | ISO 8601 (YYYY-MM-DD or YYYY-MM-DDThh:mm:ss+00:00) |
| `<changefreq>` | Optional | never, yearly, monthly, weekly, daily, hourly, always |
| `<priority>` | Optional | 0.0-1.0, relative only |

### 4. Quality Gates

| Check | Threshold | Severity |
|-------|-----------|----------|
| URLs return 200 | 100% | Critical if <100% |
| No 3xx/4xx/5xx in sitemap | 0 | Critical |
| `<lastmod>` present | >90% | High |
| `<lastmod>` accurate (matches page) | 100% | High |
| No duplicate URLs | 0 | Medium |
| No non-canonical URLs | 0 | Medium |
| No URLs blocked by robots.txt | 0 | High |
| No noindex URLs | 0 | High |
| No parameter/filter URLs | 0 | Medium |
| Pagination URLs handled | Per pagination strategy | Medium |
| Hreflang consistency | Matches page hreflang | Medium |

### 5. Coverage Analysis
- Compare sitemap URLs vs crawlable site URLs
- Find orphan pages (crawlable but not in sitemap)
- Find sitemap-only URLs (in sitemap but not crawlable)
- Calculate coverage percentage

### 6. Specialized Sitemaps
- **Image sitemap**: `<image:image>` extensions
- **Video sitemap**: `<video:video>` extensions
- **News sitemap**: `<news:news>` (Google News publishers only)
- **Mobile sitemap**: deprecated, not needed

## Generation

When user invokes `/seo sitemap generate [url]` or provides a crawl result:

1. Crawl site (respecting robots.txt, max 500 pages by default)
2. Filter to indexable, canonical URLs
3. Group by section (blog, products, categories, etc.)
4. Generate sitemap index + child sitemaps
5. Include `<lastmod>` from page headers or content dates
6. Output to `sitemap.xml` / `sitemap_index.xml`

## Output

### Sitemap Report

**Sitemap Health Score: XX/100**

| Metric | Value |
|--------|-------|
| Sitemaps found | X |
| Total URLs | X |
| Indexable URLs | X |
| Coverage | XX% |
| Errors | X |

### Issues Found (by severity)

**Critical:**
- URLs returning non-200 status
- URLs blocked by robots.txt
- URLs with noindex

**High:**
- Missing or inaccurate `<lastmod>`
- Non-canonical URLs in sitemap

**Medium:**
- Duplicate URLs
- Parameter URLs in sitemap
- Pagination handling issues

**Low:**
- Missing `<changefreq>` / `<priority>`
- Compression not enabled for large sitemaps

### Recommendations

### Missing Pages Report (if coverage < 95%)

| Page | Status | Reason Not in Sitemap |
|------|--------|----------------------|

## Error Handling

| Scenario | Action |
|----------|--------|
| No sitemap found | Report that no sitemap was discovered. Recommend creating one. |
| Sitemap URL returns 404 | Report the broken sitemap reference. Suggest fixing robots.txt or sitemap location. |
| Invalid XML | Report parsing error with line/column. Suggest regenerating sitemap. |
| Sitemap too large (>50k URLs or >50MB) | Flag as error. Recommend splitting into sitemap index with child sitemaps. |

## OpenClaw Adaptation Notes

- Uses `web_fetch` for sitemap retrieval
- XML parsing via Python `xml.etree.ElementTree` or `lxml`
- Crawl via custom Python script using `requests`/`httpx`
- Sub-agent delegation via `sessions_spawn` with `runtime: subagent`