# Proprietary Dataset Opportunities for 2026
## Concrete, Student-Feasible Data Businesses Aligned with a16z's 2026 Priorities

---

## The FlightAware Blueprint

Before diving in, it's worth understanding the model we're benchmarking against. In 2005, Daniel Baker started FlightAware with no outside investment. He aggregated publicly available FAA flight data and ADS-B radio signals that aircraft were already broadcasting. Nobody else had bothered to systematically collect, clean, and serve this data. Revenue exceeded $1M in the first 18 months. Collins Aerospace (Raytheon) acquired the company in 2021. The lesson: **the data was always there; the value was in the systematic collection, cleaning, and API-ification.**

The pattern: (1) data is technically public or freely emitted, (2) it's scattered across thousands of sources with no standard format, (3) nobody has done the grunt work of aggregating it, (4) once aggregated, it becomes the substrate for an entire industry's decision-making.

---

## DOMAIN 1: Infrastructure, Data & AI Systems

### Opportunity 1A: Municipal Water Quality Test Results

**What data is fragmented?**
Every public water system in the US is required to test water quality and publish Consumer Confidence Reports (CCRs) annually. There are ~50,000 community water systems. The EPA maintains SDWIS (Safe Drinking Water Information System), but GAO has documented that state-reported data is unreliable, with numerous unreported health-based violations. The actual test results -- contaminant-by-contaminant readings for lead, PFAS, nitrates, arsenic, etc. -- are scattered across individual utility websites, often as PDFs, and vary wildly in format.

EWG's Tap Water Database is the closest analog, but it relies on incomplete state-reported data and updates infrequently.

**Why hasn't someone aggregated it?**
- 50,000 water systems, each publishing in a different format (PDF, HTML, spreadsheet)
- No API; data must be scraped or FOIA'd system by system
- State primacy agencies are intermediaries, each with different reporting standards
- Low commercial demand historically (this is changing with PFAS awareness)

**What would it take for a student to start?**
- Start with the 500 largest water systems (serving ~50% of the US population)
- Build scrapers for CCR PDFs; use LLMs to extract structured contaminant readings
- Cross-reference with EPA's ECHO enforcement database (publicly available)
- Publish a free lookup tool; monetize via API access to historical trend data

**FlightAware-style angle:**
The data is legally required to be public. Nobody has built the systematic pipeline to make it machine-readable, searchable, and trackable over time. A "water quality time series by zip code" dataset would be valuable to real estate platforms, insurance companies, environmental consultants, and journalists.

---

### Opportunity 1B: Building Permit and Inspection Records (Nationwide)

**What data is fragmented?**
Building permits, code violations, inspection results, and certificates of occupancy are public records in every US jurisdiction. But the US has ~19,000 permit-issuing jurisdictions, each with its own system. Shovels.ai has made progress (85% coverage claimed) and BuildZoom has 350M+ permits. But there are significant gaps in: (a) inspection *results* (pass/fail/conditional), (b) code violation details, (c) contractor performance data tied to permits.

**Why hasn't someone aggregated it?**
- 19,000 different municipal systems, many still paper-based
- Shovels and BuildZoom prove the model works but haven't reached full coverage
- Inspection *outcomes* are harder to get than permit *applications*
- The long tail of small jurisdictions (towns of 5,000-50,000) is expensive to cover

**What would it take for a student to start?**
- Pick a vertical: focus on one state's permit data for a specific category (e.g., solar installations, ADU/granny flat permits, EV charger installations)
- These niche verticals are underserved even by Shovels/BuildZoom
- FOIA/public records requests are free or cheap in most jurisdictions
- Solar + EV permit data specifically aligns with the clean energy transition and has clear buyers (solar installers, utilities, real estate investors)

**FlightAware-style angle:**
The permits are public records. The market opportunity is in the long tail of jurisdictions and the specific *inspection outcome* data that even existing aggregators skip.

---

### Opportunity 1C: Government Procurement Unit Pricing

**What data is fragmented?**
Federal procurement contract data is publicly available via FPDS and USAspending.gov (~100M contract actions, 1979-2023). However, **line-item unit pricing** is often redacted under FOIA Exemption 4. State and local government procurement is far more fragmented -- each of the 90,000+ state/local government entities publishes bids and awards differently. GovSpend addresses this but charges enterprise pricing.

