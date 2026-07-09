# LocalBusiness Schema Subtypes & Industry-Specific Markup

## Core Hierarchy

```
Thing > Organization > LocalBusiness
```

**Always use the most specific subtype available.** If no subtype matches, use `LocalBusiness` with `additionalType` from schema.org or a product ontology.

---

## Common LocalBusiness Subtypes

### Food & Hospitality
| Subtype | Use For |
|---------|---------|
| `Restaurant` | Full-service restaurants |
| `FoodEstablishment` | Generic food service |
| `CafeOrCoffeeShop` | Cafes, coffee shops |
| `BarOrPub` | Bars, pubs, taverns |
| `FastFoodRestaurant` | Quick service, drive-thru |
| `IceCreamShop` | Ice cream, gelato |
| `Bakery` | Bakeries |
| `Brewery` | Breweries, taprooms |
| `Winery` | Wineries, tasting rooms |
| `Distillery` | Distilleries |
| `FoodTruck` | Mobile food vendors |
| `CateringService` | Catering companies |

### Lodging
| Subtype | Use For |
|---------|---------|
| `Hotel` | Hotels |
| `Motel` | Motels |
| `BedAndBreakfast` | B&Bs |
| `Hostel` | Hostels |
| `Campground` | Campgrounds, RV parks |
| `Resort` | Resorts |
| `LodgingBusiness` | Generic lodging |

### Medical & Health
| Subtype | Use For |
|---------|---------|
| `MedicalBusiness` | Generic medical |
| `Hospital` | Hospitals |
| `MedicalClinic` | Clinics, urgent care |
| `Dentist` | Dental practices |
| `Physician` | Doctors, specialists |
| `Optician` | Eye care |
| `Pharmacy` | Pharmacies |
| `VeterinaryCare` | Vets, animal hospitals |
| `Chiropractic` | Chiropractors |
| `PhysicalTherapy` | PT clinics |
| `MentalHealth` | Therapists, psychiatrists |
| `HealthAndBeautyBusiness` | Spas, salons (also see below) |

### Professional Services
| Subtype | Use For |
|---------|---------|
| `ProfessionalService` | Generic professional |
| `LegalService` | Law firms |
| `Attorney` | Individual attorneys |
| `AccountingService` | CPA firms, bookkeepers |
| `FinancialService` | Financial advisors, planners |
| `InsuranceAgency` | Insurance agents |
| `RealEstateAgent` | Realtors, brokers |
| `EmploymentAgency` | Staffing, recruiting |
| `TravelAgency` | Travel agents |

### Home & Construction
| Subtype | Use For |
|---------|---------|
| `HomeAndConstructionBusiness` | General contractors |
| `RoofingContractor` | Roofers |
| `Plumber` | Plumbers |
| `Electrician` | Electricians |
| `HVACBusiness` | HVAC companies |
| `Locksmith` | Locksmiths |
| `MovingCompany` | Movers |
| `CleaningService` | House cleaning |
| `PestControlService` | Exterminators |
| `LandscapingBusiness` | Landscapers |
| `PoolService` | Pool maintenance |
| `GeneralContractor` | GCs |

### Automotive
| Subtype | Use For |
|---------|---------|
| `AutoRepair` | Repair shops |
| `CarDealer` | Dealerships |
| `AutoPartsStore` | Parts retailers |
| `AutoRental` | Car rental |
| `AutoWash` | Car washes |
| `AutoBodyShop` | Collision repair |
| `TireShop` | Tire retailers |
| `GasStation` | Gas stations |
| `MotorcycleDealer` | Motorcycle dealers |
| `BoatDealer` | Boat dealers |

### Personal Care & Beauty
| Subtype | Use For |
|---------|---------|
| `HairSalon` | Hair salons |
| `BeautySalon` | Beauty salons |
| `NailSalon` | Nail salons |
| `TattooParlor` | Tattoo shops |
| `Spa` | Day spas, med spas |
| `BarberShop` | Barbershops |
| `MassageTherapist` | Massage therapy |
| `SkinCareClinic` | Dermatology, aesthetics |

