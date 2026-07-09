---
name: seo-plan
description: "Strategic SEO planning with templates for SaaS, local, e-commerce, publishers, agencies. Use when user says SEO strategy, SEO plan, keyword strategy, content strategy, or SEO roadmap."
user-invocable: true
argument-hint: "[business-type]"
license: MIT
metadata:
  author: AgriciDaniel (adapted for OpenClaw by Alfred)
  version: "2.2.0"
  category: seo
---

# Strategic SEO Planning (OpenClaw Adaptation)

## Process

1. **Detect or confirm business type**: SaaS, local, e-commerce, publisher, agency, other
2. **Gather context**: goals, target audience, competitors, current state, resources
3. **Select template**: load appropriate planning template from `assets/templates/`
4. **Interactive planning**: walk through framework with user
5. **Generate deliverable**: strategic plan with prioritized roadmap

## Business Type Templates

### SaaS SEO Plan
**Focus**: Product-led growth, feature pages, comparison content, integration pages, documentation SEO
**Key pillars**:
- Product feature pages (BOFU)
- Integration pages (high intent)
- Comparison/alternative pages
- Use case/solution pages
- Academy/documentation SEO
- Free tool/calculator pages
**Metrics**: Demo requests, trial signups, feature page traffic

### Local Service SEO Plan
**Focus**: GBP optimization, location pages, review generation, citation building, local schema
**Key pillars**:
- Google Business Profile completeness
- NAP consistency audit/cleanup
- Location page content strategy
- Review acquisition system
- Local citation campaign
- Service-area page expansion
**Metrics**: Map pack rankings, calls, direction requests, form fills

### E-commerce SEO Plan
**Focus**: Product/category optimization, faceted navigation, schema, marketplace intelligence
**Key pillars**:
- Category page content + schema
- Product page optimization (PDP)
- Faceted navigation SEO
- Review/schema markup
- Merchant Center feed optimization
- Competitive price monitoring
**Metrics**: Product page traffic, add-to-cart rate, revenue per session

### Publisher SEO Plan
**Focus**: Content clusters, author authority, news SEO, evergreen refresh, programmatic
**Key pillars**:
- Topic cluster architecture
- Author E-E-A-T profiles
- Article schema + NewsArticle
- Content refresh calendar
- Programmatic content (glossaries, tools)
- AI Overview optimization
**Metrics**: Organic sessions, RPM, AI citation rate

### Agency SEO Plan
**Focus**: Case studies, service pages, lead gen, authority building
**Key pillars**:
- Service page SEO
- Case study optimization
- Thought leadership content
- Partner/integration pages
- Client logo/schema markup
- Referral traffic optimization
**Metrics**: Qualified leads, proposal requests, brand searches

## Framework

### Phase 1: Foundation (Month 1)
- Technical audit & fixes
- Analytics/tracking setup
- Competitive gap analysis
- Keyword research (core + long-tail)

### Phase 2: Content & Authority (Months 2-3)
- Pillar content creation
- On-page optimization
- Schema implementation
- Link building campaigns

### Phase 3: Scale & Iterate (Months 4-6)
- Programmatic content (if applicable)
- New keyword clusters
- Conversion optimization
- International expansion (if applicable)

### Phase 4: Maintenance (Ongoing)
- Content refresh calendar
- Technical monitoring
- Competitive tracking
- Algorithm update response

## Output

### SEO Strategic Plan Document

**Executive Summary**
- Business type
- Primary goals
- Key opportunities
- Resource requirements

**Keyword Strategy**
| Cluster | Priority | Volume | Difficulty | Intent | Target Pages |
|---------|----------|--------|------------|--------|--------------|

**Content Roadmap**
| Phase | Content Type | Target Keywords | Effort | Owner | Deadline |
|-------|-------------|----------------|--------|-------|----------|

**Technical Roadmap**
| Issue | Priority | Effort | Dependencies | Deadline |
|-------|----------|--------|--------------|----------|

**Link Building Strategy**
- Target domains/types
- Tactics per quarter
- Content assets needed

**Measurement Plan**
| KPI | Baseline | Target | Frequency | Tool |
|-----|----------|--------|-----------|------|

**Budget & Resource Estimate**

## Templates Location

Industry templates stored in `../seo-plan/assets/templates/`:
- `saas-seo-plan.md`
- `local-seo-plan.md`
- `ecommerce-seo-plan.md`
- `publisher-seo-plan.md`
- `agency-seo-plan.md`

## Error Handling

| Scenario | Action |
|----------|--------|
| Unknown business type | Present detected signals, ask user to confirm or choose from list |
| No competitors provided | Use keyword-based competitor discovery via web_search |
| Insufficient budget info | Provide tiered plans (minimal/standard/aggressive) |

## OpenClaw Adaptation Notes

- Uses `web_search` for competitor/keyword research
- Templates loaded from workspace assets
- Interactive planning via conversational flow
- Outputs saved as markdown files in workspace