The real gap: **state and local government RFP responses and awarded pricing for commodity goods and services** (office supplies, IT equipment, janitorial services, fleet vehicles). This data is technically public record in most states but exists in thousands of separate portals.

**Why hasn't someone aggregated it?**
- 90,000+ government entities
- Each uses different e-procurement platforms (BidNet, Bonfire, IonWave, etc.)
- Award documents are often PDFs buried in procurement portals
- GovSpend has built a business here but leaves enormous gaps in local/municipal data

**What would it take for a student to start?**
- Start with one procurement category across one state (e.g., IT hardware procurement across all California municipal agencies)
- File public records requests for awarded contract prices
- Build a price comparison database
- Sell to vendors trying to price competitive bids, and to government agencies trying to benchmark their own spending

**FlightAware-style angle:**
Award prices for government contracts are public in most jurisdictions. The "boring" work is filing the requests, parsing the PDFs, and normalizing the data.

---

## DOMAIN 2: Bio, Health & Education

### Opportunity 2A: Patient-Reported Outcomes After Common Surgeries

**What data is fragmented?**
Only 46% of surgeons collect Patient-Reported Outcome Measures (PROMs), and only 35% actually use them. For common procedures (knee replacement, cataract surgery, hernia repair), there is **no public database** showing: How did patients rate their pain at 30/90/180 days? What was their functional recovery timeline? What complications occurred that aren't captured in billing codes?

Eight different PROM instruments are used for a single surgical procedure, follow-up intervals range from 3 days to 2 years, and there's no standard scoring system.

**Why hasn't someone aggregated it?**
- HIPAA makes patient-level data hard to collect through institutional channels
- Hospitals have no incentive to publish outcomes that might make them look bad
- No standard instrument or time point across providers
- CMS collects some outcomes data but it's limited to Medicare patients and specific procedures

**What would it take for a student to start?**
- Build a patient-facing app/survey tool for a single procedure (e.g., total knee replacement, the most common elective surgery in the US at ~1M/year)
- Recruit through orthopedic surgeon offices, physical therapy clinics, or patient communities (Reddit r/kneereplacement has 15K+ members)
- Collect standardized PRO data at fixed intervals (pre-op, 2 weeks, 6 weeks, 3 months, 6 months, 1 year)
- The dataset becomes valuable to: orthopedic device companies, surgeons benchmarking their outcomes, insurance companies, and patients choosing surgeons

**FlightAware-style angle:**
The patient experience data *exists* (patients know how they feel) but nobody collects it systematically outside of occasional clinical trials. A consumer-facing "rate your surgery recovery" platform could generate a dataset that doesn't exist anywhere.

---

### Opportunity 2B: Course Transfer Equivalency Data Across All US Colleges

**What data is fragmented?**
When a student transfers from one college to another, they need to know which credits transfer. This information exists but is **scattered across 50 state-specific systems** (California has ASSIST, Massachusetts has MassTransfer, Texas has TCCNS, New Jersey has NJTransfer, etc.) plus Transferology (nationwide but incomplete). There is no single, comprehensive, machine-readable database that maps: "Course X at Institution A = Course Y at Institution B" across all ~4,000 US degree-granting institutions.

**Why hasn't someone aggregated it?**
- Each state built its own system independently
- Individual institutions maintain their own equivalency tables, often as PDFs or internal-only databases
- Transferology (from CollegeSource) is the best national tool but relies on institutional participation and is designed as a student-facing tool, not a data product
- No commercial entity has had sufficient incentive to crawl all 50 state systems + individual college catalogs

**What would it take for a student to start?**
- Systematically scrape/collect equivalency tables from the major state systems (CA, TX, NY, FL cover ~40% of US enrollment)
- Supplement with individual institution equivalency pages (many publish these openly)
- Build a unified schema: (source_institution, source_course, target_institution, target_course, equivalency_type)
- The dataset becomes valuable to: EdTech companies building transfer planning tools, community colleges wanting to market articulation, and policy researchers studying transfer student outcomes

