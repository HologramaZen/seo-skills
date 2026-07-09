---
name: seo-sxo
description: "Search Experience Optimization: page-type analysis, user stories, personas, journey mapping. Use when user says SXO, search experience, user journey, page type mismatch, or persona scoring."
user-invocable: true
argument-hint: "[url]"
license: MIT
metadata:
  author: Florian Schmitz (adapted for OpenClaw by Alfred)
  version: "2.2.0"
  category: seo
---

# Search Experience Optimization (OpenClaw Adaptation)

## What to Analyze

### Page-Type Detection
Identify the true page type vs what the site thinks it is:
- Homepage
- Category/Listing
- Product/Service Detail
- Article/Blog Post
- Landing Page
- Contact/Conversion
- About/Trust
- Search Results (internal)
- Error/404

### Page-Type Mismatch
| Expected Type | Actual Signals | Gap |
|---------------|----------------|-----|
| Product | Thin content, no schema, no reviews | Critical |

### User Stories
For each page type, map user stories:
- **Who:** [Persona]
- **What:** [Task/Goal]
- **Why:** [Motivation]
- **Success:** [Completion criteria]

### Persona Scoring
Score page against key personas (0-100):
| Persona | Relevance | Task Completion | Trust | Overall |
|---------|-----------|-----------------|-------|---------|

### Journey Stage Mapping
| Stage | Pages | Gaps |
|-------|-------|------|
| Awareness | Blog, Guide | ... |
| Consideration | Category, Comparison | ... |
| Decision | Product, Pricing, Contact | ... |
| Retention | Account, Support, Docs | ... |

## Output

### SXO Score: XX/100

### Page-Type Audit
| URL | Declared Type | Detected Type | Mismatch | Severity |
|-----|---------------|---------------|----------|----------|

### Persona Coverage
| Persona | Pages Serving | Score | Gaps |
|---------|---------------|-------|------|

### Journey Coverage
| Stage | Coverage | Missing Pages |
|-------|----------|---------------|

### Recommendations

## OpenClaw Adaptation Notes

- Uses `web_fetch` + content analysis
- Persona definitions configurable
- Outputs journey map visualization data