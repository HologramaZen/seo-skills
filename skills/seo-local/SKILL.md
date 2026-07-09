---
name: seo-local
description: "Local SEO analysis: GBP signals, NAP consistency, citations, reviews, local schema, multi-location strategy. Use when user says local SEO, Google Business Profile, GBP, NAP, citations, local rankings, map pack, or service area business."
user-invocable: true
argument-hint: "[url]"
license: MIT
metadata:
  author: AgriciDaniel (adapted for OpenClaw by Alfred)
  version: "2.2.0"
  category: seo
---

# Local SEO Analysis (OpenClaw Adaptation)

## What to Analyze

### 1. Google Business Profile (GBP) Signals
- **Primary category**: Matches core service
- **Additional categories**: Up to 9, no keyword stuffing
- **Business name**: Real-world name, no keyword stuffing
- **Address (NAP)**: Consistent everywhere
- **Phone**: Local area code preferred
- **Website**: Matches NAP on site
- **Hours**: Accurate, special hours updated
- **Photos**: 100+ ideal, geo-tagged
- **Reviews**: 4.0+ avg, velocity, sentiment
- **Review responses**: Owner engagement
- **Q&A**: Answered questions
- **Posts/updates**: Regular activity
- **Products/services**: Detailed with pricing
- **Attributes**: Accessibility, amenities

### 2. On-Page Local Signals
- NAP in schema (LocalBusiness) — must match GBP exactly
- Location page content — unique per location
- City + service in title/H1 — "Austin Emergency Plumber"
- Embedded Google Map — on contact/location page
- Local testimonials — with city/neighborhood
- Service area list — for SABs

### 3. Citations (Off-Page)
- NAP consistency — exact match across top 50+ directories
- Citation count — quality > quantity
- Data aggregator presence — Neustar, Acxiom, Factual, Infogroup
- Industry-specific citations — Avvo (lawyers), Healthgrades (docs), etc.
- Unstructured citations — mentions in news, blogs

### 4. Review Benchmarks (by industry)

| Industry | Good Avg Rating | Min Review Count | Velocity Target |
|----------|----------------|------------------|-----------------|
| Restaurants | 4.2+ | 200+ | 5-10/month |
| Home Services | 4.5+ | 100+ | 3-8/month |
| Medical/Dental | 4.7+ | 50+ | 2-5/month |
| Legal | 4.6+ | 30+ | 1-3/month |
| Auto Repair | 4.4+ | 75+ | 3-6/month |
| Local Retail | 4.3+ | 100+ | 5-10/month |
| Professional Services | 4.5+ | 25+ | 1-2/month |

**Velocity matters:** Sudden spikes look unnatural. Steady drip is best.

### 5. Citation Tiers

**Tier 1 (Must Have):** GBP, Bing Places, Apple Maps, Facebook, Yelp, BBB
**Tier 2 (Data Aggregators):** Neustar/Localeze, Acxiom, Factual, Infogroup/ExpressUpdate
**Tier 3 (Major Directories):** YellowPages, Superpages, Citysearch, Manta, Chamber of Commerce, Hotfrog, DexKnows
**Tier 4 (Industry-Specific):** See references/local-schema-types.md for full list
**Tier 5 (Geo/Vertical):** Local chamber, city directory, neighborhood association, local news

### 6. GBP Status Definitions

| Status | Meaning | Action |
|--------|---------|--------|
| Verified | Fully verified, can manage | Optimize |
| Pending verification | Postcard/video/phone sent | Complete verification |
| Unverified | Claimed but not verified | Verify immediately |
| Suspended | Policy violation or quality issue | Appeal, fix issues |
| Duplicate | Multiple listings for same location | Merge or close duplicates |
| Closed | Marked permanently closed | Update if wrong |
| Not found | No listing exists | Create new |

### 7. Multi-Location Strategy

**When to create location pages:**
- Physical storefront/office in the city
- Service-area business serving the city
- Legitimate local presence (staff, inventory, license)

