---
name: seo-backlinks
description: "Backlink profile analysis: referring domains, anchor text, toxic links, authority metrics. Uses free sources (Moz, Bing, Common Crawl) and premium DataForSEO. Use when user says backlinks, link profile, referring domains, anchor text, toxic links, or link audit."
user-invocable: true
argument-hint: "[url]"
license: MIT
metadata:
  author: AgriciDaniel (adapted for OpenClaw by Alfred)
  version: "2.2.0"
  category: seo
---

# Backlink Profile Analysis (OpenClaw Adaptation)

## Data Sources

### Free (always available)
- **Common Crawl** — domain-level link graph, referring domains
- **Bing Webmaster Tools** — backlinks for verified sites
- **Moz Link Explorer** — DA/PA, top pages (limited free tier)

### Premium (when DataForSEO MCP available)
- **DataForSEO Backlinks API** — full link graph, spam scores, anchor distribution, lost/new links, page-level metrics

## What to Analyze

### Authority Metrics
- Domain Authority / Domain Rating (scale 0-100)
- Page Authority for key pages
- Referring domains count (unique IPs / C-classes)
- Total backlinks

### Anchor Text Distribution
| Anchor Type | % | Risk Level |
|-------------|---|------------|
| Branded | XX% | Low |
| Naked URL | XX% | Low |
| Generic ("click here") | XX% | Low |
| Partial match | XX% | Medium |
| Exact match | XX% | High |
| Commercial | XX% | High |

### Link Quality Signals
- Spam score / toxicity
- Link velocity (new/lost per month)
- Topical relevance of referring domains
- TLD distribution (.com, .edu, .gov, ccTLDs)
- Follow vs nofollow ratio

### Competitor Gap
- Referring domains you lack
- High-authority links competitors have
- Anchor text opportunities

## Output

### Backlink Health Score: XX/100

### Summary
| Metric | Value | Benchmark |
|--------|-------|-----------|
| Referring Domains | XX | >50 (competitive) |
| Domain Authority | XX | >40 (competitive) |
| Spam Score | XX% | <10% |
| Follow/NoFollow | XX/XX | ~70/30 |

### Top Referring Domains
| Domain | DA | Links | Anchor Sample | Spam Score |
|--------|----|-------|---------------|------------|

### Toxic Links (if detected)
| Source URL | Target URL | Anchor | Spam Score | Action |
|------------|------------|--------|------------|--------|

### Anchor Text Cloud
Visual or tabular distribution

### Recommendations
- Disavow candidates
- Link building targets
- Anchor diversification strategy
- Competitor gap opportunities

## Error Handling

| Scenario | Action |
|----------|--------|
| No backlink data | Report available sources. Note if DataForSEO unavailable. |
| Rate limited | Report partial results. Suggest retry. |
| DA/PA unavailable | Use Common Crawl domain metrics as proxy. |

## OpenClaw Adaptation Notes

- Free sources via web APIs / web_search
- DataForSEO via MCP when configured
- Disavow file generation included
- Reports saved as markdown