### Retail
| Subtype | Use For |
|---------|---------|
| `Store` | Generic retail |
| `DepartmentStore` | Department stores |
| `ClothingStore` | Clothing retailers |
| `ShoeStore` | Shoe stores |
| `JewelryStore` | Jewelers |
| `ElectronicsStore` | Electronics retailers |
| `FurnitureStore` | Furniture stores |
| `HardwareStore` | Hardware stores |
| `GardenStore` | Garden centers |
| `PetStore` | Pet supply stores |
| `BookStore` | Bookstores |
| `ToyStore` | Toy stores |
| `GroceryStore` | Supermarkets |
| `ConvenienceStore` | Convenience stores |
| `LiquorStore` | Liquor stores |
| `Florist` | Flower shops |
| `BicycleStore` | Bike shops |

### Automotive (Extended)
| Subtype | Use For |
|---------|---------|
| `MotorcycleRepair` | Motorcycle repair |
| `RVRepair` | RV repair |
| `BoatRepair` | Boat repair |

### Other Services
| Subtype | Use For |
|---------|---------|
| `ChildCare` | Daycares, preschools |
| `DryCleaningOrLaundry` | Dry cleaners, laundromats |
| `SelfStorage` | Storage facilities |
| `PostOffice` | Post offices |
| `GovernmentOffice` | Government offices |
| `Library` | Libraries |
| `PoliceStation` | Police stations |
| `FireStation` | Fire stations |
| `EventVenue` | Wedding venues, event spaces |
| `MovieTheater` | Cinemas |
| `BowlingAlley` | Bowling alleys |
| `Gym` | Fitness centers |
| `YogaStudio` | Yoga studios |
| `DanceStudio` | Dance studios |
| `MartialArtsSchool` | Martial arts |
| `TutoringCenter` | Tutoring |
| `MusicSchool` | Music lessons |
| `ArtGallery` | Art galleries |
| `Museum` | Museums |
| `Zoo` | Zoos |
| `Aquarium` | Aquariums |
| `AmusementPark` | Theme parks |

---

## Industry-Specific Schema Requirements

### Restaurants
```json
{
  "@type": "Restaurant",
  "servesCuisine": ["Italian", "Mediterranean"],
  "menu": "https://example.com/menu",
  "acceptsReservations": true,
  "hasMenu": "https://example.com/menu.json",
  "starRating": { "@type": "Rating", "ratingValue": "4.5" },
  "priceRange": "$$$"
}
```

### Medical Practices
```json
{
  "@type": "Physician",
  "medicalSpecialty": "Cardiology",
  "availableService": [
    {
      "@type": "MedicalProcedure",
      "name": "EKG",
      "description": "Electrocardiogram testing"
    }
  ],
  "acceptsInsurance": ["Medicare", "Aetna", "Blue Cross"],
  "licenseNumber": "ME123456",
  "knowsLanguage": ["English", "Spanish"]
}
```

### Legal Services
```json
{
  "@type": "LegalService",
  "areaServed": "Austin, TX",
  "practiceArea": ["Personal Injury", "Family Law", "Criminal Defense"],
  "attorney": {
    "@type": "Person",
    "name": "Jane Smith",
    "barNumber": "24012345",
    "alumniOf": "University of Texas Law School"
  }
}
```

### Real Estate
```json
{
  "@type": "RealEstateAgent",
  "licenseNumber": "123456",
  "serviceArea": "Travis County, TX",
  "brand": "Keller Williams",
  "knowsLanguage": ["English", "Spanish"]
}
```

### Home Services
```json
{
  "@type": "Plumber",
  "areaServed": ["Austin", "Round Rock", "Cedar Park"],
  "availableService": [
    {
      "@type": "Service",
      "name": "Emergency Plumbing",
      "description": "24/7 emergency service",
      "offers": {
        "@type": "Offer",
        "price": "150",
        "priceCurrency": "USD"
      }
    }
  ],
  "hasOfferCatalog": {
    "@type": "OfferCatalog",
    "name": "Plumbing Services",
    "itemListElement": [...]
  }
}
```

### E-commerce / Retail
```json
{
  "@type": "Store",
  "department": [
    { "@type": "DepartmentStore", "name": "Men's Clothing" },
    { "@type": "DepartmentStore", "name": "Women's Clothing" }
  ],
  "currenciesAccepted": "USD",
  "paymentAccepted": "Cash, Credit Card, Apple Pay",
  "priceRange": "$$"
}
```

---

## Citation Sources by Industry

### Legal
- Avvo, Justia, FindLaw, Lawyers.com, Martindale-Hubbell, Nolo, SuperLawyers
- State bar association directories
- Local chamber of commerce

### Medical/Health
- Healthgrades, Vitals, Zocdoc, RateMDs, WebMD, DocSpot
- Insurance provider directories
- Hospital affiliation pages
- State medical board license verification

