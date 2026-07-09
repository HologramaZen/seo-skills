# Local SEO Signals Reference

## Ranking Factors (Google Business Profile + On-Page + Off-Page)

### GBP Signals (Primary)
| Factor | Weight | Notes |
|--------|--------|-------|
| Primary category | Critical | Must match core service |
| Additional categories | High | Up to 9, no keyword stuffing |
| Business name | High | Real-world name, no keyword stuffing |
| Address (NAP) | Critical | Consistent everywhere |
| Phone number | High | Local area code preferred |
| Website URL | Medium | Must match NAP on site |
| Hours | Medium | Accurate, special hours updated |
| Photos (quantity/quality) | High | 100+ photos ideal, geo-tagged |
| Reviews (count, velocity, sentiment) | Critical | 4.0+ avg, recent reviews weighted |
| Review responses | Medium | Owner responses show engagement |
| Q&A activity | Low-Med | Answered questions help |
| Posts/updates | Low | Regular activity signals |
| Products/services | Medium | Detailed with pricing |
| Attributes | Medium | Accessibility, amenities, etc. |

### On-Page Local Signals
| Factor | Weight | Notes |
|--------|--------|-------|
| NAP in schema (LocalBusiness) | Critical | Must match GBP exactly |
| Location page content | High | Unique per location |
| City + service in title/H1 | High | "Austin Emergency Plumber" |
| Embedded Google Map | Medium | On contact/location page |
| Local testimonials | Medium | With city/neighborhood |
| Service area list | Medium | For SABs |

### Off-Page / Citations
| Factor | Weight | Notes |
|--------|--------|-------|
| NAP consistency | Critical | Exact match across top 50+ directories |
| Citation count | Medium | Quality > quantity |
| Data aggregator presence | High | Neustar, Acxiom, Factual, Infogroup |
| Industry-specific citations | Medium | Avvo (lawyers), Healthgrades (docs), etc. |
| Unstructured citations | Low-Med | Mentions in news, blogs |

---

## Review Benchmarks

| Industry | Good Avg Rating | Min Review Count (competitive) | Velocity Target |
|----------|----------------|-------------------------------|-----------------|
| Restaurants | 4.2+ | 200+ | 5-10/month |
| Home Services | 4.5+ | 100+ | 3-8/month |
| Medical/Dental | 4.7+ | 50+ | 2-5/month |
| Legal | 4.6+ | 30+ | 1-3/month |
| Auto Repair | 4.4+ | 75+ | 3-6/month |
| Local Retail | 4.3+ | 100+ | 5-10/month |
| Professional Services | 4.5+ | 25+ | 1-2/month |

**Velocity matters:** Sudden spikes look unnatural. Steady drip is best.

---

## Citation Tiers

### Tier 1: Must Have (Core)
- Google Business Profile
- Bing Places
- Apple Maps
- Facebook Business
- Yelp
- BBB (Better Business Bureau)

### Tier 2: Data Aggregators (Feed Tier 3+)
- Neustar/Localeze
- Acxiom
- Factual
- Infogroup/ExpressUpdate

### Tier 3: Major Directories
- YellowPages
- Superpages
- Citysearch
- Manta
- Chamber of Commerce
- Hotfrog
- DexKnows

### Tier 4: Industry-Specific
| Industry | Key Citations |
|----------|---------------|
| Legal | Avvo, Justia, FindLaw, Lawyers.com |
| Medical | Healthgrades, Vitals, Zocdoc, RateMDs |
| Home Services | Angi, HomeAdvisor, Thumbtack, Houzz |
| Auto | Cars.com, AutoTrader, RepairPal |
| Restaurant | OpenTable, TripAdvisor, Zomato |
| Real Estate | Zillow, Realtor.com, Trulia |
| Dental | DentalPlans, 1-800-DENTIST |

### Tier 5: Geo/Vertical
- Local chamber of commerce
- City business directory
- Neighborhood association
- Local news/media sites

---

## GBP Status Definitions

| Status | Meaning | Action |
|--------|---------|--------|
| **Verified** | Fully verified, can manage | Optimize |
| **Pending verification** | Postcard/video/phone sent | Complete verification |
| **Unverified** | Claimed but not verified | Verify immediately |
| **Suspended** | Policy violation or quality issue | Appeal, fix issues |
| **Duplicate** | Multiple listings for same location | Merge or close duplicates |
| **Closed** | Marked permanently closed | Update if wrong |
| **Not found** | No listing exists | Create new |

---

## Multi-Location Strategy

### When to Create Location Pages
- Physical storefront/office in the city
- Service-area business serving the city
- Legitimate local presence (staff, inventory, license)

### Page Structure per Location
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

### Warning Thresholds
- **30+ location pages** → WARNING: enforce 60% unique content
- **50+ location pages** → HARD STOP: require business justification

---

## Local Schema Types

### Core
- **LocalBusiness** (or subtype)
- **PostalAddress**
- **GeoCoordinates**
- **OpeningHoursSpecification**

### Subtypes (use most specific)
- Restaurant, FoodEstablishment
- MedicalBusiness, Dentist, Physician
- LegalService, Attorney
- HomeAndConstructionBusiness, Plumber, Electrician, HVACBusiness
- AutomotiveBusiness, AutoRepair, CarDealer
- Store, DepartmentStore, ClothingStore
- ProfessionalService, Accountant, FinancialService
- RealEstateAgent
- LodgingBusiness, Hotel, Motel
- ChildCare, DryCleaningOrLaundry, SelfStorage
- EventVenue, MovieTheater, BowlingAlley
- Gym, YogaStudio, DanceStudio
- And many more...

### Recommended Properties
| Property | Required/Rec | Example |
|----------|-------------|---------|
| @type | Required | "Plumber" |
| name | Required | "ABC Plumbing" |
| address | Required | PostalAddress object |
| telephone | Required | "+1-512-555-0100" |
| url | Recommended | "https://abcplumbing.com/austin" |
| geo | Recommended | GeoCoordinates |
| openingHoursSpecification | Recommended | OpeningHoursSpecification[] |
| priceRange | Recommended | "$$" |
| areaServed | Recommended | "Austin, TX" or GeoShape |
| aggregateRating | Recommended | AggregateRating |
| review | Recommended | Review[] |
| hasMap | Optional | Map URL |
| logo | Optional | Logo URL |
| image | Optional | Photo URLs |
| sameAs | Optional | Social profiles |

---

## Service Area Business (SAB) Notes

SABs hide address on GBP but must still:
- Verify via postcard to hidden address
- Set service areas (cities, zip codes, radius)
- Create location pages for top service cities
- Use LocalBusiness schema with `areaServed` (not physical address)
- Build citations with hidden address (use "suite" or just city)

### SAB Citation Strategy
- Use "service area" fields where available
- For directories requiring address: use HQ address + note service areas
- Prioritize directories with service area fields (Yelp, Thumbtack, Angi)