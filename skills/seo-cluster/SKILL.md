---
name: seo-cluster
description: "SERP-based semantic clustering and content architecture. Groups keywords by SERP overlap to build topic clusters. Use when user says keyword clustering, topic clusters, content architecture, semantic SEO, or SERP clustering."
user-invocable: true
argument-hint: "[seed-keyword]"
license: MIT
metadata:
  author: Lutfiya Miller (adapted for OpenClaw by Alfred)
  version: "2.2.0"
  category: seo
---

# SERP-Based Semantic Clustering (OpenClaw Adaptation)

## Process

1. **Fetch SERPs** for seed keyword + related keywords (via DataForSEO or web_search)
2. **Calculate overlap** — URLs appearing in multiple SERPs
3. **Cluster** — group keywords with >40% URL overlap
4. **Map architecture** — hub page + spoke pages per cluster
5. **Output** content brief for each cluster

## Methodology

- Uses live SERP data, not keyword similarity
- Google's revealed preference for intent determines clusters
- Minimum 3 keywords per cluster
- Overlap threshold: 40% (configurable)

## Output

### Cluster Map

| Cluster | Keywords | Search Intent | Hub Page | Spoke Pages |
|---------|----------|---------------|----------|-------------|

### Content Architecture

```
/topic-hub/
├── hub-page (comprehensive guide)
├── spoke-1 (subtopic)
├── spoke-2 (subtopic)
└── spoke-3 (subtopic)
```

### Per-Cluster Brief
- Target keywords (primary + secondary)
- Search intent
- SERP features present
- Recommended word count
- Heading outline
- Internal link targets
- Schema opportunities

## DataForSEO Integration (Optional)

If available, use:
- `serp_organic_live_advanced` for real SERPs
- `dataforseo_labs_keyword_suggestions` for keyword expansion
- `dataforseo_labs_bulk_keyword_difficulty` for prioritization

## Error Handling

| Scenario | Action |
|----------|--------|
| No SERP data | Report limitation. Suggest DataForSEO or manual SERP review. |
| Single-keyword cluster | Flag as potential standalone page. |
| Too many clusters (>20) | Suggest higher overlap threshold. |

## OpenClaw Adaptation Notes

- SERP fetching via web_search + DataForSEO when available
- Clustering algorithm in Python script
- Outputs markdown + JSON for content briefs