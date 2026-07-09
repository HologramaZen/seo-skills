---
name: seo-content-brief
description: "Generate detailed SEO content brief with target keywords, outline, internal links, and word count targets. Use when user says content brief, SEO brief, keyword outline, or content plan for a topic."
user-invocable: true
argument-hint: "[topic or url]"
license: MIT
metadata:
  author: puneetindersingh (adapted for OpenClaw by Alfred)
  version: "2.2.0"
  category: seo
---

# SEO Content Brief Generation (OpenClaw Adaptation)

## What to Analyze

When given a topic:
1. Research target keywords (volume, difficulty, intent)
2. Analyze SERP for top 10 results
3. Extract heading structures from ranking pages
4. Identify content gaps and unique angles

When given a URL:
1. Analyze existing page content and gaps
2. Research competitor pages on same topic
3. Identify keyword expansion opportunities

## Output

### Content Brief

**Target Keyword:** [primary keyword]
**Secondary Keywords:** [list with volumes]
**Search Intent:** [informational/commercial/transactional/navigational]
**Content Type:** [blog post/guide/landing page/category page]
**Target Word Count:** [minimum based on page type]
**Difficulty Score:** [0-100]

### SERP Analysis
| Rank | Domain | Title | Word Count | Content Type |
|------|--------|-------|------------|--------------|
| 1 | ... | ... | ... | ... |

### Recommended Outline

**H1:** [Primary title with keyword]

**H2:** [Section 1]
- H3: [Subsection]
- H3: [Subsection]

**H2:** [Section 2]
- H3: [Subsection]
- H3: [Subsection]

**H2:** [Section 3]
...

### Key Points to Cover
- [Key point 1 with supporting data/statistics]
- [Key point 2 with examples]
...

### Internal Link Opportunities
| Target Page | Anchor Text | Context |
|-------------|-------------|---------|

### External Sources to Cite
| Source | URL | What to Reference |
|--------|-----|-------------------|

### E-E-A-T Requirements
- Author expertise signals needed
- First-hand experience elements
- Trust signals to include

### Meta Tags
**Title:** [50-60 chars with keyword]
**Meta Description:** [150-160 chars with CTA]

### Content Quality Gates
- Minimum word count: [per page type]
- Unique content %: [per page type]
- Readability: Flesch 60-70
- Heading hierarchy: H1 → H2 → H3

### AI Citation Optimization
- Answer-first format for key questions
- Structured data (Article schema)
- Clear statistics with sources
- Definition patterns for key terms

## OpenClaw Adaptation Notes

- Uses `web_search` for SERP analysis
- Keyword research via DataForSEO when available
- Output saved as markdown file in workspace