**FlightAware-style angle:**
Every equivalency decision is already made and most are already published somewhere online. The value is in unifying 50+ disconnected systems into one searchable, API-accessible dataset.

---

### Opportunity 2C: Tutoring and Supplemental Education Efficacy Data

**What data is fragmented?**
The US tutoring market is ~$12B, but there's almost no standardized data on which programs actually work. Less than 1 in 50 US students receives high-quality tutoring. School districts spending ESSER/Title I funds on tutoring programs have no benchmark data to compare vendors. Research shows tutoring works, but "which tutor/program, for which student, under what conditions" remains unanswered.

**Why hasn't someone aggregated it?**
- Tutoring companies have no incentive to share performance data (especially if they underperform)
- School districts don't systematically track tutoring outcomes at the vendor level
- No standard outcome metric (some measure test scores, some measure grades, some measure attendance)
- FERPA restrictions make student-level data sharing complicated

**What would it take for a student to start?**
- Partner with 5-10 school districts to collect anonymized, vendor-level tutoring outcome data
- Define a standard reporting framework: dosage (hours), modality (in-person/online), student demographics, pre/post assessment scores
- Even district-level aggregates (not student-level) would be valuable
- Monetize by selling benchmarks to school districts making purchasing decisions and to tutoring companies wanting to prove efficacy

**FlightAware-style angle:**
School districts are spending billions on tutoring post-COVID. They have no way to comparison-shop on outcomes. The first entity to build a "Consumer Reports for tutoring vendors" backed by real outcome data owns a powerful dataset.

---

## DOMAIN 3: American Dynamism, Industry & Science

### Opportunity 3A: Machine Shop Quoting and Job Costing Data

**What data is fragmented?**
There are ~27,000 machine shops in the US. The most common quoting method is still spreadsheets, and the second most common is an "eyeball guestimate" by an experienced machinist. For 40%+ of jobs, quotes are generated without even a CAD model. There is **no public benchmark** for: "What should it cost to CNC mill a 6061-T6 aluminum bracket with 5 features and 0.005" tolerance?" The best shops have a 70% quote-to-book ratio; the average has 51%. Nobody knows why.

**Why hasn't someone aggregated it?**
- Machine shops view pricing as a competitive secret
- Extreme variability: material, geometry, tolerance, volume, machine type, region, shop utilization
- Fragmented industry of mostly small businesses (average shop has <20 employees)
- Existing quoting software (QuoteCam, KipwareQTE, DigiFabster) is tool-focused, not data-focused

**What would it take for a student to start?**
- Build a free instant-quoting tool for simple parts (web-based, upload a STEP file, get a rough estimate)
- Every quote request generates data: geometry features, material, tolerance, quantity, and the user's target price
- Aggregate anonymized quoting data across thousands of requests
- Monetize the benchmark data back to shops: "Your quotes for 3-axis aluminum parts are 22% above market in the Midwest"
- This is a classic "data trap": the free tool collects the data that becomes the product

**FlightAware-style angle:**
The pricing data exists in thousands of shop spreadsheets and ERP systems. Nobody has created the incentive (a useful free tool) to get shops to voluntarily contribute it to a shared pool.

---

### Opportunity 3B: Industrial Equipment Secondary Market Pricing

**What data is fragmented?**
Used CNC machines, lathes, presses, and industrial equipment trade on fragmented marketplaces (Premier Equipment, Machinery Network, UsedCNC.com, Surplus Record, eBay Industrial, auction houses). There's **no Kelley Blue Book equivalent** for industrial equipment. A 2015 Haas VF-2 might sell for $35K in one transaction and $55K in another, and nobody can tell you the "fair market value" with data backing it.

**Why hasn't someone aggregated it?**
- Dealers profit from information asymmetry (they buy low, sell high)
- Transactions happen across dozens of platforms, many without public pricing
- Equipment condition varies enormously (hours on spindle, maintenance history, tooling included)
- Auction prices are public but not systematically collected or indexed

**What would it take for a student to start?**
- Scrape listing prices from all major used equipment marketplaces (most are public)
- Track listings over time to capture price reductions and estimated sale prices
- Attend/monitor online auction results (many results are public for 30-90 days)
- Build a database: make, model, year, listed price, days on market, estimated sale price, location
- Monetize via: equipment appraisal services, buyer alerts, dealer analytics

