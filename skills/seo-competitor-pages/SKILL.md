---
name: seo-competitor-pages
description: "Generate competitor comparison pages for SEO. Analyzes competitor strengths, weaknesses, and creates structured comparison content. Use when user says competitor comparison, vs page, alternative page, or competitor analysis."
user-invocable: true
argument-hint: "[url or generate]"
license: MIT
metadata:
  author: AgriciDaniel (adapted for OpenClaw by Alfred)
  version: "2.2.0"
  category: seo
---

# Competitor Comparison Page Generation (OpenClaw Adaptation)

## Modes

### Analyze Competitor
- Input: competitor URL or domain
- Output: content gaps, keyword overlaps, page-type analysis

### Generate Comparison Page
- Input: your URL + competitor URLs
- Output: structured comparison page with:
  - Feature matrix
  - Pricing comparison
  - Pros/cons
  - Schema markup (Product, Service, or ComparisonPage)

## Output Structure

### Comparison Page Template

**H1:** [Your Brand] vs [Competitor 1] vs [Competitor 2]: [Category] Comparison 2026

**Quick Verdict:** [2-3 sentence summary]

**Comparison Table:**
| Feature | You | Competitor 1 | Competitor 2 |
|---------|-----|--------------|--------------|
| Price | $X | $Y | $Z |
| Feature A | ✅ | ❌ | ✅ |

**Deep Dive Sections:**
- [Your Brand] Overview
- [Competitor 1] Overview
- [Competitor 2] Overview
- Key Differentiators
- Pricing Deep Dive
- Who Should Choose Each

**Schema:** ComparisonPage or ProductGroup markup

## Quality Gates

- All claims verifiable
- No misleading comparisons
- Update date visible
- Disclosure if affiliate

## OpenClaw Adaptation Notes

- Web search for competitor data
- Outputs markdown + HTML template
- Schema generation included