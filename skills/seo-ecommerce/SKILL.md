---
name: seo-ecommerce
description: "E-commerce SEO intelligence: product schema, faceted navigation, marketplace intelligence, Merchant Center optimization. Use when user says e-commerce SEO, product schema, Merchant Center, product feed, or marketplace SEO."
user-invocable: true
argument-hint: "[url]"
license: MIT
metadata:
  author: Matej Marjanovic (adapted for OpenClaw by Alfred)
  version: "2.2.0"
  category: seo
---

# E-commerce SEO Intelligence (OpenClaw Adaptation)

## What to Analyze

### Product Schema (Product / ProductGroup)
- Required: name, image, description, sku, brand, offers
- Offers: price, priceCurrency, availability, url, validFrom
- Reviews: aggregateRating, review
- Shipping/return policies (required March 2025+)
- Product variants: ProductGroup with variesBy, hasVariant
- Certification markup (energy ratings, safety) — April 2025+

### Category / Collection Pages
- Unique intro content (not just product grid)
- BreadcrumbList schema
- Faceted navigation SEO (indexable vs parameterized)
- Pagination vs infinite scroll

### Merchant Center / Product Feed
- Feed completeness (GTIN, MPN, brand, condition)
- Product attributes (color, size, material, pattern, age_group, gender)
- AI-generated image labeling (DigitalSourceType: trainedAlgorithmicMedia)
- AI-generated title/description labeling
- Shipping/return settings at Organization level (Nov 2025+)
- Content API for Shopping sunset Aug 18, 2026 → migrate to Merchant API

### Marketplace Intelligence
- Amazon: ASIN optimization, A+ content, Brand Registry
- Google Shopping: free listings vs paid, GTIN requirements
- Walmart/Target: feed specs, attribute mapping
- Price competitiveness monitoring

### Technical E-commerce
- Faceted navigation: rel=canonical, noindex, parameter handling
- Product URL structure: /product/sku vs /category/product
- Out-of-stock handling (404 vs 200 with availability=OutOfStock)
- Duplicate content: variant pages, color/size parameters
- Crawl budget for large catalogs

## Output

### E-commerce SEO Score: XX/100

### Product Schema Audit
| Product | Schema Status | Missing Required | Missing Recommended | Issues |
|---------|---------------|------------------|---------------------|--------|

### Category Page Analysis
| Category | Content Score | Schema | Facets | Issues |
|----------|---------------|--------|--------|--------|

### Merchant Center Feed
| Attribute | Coverage | Issues |
|-----------|----------|--------|

### Marketplace Opportunities
| Marketplace | Status | Priority Actions |
|-------------|--------|------------------|

### Recommendations

## OpenClaw Adaptation Notes

- Uses `web_fetch` for product page analysis
- Schema validation via Python
- Merchant Center API via Google credentials
- Outputs markdown + JSON for feed fixes