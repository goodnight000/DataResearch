# Data Gathering Strategies: Actionable Meta-Analysis
**Compiled: February 23, 2026 | Synthesized from 50+ research files**

What data can you start collecting RIGHT NOW, how to collect it, and what it becomes once it compounds.

---

## TABLE OF CONTENTS

1. [Start This Week (Zero Cost, <2 Hours Each)](#1-start-this-week)
2. [Browser Extensions & Passive Collection](#2-browser-extensions)
3. [Web Scraping & Public Data Aggregation](#3-web-scraping--public-data)
4. [Community Platforms & Crowdsourcing](#4-community-platforms--crowdsourcing)
5. [Mobile Apps & Wearable Data](#5-mobile-apps--wearable-data)
6. [Trojan Horse Tools (Free Tool → Data Byproduct)](#6-trojan-horse-tools)
7. [API-Based Collection & Middleware](#7-api-based-collection)
8. [CMU-Specific Data Sources](#8-cmu-specific-data-sources)
9. [Physical Sensors & IoT](#9-physical-sensors--iot)
10. [Data Source Directory (Tiered by Access)](#10-data-source-directory)
11. [Data Moat Patterns That Work](#11-data-moat-patterns)
12. [Prioritized Execution Roadmap](#12-execution-roadmap)

---

## 1. START THIS WEEK

These require no code, no budget, and less than 2 hours each. They validate markets AND begin building proprietary datasets.

### 1.1 Reddit + TikTok Sentiment Mining (2 hours)
- **What:** Monitor subreddits where Gen Z discusses pain points (r/personalfinance, r/socialanxiety, r/freelance, r/badroommates)
- **How:** PRAW (Reddit API, free) or manual spreadsheet. Track exact quotes, frequency of mentions, emerging solutions people attempt
- **Tools:** PRAW Python library, Google Sheets
- **Output:** "Gen Z Wants This" log with 20-30 verified pain points per week
- **Why it compounds:** Direct unfiltered voice data; you can cite specific threads in demo videos; language becomes your ad copy

### 1.2 Ghost Job Dataset (30 min/day)
- **What:** Monitor LinkedIn for jobs posted 30+ days, entry-level requiring 5+ years, identical postings across companies, removed salary info
- **How:** Daily manual logging: Company | Job Title | Posted Date | Last Updated | Salary | Red Flags | Status
- **Tools:** LinkedIn, Google Sheets
- **Output:** 50+ confirmed ghost job postings per week with red flag patterns
- **Why it compounds:** 71% of Gen Z reports encountering ghost jobs. Building the database proves market AND becomes the product data

### 1.3 App Store Review Mining (1.5 hours)
- **What:** Read 100+ 1-star reviews of top 10 apps in your target category
- **How:** Download top apps (Splitwise, YNAB, Mint, Todoist, Bumble). Extract exact frustrations. Count frequency
- **Tools:** App Store, Google Play, spreadsheet
- **Output:** Competitive gap analysis: "X% frustrated about Y, Z% frustrated about problem Z"
- **Why it compounds:** Shows exactly what competitors miss; informs your feature set with real user language

### 1.4 Subscription Behavior Interviews (2 hours)
- **What:** Interview 10-15 Gen Z people about subscription tracking, forgotten trials, spending awareness
- **How:** Simple questions: "How many active subscriptions?" "Which are you forgetting?" "What would surprise you about annual spend?"
- **Tools:** Voice memo app, Google Forms
- **Output:** Subscription behavior patterns; average $135/month spend proves market
- **Why it compounds:** Each interview adds a data point to your pricing and behavior model

### 1.5 Competitive Feature Gap Mining (2 hours)
- **What:** Download top 20 apps across budgeting, productivity, dating, social categories. Log feature-by-feature comparison
- **How:** Create matrix: App | Feature A | Feature B | Missing Feature | Gen Z Complaint
- **Tools:** Spreadsheet
- **Output:** 50+ validated missing features across categories
- **Why it compounds:** Becomes your product roadmap AND investor pitch evidence

### 1.6 Viral Keyword Research (1 hour)
- **What:** Use Google Trends, TikTok search, Reddit search for keywords people actually use
- **How:** Search: "How to tell if a job is fake", "How do I cancel my subscription", "I haven't talked to my friend in", "How much am I spending on subscriptions"
- **Tools:** Google Trends, TikTok search bar, Reddit search
- **Output:** 100+ verified search queries revealing pain points. These become your TikTok video titles and hooks
- **Why it compounds:** SEO and content strategy; proves demand with search volume

### 1.7 Gig Worker Income Tracking (recruit today, collect 4 weeks)
- **What:** Recruit 5-10 Gen Z gig workers to log: platform, weekly earnings, time spent, expenses, actual hourly rate
- **How:** Google Form: Date | Platform | Gross | Time Spent | Expenses | Net Hourly Rate
- **Tools:** Google Forms, Sheets
- **Output:** Real hourly rate data (typically 50-60% lower than reported rates)
- **Why it compounds:** Nobody has verified gig economy net hourly rates. This is TikTok-viral content AND product validation

### 1.8 Friendship Maintenance Gap Audit (1.5 hours)
- **What:** Ask 5-10 Gen Z people to list 15 close friends + when they last talked to each + whether they felt guilty about the gap
- **How:** Structured interview or Google Form
- **Output:** Average friendship maintenance gap in days; guilt percentage
- **Why it compounds:** 67% of Gen Z is lonely. This data validates the friendship/nudge app wedge

---

## 2. BROWSER EXTENSIONS

Low-cost collection method. Users get value; you get passive behavioral data.

### 2.1 AI Prompt Failure Journal
- **What:** Failed LLM responses, prompt-to-output pairs, failure categories (hallucination, factual error, misunderstanding)
- **How:** Chrome extension with "Log Failure" button on ChatGPT/Claude/Gemini interfaces. Captures prompt, response, user annotation
- **Cost:** $0-100 to build
- **Timeline:** 4-6 weeks for 1,000 logged failures; 6+ months for cross-model patterns
- **Moat:** Organic AI failure data from real-world use (not synthetic red-teaming); valuable to AI labs

### 2.2 Cross-Marketplace Price Tracker
- **What:** Pricing for used/vintage goods across Depop, Poshmark, Grailed, eBay, Reverb, Chairish
- **How:** Browser extension that lets users save listings; extracts price, condition, date, platform
- **Cost:** Low (extension + storage)
- **Timeline:** Weeks for initial data; months for meaningful trends
- **Moat:** No cross-marketplace pricing history exists for secondary markets

### 2.3 Developer AI Tool Usage Patterns
- **What:** Which AI coding tools developers use (Cursor, Copilot, ChatGPT, Claude), switching patterns, acceptance rates
- **How:** VS Code/IDE extension logging AI tool invocations, task types, accept/reject decisions
- **Cost:** ~$0 hosting; medium dev effort
- **Timeline:** 2-3 months for meaningful cross-tool patterns
- **Moat:** Individual vendors only see their own usage; you see the cross-tool picture

### 2.4 Sales/GTM Tool Usage Tracking
- **What:** Which GTM tools SDRs use daily, time per tool, feature overlap
- **How:** Chrome extension tracking tool switching (like RescueTime for sales tools)
- **Cost:** Low
- **Timeline:** 6-8 weeks for meaningful patterns
- **Moat:** Reveals tool overlap/waste in enterprise GTM stacks; ROI attribution per tool

### 2.5 Research Paper Reading Behavior
- **What:** How researchers read papers (section timing, re-reads, annotations), quality signals from engagement
- **How:** Browser extension for arxiv/paper PDFs; allows inline annotations with structured tags
- **Cost:** Medium development effort
- **Timeline:** 3-6 months to reach critical mass in one research community
- **Moat:** Reading behavior far superior signal vs. citations alone

---

## 3. WEB SCRAPING & PUBLIC DATA

Aggregate freely available but scattered public data. The FlightAware model: collect what's broadcast publicly but nobody has organized.

### 3.1 Highest-Value Public Data Sources (Start Immediately)

| Source | Data | Access | Commercial Use |
|--------|------|--------|---------------|
| **SEC EDGAR** | 10-K, 10-Q, 8-K, Form 4 filings | Free API + bulk download | YES |
| **USPTO** | Patent filings, citations, tech landscapes | Free API + bulk download | YES |
| **GitHub API** | Repos, commits, dependencies, stars, contributors | Free (generous rate limits) | YES |
| **Semantic Scholar** | 225M+ papers, citations, metadata | Free API | YES |
| **arXiv** | Research papers (CS, ML, physics, math) | Bulk download | YES |
| **npm/PyPI APIs** | Package metadata, dependencies, download counts | Free API | YES |
| **Google Places API** | Business info, reviews (free tier) | Free tier available | YES |
| **Census/BLS** | Demographics, labor stats, economic indicators | Free | YES |

### 3.2 Government Data (Fragmented but Valuable)

**Building Permits & Municipal Records (Shovels Model)**
- **What:** Construction, electrical, solar, EV charger permits; inspection results; code violations
- **How:** Scrape municipal permit portals; FOIA for gaps
- **Cost:** $0-5K infrastructure; heavy on process automation
- **Timeline:** Months for one metro; years for 85%+ national coverage
- **Moat:** Municipal data stays fragmented; first to unify wins

**EPA Environmental Data**
- **What:** Emissions, compliance filings, Superfund sites, water discharge permits
- **How:** Aggregate EPA ECHO database + state environmental databases
- **Cost:** Low (fragmented across agencies)
- **Timeline:** Months for comprehensive geographic coverage
- **Moat:** ESG scoring for real estate and investment decisions

**Government Procurement Pricing**
- **What:** Federal procurement (FPDS), state/local RFP responses, awarded contract prices
- **How:** Scrape procurement portals; FOIA for RFP data
- **Cost:** Medium (90,000+ government entities)
- **Timeline:** Months for state-level coverage
- **Moat:** Unit pricing benchmarks for government vendors

**Water Quality Data (Consumer Confidence Reports)**
- **What:** Contaminant levels (lead, PFAS, nitrates) by water system
- **How:** Scrape utility websites for CCR PDFs; LLM to extract structured data; FOIA for gaps
- **Cost:** Low
- **Timeline:** Weeks for 500 largest systems (covers ~50% US population)
- **Moat:** Structured, searchable water quality by ZIP code
- **Legal:** Fully viable - factual data is not copyrightable. Precedent: SimpleWater/TapScore built via FOIA

### 3.3 Industry-Specific Scraping Opportunities

**Manufacturing Equipment Pricing (KBB for Equipment)**
- **What:** Used CNC machines, lathes, presses; listings and auction prices
- **How:** Scrape equipment marketplaces (Premier Equipment, Machinery Network, UsedCNC.com)
- **Timeline:** Weeks for initial data; months for pricing trends
- **Moat:** No Kelley Blue Book exists for industrial equipment

**Restaurant Health Inspection Aggregation**
- **What:** Food safety scores + violation details across 3,000 US jurisdictions
- **How:** Scrape inspection portals; normalize scoring across jurisdictions
- **Timeline:** 2-3 months for 100 largest metros (60% of US restaurant visits)
- **Moat:** Unified national food safety database (currently fragmented)

**Energy Infrastructure Data**
- **What:** Substations, transformer ages, grid capacity, outage history, EV charger locations
- **How:** Aggregate DOE, EIA-860/861, FERC Form 1, state PUC filings, AFDC charger data
- **Timeline:** Weeks-months for initial coverage
- **Moat:** Unified API for fragmented energy data (Shovels model for energy)

**Job Postings Aggregation**
- **What:** Salary benchmarks, skills demand, labor market intelligence
- **How:** Scrape where ToS allows; use JobSpy (open-source, aggregates 19+ boards)
- **Timeline:** Days for snapshot; weeks for trends
- **Moat:** Real-time labor market intelligence

**Infrastructure Inspection Data (Pittsburgh Model)**
- **What:** Bridge corrosion, water pipe degradation, road conditions over time
- **How:** Aggregate inspection records + city data (Pittsburgh WPRDC has this)
- **Timeline:** Years for meaningful degradation curves
- **Moat:** Temporal data that cannot be collected retroactively

---

## 4. COMMUNITY PLATFORMS & CROWDSOURCING

Build something people want to participate in. The Glassdoor model: submit data, see benchmarks.

### 4.1 Freelancer Rate Benchmarking
- **What:** Freelance rates by skill, geography, project type, experience
- **How:** Web form where freelancers anonymously submit proposals; platform shows rate comparisons
- **Cost:** Very low (form + database)
- **Timeline:** 4-6 weeks for 500 proposals
- **Moat:** Off-platform direct freelancing rates (Upwork data is distorted by platform dynamics)

### 4.2 Creator Sponsorship Rate Database
- **What:** Brand deal rates by platform, niche, follower count, CPM achieved
- **How:** Anonymous form; platform shows rate benchmarks by category
- **Cost:** Very low
- **Timeline:** 4-6 weeks for 200+ deal submissions
- **Moat:** Sensitive pricing data creators only share in trusted communities

### 4.3 Technical Interview Debrief Platform
- **What:** Interview experiences: company, role, topics tested, follow-up questions, outcome, prep effectiveness
- **How:** Structured debrief form; aggregates company-specific patterns
- **Cost:** Very low
- **Timeline:** 4-6 weeks during recruiting season for 100+ debriefs
- **Moat:** Hiring dataset from candidate side; competitive intelligence for job seekers
- **CMU advantage:** 400 CS students × 15-20 interviews = 6,000-8,000 interviews per cohort

### 4.4 Offer Comparison Engine (Levels.fyi for Entry-Level)
- **What:** Entry-level salary, signing bonus, RSU vesting, relocation, return offer rates, team quality ratings
- **How:** Anonymous form for offer submissions; personal dashboard comparing to peer data
- **Cost:** Very low
- **Timeline:** 4-6 weeks during recruiting season for 100+ offers
- **Moat:** Comprehensive early-career compensation data with qualitative team data (Levels.fyi underserves entry-level)

### 4.5 Lease Clause Analyzer
- **What:** Lease terms, clause prevalence, landlord behavior, negotiation outcomes
- **How:** Users upload leases anonymously; AI extracts/categorizes clauses; shows local norms
- **Cost:** Low (LLM API for extraction)
- **Timeline:** 6-8 weeks for 500 leases in one metro
- **Moat:** Structured lease corpus doesn't exist anywhere

### 4.6 SaaS Contract Pricing Benchmarks
- **What:** SaaS tool pricing (base, seats, contract length, negotiated discounts) by company size
- **How:** Anonymous invoice submissions; platform shows what others pay for same tools
- **Cost:** Very low
- **Timeline:** 4-6 weeks for 100+ submissions
- **Moat:** 90% of mid-market buyers overpay 20-30% for SaaS

### 4.7 Side Project Revenue Tracker
- **What:** Indie project revenue, MRR, churn, growth rate; anonymized benchmarks
- **How:** Connect Stripe/Gumroad/payment APIs; dashboard shows personal metrics + benchmarks
- **Cost:** Low (payment API integrations)
- **Timeline:** 6-8 weeks for 100 connected accounts
- **Moat:** Longitudinal indie SaaS economics dataset (doesn't exist)

### 4.8 Community Surveys (Annual Iteration Model)
- **What:** Industry benchmarks, pricing, market trends
- **How:** Google Forms posted in Reddit, Discord, Twitter communities; incentivize via report sharing
- **Cost:** $0-5K
- **Timeline:** Weeks for single survey; annual cycles compound the moat
- **Moat:** First dataset becomes reference standard; grows stronger each year (CB Insights model)

---

## 5. MOBILE APPS & WEARABLE DATA

### 5.1 Workout Form Tracking with AI
- **What:** Exercise form videos, quality assessments, progression data, injury correlation
- **How:** React Native app + AI pose estimation (MediaPipe, MoveNet)
- **Cost:** $500-2K for app + cloud GPU
- **Timeline:** 8-12 weeks for ~5,000 form videos
- **Moat:** Largest exercise form video dataset with quality annotations

### 5.2 Health Biomarker Correlation (Wearable Integration)
- **What:** Lifestyle interventions (supplements, diet changes) correlated with wearable metrics (HRV, sleep, blood oxygen)
- **How:** App connecting to Apple Health, Google Fit, Oura APIs; users log interventions
- **Cost:** Low-medium (API integrations)
- **Timeline:** 6-12 weeks for correlation data per user; months for aggregate
- **Moat:** Longitudinal intervention-to-biomarker correlation data

### 5.3 Supplement Outcome Tracking
- **What:** Supplement stack + daily outcome ratings (sleep, energy, mood, focus, digestion)
- **How:** Mobile app; users log products/doses/timing and rate outcomes
- **Cost:** Low (simple form + dashboard)
- **Timeline:** 4-6 weeks for initial submissions
- **Moat:** Consumer wellness outcome data at scale

### 5.4 Home Repair Contractor Invoice Scanner
- **What:** Receipt photos → trade, job type, ZIP, cost, materials vs labor split
- **How:** Mobile app with OCR (Cloud Vision API)
- **Cost:** Low
- **Timeline:** 6-10 weeks for meaningful estimates in one metro
- **Moat:** Aggregated contractor pricing by region/job type

### 5.5 Neighborhood Walkability Mapper
- **What:** User-reported walkability ratings at block level (sidewalk quality, lighting, safety)
- **How:** Mobile app with GPS-tagged ratings and photo uploads; heatmap visualization
- **Cost:** Low (map API + photo storage)
- **Timeline:** 6-10 weeks for one city; years for multi-city
- **Moat:** Block-level walkability (far more granular than WalkScore)

### 5.6 Job Application Outcome Tracker
- **What:** Applications, responses, timelines, outcomes (ghost, rejection, offer) by company
- **How:** Mobile/web app with Gmail API for auto-detecting status updates
- **Cost:** Low
- **Timeline:** 6-8 weeks for benchmarks from ~50 users tracking 1,000+ applications
- **Moat:** Application-to-offer funnel data by company

---

## 6. TROJAN HORSE TOOLS

Free tools that solve a real problem. Data collection is the byproduct. Highest-leverage strategy.

### 6.1 Open Source Dependency Health Monitor
- **What:** Health trajectories of packages (maintainer activity, bus factor, CVE history)
- **How:** GitHub API + npm/PyPI API to score health; distribute via GitHub Actions
- **Cost:** Low-medium
- **Timeline:** 2-3 months for initial data; months for trends
- **Moat:** Historical health trends are irreplaceable temporal data; first-mover defines the standard

### 6.2 Public API Uptime Monitor
- **What:** Actual API uptime, latency, error rates from end-user perspective
- **How:** CLI + web dashboard monitoring popular APIs (Stripe, OpenAI, etc.)
- **Cost:** Low-medium (monitoring infrastructure)
- **Timeline:** 1-2 months for 30 days of data
- **Moat:** Provider-independent reliability data (status pages are marketing)

### 6.3 GPU Job Scheduler for ML Clusters
- **What:** ML training characteristics (architecture, dataset size, hyperparameters, GPU type, time, convergence)
- **How:** SLURM wrapper that logs workload metadata; predicts runtime; suggests optimizations
- **Cost:** Medium
- **Timeline:** 2-3 months for initial data
- **Moat:** Training efficiency benchmarks cloud providers don't have
- **CMU advantage:** ORCHARD cluster (296 H100s) + PSC Bridges-2

### 6.4 AI Prompt Versioning for Research Teams
- **What:** Prompt libraries, version control, A/B testing across models
- **How:** VS Code extension + web dashboard
- **Cost:** $0-5K
- **Timeline:** 12-18 months for cross-lab patterns
- **Moat:** Research-specific prompt data (AI labs see consumer prompts, not research prompts)

### 6.5 Office Hours Queue System (CMU Model)
- **What:** Question types, TA explanations that work, pedagogical effectiveness data
- **How:** Platform replacing chaotic office hours; question → TA assignment → resolution logging
- **Cost:** Low-medium
- **Timeline:** 1-2 semesters per course
- **Moat:** Pedagogical data from world's hardest CS courses; valuable to AI tutoring companies

### 6.6 Discord Community Health Analytics Bot
- **What:** Engagement, topics, sentiment, churn prediction, optimal posting times
- **How:** Discord bot observing message metadata; generates engagement scorecards
- **Cost:** Low (Discord API free)
- **Timeline:** 4-6 weeks for 50+ servers
- **Moat:** Cross-community behavioral data; churn prediction

### 6.7 Agent Failure Observatory
- **What:** Multi-agent system failure modes, execution traces across frameworks (LangChain, CrewAI, AutoGen)
- **How:** Open-source tracer tool with OpenTelemetry schema
- **Cost:** Low-medium
- **Timeline:** 9-15 months for meaningful cross-framework patterns
- **Moat:** No centralized failure data exists for AI agents

### 6.8 Document Quality Scanner (DocBench)
- **What:** Document transformation pairs (messy → clean), error taxonomy
- **How:** Free "Document Quality Score" tool; users correct errors providing labeled data
- **Cost:** Medium
- **Timeline:** 3-6 months for useful corpus
- **Moat:** Labeled document transformation data; can build on CMU's OmniDocBench (CVPR 2025)

---

## 7. API-BASED COLLECTION

### 7.1 GitHub Ecosystem Intelligence
- **What:** Repo metadata, commit activity, dependency usage, star trends, contributor data
- **How:** GitHub API (generous free rate limits)
- **Timeline:** Weeks for snapshot; months for trends
- **Moat:** Technology adoption trends; predicts enterprise adoption 6-12 months later

### 7.2 Package Registry Monitoring (Supply Chain Security)
- **What:** Malicious packages in npm/PyPI/crates.io; dependency health; maintainer activity
- **How:** Package registry APIs + CVE monitoring
- **Timeline:** Days for initial data; months for trend analysis
- **Moat:** Supply chain security intelligence

### 7.3 Product Launch Outcome Tracking
- **What:** Product launches (Product Hunt + HN + Indie Hackers); 3/6/12-month survival, revenue, pivots
- **How:** Scrape launches; track outcomes via website persistence, social signals
- **Timeline:** 8-12 weeks for initial data; months for survival statistics
- **Moat:** No platform tracks post-launch outcomes

### 7.4 Academic Paper Trend Analysis
- **What:** Research trends, citation networks, emerging topics
- **How:** Semantic Scholar API (225M+ papers, free), arXiv bulk downloads
- **Timeline:** Days for initial data
- **Moat:** Technology forecasting from research signal

---

## 8. CMU-SPECIFIC DATA SOURCES

### Tier 1: Free, Available Now

| Source | URL | What | Commercial Use |
|--------|-----|------|---------------|
| **KiltHub** | kilthub.cmu.edu | 672+ datasets from all departments | Varies per dataset |
| **WPRDC** | data.wprdc.org | Pittsburgh public safety, property, transit, health data | Varies (mostly YES) |
| **CMU Motion Capture** | mocap.cs.cmu.edu | 140+ subjects, 2,548 motions | YES (in products) |
| **CMUdict** | github.com/cmusphinx/cmudict | 134K+ words → phoneme pronunciations | YES |
| **TartanAir** | theairlab.org/tartanair-dataset | Photo-realistic robotics simulation data | YES |
| **OpenPose** | github.com/CMU-Perceptual-Computing-Lab/openpose | Real-time multi-person keypoint detection | YES |
| **ESDR** | esdr.cmucreatelab.org | Environmental sensor data with public API | YES |
| **SEI Insider Threat Dataset** | KiltHub (CC BY 4.0) | Synthetic insider threat scenarios | YES |
| **CERT Vulnerability Notes** | kb.cert.org/vuls/ | 3,500+ vulnerability notes (1998+) | Needs SEI permission |
| **CMU S&DS Repository** | cmustatistics.github.io/data-repository | Curated statistical datasets | YES |
| **LearnSphere/DataShop** | pslcdatashop.web.cmu.edu | Learning data from educational systems | Varies |
| **Open Images V4-V7** | Google collab w/ CMU | 9M images, 16M bounding boxes | YES |
| **MOMENT Models** | HuggingFace AutonLab | Time series foundation models | YES |
| **ALFA Dataset** | theairlab.org/datasets | Autonomous systems failure/anomaly data | YES |
| **Autolab** | autolabproject.com | 5K+ student submissions auto-grader | YES |

### Tier 2: Requires Registration/Approval

| Source | Access Method | What | Notes |
|--------|-------------|------|-------|
| **ORCHARD Cluster** | CMU Andrew ID | 296 NVIDIA H100 GPUs | Google Cloud partnership |
| **PSC Bridges-2** | NSF ACCESS program | Supercomputer | Via XSEDE account |
| **PHDA/UPMC Data** | Faculty advisor + IRB | De-identified clinical EHR data | 3-6 months for IRB |
| **CMU Panoptic Studio** | Research registration | 480 VGA + 31 HD camera social capture | Non-commercial only |
| **CMU-MOSI/MOSEI** | Free registration | Opinion/sentiment video datasets | Research only |
| **ARM Institute** | Partnership application | Manufacturing robotics data | $253M DoD grant |

### Tier 3: CMU Partnership Advantages

**Pittsburgh Health Data Alliance (PHDA)**
- CMU + University of Pittsburgh + UPMC collaboration
- $10-20M/year from UPMC
- Access path: Faculty advisor → IRB → Data Use Agreement → de-identified clinical data
- Precedent: Abridge (CMU spin-out, 2018) reached $2.75B valuation via this pathway

**Manufacturing Futures Institute (MFI)**
- Mill 19, Pittsburgh. 265,000 sq ft
- ARM Institute co-located (national AI Data Foundry for manufacturing robots)
- Access: Partner program

**CyLab + SEI + PPP**
- 50+ faculty, 100+ grad students in security
- SEI: 25+ year vulnerability database
- PPP: globally top CTF team
- Unique combination doesn't exist at any other university

**Simon Initiative + LearnLab**
- CMU invented intelligent tutoring systems
- 25 years of accumulated learning science data
- 15,000+ captive student users in rigorous CS courses

---

## 9. PHYSICAL SENSORS & IoT

Higher effort, highest defensibility. Data that literally cannot be collected retroactively.

### 9.1 Robotics Sim-to-Real Transfer Database
- **What:** Gap between simulated and real-world robot performance
- **How:** Lab projects log simulation vs. real deployment results
- **Timeline:** 12-18 months for cross-lab patterns
- **CMU advantage:** Top robotics program; RI labs running these experiments daily

### 9.2 Building Occupancy-Energy-Behavior Intelligence
- **What:** Occupancy patterns, energy flows, space utilization, productivity correlation
- **How:** Tap into building sensor data (Mites system at CMU, requires Synergy Lab permission)
- **Timeline:** 6-12 months per building
- **Moat:** Behavior-to-productivity linkage valuable for real estate/workplace design

### 9.3 Infrastructure Degradation Monitoring
- **What:** Bridge corrosion, water pipe degradation, road conditions over time
- **How:** Aggregate inspection records + sensor data where available
- **Timeline:** 24-36 months minimum for meaningful degradation curves
- **Moat:** Temporal data; late entrant has zero historical context

### 9.4 3D Environment Scanning (ScanToWorld)
- **What:** Real-to-digital environment pairs, exploration behavior data
- **How:** Mobile app leveraging iPhone LiDAR/depth sensors; gamified crowd-sourced scanning
- **Start:** Scan dorm rooms, CMU campus
- **CMU advantage:** Robotics Institute + School of Architecture collaboration

---

## 10. DATA SOURCE DIRECTORY (Tiered by Access)

### Tier 1: Free Public Data (Start Today)

**Federal Government:**
- SEC EDGAR (corporate filings, insider trading) — Free API
- USPTO (patents, citations) — Free API + bulk
- FDA (drug approvals, adverse events, recalls) — Free
- EPA ECHO (environmental compliance) — Free
- FCC (spectrum, broadband, equipment certs) — Free
- Census/BLS (demographics, labor stats) — Free
- FPDS (federal procurement) — Free
- DOE/EIA (energy data) — Free

**Academic/Research:**
- Semantic Scholar — Free API, 225M+ papers
- arXiv — Free bulk download
- PubMed/MEDLINE — Free API

**Tech/Developer:**
- GitHub API — Free (generous limits)
- npm API — Free
- PyPI API — Free
- crates.io API — Free

**Pittsburgh/Regional:**
- WPRDC — Free CKAN API
- Allegheny County GIS — Free
- City of Pittsburgh GIS — Free
- Pennsylvania Open Data Portal — Free

### Tier 2: Requires Registration/Approval
- PACER (federal court records) — $0.10/page
- Google Places API — Free tier then paid
- LinkedIn public profiles — Legal per hiQ v. LinkedIn but high enforcement risk
- CMU-specific datasets — Andrew ID required
- NSF ACCESS/XSEDE — Application required for compute

### Tier 3: Requires Building
- Municipal permit data (scraping 3,000+ portals)
- Water quality CCRs (FOIA + PDF extraction)
- Equipment marketplace pricing (marketplace scraping)
- Restaurant health inspections (3,000 jurisdictions)
- Any Trojan Horse tool data (Section 6)

### Tier 4: Requires Partnerships
- UPMC clinical data (PHDA + IRB)
- ARM Institute manufacturing data (partner application)
- SEI/CERT commercial license (permission@sei.cmu.edu)
- Equipment auction data (partnership vs. scraping due to ToS)
- Mites sensor data (Synergy Lab permission + IRB)

---

## 11. DATA MOAT PATTERNS

Six proven patterns from the research. Every strategy above maps to one or more.

### Pattern 1: FlightAware Model (Aggregate Scattered Public Data)
- Collect freely available data nobody has bothered to organize
- Value is in the aggregation, cleaning, and structuring
- **Best for:** Government data, municipal records, equipment pricing, health inspections
- **Timeline to moat:** 6-18 months (first-mover defines the standard)

### Pattern 2: Eve Model (Generate Data Through Product Usage)
- Private outcome data created by users interacting with your product
- Flywheel: more users → more data → better product → more users
- **Best for:** Workout tracking, health biomarkers, supplement outcomes, interview debriefs
- **Timeline to moat:** 6-12 months (need critical mass of active users)

### Pattern 3: Slingshot Model (Free Tool → Proprietary Data)
- Provide a genuinely useful free tool; data is the byproduct
- Users voluntarily contribute because the tool helps them
- **Best for:** Dependency health monitor, API uptime tracker, prompt versioning, Discord analytics bot
- **Timeline to moat:** 3-12 months (depends on tool utility and distribution)

### Pattern 4: PitchBook Model (Systematically Gather Fragmented Data)
- Data exists but nobody has organized it systematically
- Labor-intensive to collect; that's the moat
- **Best for:** Freelancer rates, creator sponsorship rates, SaaS pricing, lease clauses
- **Timeline to moat:** 4-12 months (each data point increases value)

### Pattern 5: VLex Model (Digitize/License Existing Records + AI)
- Legacy data trapped in PDFs, paper records, proprietary databases
- Add AI to extract, structure, and make searchable
- **Best for:** Water quality CCRs, court records, building permits, scientific papers
- **Timeline to moat:** 3-18 months (depends on domain complexity)

### Pattern 6: Salient Model (Accumulate Interaction Data)
- Millions of micro-interactions create a unique behavioral dataset
- Each interaction improves the model; competitors start at zero
- **Best for:** Browser extensions, mobile apps, community bots, educational tools
- **Timeline to moat:** 12-24 months (need volume of interactions)

---

## 12. EXECUTION ROADMAP

### Week 1: Zero-Cost Validation (Section 1)
- [ ] Reddit + TikTok sentiment mining (2 hours)
- [ ] App Store review mining (1.5 hours)
- [ ] Ghost job dataset collection starts (30 min/day)
- [ ] Viral keyword research (1 hour)
- [ ] Recruit 5 gig workers for income tracking
- [ ] Friendship maintenance gap audit (1.5 hours)

### Weeks 2-4: First Data Products
- [ ] Launch Google Form surveys (freelancer rates, interview debriefs, subscription behavior)
- [ ] Begin scraping one public data source (SEC EDGAR, patents, or job postings)
- [ ] Set up competitive feature gap tracking matrix
- [ ] Accumulate 200+ ghost job data points
- [ ] Complete 4-week gig worker income study

### Month 2: Build First Tool
- [ ] Pick ONE Trojan Horse tool to build (dependency monitor, API uptime tracker, or Discord bot)
- [ ] Deploy to initial users (CMU students, dev communities, Discord servers)
- [ ] Launch one community platform (interview debriefs or offer comparisons during recruiting season)
- [ ] Begin aggregating one government data source

### Month 3-6: Scale Data Collection
- [ ] Expand tool distribution (Product Hunt, Hacker News, GitHub)
- [ ] Add second data collection channel
- [ ] Build dashboard showing data accumulation (for investor pitch)
- [ ] Cross-reference datasets for unique insights
- [ ] Publish first "State of X" report using your data (establishes authority)

### Month 6-12: Compound the Moat
- [ ] Historical data advantage becomes irreplaceable
- [ ] Network effects kick in (more users → more data → better product)
- [ ] Temporal data (trends, degradation curves, price history) cannot be replicated by late entrant
- [ ] Consider CMU-specific partnerships (PHDA for health, ARM for manufacturing, CyLab for security)

---

## KEY LEGAL NOTES

- **Public government data:** Always legal to collect and commercialize (factual data not copyrightable)
- **Web scraping public profiles:** Legal per hiQ v. LinkedIn, but companies actively block scrapers
- **ToS violations:** Lower risk for public data; higher risk for authenticated platforms
- **HIPAA data:** Only via Safe Harbor de-identification or Limited Data Set with DUA
- **FERPA data:** Only aggregate/de-identified student data
- **CMU IP Policy:** Student-created IP belongs to student; CMU gets non-exclusive license; student can request CMU decide on commercialization within 120 days
- **Always respect:** robots.txt, rate limits, CFAA boundaries
