---
name: seo-dataforseo
description: "Live SEO data via DataForSEO MCP: SERP positions, keyword metrics, backlinks, on-page analysis, business listings, AI visibility. Extension mirror - requires separate install."
user-invocable: true
argument-hint: "[command]"
license: MIT
metadata:
  author: AgriciDaniel (adapted for OpenClaw by Alfred)
  version: "2.2.0"
  category: seo
---

# DataForSEO Live SEO Data (Extension Mirror)

This is an extension mirror skill. Install via `extensions/dataforseo/install.sh` (Unix) or `extensions/dataforseo/install.ps1` (Windows).

## Commands

### `/seo dataforseo serp <keyword>`
Live SERP data:
- Organic results (position, title, URL, snippet)
- SERP features (FAQ, People Also Ask, AI Overview, etc.)
- Paid results
- Local pack
- Images/videos

### `/seo dataforseo keywords <seed>`
Keyword research:
- Search volume (Google Ads)
- Keyword difficulty
- CPC
- Search intent
- Related keywords
- Questions

### `/seo dataforseo backlinks <url>`
Backlink profile:
- Referring domains
- Domain/page authority
- Anchor text distribution
- Spam score
- New/lost links
- Topical relevance

### `/seo dataforseo onpage <url>`
On-page analysis:
- Lighthouse scores
- Meta tags
- Headings
- Content metrics
- Technical issues
- Schema detection

### `/seo dataforseo local <query>`
Local SEO data:
- GBP rankings (geo-grid)
- Competitor radius map
- Review intelligence
- Citation audit

### `/seo dataforseo ai-visibility <domain>`
AI search visibility:
- ChatGPT mentions
- Perplexity citations
- Bing Copilot visibility
- Brand mention tracking

## Output

Structured JSON + markdown summaries per command.

## Requirements

- DataForSEO account with API credentials
- MCP server configured
- Credentials in `~/.config/claude-seo/`

## OpenClaw Adaptation Notes

- MCP tool calls via OpenClaw's MCP integration
- Results cached for audit enrichment
- Fallback to free sources when unavailable