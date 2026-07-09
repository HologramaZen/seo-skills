---
name: seo-hreflang
description: "Hreflang/i18n SEO audit and generation. Validates hreflang tags, checks cultural adaptation, content parity across languages. Use when user says hreflang, international SEO, i18n, multilingual SEO, or language targeting."
user-invocable: true
argument-hint: "[url]"
license: MIT
metadata:
  author: AgriciDaniel (adapted for OpenClaw by Alfred)
  version: "2.2.0"
  category: seo
---

# Hreflang / i18n SEO Audit & Generation (OpenClaw Adaptation)

## What to Analyze

### Hreflang Validation
- Presence of hreflang tags (HTML head, HTTP header, or sitemap)
- Correct ISO language/region codes (e.g., `en-US`, `es-MX`)
- Bidirectional links (every page points to all alternates)
- Self-referencing hreflang on each page
- `x-default` for unmatched languages
- No hreflang on noindex pages
- Canonical consistency (canonical matches one hreflang)

### Common Errors
| Error | Severity | Fix |
|-------|----------|-----|
| Missing return tags | Critical | Add bidirectional links |
| Invalid language code | Critical | Use ISO 639-1 + ISO 3166-1 |
| Multiple for same language | High | Consolidate |
| Hreflang on blocked pages | High | Remove noindex/robots block |
| Conflicting canonical | Critical | Align canonical with hreflang |
| Missing x-default | Medium | Add x-default for language selector |

### Content Parity
- Equivalent content depth across languages
- Localized (not just translated) content
- Currency, units, dates, addresses adapted
- Local contact info per region
- Cultural adaptation of images/examples

### Technical Setup
- ccTLD / subdomain / subdirectory structure
- Geo-targeting in Search Console
- Server location / CDN per region
- Language detection (no auto-redirect)
- `Content-Language` header

## Generation

When user invokes `/seo hreflang generate`:
1. Collect all language versions of a page
2. Validate existing implementation
3. Generate complete hreflang tag set
4. Output XML sitemap with hreflang extensions

## Output

### Hreflang Report

**Score: XX/100**

### Implementation Status
| Page | Self-Ref | Alternates | Return Tags | x-default | Issues |
|------|----------|------------|-------------|-----------|--------|

### Content Parity
| Language | Word Count | Unique Content | Localized Elements |
|----------|------------|----------------|-------------------|

### Recommendations

### Generated Hreflang Tags
```html
<link rel="alternate" hreflang="en-US" href="https://example.com/en-us/page" />
<link rel="alternate" hreflang="es-MX" href="https://example.com/es-mx/page" />
<link rel="alternate" hreflang="x-default" href="https://example.com/page" />
```

## Cultural Profiles Reference

Load `references/cultural-profiles.md` for region-specific adaptation guidelines (date formats, number formats, color meanings, trust signals, etc.).

## OpenClaw Adaptation Notes

- Uses `web_fetch` for page analysis
- Generates hreflang XML for sitemaps
- Validation via Python script