**Page structure per location:**
```
/locations/[city]/
├── NAP (exact GBP match)
├── Unique content (600+ words primary, 500+ secondary)
├── LocalBusiness schema
├── Embedded map
├── Local reviews/testimonials
├── Service area specifics
├── Local team/staff bios
└── Directions/parking info
```

**Warning thresholds:**
- 30+ location pages → WARNING: enforce 60% unique content
- 50+ location pages → HARD STOP: require business justification

### 8. Local Schema Types

**Core:** LocalBusiness (or subtype), PostalAddress, GeoCoordinates, OpeningHoursSpecification

**Subtypes (use most specific):**
- Restaurant, FoodEstablishment, CafeOrCoffeeShop, BarOrPub
- MedicalBusiness, Hospital, MedicalClinic, Dentist, Physician
- LegalService, Attorney, AccountingService, FinancialService
- HomeAndConstructionBusiness, Plumber, Electrician, HVACBusiness
- AutoRepair, CarDealer, AutoPartsStore, AutoRental
- Store, DepartmentStore, ClothingStore, GroceryStore
- And many more — see references/local-schema-types.md

**Recommended properties:** @type, name, address, telephone, url, geo, openingHoursSpecification, priceRange, areaServed, aggregateRating, review, hasMap, logo, image, sameAs

### 9. Service Area Business (SAB) Notes

SABs hide address on GBP but must still:
- Verify via postcard to hidden address
- Set service areas (cities, zip codes, radius)
- Create location pages for top service cities
- Use LocalBusiness schema with `areaServed` (not physical address)
- Build citations with hidden address (use "suite" or just city)

## Output

### Local SEO Score: XX/100

### GBP Health
| Factor | Status | Notes |
|--------|--------|-------|
| Verification | ✅/⚠️/❌ | ... |
| Categories | ✅/⚠️/❌ | ... |
| NAP Consistency | ✅/⚠️/❌ | ... |
| Photos | ✅/⚠️/❌ | ... |
| Reviews | ✅/⚠️/❌ | ... |
| Posts | ✅/⚠️/❌ | ... |

### Citation Audit
| Tier | Found | Missing | Consistency |
|------|-------|---------|-------------|
| Tier 1 (Core) | X/6 | X | XX% |
| Tier 2 (Aggregators) | X/4 | X | XX% |
| Tier 3 (Major) | X/10 | X | XX% |
| Tier 4 (Industry) | X/8 | X | XX% |

### Review Analysis
- Average rating: X.X
- Total reviews: XXX
- Monthly velocity: X.X
- Sentiment: Positive/Neutral/Negative breakdown
- Response rate: XX%

### On-Page Local Signals
| Signal | Status | Notes |
|--------|--------|-------|
| LocalBusiness Schema | ✅/⚠️/❌ | ... |
| NAP in Schema | ✅/⚠️/❌ | ... |
| Location Pages | ✅/⚠️/❌ | ... |
| City + Service in Title | ✅/⚠️/❌ | ... |

### Prioritized Action Plan
- Critical
- High
- Medium
- Low

## DataForSEO Integration (Optional)

If DataForSEO MCP available, enrich with:
- Live local pack rankings (geo-grid)
- GBP audit via API
- Review intelligence (sentiment, topics)
- Competitor radius mapping

## Error Handling

| Scenario | Action |
|----------|--------|
| No GBP found | Report not found. Suggest creating one. |
| GBP suspended | Report suspension. Provide appeal guidance. |
| NAP mismatch | List all variants found. Recommend master NAP. |
| Too many location pages | Enforce quality gates (WARNING at 30, HARD STOP at 50). |

## OpenClaw Adaptation Notes

- Uses `web_fetch` for GBP public view, directory checks
- `web_search` for citation discovery
- Python scripts for schema generation/validation via `exec`
- Sub-agent delegation via `sessions_spawn` with `runtime: subagent`