### Home Services
- Angi, HomeAdvisor, Thumbtack, Houzz, Porch, TaskRabbit
- Nextdoor, Neighborly
- Manufacturer certified dealer directories

### Automotive
- Cars.com, AutoTrader, CarGurus, RepairPal, Edmunds
- Manufacturer dealer locators
- AAA Approved Auto Repair

### Restaurants
- OpenTable, Resy, TripAdvisor, Yelp, Zomato
- UberEats, DoorDash, Grubhub
- Michelin Guide, local food blogs

### Real Estate
- Zillow, Realtor.com, Trulia, Redfin, Homes.com
- Local MLS public portals
- State real estate commission license lookup

### Dental
- DentalPlans, 1-800-DENTIST, Opencare, SmileGeneration
- ADA Find-a-Dentist
- Insurance provider directories

### Financial Services
- NMLS Consumer Access (mortgage)
- SEC Investment Adviser Public Disclosure
- FINRA BrokerCheck
- BBB, local chamber

---

## Multi-Location Schema Strategy

### Option 1: Separate Pages (Recommended)
```
/locations/austin/
/locations/dallas/
```
Each page has its own `LocalBusiness` schema with location-specific NAP.

### Option 2: Department Markup (For Same Building)
```json
{
  "@type": "Store",
  "name": "Best Buy",
  "department": [
    {
      "@type": "DepartmentStore",
      "name": "Geek Squad",
      "telephone": "+1-512-555-0100",
      "openingHoursSpecification": [...]
    },
    {
      "@type": "DepartmentStore",
      "name": "Apple Shop",
      "telephone": "+1-512-555-0200",
      "openingHoursSpecification": [...]
    }
  ]
}
```

### Option 3: Organization with LocalBusiness Children
```json
{
  "@type": "Organization",
  "name": "ABC Plumbing",
  "url": "https://abcplumbing.com",
  "hasPart": [
    {
      "@type": "LocalBusiness",
      "@id": "https://abcplumbing.com/locations/austin#business",
      "name": "ABC Plumbing Austin",
      "address": {...},
      "telephone": "+1-512-555-0100"
    },
    {
      "@type": "LocalBusiness",
      "@id": "https://abcplumbing.com/locations/dallas#business",
      "name": "ABC Plumbing Dallas",
      "address": {...},
      "telephone": "+1-214-555-0100"
    }
  ]
}
```

---

## Service Area Business (SAB) Schema

SABs hide physical address but still need LocalBusiness schema:

```json
{
  "@type": "Plumber",
  "name": "ABC Plumbing",
  "areaServed": [
    {
      "@type": "City",
      "name": "Austin"
    },
    {
      "@type": "City",
      "name": "Round Rock"
    },
    {
      "@type": "GeoCircle",
      "geoMidpoint": {
        "@type": "GeoCoordinates",
        "latitude": 30.2672,
        "longitude": -97.7431
      },
      "geoRadius": "50000"
    }
  ],
  "serviceArea": {
    "@type": "GeoShape",
    "box": "30.0 -98.0 30.5 -97.5"
  },
  "telephone": "+1-512-555-0100",
  "url": "https://abcplumbing.com"
}
```

**Key SAB properties:**
- `areaServed`: Array of Place, AdministrativeArea, GeoShape, or GeoCircle
- `serviceArea`: GeoShape (polygon, circle, box)
- **Do NOT include** `address` property (or use `PostalAddress` with only `addressLocality`, `addressRegion`, `addressCountry`)

---

## Validation Checklist for Local Schema

- [ ] Most specific `@type` used
- [ ] `name` matches real-world business name exactly
- [ ] `address` matches GBP exactly (or omitted for SAB)
- [ ] `telephone` is local number with country code
- [ ] `url` points to location-specific landing page
- [ ] `openingHoursSpecification` uses proper format (DayOfWeek, opens, closes)
- [ ] `geo` coordinates accurate to building
- [ ] `priceRange` uses $ - $$$$ format
- [ ] `areaServed` defined for SABs
- [ ] `aggregateRating` / `review` markup present if reviews exist
- [ ] `sameAs` includes active social profiles
- [ ] `image` includes exterior, interior, team photos
- [ ] `logo` points to logo file
- [ ] No deprecated types (`LocalBusiness` as top-level only if no subtype fits)
- [ ] JSON-LD validates at validator.schema.org
- [ ] Rich Results Test passes for relevant features