---
name: seo-geo
description: "AI Overviews / Generative Engine Optimization. Citability scoring, primary-source evidence, llms.txt, AI crawler access, brand mention signals. Use when user says AI Overviews, GEO, AI search, generative engine optimization, or LLM visibility."
user-invocable: true
argument-hint: "[url]"
license: MIT
metadata:
  author: AgriciDaniel (adapted for OpenClaw by Alfred)
  version: "2.2.0"
  category: seo
---

# AI Overviews / Generative Engine Optimization (OpenClaw Adaptation)

## Core Principle

Per Google's AI Optimization Guide: "AEO" and "GEO" are rebranded labels for SEO. AI Overviews and AI Mode are grounded in the same ranking and quality systems as classic Search. Pages must be indexed and eligible for snippet display to appear in any AI feature.

## What to Analyze

### 1. AI Crawler Access
- robots.txt: allow `Googlebot`, `GPTBot`, `ChatGPT-User`, `ClaudeBot`, `PerplexityBot`, `Bytespider`, `CCBot`
- Check for accidental blocking of AI crawlers
- Note: `Google-Extended` controls Gemini training, NOT search visibility

### 2. llms.txt
- Check for `llms.txt` at root (AI training data license + content pointers)
- Validate format and content
- See `references/llms-txt-guide.md`

### 3. Citability Scoring
Claude SEO scores passage citability (optimal 134-167 word self-contained answer blocks), question-based heading hierarchy, attribution density, structured data coverage, and entity presence across Wikipedia, Reddit, YouTube, and LinkedIn.

### 4. Structured Data for AI
- Article, FAQPage (retired from rich results but aids AI parsing), QAPage for genuine Q&A
- Structured content schemas help AI systems parse and attribute content

### 5. Topical Authority
- AI systems preferentially cite sources demonstrating deep expertise
- Build content clusters, not isolated pages
- Cross-reference `seo-cluster` skill

### 6. Entity Clarity
- Organization, Person schema for brand/author definition
- Clear entity definitions across platforms

### 7. Multi-Platform Tracking
Monitor visibility across:
- Google AI Overviews
- Google AI Mode (Gemini 3.5 Flash, 1B+ monthly users, distinct from Overviews — ~14% URL overlap)
- ChatGPT (browsing + training)
- Perplexity
- Bing Copilot

Treat AI citation as a standalone KPI alongside organic rankings and traffic.

## Key Myths (Evidence-Based Reframes)

Read `skills/seo-geo/references/llmstxt-evidence.md` for primary-source evidence on:
1. **llms.txt is not currently a citation lever** — no evidence it directly influences AI citations
2. **Content chunking is not required** — AI systems can extract from full pages
3. **AI-specific keyword rewriting is unnecessary** — synonym understanding is sufficient

## Output

### GEO Readiness Score: XX/100

### Breakdown
| Factor | Score | Notes |
|--------|-------|-------|
| AI Crawler Access | XX/100 | ... |
| llms.txt | XX/100 | ... |
| Citability | XX/100 | ... |
| Structured Data | XX/100 | ... |
| Topical Authority | XX/100 | ... |
| Entity Clarity | XX/100 | ... |
| Multi-Platform Visibility | XX/100 | ... |

### Critical Issues
### Recommendations

## Google AI Optimization Guide Reference

Primary-source synthesis in `skills/seo-geo/references/google-ai-optimization-guide.md` — shared with `seo-geo` skill.

## Error Handling

| Scenario | Action |
|----------|--------|
| URL unreachable | Report error with status code. Suggest verifying URL and checking if site is publicly accessible. |
| Robots.txt blocks AI crawlers | Report which AI crawlers are blocked. Explain implications for AI visibility. |
| No indexable content | Report that page cannot be indexed (noindex, auth wall, etc.). AI features require indexability. |

## OpenClaw Adaptation Notes

- Uses `web_fetch` for page retrieval and robots.txt check
- Python scripts for analysis via `exec`
- Multi-platform monitoring via API calls where available