**FlightAware-style angle:**
Equipment listings are already public on dozens of websites. Auction results are often public. Nobody has built the systematic tracking pipeline to turn scattered listings into a pricing database. This is essentially Zillow's Zestimate for industrial equipment.

---

### Opportunity 3C: Agricultural Input Costs at the Farm Level

**What data is fragmented?**
USDA publishes county-level yield data and crop prices, but **farm-level input costs** -- what farmers actually pay for seed, fertilizer, pesticides, fuel, custom hire, crop insurance -- are poorly tracked. USDA's ARMS survey samples only ~30,000 farms nationally and publishes with 1-2 year lag. There's no real-time database of: "What are farmers in central Iowa paying per acre for anhydrous ammonia application this spring?"

**Why hasn't someone aggregated it?**
- Farmers are private about their costs (fear of landlords raising rent, suppliers raising prices)
- USDA ARMS data is the gold standard but small sample size and lag
- Ag retailers and co-ops have this data but it's proprietary
- Precision ag companies (Climate Corp, Granular) capture some data but don't share it

**What would it take for a student to start?**
- Build a "GasBuddy for farm inputs" -- a mobile app where farmers anonymously report what they're paying for key inputs
- Start with one crop/region (corn in Iowa, or soybeans in Illinois)
- Incentivize participation: farmers who contribute see the aggregated benchmark data
- Partner with ag extension offices or FFA chapters for distribution
- Monetize by selling anonymized, aggregated input cost benchmarks to ag lenders, insurance companies, and input suppliers

**FlightAware-style angle:**
Every farmer knows what they paid. Nobody collects it systematically or shares it back. The GasBuddy model (crowdsourced, anonymous, mutually beneficial) is proven to work for commodity pricing.

---

## DOMAIN 4: Enterprise, SaaS & Workflows

### Opportunity 4A: SaaS Contract Pricing Benchmarks

**What data is fragmented?**
90% of SaaS buyers are overpaying by 20-30% because vendor list prices don't reflect actual negotiated deal values. The average enterprise has 269 SaaS apps. Vertice has 35,000 negotiated contracts; Vendr claims the "deepest SaaS pricing dataset." But mid-market companies (50-500 employees) are underserved -- they don't have procurement teams and can't afford Vertice/Vendr.

**Why hasn't someone aggregated it?**
- SaaS vendors deliberately obscure pricing ("contact sales")
- Existing players (Vertice, Vendr) serve enterprise and charge enterprise prices
- Mid-market companies don't have procurement departments to contribute data
- Contract terms are considered confidential (though not legally protected in most cases)

**What would it take for a student to start?**
- Build a free "SaaS price checker" where users submit their current SaaS invoices (redacted) in exchange for seeing what others pay
- Focus on the 50 most common mid-market SaaS tools (Slack, HubSpot, Notion, Figma, Datadog, etc.)
- Start by crowdsourcing via communities: r/startups, Hacker News, indie hacker communities
- Every submission builds the dataset: tool, tier, seats, annual price, contract length, discounts obtained
- Monetize: sell benchmarks to SaaS buyers; sell aggregate demand data to SaaS vendors

**FlightAware-style angle:**
Every company knows what they pay for SaaS. The data is on invoices sitting in email inboxes. The value is in getting thousands of companies to contribute anonymized pricing data to a shared benchmark. The "submit your invoice, see the benchmark" exchange is the collection mechanism.

---

### Opportunity 4B: Restaurant Health Inspection Scores (Nationwide)

**What data is fragmented?**
Restaurant health inspection data is public in every US jurisdiction. NYC has ABCEats, LA County publishes grades, Chicago publishes inspection reports. But there's **no single national database**. The ~3,000 county/city health departments each publish (or don't publish) in their own format. Some use letter grades, some use numeric scores, some publish violation details, some publish only pass/fail.

**Why hasn't someone aggregated it?**
- 3,000+ jurisdictions with different scoring systems, formats, and publication methods
- Many jurisdictions still don't publish online at all
- Scoring systems are not comparable across jurisdictions (an "A" in NYC != an "A" in LA)
- Yelp and Google integrate some local data but coverage is spotty

