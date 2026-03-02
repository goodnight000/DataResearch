# Data Source Legal & Licensing Analysis

## Comprehensive Assessment for Startup Feasibility

---

## 1. INDUSTRIAL EQUIPMENT AUCTION DATA

### Ritchie Bros / IronPlanet / GovPlanet

**Data Status:** PRIVATE / PROPRIETARY

**Terms of Service Restrictions:**
- Ritchie Bros' [General User Terms](https://www.rbauction.com/legal-policies/terms-of-service) restrict the use of the Services to bidding, buying, and selling equipment.
- Explicitly prohibits "disassembling, reverse engineering, decoding or decompiling any part of the Services, including the online bidding engine and pricing tools."
- GovPlanet (a Ritchie Bros subsidiary) [explicitly prohibits](https://www.govplanet.com/pop/terms_page.jsp?noh1=yes) "copying, distributing, or disclosing any part of the Services by any automated or non-automated scraping" and prohibits use of "robots, spiders, offline readers" or similar automated systems.

**Can you scrape it?** Technically possible, but legally risky. Their ToS creates contractual obligations that prohibit it. However, whether browsewrap ToS are enforceable depends on how conspicuous the notice is (see Machinio case below).

**Commercial use of scraped data?** Explicitly prohibited by their terms. Auction result pricing data may also be considered proprietary databases with database rights in some jurisdictions.

### EquipmentTrader / MachineryTrader

**Data Status:** PRIVATE / PROPRIETARY

**ToS Restrictions:**
- [MachineryTrader.com's Terms of Use](https://www.machinerytrader.com/info/terms-of-use) prohibit use of "any robot, spider, scraper, data mining tool, data gathering tools, data extraction tools, or any other automated means" and prohibit copying, downloading, or distributing site information "for public or commercial purposes."
- EquipmentTrader likely uses similar language (same industry pattern). There are publicly available scraping tools on Apify for EquipmentTrader, but using them commercially would violate ToS.

### Machinio

**Data Status:** PRIVATE (but Machinio itself is a data aggregator)

**Key Legal Precedent - Alan Ross Machinery Corp. v. Machinio Corp. (N.D. Ill. 2019):**
- Alan Ross alleged Machinio scraped its equipment listings in violation of DMCA and CFAA.
- The court **dismissed** the CFAA claim because Alan Ross failed to show $5,000+ in damages.
- The court also found that Alan Ross's browsewrap agreement (hyperlinked at the bottom of every page) was **insufficient to provide adequate constructive notice** to create an enforceable contract.
- Machinio was later acquired by Liquidity Services in 2018 for its aggregation model.

**Implication for a startup:** Machinio successfully built and sold a business on aggregated equipment listing data. The legal risk was manageable because: (a) the underlying listing data was factual (not copyrightable expression), (b) the ToS was a browsewrap (not clickwrap), and (c) the plaintiff couldn't demonstrate sufficient damages. However, Machinio also received a lawsuit for doing it.

### Assessment for Startup

| Factor | Risk Level | Notes |
|--------|-----------|-------|
| CFAA violation | LOW-MEDIUM | Post-Van Buren, scraping publicly accessible data is unlikely a CFAA violation |
| Breach of Contract | MEDIUM | Depends on whether ToS is browsewrap vs. clickwrap; clickwrap more enforceable |
| Copyright | LOW | Factual equipment data (make, model, year, price) is not copyrightable; creative expression in descriptions could be |
| Trespass to Chattels | LOW-MEDIUM | Must not overload servers (see eBay v. Bidder's Edge) |
| Practical Risk | MEDIUM | Companies like Ritchie Bros have resources to litigate |

**Recommendation:** The Machinio model (aggregate publicly listed data, provide value-add through search/comparison) is viable but carries litigation risk. A safer approach is to obtain data through partnerships, APIs, or affiliate agreements rather than scraping.

---

## 2. CERT/SEI VULNERABILITY DATA

### CERT Vulnerability Notes Database (kb.cert.org/vuls/)

**Data Status:** PUBLIC but NOT public domain

**Copyright:** Carnegie Mellon University (2017-2024). Although funded by DHS/DoD, CMU retains copyright as the operator of the FFRDC.

**Terms of Use:**
- Material may be reproduced **in its entirety, without modification**, and freely distributed without requesting formal permission.
- **Permission is required for any other external and/or commercial use.** Requests must go to permission@sei.cmu.edu.
- These restrictions **do not apply to U.S. government entities.**
- Source: [CERT CVD Copyright Page](https://certcc.github.io/CERT-Guide-to-CVD/about/copyright/)

**Can a CMU student build a commercial product?** Not automatically. Commercial use requires written permission from SEI. Being a CMU student does not grant special rights -- CMU is the copyright holder via its contract with the federal government.

### CERT Vulnerability Data Archive on GitHub

**Repository:** [github.com/CERTCC/Vulnerability-Data-Archive](https://github.com/CERTCC/Vulnerability-Data-Archive)

**License:** Custom CMU/SEI license (NOT MIT, NOT open source). The LICENSE.md contains the same SEI copyright terms:
- Non-commercial redistribution allowed if reproduced in entirety without modification.
- **Commercial use requires written permission from SEI** (permission@sei.cmu.edu).
- Provided "AS-IS" with no warranties.
- Note: This archive is no longer maintained; the VINCE API has replaced it.

**Important:** Despite being on GitHub, this is NOT under an open-source license. The custom CMU/SEI license explicitly restricts commercial use.

### SEI Insider Threat Test Dataset

**Data Status:** PUBLIC, hosted on [KiltHub/Figshare](https://kilthub.cmu.edu/articles/dataset/Insider_Threat_Test_Dataset/12841247)

**License:** **Creative Commons Attribution 4.0 International (CC BY 4.0)**

**Commercial Use:** YES -- CC BY 4.0 explicitly allows commercial use, modification, and redistribution with attribution.

**Key Details:**
- Synthetic data generated by CERT Division in partnership with ExactData, LLC, under DARPA I2O sponsorship.
- Contains synthetic insider threat scenarios with background data and malicious actor data.
- No real personal data involved (fully synthetic).

**Can a CMU student build a commercial product?** YES. The CC BY 4.0 license allows this as long as you provide attribution. This is one of the cleanest datasets for commercial use.

### Summary Table for CERT/SEI Data

| Dataset | License | Commercial Use | Permission Needed |
|---------|---------|---------------|-------------------|
| CERT Vulnerability Notes (kb.cert.org) | Custom CMU/SEI | Requires permission | Yes, from SEI |
| GitHub Vulnerability Data Archive | Custom CMU/SEI | Requires permission | Yes, from SEI |
| Insider Threat Test Dataset (KiltHub) | CC BY 4.0 | Allowed with attribution | No |
| VINCE (API) | Custom | Check current terms | Likely yes |

---

## 3. CMU RESEARCH DATASETS

### KiltHub (CMU Institutional Repository)

**Platform:** Hosted on [Figshare](https://kilthub.cmu.edu/), CMU's institutional repository.

**Default License:** There is NO single default license. Each depositor **must select a license** at submission time. CMU encourages use of Creative Commons licenses, but the specific license varies per dataset.

**How to check:** Each dataset page on KiltHub displays its license. You must check per-dataset.

**Repository Policies:** [KiltHub Policies](https://guides.library.cmu.edu/kilthub/policies) require that all items receive a machine-readable copyright license, a DOI, and recommended citation.

### Mites Sensor Data (TCS Hall)

**Data Status:** PRIVATE / NOT publicly available

**Background:**
- 314 Mites sensors deployed across 5 floors of TCS Hall at CMU, capturing 12 sensing modalities including audio, temperature, humidity, light, and motion.
- Significant [privacy controversy](https://www.technologyreview.com/2023/04/03/1070665/cmu-university-privacy-battle-smart-building-sensors-mites/) erupted in 2023 when students and faculty raised concerns about surveillance.
- Raw data never leaves the sensor; only featurized data is transmitted to on-campus servers.

**Availability to Students:** The data appears to be accessible only to researchers affiliated with CMU's Synergy Lab (led by Prof. Yuvraj Agarwal). There is no public dataset download available. Given the privacy controversies, any use of this data would require:
- IRB approval if involving any human subjects data
- Permission from the Synergy Lab / PI
- Compliance with CMU's data governance policies

**Can a student use it for a startup?** Extremely unlikely without explicit lab permission and potentially IRB approval. The privacy controversy makes commercialization of this data politically and legally sensitive within CMU.

### EduSense Classroom Data

**Data Status:** CODE is public, DATA is NOT

**Code License:** BSD 3-Clause License ([GitHub: edusense/edusense](https://github.com/edusense/edusense))

**Data Availability:** The EduSense software is open-source, but the actual classroom sensing data collected using EduSense is not publicly distributed. The system processes video and audio from classrooms, raising significant privacy concerns.

**Can a student use it for a startup?** You can use the open-source code (BSD 3-Clause allows commercial use). However, you cannot access the collected classroom data without affiliation with the research group and IRB approval. Building your own deployment with the open-source tools would be the viable path.

### CMU Motion Capture Database

**Data Status:** PUBLIC, freely available at [mocap.cs.cmu.edu](https://mocap.cs.cmu.edu/)

**License Terms (from the official site):**
- **Free for use in research projects.**
- **You MAY include this data in commercially-sold products.**
- **You may NOT resell this data directly, even in converted form.**
- Citation/acknowledgment requested but not legally required.

**Can a CMU student build a commercial product?** YES, with one critical restriction: you can use the data as part of a commercial product (e.g., a game, animation tool, ML model), but you cannot simply repackage and sell the mocap data itself. This is a practical and permissive license for most startup use cases.

### CMU Panoptic Studio Data

**Data Status:** PUBLIC but RESTRICTED

**License:** Non-commercial research only. From [domedb.perception.cs.cmu.edu](http://domedb.perception.cs.cmu.edu/):
- **Freely available for non-commercial and research purposes ONLY.**
- **Cannot be used for any commercial purposes.**
- **Cannot be redistributed** (even modified versions) without permission from dataset organizers.
- Must cite the associated papers.

**Can a CMU student build a commercial product?** NO. The license explicitly prohibits commercial use. You would need to negotiate a separate commercial license with the CMU Perceptual Computing Lab, which would likely involve CMU's CTTEC (Center for Technology Transfer and Enterprise Creation).

### Summary Table for CMU Datasets

| Dataset | Public? | Commercial Use | Key Restriction |
|---------|---------|---------------|-----------------|
| KiltHub (general) | Varies | Varies per dataset | Check individual licenses |
| Mites Sensor Data | No | No | Not publicly available; privacy issues |
| EduSense Code | Yes | Yes (BSD 3-Clause) | Data is not publicly available |
| EduSense Data | No | No | Requires lab affiliation + IRB |
| CMU MoCap | Yes | Yes (in products) | Cannot resell data directly |
| CMU Panoptic Studio | Yes | NO | Non-commercial research only |

---

## 4. PITTSBURGH HEALTH DATA ALLIANCE / UPMC

### Can a CMU Student Access De-identified Patient Data for a Startup?

**Short Answer:** Not directly or easily. Multiple gatekeepers exist.

**How it works:**
1. The Pittsburgh Health Data Alliance (PHDA) was formed in 2015 as a collaboration between CMU, University of Pittsburgh, and UPMC.
2. UPMC funds early-stage research projects and provides access to clinicians, living lab environments, healthcare data, and commercialization advice.
3. The Research Informatics Office (RIO) extracts data from UPMC's EHR systems, de-identifies it per HIPAA Safe Harbor requirements, and provisions it for IRB-approved research.
4. Access to UPMC data requires IRB approval through the [University of Pittsburgh IRB](https://www.irb.pitt.edu/hipaa) (not CMU's IRB), since UPMC is affiliated with Pitt.

**HIPAA De-identification Methods:**
- **Safe Harbor:** Removes all 18 HIPAA identifiers. No Data Use Agreement required for fully de-identified data.
- **Limited Data Set:** Retains some dates and geographic info. Requires a signed Data Use Agreement.

### IRB Process Required

1. **CMU IRB:** If you are a CMU student conducting human subjects research, you must file through [CMU's IRB via SPARCS](https://www.cmu.edu/research-compliance/human-subjects-research/). Students need a Faculty Advisor to complete a Faculty Assurance Form.
2. **Pitt IRB:** If accessing UPMC data, you likely need Pitt IRB approval as well (or a reliance agreement between CMU and Pitt IRBs).
3. **CITI Training:** All personnel must complete CITI training on human subjects research, renewed every 3 years.

### Has Any CMU Student Startup Commercialized PHDA Health Data?

**YES. The most notable example is Abridge:**
- Co-founded by Sandeep Konam and Florian Metze (CMU) along with Dr. Shiv Rao (UPMC cardiologist).
- Emerged directly from the Pittsburgh Health Data Alliance in 2018 as a UPMC Enterprises spinout.
- Uses AI to generate summaries of clinical conversations.
- UPMC scaled Abridge enterprise-wide to 12,000 clinicians.
- Closed a $250M Series D in February 2025 at ~$2.75B valuation.
- Demonstrates that the CMU-UPMC pipeline CAN produce commercial health startups.

**Other example: Xlue**
- Spun out of CMU, uses AI for pancreatic cancer detection.
- In talks with UPMC to test its cancer-detection model.

### Pathway for a Student

1. Develop research under a faculty advisor with PHDA connections (especially through CMU's Center for Machine Learning and Health, CMLH).
2. Get IRB approval for the specific data access needed.
3. Work through UPMC Enterprises for commercialization support.
4. If IP is created, CMU's [IP Policy](https://www.cmu.edu/policies/administrative-and-governance/intellectual-property.html) applies:
   - Student-created IP: Creator is exempt from paying CMU a fraction of net proceeds, but CMU gets a non-exclusive license.
   - Creator can request CMU decide within 120 days whether to commercially develop the IP, or CMU waives rights.
   - If licensed through CTTEC: 50/50 split of net proceeds between CMU and inventor.

---

## 5. WPRDC (Western PA Regional Data Center)

**Data Status:** PUBLIC / OPEN DATA

**License Framework:**
- WPRDC does not impose a single license. Each data provider selects their own license.
- Available license types include: [Creative Commons (CC BY)](https://data.wprdc.org/organization/4eb88a01-738a-4ca1-96e4-b0bf8d3ec3dc?license_id=cc-by), CC0 Public Domain Dedication, Open Data Commons PDDL, and others.
- WPRDC [encourages](https://www.wprdc.org/en/licensing) data providers to use CC0 (public domain) to enable the broadest possible reuse.
- Source: [WPRDC Licensing Page](https://www.wprdc.org/en/licensing)

**Commercial Use:** Depends entirely on the individual dataset's license:
- **CC0 / PDDL datasets:** Yes, fully commercial use allowed, no attribution required.
- **CC BY datasets:** Yes, commercial use allowed with attribution.
- **Other licenses:** Check per-dataset.

**Terms of Use:**
- Users must accept the [Data Use Agreement](http://www.wprdc.org/terms-of-use/) via click-through before accessing data.
- Users must abide by individual dataset licenses.
- Data provided "as-is" with no warranties.
- [Attribution and citation](https://www.wprdc.org/en/attribution-and-citation) are encouraged but not legally required unless the specific license mandates it.

**Can it be used commercially?** YES for most datasets, especially those under CC0 or CC BY. Check the license on each individual dataset page on [data.wprdc.org](https://data.wprdc.org/dataset/).

**Restrictions:** No blanket restrictions beyond individual dataset licenses. The major data providers (City of Pittsburgh, Allegheny County) generally use permissive licenses.

---

## 6. WATER QUALITY DATA (CCR REPORTS)

### Are Consumer Confidence Reports Public Domain?

**Legal Status:** CCRs exist in a gray area:
- They are **mandated by federal law** (1996 Safe Drinking Water Act Amendments) and must be delivered to all customers annually by July 1.
- Water systems must **make CCRs available to the public upon request.**
- CCRs are produced by ~50,000 community water systems, which can be municipal (government) or private utilities.
- **Municipal utility CCRs:** Likely government works and public records, potentially public domain under state law. Subject to FOIA/public records requests.
- **Private utility CCRs:** Still mandated public documents, but copyright status is less clear. The underlying data (contaminant levels, test results) is factual and not copyrightable.

### Can You Legally Scrape and Redistribute Structured Water Quality Data?

**Yes, with caveats:**
- The underlying **data** (contaminant measurements, EPA MCL thresholds, violation records) is factual and not subject to copyright protection.
- The **presentation/formatting** of a CCR may have minimal copyright protection as a compilation, but the factual data within it is free to extract and restructure.
- Many CCRs are available as PDFs on utility websites or can be obtained via public records requests.
- Academic researchers have published on [automated scraping and analysis of drinking water quality data](https://www.sciencedirect.com/science/article/pii/S1438463923001864), establishing a precedent for programmatic extraction.

### Precedent Companies Doing This Commercially

**Yes, several companies have built businesses on water quality data:**

1. **SimpleWater / Tap Score** ([mytapscore.com](https://mytapscore.com)):
   - Founded by UC Berkeley alumni.
   - Built a database by FOIA-requesting ~1 million pages of CCRs.
   - Uses AI to extract and structure data from CCR PDFs.
   - Provides personalized water quality reports and product recommendations.
   - Encountered practical challenges: Michigan quoted $50,000 for a FOIA request; many departments had never digitized their CCRs.

2. **120WaterAudit (now 120Water)**:
   - Started as a consumer water testing subscription ($120/4 months).
   - Pivoted to serving municipal water utilities.
   - Raised $2M+ seed funding.

**Key insight:** The real barrier is not legal but practical -- extracting structured data from thousands of inconsistent PDF reports across different state/local formats. This is where the data moat opportunity exists.

---

## 7. EQUIPMENT MARKETPLACE SCRAPING - LEGAL FRAMEWORK

### Key Legal Precedents

**hiQ Labs v. LinkedIn (9th Cir. 2022; settled 2022):**
- The most important web scraping case in U.S. law.
- Ninth Circuit held that scraping publicly accessible data does NOT violate the CFAA.
- Supreme Court vacated and remanded in light of Van Buren v. United States (2021), which held that accessing data for unauthorized purposes does not violate CFAA if you had legitimate access.
- On remand, Ninth Circuit **reaffirmed** its position.
- Case ultimately settled: hiQ paid $500,000 and agreed to destroy all scraped data.
- [EFF Summary](https://www.eff.org/cases/hiq-v-linkedin) | [Ninth Circuit Analysis](https://calawyers.org/privacy-law/ninth-circuit-holds-data-scraping-is-legal-in-hiq-v-linkedin/)

**Key Takeaway:** CFAA cannot be used to prevent scraping of publicly accessible data, but other legal theories remain available.

**Alan Ross Machinery v. Machinio (N.D. Ill. 2019):**
- Equipment listing scraping case directly relevant to industrial equipment data.
- Court dismissed CFAA and breach of contract claims.
- Browsewrap ToS (hyperlinked at page bottom) was insufficient for constructive notice.
- Machinio continued operating and was later acquired by Liquidity Services.
- [Case Discussion](https://news.ycombinator.com/item?id=18489601)

**eBay v. Bidder's Edge (N.D. Cal. 2000):**
- Early case establishing trespass to chattels theory for scraping.
- Court granted preliminary injunction against auction data aggregator.
- Key factor: scraping placed actual burden on eBay's servers.
- Subsequent courts have limited this theory, requiring proof of actual harm.

### Available Legal Theories Against Scrapers

| Legal Theory | Post-2022 Viability | Risk Level for Scraper |
|-------------|---------------------|----------------------|
| CFAA (unauthorized access) | LOW for public data (per hiQ/Van Buren) | Low if data is publicly accessible |
| Breach of Contract (ToS) | MEDIUM -- depends on browsewrap vs. clickwrap | Higher if clickwrap agreement signed |
| Copyright Infringement | LOW for factual data; MEDIUM for creative content | Low for equipment specs/prices |
| Trespass to Chattels | LOW unless server harm demonstrated | Low if scraping is respectful |
| Tortious Interference | MEDIUM | Depends on business relationships affected |
| State Computer Crime Statutes | VARIES by state | Check specific state law |
| DMCA (circumvention) | MEDIUM if technical protections bypassed | Higher if bypassing CAPTCHAs, login walls |

### Practical Guidance for Equipment Data Startups

1. **Scrape only publicly accessible data** -- never bypass login walls or CAPTCHAs.
2. **Respect robots.txt** -- while not legally binding, it demonstrates good faith.
3. **Don't overload servers** -- rate-limit requests to avoid trespass to chattels claims.
4. **Extract facts, not expression** -- equipment specs, model numbers, and prices are factual; avoid copying descriptive text verbatim.
5. **Add transformative value** -- analytics, comparisons, and insights on top of raw data strengthen fair use arguments.
6. **Consider the Machinio path** -- they successfully built and sold a business on this model despite receiving litigation.

---

## 8. SAAS CONTRACT DATA

### Legal Considerations for Collecting and Benchmarking Contract Pricing

**Core Legal Issue:** Most SaaS vendor agreements contain confidentiality clauses that make the contract terms (including pricing) confidential. [Hunton Andrews Kurth analysis](https://www.hunton.com/hunton-retail-law-resource/sharing-business-contracts-benchmarking-consultant-might-breaching-vendor-agreements) warns that sharing contract details with benchmarking consultants may breach vendor agreements.

**Specific Risks:**
1. **Confidentiality Breach:** Most SaaS contracts include NDAs covering pricing terms. Users who share their contract pricing with a benchmarking platform may be violating their vendor agreements.
2. **Aggregation Defenses:** If data is properly anonymized and aggregated, individual confidentiality may not be breached. But the original act of sharing may still violate the contract.
3. **Consent Models:** Platforms like Vendr collect data through user consent -- customers voluntarily input their contract data. This shifts the compliance burden to the customer.

### Precedent Companies Successfully Doing This

| Company | Model | Scale | Legal Approach |
|---------|-------|-------|---------------|
| **Vendr** | Procurement platform; benchmarks from $4B+ in managed transactions | 3,000+ customers | Users voluntarily share data; Vendr aggregates and anonymizes |
| **Zylo** | SaaS management platform; benchmarks from $34B+ in managed spend | Enterprise IT | Data collected through platform usage; anonymized for benchmarks |
| **Vertice** | AI procurement; trained on 35,000+ human-negotiated contracts | 16,000+ vendor benchmarks | Uses proprietary negotiation data; in-house procurement team |

### How These Companies Manage Legal Risk

1. **User Consent Model:** Users voluntarily submit their own contract data into the platform. The platform's ToS grants rights to aggregate and anonymize.
2. **Anonymization:** Individual company pricing is never exposed; only aggregated benchmarks are published.
3. **Value Exchange:** Users get procurement savings in exchange for contributing data to the benchmark pool.
4. **Carve-out Clauses:** Sophisticated companies negotiate confidentiality carve-outs in their vendor agreements allowing sharing with procurement tools.

### Can a Student Build This?

**YES, but the legal structure matters:**
- You need clear Terms of Service granting your platform the right to aggregate user-submitted data.
- Users should be informed that their data contributes to anonymized benchmarks.
- You should advise users to check their vendor agreements for confidentiality restrictions.
- Consider adding contractual indemnification (users represent they have the right to share the data).
- Start with publicly available pricing (published price lists, public discount tiers) before moving to confidential contract terms.

---

## OVERALL RISK MATRIX

| Data Source | Legal Clearance | Commercial Feasibility | Recommended Approach |
|------------|----------------|----------------------|---------------------|
| Equipment Auction Data (Ritchie Bros etc.) | MEDIUM RISK | Viable with legal structure | Partnerships/APIs preferred over scraping |
| CERT Vulnerability Notes | REQUIRES PERMISSION | Must contact SEI | Apply for commercial license |
| CERT GitHub Archive | REQUIRES PERMISSION | Must contact SEI | Apply for commercial license |
| SEI Insider Threat Dataset | CLEAR (CC BY 4.0) | Fully viable | Attribute and build |
| KiltHub Datasets | VARIES | Check per-dataset | Review individual licenses |
| Mites Sensor Data | NOT AVAILABLE | Not viable externally | Requires lab affiliation |
| EduSense Code | CLEAR (BSD 3-Clause) | Code is viable | Deploy your own system |
| EduSense Data | NOT AVAILABLE | Not viable externally | Requires lab affiliation + IRB |
| CMU MoCap | CLEAR (custom permissive) | Viable in products | Cannot resell data directly |
| CMU Panoptic Studio | NON-COMMERCIAL ONLY | Not viable for startup | Would need separate commercial license |
| UPMC Health Data | REQUIRES PROCESS | Viable through PHDA pipeline | Faculty advisor + IRB + UPMC Enterprises |
| WPRDC | MOSTLY CLEAR | Viable (check per-dataset) | Use CC0/CC BY datasets |
| CCR Water Quality Data | CLEAR (public records) | Fully viable | FOIA + scraping |
| Equipment Marketplace Scraping | MEDIUM RISK | Viable (see Machinio precedent) | Add transformative value |
| SaaS Contract Data | STRUCTURE-DEPENDENT | Viable with proper ToS | User-consent collection model |

---

## KEY TAKEAWAYS FOR A CMU STUDENT STARTUP

1. **Cleanest data for commercial use:** SEI Insider Threat Dataset (CC BY 4.0), CMU MoCap (permissive), WPRDC (mostly CC0/CC BY), CCR water quality data (public records).

2. **Viable but requires legal structure:** Equipment marketplace aggregation (Machinio precedent proves it works), SaaS contract benchmarking (Vendr/Zylo/Vertice prove it works).

3. **Viable but requires institutional process:** UPMC health data (follow the Abridge playbook -- faculty advisor, PHDA, IRB, UPMC Enterprises).

4. **Requires permission from SEI:** CERT vulnerability data -- do not assume GitHub hosting means open source. The license explicitly requires commercial permission.

5. **Not viable for commercial use without negotiation:** CMU Panoptic Studio (non-commercial only), Mites data (not publicly available), EduSense data (not publicly available).

6. **CMU IP Policy advantage:** If a student creates IP solely, CMU gets only a non-exclusive license. The student can request CMU decide on commercialization within 120 days or forfeit rights. Since 2008, 137 startups have licensed CMU IP through CTTEC.