**What would it take for a student to start?**
- Start with the 100 largest metro areas (cover ~60% of US restaurant visits)
- Build scrapers for each jurisdiction's public inspection portal
- Normalize scoring: create a standardized "food safety index" that maps local scores to a common scale
- Cross-reference with restaurant listings from Google Maps/Yelp
- Monetize: API for food delivery apps, restaurant search engines, commercial real estate (food court operators), insurance companies

**FlightAware-style angle:**
The inspection data is already public -- it's legally required to be. Nobody has done the tedious work of unifying 3,000 different publication formats into one searchable, comparable dataset. This is the building permit play applied to food safety.

---

### Opportunity 4C: Skilled Trades Contractor Pricing by Region and Job Type

**What data is fragmented?**
There are 3.6M+ skilled trades workers in the US (plumbers, electricians, HVAC techs). Homeowners have no way to know if a $4,500 quote for a panel upgrade is fair in their zip code. Angi and HomeAdvisor publish ranges but they're broad and self-reported. The actual job-level pricing data -- scope, materials, labor hours, total cost, customer satisfaction -- is locked inside individual contractor invoices and homeowner receipts.

ServiceTitan (the dominant field service SaaS) sits on an enormous dataset of actual job pricing but doesn't publish benchmarks. The $800B field service market still runs largely on "gut feel" pricing.

**Why hasn't someone aggregated it?**
- Contractors view pricing as competitive intelligence
- Homeowners don't share invoices systematically
- Platforms like Angi/HomeAdvisor collect lead data, not outcome/pricing data
- ServiceTitan has the data but uses it internally, not as a data product
- Extreme variability: same job type varies 3-5x by region, complexity, access difficulty

**What would it take for a student to start?**
- Build a "receipt scanner" app for homeowners: photograph your contractor invoice, get it parsed, see how your price compares
- Every scanned receipt = one data point: trade, job type, zip code, total cost, materials vs. labor breakdown
- Start with one trade in one metro (e.g., electrical work in the Dallas-Fort Worth metro)
- Incentive: homeowners get instant "was I overcharged?" analysis
- Monetize: sell pricing benchmarks to contractors (help them price competitively), to insurance companies (validate claims), to home warranty companies

**FlightAware-style angle:**
Millions of contractor invoices are generated every month. They sit in kitchen drawers and email inboxes. A receipt-scanning app creates the collection mechanism; the aggregated pricing database is the asset.

---

## RANKING: Best Opportunities for a Student to Start in 2026

| Rank | Opportunity | Data Source | Startup Cost | Time to MVP | Defensibility |
|------|-----------|-------------|-------------|-------------|--------------|
| 1 | Municipal Water Quality | Public CCRs (PDFs) | Very Low | 2-3 months | High (grunt work moat) |
| 2 | Machine Shop Quoting | User-contributed via free tool | Low | 3-4 months | High (network effects) |
| 3 | Restaurant Health Inspections | Public inspection portals | Very Low | 2-3 months | High (coverage moat) |
| 4 | Course Transfer Equivalencies | Public state databases | Very Low | 2-3 months | Medium (can be replicated) |
| 5 | SaaS Contract Pricing | User-contributed invoices | Low | 2-3 months | High (network effects) |
| 6 | Industrial Equipment Pricing | Public marketplace listings | Very Low | 1-2 months | Medium (scraping can be replicated) |
| 7 | Farm Input Costs | Crowdsourced from farmers | Low | 3-4 months | High (community trust) |
| 8 | Contractor Pricing | User-contributed receipts | Low | 3-4 months | High (network effects) |
| 9 | Patient-Reported Outcomes | User-contributed surveys | Medium | 4-6 months | Very High (regulatory value) |
| 10 | Gov Procurement Pricing | Public records/FOIA | Low | 3-4 months | High (grunt work moat) |
| 11 | Building Permits (niche) | Public records | Low | 2-3 months | Medium (Shovels exists) |
| 12 | Tutoring Efficacy | School district partnerships | Medium | 6+ months | Very High (unique data) |

---

## Key Principles for Choosing

1. **Start with publicly available data** -- it de-risks collection and eliminates the chicken-and-egg problem of needing users before you have data.

2. **"Data trap" beats "data scrape"** -- the best opportunities involve building something useful (a free tool, an app) that generates data as a byproduct. Scraping is a good start but doesn't create a lasting moat.

3. **Pick a domain where the current alternative is "call around and ask"** -- if people are making decisions worth $1,000+ based on guesswork, there's willingness to pay for data.

4. **Go deep on one niche before going broad** -- "all water quality data for the 500 largest utilities" beats "some data for every data type."

5. **Align with regulatory tailwinds** -- PFAS regulation (water quality), ESSER reporting (tutoring), building code modernization (permits), and OSHA/workers comp reform all create institutional buyers who need data they can't currently get.

---

## Sources

- [a16z Big Ideas 2026: Part 1](https://a16z.com/newsletter/big-ideas-2026-part-1/)
- [a16z Big Ideas 2026: Part 2](https://a16z.com/newsletter/big-ideas-2026-part-2/)
- [a16z Big Ideas 2026: Part 3](https://a16z.com/newsletter/big-ideas-2026-part-3/)
- [The Fragmentation of Health Data - Datavant](https://www.datavant.com/real-world-data-rwd/the-fragmentation-of-health-data)
- [GAO: Unreliable State Data Limit EPA's Ability to Target Enforcement](https://www.gao.gov/products/gao-11-381)
- [EWG Tap Water Database](https://www.ewg.org/tapwater/methodology.php)
- [Shovels.ai - Building Permit Database](https://www.shovels.ai/permit-database)
- [BuildZoom National Permit Database](https://www.buildzoomdata.com/)
- [FlightAware Company History](https://www.flightaware.com/about/history)
- [FlightAware Data Sources](https://www.flightaware.com/about/data-sources/)
- [USAspending.gov](https://www.usaspending.gov/)
- [Federal Procurement Data (1979-2023) Dataset](https://www.nature.com/articles/s41597-025-05714-1)
- [GovSpend - B2G Intelligence](https://govspend.com/)
- [Patient-Reported Outcomes and Surgical Quality - PMC](https://pmc.ncbi.nlm.nih.gov/articles/PMC10202543/)
- [Fragmented Data Systems a Barrier to Better Schools - EdWeek](https://www.edweek.org/technology/fragmented-data-systems-a-barrier-to-better-schools-experts-say/2013/03)
- [ASSIST - California Transfer Equivalency](https://assist.org/)
- [Transferology](https://www.transferology.com/)
- [Tutoring Statistics 2026 - ConsumerAffairs](https://www.consumeraffairs.com/education/tutoring-statistics.html)
- [Machine Shop Quoting Survey Results - CNCCookbook](https://www.cnccookbook.com/job-quote-cost-estimation-survey-results/)
- [Manual Data Collection: Manufacturing's Biggest Problem](https://www.machinemetrics.com/blog/manual-data-collection)
- [USDA NASS Data and Statistics](https://www.nass.usda.gov/Data_and_Statistics/index.php)
- [Vertice SaaS Pricing Benchmarks](https://www.vertice.one/platform/saas-pricing-benchmarks)
- [Vendr - Software Pricing Transparency](https://www.vendr.com)
- [Food Establishment Inspection Reports by State - AFDO](https://www.afdo.org/resources/online-inspection-reports/)
- [ServiceTitan Trades Salary Data](https://www.servicetitan.com/blog/trades-salary-data)
- [EPA Water Quality Data Portal](https://www.epa.gov/waterdata/water-quality-data)
- [Forerunner: Modernizing How Governments Manage the Built Environment](https://ideas.everywhere.vc/p/forerunner-flood-raises-39m-to-modernize)
- [IBM: Enabling AI at Scale with Unstructured Data](https://www.ibm.com/think/insights/enable-ai-unstructured-data-integration-governance)
- [The Data Moat is the Only Moat - Brim Labs](https://brimlabs.ai/blog/the-data-moat-is-the-only-moat-why-proprietary-data-pipelines-define-the-next-generation-of-ai-startups/)
