# Team 3: BRUTALLY HONEST FEASIBILITY AUDIT
## Auditing All Ideas from Team 1 (Data Collection) and Team 2 (Business Models)

**Date:** February 23, 2026
**Client Profile:** Single CMU undergraduate student, ~20 years old, $0-5K capital, strong CS skills, limited industry experience and connections

---

## METHODOLOGY

Every idea from both teams was evaluated against five criteria: (1) Can a single 20-year-old student actually do this? (2) Legal/regulatory reality, (3) Revenue reality, (4) Competitive moat reality, and (5) Growth potential. Web searches were conducted to verify competitor claims, check market conditions, and identify overlooked risks. Revenue projections from both teams were stress-tested against actual startup benchmarks.

---

# TEAM 1 AUDITS: DATA COLLECTION IDEAS

---

## Opportunity 1: Pittsburgh Bridge Health Oracle — TEAM 1
**VERDICT: RED (Kill It)**

**What's right:**
- Pittsburgh genuinely has more bridges per capita than any US city (446 bridges)
- The federal infrastructure spending is real ($40B for bridges via the 2021 Infrastructure Act)
- The data would compound over time and is place-locked
- WPRDC open data is real and accessible

**What's wrong (be brutal):**
- A 20-year-old student cannot deploy IoT sensor arrays on public bridges. Full stop. This requires municipal permits, engineering certifications, insurance, safety training, and institutional partnerships that take years to establish.
- "Partner with Safety21" is a fantasy sentence. Safety21 is a $20M federally funded research center with its own agenda, PIs, and grad students. They don't "partner with" random undergrads. You'd need a faculty sponsor willing to attach your work to their grant, and even then, you'd be a research assistant, not a startup founder.
- Deploying sensors on bridges requires structural engineering expertise to ensure sensors don't affect bridge integrity. This is a regulated activity.
- The timeline of "6 months to pilot sensor deployment" is wildly optimistic. Municipal permitting alone takes 3-6 months. Sensor procurement, calibration, and installation adds another 3-6 months.
- Cost: Even "low-cost" IoT sensor arrays cost $500-2K per bridge per sensor type. Multiplied across 10-20 bridges with multiple sensor types, you're looking at $50K-200K just for hardware — way beyond a student budget.
- Engineering firms like WSP, AECOM, and Jacobs already do structural health monitoring. They have the relationships, certifications, and deployed infrastructure. A student with some Raspberry Pis is not competitive.

**Tomorrow morning test:** NO. What would you do? Email Safety21's director? They won't respond. Buy sensors? With what money? Visit a bridge? You can't attach anything to it without permits.

**Revenue reality:**
- Realistic Year 1: $0
- Realistic Year 3: $0-50K (if you somehow get attached to a research grant as a data contributor)
- Time to first dollar: 24-36 months minimum

**Competitive threat:**
- Existing companies: Resensys (bridge monitoring sensors), MISTRAS Group, Strainstall, and every major engineering firm already doing this
- These are capital-intensive businesses with existing municipal relationships

**Single biggest risk:** You can't physically deploy sensors on public infrastructure as a student.

**Growth potential:** LOW (for a student; HIGH for an established infrastructure company)
**Confidence in assessment:** HIGH

---

## Opportunity 2: The Last Pre-AI Generation Study — TEAM 1
**VERDICT: YELLOW (Proceed with Major Modifications)**

**What's right:**
- The core insight is genuinely brilliant: pre-AI cognitive baselines are disappearing permanently. This is time-locked data that becomes more valuable every year.
- CMU's cross-disciplinary student body is a real advantage.
- The "Rosetta Stone" framing is compelling to buyers.
- EdTech companies genuinely need this data (Pearson, Coursera, Khan Academy are spending millions on AI learning research).

**What's wrong (be brutal):**
- CMU IRB approval takes a minimum of 6 weeks for expedited review, but this study involves screen recordings, eye-tracking, think-aloud protocols, and keystroke dynamics. This is NOT exempt or expedited — it's full board review. Realistic timeline: 3-6 months for approval, not "3 months" as claimed. The study design alone will take 2-3 months for a student with no prior IRB experience.
- Recruiting 200+ participants across 5+ departments is a massive coordination challenge. Fair compensation at CMU rates ($15-20/hr) for multi-session studies means $30K-100K+ in participant compensation alone.
- Eye-tracking labs and equipment are expensive and require training to operate. You can't just book the HCII labs as an undergrad — they're reserved for funded research projects.
- "Partner with HCII and CoALA Lab" — again, this means becoming part of their research pipeline, not running your own independent startup. HCII professors have their own research agendas.
- IP ownership is a MAJOR issue. If you use CMU equipment, labs, and IRB infrastructure, CMU's IP policy gives the university claims on resulting IP. The student doesn't own this cleanly.
- Data from human subjects studies has strict use limitations. You can't just "sell" IRB-approved data to companies without specific consent language and potentially re-review.
- FERPA applies to student educational records. If you're capturing student performance data, you're in FERPA territory.

**Tomorrow morning test:** PARTIALLY YES. You could draft a study protocol and start the IRB application process. But you'd need a faculty sponsor (CMU IRB requires a PI, and undergrads typically can't serve as PI). So tomorrow morning: email 3-5 HCII or psychology professors proposing a collaboration.

**Revenue reality:**
- Realistic Year 1: $0-10K (maybe a small grant or pilot data sale)
- Realistic Year 3: $50K-300K (if study is successful and data is publishable/licensable)
- Time to first dollar: 18-24 months

**Competitive threat:**
- Stanford HAI, MIT Media Lab, and Oxford Internet Institute all study AI's impact on cognition. They have more resources.
- However, nobody is doing exactly this longitudinal paired within-subject design. The specific methodology IS novel.

**Required modifications:**
1. Find a faculty co-PI immediately. This is non-negotiable for IRB and lab access.
2. Start with a much smaller pilot: 20-30 CS students, simple tasks, no eye-tracking. Use screen recording + think-aloud only.
3. Apply for CMU undergraduate research grants (SURG, SURF) to fund participant compensation.
4. Negotiate IP ownership upfront in writing with the faculty advisor.
5. Design consent forms that explicitly allow commercial data licensing.

**Single biggest risk:** IP ownership dispute with CMU/faculty advisor.

**Growth potential:** MEDIUM-HIGH (the data is genuinely unique and time-locked)
**Confidence in assessment:** HIGH

---

## Opportunity 3: Drama-to-Data Emotion Foundry — TEAM 1
**VERDICT: RED (Kill It)**

**What's right:**
- CMU's Drama School + CS + MoCap is genuinely unique.
- Current emotion datasets are indeed low quality.
- The market for emotion AI training data is real.
- Trained actors produce better emotion data than crowdsourced workers.

**What's wrong (be brutal):**
- MFA acting students cost $50-100/hr as performers. Professional model releases for commercial data licensing add legal complexity and cost. Budget for 50+ scenarios x multiple actors = $50K-200K minimum.
- The motion capture lab (Vicon system) costs $500K+ and is operated by trained technicians. An undergrad cannot book this facility for a commercial venture. It's a research facility with existing scheduling priorities.
- Multi-modal capture (4K video + mocap + spatial audio + biosensors simultaneously) requires a team of 3-5 technicians. One student cannot operate all systems at once.
- Physiological data (heart rate, galvanic skin response) triggers IRB review and potentially HIPAA considerations.
- The emotion recognition market's $136.2B figure is the projected total by 2031, not the dataset market. The actual market for emotion training datasets is much smaller — probably $10-50M.
- Affectiva (acquired by Smart Eye for $73.5M), Hume AI, and other companies already have large emotion datasets. They have head starts of 5-10 years.
- Drama faculty have their own interests. Convincing them to lend students for a commercial data project requires significant relationship building and likely revenue sharing.

**Tomorrow morning test:** NO. You can't book the MoCap lab, hire actors, or set up multi-modal capture tomorrow. You'd need to spend 3-6 months just establishing the relationships.

**Revenue reality:**
- Realistic Year 1: $0
- Realistic Year 3: $20K-80K (if you manage a small pilot dataset sale)
- Time to first dollar: 12-18 months

**Competitive threat:**
- Hume AI (raised $50M+, backed by a16z) is building exactly this: nuanced, multi-modal emotion AI. They have a massive head start.
- Affectiva/Smart Eye has 10+ years of emotion data.
- EmoWork dataset (published January 2026) shows academic groups are producing similar data.

**Single biggest risk:** Capital requirements far exceed student budget.

**Growth potential:** LOW (as a student venture; HIGH for a funded company)
**Confidence in assessment:** HIGH

---

## Opportunity 4: Retiring Expert Brain Drain Capture Network — TEAM 1
**VERDICT: YELLOW (Proceed with Major Modifications)**

**What's right:**
- The knowledge attrition problem is real ($31.5B annual loss, per Deloitte)
- Pittsburgh's manufacturing heritage provides genuine access to retiring experts
- Rivers of Steel is a real organization doing oral history work
- The knowledge-graph format IS more valuable than narrative oral history
- This data genuinely becomes impossible to collect as experts retire/die

**What's wrong (be brutal):**
- "Partner with Rivers of Steel" — Rivers of Steel is a small nonprofit focused on heritage tourism and education, not commercial data licensing. They may be open to collaboration, but their mission is cultural preservation, not selling data to Siemens.
- Getting into active manufacturing facilities requires employer buy-in, NDAs, safety certifications (OSHA), and relationship building that a student cannot easily do.
- Manufacturing tacit knowledge is often proprietary. Companies won't let you capture and sell their process knowledge. The expert may be willing to share, but their employer may block it.
- "Expand to UPMC's retiring senior clinicians" — this triggers HIPAA, hospital IRB review (which takes 6-12 months), and medical liability concerns. Cross this off the list entirely for a student.
- The interview protocol design requires domain expertise. A CS undergrad doesn't know what questions to ask a retiring steelworker about furnace operations. You'd need domain experts to design the elicitation, which means more team members.
- Structured knowledge graph construction from interview transcripts is a legitimate ML/NLP challenge. Current LLMs can help but require significant human oversight for accuracy.

**Tomorrow morning test:** PARTIALLY YES. You could email Rivers of Steel tomorrow and propose a collaboration. They are a small organization and may respond. You could also start by interviewing a few retired workers informally (no commercial use, just protocol development).

**Revenue reality:**
- Realistic Year 1: $0-15K (maybe a small grant from a heritage foundation or manufacturing association)
- Realistic Year 3: $30K-150K (if you build a viable pipeline and find buyers)
- Time to first dollar: 12-18 months

**Competitive threat:**
- LineWise (YC-funded) builds AI assistants that extract frontline manufacturing know-how from live video recordings and turn them into structured SOPs. This is a DIRECT competitor that the research missed.
- Cognite, Sight Machine, and other industrial data companies could expand into this space.
- However, nobody is specifically targeting retiring experts in Pittsburgh's legacy industries.

**Required modifications:**
1. Drop the UPMC/clinical expansion entirely. Stay focused on manufacturing.
2. Start with unpaid informational interviews with retired (not active) workers. No employer permission needed for retired people.
3. Partner with Rivers of Steel as a cultural/educational project first, commercial venture second.
4. Focus the data product on "training AI for manufacturing troubleshooting" rather than "expert systems" — the framing matters for buyers.
5. Apply for NEH (National Endowment for the Humanities) or NSF grants for the cultural preservation angle.

**Single biggest risk:** Employer IP claims block commercial use of captured knowledge.

**Growth potential:** MEDIUM
**Confidence in assessment:** MEDIUM

---

## Opportunity 5: Campus as a Living Sensor Grid — TEAM 1
**VERDICT: RED (Kill It)**

**What's right:**
- Smart campus analytics is a real market.
- CMU's CREATE Lab sensor infrastructure exists.
- WPRDC data integration is feasible.

**What's wrong (be brutal):**
- The moat is self-assessed as "MODERATE" by Team 1 themselves. They're right — any university could replicate this.
- WiFi connection data from CMU Facilities Management is not something a random undergrad can access. This is institutional data with privacy implications. Getting a data sharing agreement requires going through the CIO's office, legal, and privacy review — a 6-12 month process.
- Even "anonymized, aggregated" WiFi data is considered sensitive by most universities. FERPA and student privacy concerns make this politically difficult.
- The buyers (JLL, CBRE, Cushman & Wakefield) want data from commercial buildings, not university campuses. University usage patterns don't transfer directly to corporate real estate.
- The "digital twin" concept requires significant engineering to build, well beyond one person.
- CREATE Lab has its own projects and priorities. Their sensors aren't available for student commercial ventures.

**Tomorrow morning test:** NO. You cannot access CMU's WiFi data, building energy data, or deploy sensors in campus buildings tomorrow.

**Revenue reality:**
- Realistic Year 1: $0
- Realistic Year 3: $0-30K
- Time to first dollar: 18+ months

**Competitive threat:**
- Density (occupancy sensing), VergeSense, and SpaceIQ already do building analytics
- Google, Microsoft, and Siemens have smart building platforms

**Single biggest risk:** Can't access the institutional data needed.

**Growth potential:** LOW
**Confidence in assessment:** HIGH

---

## Opportunity 6: The Debug-a-thon Data Engine — TEAM 1
**VERDICT: GREEN (Proceed)**

**What's right:**
- This is the MOST feasible idea from Team 1 for a student. You can organize a hackathon-style event with minimal capital.
- CMU SCS students are genuinely world-class debuggers.
- The debugging PROCESS data gap is real — current datasets only capture commit diffs, not the journey.
- Developer tool companies (GitHub, JetBrains, Cursor, Sourcegraph) genuinely need this data for AI coding assistant training.
- Microsoft Research just published Debug-gym (August 2025), validating that debugging process data is a hot research topic.
- The competitive league structure creates network effects.

**What's wrong (be brutal):**
- Revenue projections are vague. Who specifically pays for this data, and how much? Developer tool companies have their own internal telemetry. They may not need external debugging process data.
- 50+ participants per event is ambitious for a first event. More realistic: 15-25 for the first event.
- Expert annotation is labor-intensive and requires experienced developers, not just students.
- Screen recording + IDE telemetry + think-aloud capture for 50 people simultaneously requires significant infrastructure (servers, storage, tooling).
- Think-aloud protocols require IRB approval at CMU since you're studying human subjects.
- Scaling to a "competitive league" across universities is a massive organizational challenge.
- The data quality depends entirely on the bug design. Poorly designed bugs = useless data.

**Tomorrow morning test:** YES. Tomorrow morning, this student can:
1. Email 3 CMU CS student organizations (ACM, SCS Club, etc.) proposing a "Debug-a-thon" event
2. Start designing 5 bugs in a Python codebase
3. Set up a simple screen recording solution (OBS is free)
4. Create a Google Form for participant registration
5. Book a CMU classroom for a Saturday event

**Revenue reality:**
- Realistic Year 1: $0-30K (pilot data sales to 1-2 developer tool companies)
- Realistic Year 3: $100K-500K (if the event series gains traction and data proves valuable)
- Time to first dollar: 6-9 months

**Competitive threat:**
- Microsoft Debug-gym is focused on AI agent environments, not human debugging data. Different approach.
- No direct competitor doing event-based debugging process capture.
- However, companies like Cursor, GitHub Copilot, and JetBrains have internal user telemetry that captures some debugging behavior (with consent).

**Required modifications:**
1. Start with a small pilot event (15-20 people, 1 language, simple recording setup)
2. Skip the think-aloud protocol initially — too complex and triggers IRB. Just do screen recording + post-event surveys.
3. Focus on proving data value BEFORE scaling. Run 1 event, package the data, and pitch to 5 developer tool companies. If nobody bites, pivot.
4. Price the data: $5K-20K per dataset package is realistic for a pilot.
5. Consider making the events fun/social to drive attendance (pizza, prizes, bragging rights).

**Single biggest risk:** Developer tool companies may not pay for external debugging data when they have internal telemetry.

**Growth potential:** MEDIUM-HIGH
**Confidence in assessment:** MEDIUM

---

## Opportunity 7: AI Compliance Evidence Factory — TEAM 1
**VERDICT: YELLOW (Proceed with Modifications)**

**What's right:**
- The EU AI Act deadline (August 2, 2026) is real and creating genuine compliance demand.
- Penalties are severe (up to 35M EUR or 7% of global turnover).
- The cross-disciplinary approach (ML + policy students) leverages CMU's Heinz College uniquely.
- Open-sourcing the methodology and selling the packages is a smart go-to-market.

**What's wrong (be brutal):**
- The AI compliance market is already CROWDED. There are 20+ observability platforms (Langfuse, Arize, Braintrust, Fiddler, etc.), and Langfuse was just acquired by ClickHouse for their $15B Series D round in January 2026. These platforms are adding compliance features.
- Vanta ($2.45B valuation) and Drata ($3B valuation) already do compliance automation and are expanding into AI compliance.
- A student-produced compliance template is not something a Fortune 500 company will trust for their EU AI Act submission. They'll hire Deloitte, PwC, or KPMG.
- "Compliance evidence packages" carry legal liability risk. If a company uses your template and fails an audit, they may blame you.
- The revenue model is unclear. Open-sourcing the methodology while selling packages creates a free-rider problem.
- Auditing 50+ open-source models is significant labor — requires deep ML expertise to assess training data provenance for models where documentation is intentionally sparse.

**Tomorrow morning test:** YES. You could start auditing one popular open-source model (e.g., Llama 3) against Article 10 requirements today. Publish a blog post. See if it gets traction.

**Revenue reality:**
- Realistic Year 1: $0-20K (consulting fees for small compliance assessments)
- Realistic Year 3: $50K-200K (if you build a reputation and client base)
- Time to first dollar: 3-6 months (small consulting gigs)

**Competitive threat:**
- Holistic AI (raised $100M+), Credo AI, Monitaur, and many others are building AI governance platforms
- Big 4 consulting firms will dominate enterprise AI compliance consulting
- Langfuse (now ClickHouse) is MIT-licensed and adding compliance features

**Required modifications:**
1. Don't try to be a compliance platform. Be a compliance CONTENT company — blog posts, templates, guides, conference talks.
2. Position as the "student researcher perspective" — academics auditing AI systems. This is credible and differentiable.
3. Focus on one specific compliance requirement (e.g., Article 10 data provenance) rather than all requirements.
4. Partner with Heinz College professors who study tech policy for credibility.
5. Revenue comes from consulting/advising, not from selling template packages.

**Single biggest risk:** Commoditization — free compliance tools will proliferate as the deadline approaches.

**Growth potential:** LOW-MEDIUM (consulting business, not a venture-scale outcome)
**Confidence in assessment:** HIGH

---

## Opportunity 8: Cross-Discipline Design Collision Lab — TEAM 1
**VERDICT: RED (Kill It)**

**What's right:**
- CMU's cross-disciplinary breadth is real and rare.
- Understanding collaboration patterns has genuine research value.

**What's wrong (be brutal):**
- This is a research project, not a startup. The output (collaboration pattern data) has unclear commercial buyers.
- "McKinsey, IDEO, BCG, and Google X pay heavily for collaboration methodology" — they pay for CONSULTING, not raw data. They have their own internal research teams.
- The $37.12B "human-AI collaboration market" figure is misleading. That includes all human-AI collaboration tools, not just collaboration research data.
- Running monthly 48-hour sprints requires significant logistics, space, food, and volunteer coordination.
- The moat is MODERATE (Team 1's own assessment). Other universities WILL replicate if this proves valuable.
- IRB approval is required for communication logging and behavioral observation.
- The data is too niche. Who writes the check? The answer is unclear.

**Tomorrow morning test:** SORT OF. You could organize a small cross-department team for a weekend project. But the data capture infrastructure (communication logging, structured reflection surveys, idea provenance tracking) requires significant upfront development.

**Revenue reality:**
- Realistic Year 1: $0
- Realistic Year 3: $0-20K
- Time to first dollar: Unknown — no clear buyer

**Single biggest risk:** No identifiable paying customer.

**Growth potential:** LOW
**Confidence in assessment:** HIGH

---

## Opportunity 9: Pittsburgh Urban Metamorphosis Tracker — TEAM 1
**VERDICT: YELLOW (Proceed with Modifications)**

**What's right:**
- WPRDC open data is genuinely excellent and accessible.
- The "Neighborhood Velocity Index" concept is compelling.
- Real estate investors DO pay for this kind of intelligence.
- Pittsburgh's rapid neighborhood change makes it a good testbed.
- Web scraping + data aggregation is technically feasible for a strong CS student.

**What's wrong (be brutal):**
- Scraping Zillow/Redfin likely violates their Terms of Service. Zillow has sued companies for scraping. This is a legal risk.
- "Deploy periodic street-level photo surveys using drones" — drone flights in urban areas require FAA Part 107 certification, and many Pittsburgh neighborhoods are in restricted airspace (near the airport).
- Computer vision models for "detecting visual indicators of change" require training data that doesn't exist yet. You'd need to manually annotate thousands of images first.
- The real estate data analytics space is CROWDED: CoStar ($35B), Zillow, Redfin, Reonomy, ATTOM Data, RealPage, and dozens of PropTech startups.
- The "gentrification prediction" angle is politically sensitive. Community organizations may oppose being "data subjects" for investor profit.
- Lofty AI already uses AI to identify neighborhood growth for real estate investors.

**Tomorrow morning test:** YES. You could start building WPRDC data pipelines today. Pull property sales, building permits, and 311 requests. This is the right starting point.

**Revenue reality:**
- Realistic Year 1: $0-10K (maybe a small data product or consulting gig)
- Realistic Year 3: $30K-150K (if the Neighborhood Velocity Index gains traction)
- Time to first dollar: 6-12 months

**Required modifications:**
1. Start with WPRDC public data ONLY. No scraping, no drones, no street-level photography.
2. Build a simple dashboard/newsletter showing neighborhood trends from public data.
3. Target local real estate agents and community development organizations first, not institutional investors.
4. Avoid the "gentrification prediction" framing — it alienates potential partners. Frame as "neighborhood intelligence."
5. Consider partnering with a Heinz College urban planning student for domain expertise.

**Single biggest risk:** Existing players (CoStar, ATTOM Data) could build this easily if it works.

**Growth potential:** MEDIUM
**Confidence in assessment:** MEDIUM

---

## Opportunity 10: Agent Negotiation Corpus — TEAM 1
**VERDICT: YELLOW (Proceed with Modifications)**

**What's right:**
- Multi-agent AI is genuinely the 2026 trend.
- Nobody has systematic data on how AI agents interact.
- The "packet capture for the agent era" framing is compelling.
- A CS undergrad at CMU can build a multi-agent testbed.
- No hardware costs, no partnerships required, no IRB needed.

**What's wrong (be brutal):**
- This is a research project first, commercial product second. The first step is publishing a paper, not selling data.
- The agent landscape is evolving so rapidly that data collected today may be irrelevant in 6 months when new protocols emerge.
- API costs for running multi-agent scenarios at scale could be $1K-10K/month.
- "Test across multiple frameworks: A2A, MCP, ACP, and custom protocols" — this is a massive engineering effort for one person.
- The buyers are unclear. Agent framework companies (LangChain, CrewAI) build their own benchmarks. Cloud providers (Microsoft, Google, Anthropic) have internal testing infrastructure.
- The "Agent Certificates" and security testing angle is interesting but requires CyLab-level expertise.

**Tomorrow morning test:** YES. You could start building a simple multi-agent arena today using LangChain or CrewAI, logging interactions, and analyzing failure modes. This is pure software work.

**Revenue reality:**
- Realistic Year 1: $0-5K (possibly prize money from publishing at a workshop or small dataset sale)
- Realistic Year 3: $20K-100K (if the benchmark becomes an industry standard)
- Time to first dollar: 9-15 months

**Required modifications:**
1. Start as a research project. Build the testbed, run experiments, publish a paper.
2. Focus on ONE framework (e.g., LangChain) and ONE scenario type (e.g., multi-agent coordination failures).
3. Open-source the testbed and build community. Traction drives revenue later.
4. Revenue comes from hosted benchmark services, not raw data sales.
5. Apply for CMU undergraduate research grants to fund API costs.

**Single biggest risk:** The agent ecosystem evolves too fast — your benchmark becomes obsolete.

**Growth potential:** MEDIUM (if it becomes an industry-standard benchmark; LOW otherwise)
**Confidence in assessment:** MEDIUM

---

## Opportunity 11: Music-as-Biomarker Dataset — TEAM 1
**VERDICT: RED (Kill It)**

**What's right:**
- The Music Technology program at CMU is genuinely unique.
- Digital therapeutics is a real market.
- The concept of music as a biomarker is scientifically interesting.

**What's wrong (be brutal):**
- This is a clinical research study, not a startup. The FDA regulates digital therapeutics. Making health claims about music requires clinical trials and regulatory approval.
- HIPAA applies if you're making health-related claims about the data.
- "Recruit 100+ participants who wear lightweight EEG headbands and smartwatches during daily music listening over 8 weeks" — this requires: (a) 100+ EEG headbands ($200-500 each = $20K-50K), (b) 8 weeks of participant compliance, (c) full IRB approval, (d) Spotify API compliance.
- Spotify's API Terms of Service explicitly prohibit using their data for health-related purposes.
- The longitudinal compliance rate for wearable studies is typically 40-60%. Expect to lose half your participants.
- Who buys this data? Spotify has their own data science team. Apple Health has their own research program. Pharmaceutical companies want clinical-grade data from regulated studies, not student projects.
- The Music Tech program has its own research priorities and faculty. Getting buy-in for a commercial project is uncertain.

**Tomorrow morning test:** NO. You can't buy 100 EEG headbands, design a clinical study, get IRB approval, or recruit participants tomorrow.

**Revenue reality:**
- Realistic Year 1: $0
- Realistic Year 3: $0-20K
- Time to first dollar: 24+ months

**Single biggest risk:** Regulatory barriers (FDA, HIPAA, Spotify ToS) make commercial use nearly impossible for a student.

**Growth potential:** LOW
**Confidence in assessment:** HIGH

---

## Opportunity 12: Municipal Ghost Records Digitization Pipeline — TEAM 1
**VERDICT: YELLOW (Proceed with Modifications)**

**What's right:**
- The SLFRF funding deadline (December 31, 2026) creates genuine urgency.
- Municipal records genuinely are rotting in basements.
- CMU's ML capabilities for OCR/handwriting recognition are real.
- WPRDC is a real partner for data distribution.
- Government records are public — minimal privacy concerns.

**What's wrong (be brutal):**
- Government sales cycles are 6-18 months. A student cannot navigate municipal procurement processes, RFP responses, and government contracting requirements.
- The SLFRF deadline is December 2026, meaning municipalities need to OBLIGATE funds by then. Most have already committed their SLFRF funds. You're late.
- "Partner with the City of Pittsburgh, Allegheny County, and WPRDC" — city government doesn't "partner" with random students. There are formal procurement processes, vendor registration requirements, and usually minimum insurance/bonding requirements.
- OCR for handwritten historical records is a hard ML problem. Current LLMs help but still produce significant errors on deteriorated or non-standard handwriting. Accuracy requirements for legal records are very high.
- The digitization market has incumbents: Iron Mountain, Hyland, and dozens of document digitization companies. They have government contracts already.
- Some records may contain personal information (SSNs, addresses) requiring careful redaction. One data breach could create legal liability.

**Tomorrow morning test:** PARTIALLY YES. You could contact WPRDC tomorrow and ask about undigitized record sets. They're an accessible organization. You could also start building an OCR pipeline on publicly available historical document samples.

**Revenue reality:**
- Realistic Year 1: $0-15K (maybe a small government pilot contract)
- Realistic Year 3: $30K-100K (if you build a reputation and pipeline)
- Time to first dollar: 9-15 months

**Required modifications:**
1. Don't target city government directly. Partner with WPRDC as a student volunteer/intern digitizing one record category.
2. Start with the easiest records first: typed (not handwritten) building permits from the 1980s-2000s.
3. Build the ML pipeline as a class project or thesis. Get academic credit while building commercial value.
4. Apply for NEH or IMLS digitization grants — these are designed for exactly this kind of work.
5. Revenue comes from the structured dataset API, not government contracts.

**Single biggest risk:** Government sales cycles are too long for a student.

**Growth potential:** MEDIUM
**Confidence in assessment:** HIGH

---

## Opportunity 13: AV Curb Interaction Dataset — TEAM 1
**VERDICT: RED (Kill It)**

**What's right:**
- Pittsburgh IS a uniquely challenging driving environment.
- Waymo IS expanding in Pittsburgh.
- Safety21's federal grant is real.
- The "Pittsburgh Difficulty Benchmark" concept is clever.

**What's wrong (be brutal):**
- You need LiDAR-equipped vehicles. A single LiDAR system costs $5K-75K. Vehicle instrumentation, mounting, calibration, and insurance add more.
- "Partner with Waymo" — Waymo does not partner with undergraduate students for data collection. They have their own data collection fleet and $5B+ in funding.
- "Partner with Uber AV Labs" — Uber sold its AV division to Aurora in 2020. The reference is outdated.
- Safety21 is a research center, not a service provider for student projects.
- Anonymizing all pedestrian/driver faces and license plates in LiDAR + camera data is a significant technical challenge requiring ML pipelines.
- AV companies already have massive internal datasets. Waymo has driven over 20 million autonomous miles. They don't need a student's dashcam data.
- The regulatory environment around AV data collection is complex. Recording on public roads may require privacy impact assessments.

**Tomorrow morning test:** NO. You cannot acquire LiDAR equipment, instrument a vehicle, or establish AV industry partnerships tomorrow.

**Revenue reality:**
- Realistic Year 1: $0
- Realistic Year 3: $0
- Time to first dollar: Unknown — no clear path

**Single biggest risk:** Capital requirements ($100K+) and inability to match AV companies' existing data assets.

**Growth potential:** LOW (for a student)
**Confidence in assessment:** HIGH

---

## Opportunity 14: Academic-to-Industry Signal Translator — TEAM 1
**VERDICT: YELLOW (Proceed with Modifications)**

**What's right:**
- The concept of mapping citation patterns to commercial outcomes is genuinely novel.
- All data sources are public (OpenAlex, Semantic Scholar, USPTO, Crunchbase, SEC filings).
- A strong CS student can build these data pipelines.
- VCs DO want better deal sourcing signals.
- No hardware, no partnerships, no IRB required.

**What's wrong (be brutal):**
- Crunchbase API costs $2,988/year for the pro tier. USPTO bulk data is free but complex. LinkedIn scraping violates ToS. Multiple API costs add up.
- The "citation velocity predicts commercial translation" hypothesis is unproven. Academic citation patterns and commercial success are weakly correlated at best. Many highly cited papers never commercialize; many successful products come from obscure research.
- Validating predictions against historical patterns (the transformer example) is survivorship bias. You'd need to show the model works on a BLIND holdout set.
- The market for this data is very niche. There are maybe 50-100 deep tech VCs who would pay for this, and they already have analysts doing manual versions of this research.
- IP/patent databases already have tools like Google Patents, PatSnap ($700M+ raised), and Clarivate for technology intelligence.
- This has been tried before. Quid (acquired by NetBase) and similar companies have attempted citation-to-commercial mapping.

**Tomorrow morning test:** YES. You could start pulling OpenAlex citation data and building a prototype today. This is pure software work with public APIs.

**Revenue reality:**
- Realistic Year 1: $0-10K (maybe a newsletter or pilot data product)
- Realistic Year 3: $20K-100K (if the signal proves predictive)
- Time to first dollar: 6-12 months

**Required modifications:**
1. Start with one narrow domain: CMU ML papers that led to startups in the last 10 years.
2. Publish the findings as a blog post or research paper first to validate the signal.
3. Build a free newsletter or dashboard as a lead generation tool.
4. Revenue comes from consulting/reports to VCs, not raw data feeds (the market is too small for a data licensing business).
5. Use only free API tiers initially. Skip Crunchbase Pro — use OpenAlex + Semantic Scholar + SEC EDGAR (all free).

**Single biggest risk:** Weak signal — citation patterns may not actually predict commercialization.

**Growth potential:** LOW-MEDIUM
**Confidence in assessment:** MEDIUM

---

## Opportunity 15: UPMC Clinical AI Workflow Observational Study — TEAM 1
**VERDICT: RED (Kill It)**

**What's right:**
- Healthcare AI adoption data is genuinely valuable.
- UPMC is one of the largest health systems in the US.
- The Pittsburgh Health Data Alliance is a real institution.

**What's wrong (be brutal):**
- This is completely infeasible for an undergraduate student. HIPAA compliance, hospital IRB review (which is SEPARATE from CMU's IRB and takes 6-12 months), clinician recruitment, and UPMC's research governance make this a multi-year research project requiring a medical school affiliation.
- "Leverage the Pittsburgh Health Data Alliance" — PHDA is a research institution with its own funded projects. A 20-year-old undergrad cannot "leverage" it for a commercial data venture.
- Clinician time is extremely expensive. Getting physicians to participate in an observational study requires significant institutional support and often payment ($200-500/hr).
- The 14-month timeline is unrealistically optimistic. Hospital IRB alone is 6-12 months. Study recruitment is another 3-6 months. Data collection is 8 months. Total: 18-30 months minimum.
- Healthcare data is the MOST regulated category. One privacy violation could result in criminal penalties.
- The student has no medical domain expertise, no clinical relationships, and no HIPAA training.

**Tomorrow morning test:** NO. Absolutely not. You can't even begin to navigate UPMC's research governance as an undergrad.

**Revenue reality:**
- Realistic Year 1: $0
- Realistic Year 3: $0
- Time to first dollar: 30+ months

**Single biggest risk:** Complete inability to access the clinical environment.

**Growth potential:** LOW (for a student; HIGH for someone with medical school affiliation)
**Confidence in assessment:** HIGH

---

# TEAM 2 AUDITS: BUSINESS MODEL IDEAS

---

## Concept 1: AgentLedger — TEAM 2
**VERDICT: YELLOW (Proceed with Modifications)**

**What's right:**
- The EU AI Act compliance deadline (August 2, 2026) is real and imminent.
- Agent observability is a genuine market need.
- The open-source SDK go-to-market strategy is proven (Datadog, Sentry model).
- CMU SEI/CERT connections are real and valuable.
- The compliance-first positioning differentiates from observability-first competitors.

**What's wrong (be brutal):**
- The market is EXTREMELY crowded. There are 20+ AI agent observability platforms (Langfuse, Arize, Braintrust, Fiddler, Maxim AI, Helicone, LangSmith, WhyLabs, etc.). Langfuse was just acquired by ClickHouse for their $15B round in January 2026 — they have massive resources now.
- Year 1 revenue of $600K is fantasy. Most open-source developer tools have $0 revenue in year 1. They build community first. Langfuse had 2,000+ paying customers when acquired — but it took them years and they were backed by VC funding.
- "120 teams at ~$400/mo" in year 1 means you need 120 paying customers within 12 months of building an SDK. This requires a full-time sales/marketing effort.
- Building a production-grade observability SDK that handles enterprise requirements (SOC 2, HIPAA, EU AI Act) is 6-12 months of full-time engineering work. An undergrad with classes can't do this alone.
- Enterprise sales to "regulated industries (banking, healthcare, insurance)" require years of relationship building, SOC 2 certification of your own product, and usually a sales team.
- Langfuse is now MIT-licensed and backed by ClickHouse's $15B valuation. They will eat this market.

**Tomorrow morning test:** YES. You could start building a lightweight agent logging SDK today. Wrap OpenTelemetry for LLM agents, publish on PyPI, post on Hacker News.

**Revenue reality:**
- Realistic Year 1: $0-5K (donations/sponsorships)
- Realistic Year 3: $50K-300K (if the open-source project gains traction; most likely $0 if it doesn't)
- Time to first dollar: 12-18 months

**Required modifications:**
1. Accept that Langfuse/ClickHouse will dominate the general agent observability space. Don't compete head-on.
2. Instead, focus on a NICHE compliance requirement: specifically EU AI Act Article 10 data governance for agent systems. Be the best at one thing.
3. Build a lightweight tool, not a platform. A simple Python library that generates Article 10 compliance reports from agent logs.
4. Target the August 2026 deadline aggressively. Create urgency.
5. Revenue model: compliance consulting + tool, not SaaS subscriptions.
6. Be realistic about timeline — this is a 1-2 person project, not an enterprise platform.

**Single biggest risk:** Langfuse/ClickHouse adds compliance features and makes you irrelevant.

**Growth potential:** LOW-MEDIUM (as a niche tool; LOW chance of reaching $18M ARR)
**Confidence in assessment:** HIGH

---

## Concept 2: GridMind — TEAM 2
**VERDICT: RED (Kill It)**

**What's right:**
- Energy infrastructure data IS a massive market need.
- The "Bloomberg Terminal for energy" positioning is compelling.
- PJM proximity is a real advantage.

**What's wrong (be brutal):**
- Pearl Street Technologies, a CMU-founded startup, was ALREADY doing exactly this — and was acquired by Enverus (a $4.5B+ energy data company) in March 2025. The CMU advantage has already been captured by someone else.
- Interconnection.fyi already provides free, daily-updated interconnection queue tracking across all US ISOs. This is a core part of what GridMind proposes.
- Enverus, Wood Mackenzie, S&P Global Platts, and Bloomberg NEF already provide energy data analytics to institutional buyers. They have decades of data and established customer relationships.
- Scraping utility filings from 3,000+ utilities is a massive data engineering challenge. Each utility has different formats, different portals, different update schedules. This is a full team's work.
- Year 1 revenue of $1.2M is fantasy. Bloomberg Terminal took years to reach $1M in revenue, and they had proprietary trading floor data. A student scraping FERC filings is not comparable.
- Energy industry sales cycles are 6-12 months. Decision-makers are institutional investors, utility executives, and energy developers — not people who respond to Hacker News posts.

**Tomorrow morning test:** PARTIALLY YES. You could start scraping FERC and EIA public data today. But Interconnection.fyi and LBL's Queued Up project already do this for free.

**Revenue reality:**
- Realistic Year 1: $0-5K
- Realistic Year 3: $10K-50K (as a niche data tool)
- Time to first dollar: 12-18 months

**Single biggest risk:** Pearl Street Technologies/Enverus already captured this opportunity from CMU. You're too late.

**Growth potential:** LOW (the opportunity has been taken)
**Confidence in assessment:** HIGH

---

## Concept 3: SpecSheet — TEAM 2
**VERDICT: YELLOW (Proceed with Modifications)**

**What's right:**
- The "PCPartPicker for hardware engineers" is a real need.
- Hardware engineers genuinely struggle with component selection.
- The BOM cost comparison tool is a concrete, buildable product.
- CMU ECE students building senior projects is a real first market.
- The component shortage problem validated dramatically during 2020-2023 chip crisis.

**What's wrong (be brutal):**
- Octopart (acquired by Altium) already does component search with real-time pricing. They have years of data.
- Digi-Key and Mouser have APIs providing component search, pricing, and availability data. Building on their APIs means you're a layer on top of their data — they can build the same features.
- Scraping component data from multiple distributors at scale requires navigating complex Terms of Service. Distributors may block you.
- Year 1 revenue of $400K (2,000 pro users at $200/mo) is extremely aggressive. PCPartPicker (the consumer equivalent) is bootstrapped and took years to reach significant revenue.
- "Enterprise sales to defense contractors, automotive OEMs" — these organizations have existing procurement systems (SAP, Oracle) with approved vendor lists. They won't adopt a student's tool.
- Supply chain intelligence requires real-time data feeds from distributors, which means partnership agreements or expensive data licensing.

**Tomorrow morning test:** YES. You could start building a BOM cost comparison tool today using Octopart's API (free tier available) and Digi-Key's API. This is a real product you can build this week.

**Revenue reality:**
- Realistic Year 1: $0-10K (freemium users, maybe a few pro subscriptions)
- Realistic Year 3: $30K-200K (if the community grows)
- Time to first dollar: 3-6 months (if you launch a freemium product quickly)

**Required modifications:**
1. Start with a FREE BOM cost comparison tool. Don't charge until you have 1,000+ active users.
2. Focus on one segment: CMU and university engineering students building projects. This is your natural market.
3. Build on existing APIs (Octopart, Digi-Key) rather than scraping.
4. The behavioral data (how engineers search for components) is the real moat — make sure your privacy policy allows capturing this.
5. Skip enterprise sales entirely. Build a community-driven product.
6. Revenue comes from affiliate/referral fees from distributors, not subscriptions (initially).

**Single biggest risk:** Octopart/Altium builds this feature natively.

**Growth potential:** MEDIUM
**Confidence in assessment:** MEDIUM

---

## Concept 4: CarbonTrace — TEAM 2
**VERDICT: RED (Kill It)**

**What's right:**
- Scope 3 supply chain emissions is a real, unsolved problem.
- The "TurboTax for carbon accounting" framing is strong.
- The bottom-up SMB approach is differentiated from enterprise-focused competitors.

**What's wrong (be brutal):**
- The SEC climate disclosure rule is DEAD. The SEC voted to end its defense of the rule in March 2025. Under the Trump administration, enforcement is not happening. This eliminates a major US regulatory driver.
- California SB 253 is real, but it primarily affects large companies with >$1B revenue. SMBs aren't required to report.
- EU CSRD is real, but it's a European regulation that primarily affects European companies. A CMU student in Pittsburgh has no path to EU SMBs.
- The carbon accounting market has 30+ competitors: Watershed ($1.8B), Persefoni ($1B+), Sweep, Normative, Plan A (being acquired by Diginex), Emitwise, Coolset, Seedling, SustainLife, Carbonly, and many more. This market is SATURATED.
- "Free carbon reports in exchange for data" — why would an SMB give you their operational data for a free report? They don't have a compliance mandate (SEC rule is dead).
- Integrating with Shopify and QuickBooks to auto-calculate emissions requires significant engineering and partnership development.
- Year 1 revenue of $500K with 10 enterprise contracts is fantasy for a student founder in a crowded market with no enterprise sales experience.

**Tomorrow morning test:** SORT OF. You could build a simple carbon calculator web app. But without a regulatory driver, who uses it?

**Revenue reality:**
- Realistic Year 1: $0
- Realistic Year 3: $0-20K
- Time to first dollar: 12-18 months (and only if regulatory environment changes)

**Single biggest risk:** The SEC killed the US regulatory driver. Without a compliance mandate, SMBs have no incentive to measure emissions.

**Growth potential:** LOW (regulatory headwinds in the US)
**Confidence in assessment:** HIGH

---

## Concept 5: FloorPlan AI — TEAM 2
**VERDICT: YELLOW (Proceed with Modifications)**

**What's right:**
- The building interior data gap is real.
- AI-powered floor plan digitization (photo to CAD) is a genuine product.
- CMU's computer vision research is world-class.
- The crowdsourcing model (like Waze) is smart.
- Commercial real estate agents DO deal with hand-drawn floor plans.

**What's wrong (be brutal):**
- Photo-to-CAD floor plan generation is an active research area with many competitors: CubiCasa, Matterport, magicplan, RoomScan, and others.
- CoStar has $35B market cap and could build this feature if it proved valuable.
- "Crowdsourcing interior data from every tenant tour" requires getting property managers and brokers to adopt your tool. CRE professionals are notoriously slow to adopt new technology.
- Year 1 revenue of $300K from 1,000 broker accounts is aggressive. CRE SaaS products have long sales cycles even for small brokerages.
- Pittsburgh's CRE market is small. You'd need to expand to NYC, LA, or Chicago quickly, but that requires market knowledge you don't have.
- The insurance data licensing angle ($50K-500K/yr from "actual fire egress capacity") requires liability insurance you can't afford.

**Tomorrow morning test:** YES. You could start building an AI floor plan digitization tool today using open-source computer vision models. Upload a photo, get a measured floor plan. This is a real product.

**Revenue reality:**
- Realistic Year 1: $0-20K (freemium tool, a few paid users)
- Realistic Year 3: $50K-200K (if the tool gains traction)
- Time to first dollar: 3-6 months

**Required modifications:**
1. Focus on the floor plan digitization tool ONLY. Skip the data marketplace, crowdsourcing, and insurance angles.
2. Make it free and excellent. Build the best photo-to-floor-plan tool available.
3. Monetize through premium features (PDF export, 3D rendering, furniture placement).
4. Target residential real estate agents first (larger market, shorter sales cycles).
5. Pittsburgh is a fine starting market but plan expansion to 3-5 cities within 6 months.

**Single biggest risk:** CubiCasa and Matterport already do this.

**Growth potential:** MEDIUM
**Confidence in assessment:** MEDIUM

---

## Concept 6: SynthBench — TEAM 2
**VERDICT: YELLOW (Proceed with Modifications)**

**What's right:**
- The reproducibility crisis in biology is real and well-documented.
- Linking protocols to outcomes IS the missing data layer.
- The "GitHub for lab protocols" framing is excellent.
- The free academic lab notebook go-to-market is smart.
- iGEM provides a natural distribution channel to 6,000+ synthetic biology students.
- Benchling's $6.1B valuation proves the lab software market.

**What's wrong (be brutal):**
- Benchling is a $6.1B gorilla with deep enterprise penetration. Competing with them on lab notebooks is suicidal.
- protocols.io already does protocol sharing and has been around since 2013. They have first-mover advantage in protocol sharing.
- Scispot, eLabNext, Labguru, and many others compete in the lab informatics space. Benchling has at least 12 direct alternatives.
- "Protocol-outcome pairs" require researchers to input their results, which they're notoriously reluctant to do (especially negative results). Data collection depends on user behavior change.
- Year 1 revenue of $200K from 400 lab teams is ambitious when protocols.io has been free for years and hasn't achieved this scale of monetization.
- CMU's biology department is not top-tier (unlike its CS department). The domain expertise gap is real.
- Pharma enterprise sales ($10K-50K/mo) require regulatory compliance (GxP), audit trails, and validation that takes years to build.

**Tomorrow morning test:** YES. You could start building a protocol editor web app today. The MVP is a simple markdown editor with version control and a results field.

**Revenue reality:**
- Realistic Year 1: $0-5K (all free tier users)
- Realistic Year 3: $20K-100K (if protocol-outcome data proves valuable)
- Time to first dollar: 12-18 months

**Required modifications:**
1. Don't compete with Benchling. Position as a complementary tool: "Benchling manages your lab. SynthBench captures what actually works."
2. Start with iGEM teams specifically. This is a narrow, passionate community with a shared need.
3. Focus on protocol SEARCH and DISCOVERY rather than protocol management. "Find the optimal protocol for X expression system" is the killer feature.
4. Make outcome data entry dead simple — one-click success/fail/partial with optional metrics.
5. Forget pharma enterprise sales. Focus on academic labs and small biotech startups.

**Single biggest risk:** Researchers won't input outcome data.

**Growth potential:** MEDIUM (if the protocol-outcome database achieves critical mass)
**Confidence in assessment:** MEDIUM

---

## Concept 7: PermitFlow Intelligence — TEAM 2
**VERDICT: YELLOW (Proceed with Modifications)**

**What's right:**
- PermitFlow (YC W22) validated the permit market by raising $91M through Series B (December 2025).
- Permit data IS scattered across 30,000+ jurisdictions in incompatible formats.
- The data intelligence angle (not workflow automation) is differentiated from PermitFlow.
- The government sales pitch ("your city is 3x slower than comparable cities") is compelling.

**What's wrong (be brutal):**
- PermitFlow already raised $91M and is well-positioned to build this intelligence layer on top of their workflow data. They have the permit application data flowing through their system. They'll build your product as a feature.
- Scraping 30,000+ municipal permit databases is a Herculean engineering effort. Each jurisdiction has a different system, different format, different access method. Many don't have online systems at all.
- Government SaaS sales cycles are 6-18 months with procurement requirements, RFP processes, and budget cycles.
- Year 1 revenue of $800K from "100 builders at $500/mo + 5 enterprise contracts" assumes you can acquire 100 paying customers in a market where PermitFlow (with $91M in funding) is the established player.
- "Data licensing ($100K-1M/yr)" to "real estate analytics firms" — these firms (CoStar, ATTOM Data) already have some permit data and can build scrapers themselves.
- Heinz College connections to municipal government are real but not as strong as implied. A student taking Heinz courses doesn't automatically get meetings with city procurement officers.

**Tomorrow morning test:** YES. You could start building scrapers for Pittsburgh's permit database today (it's publicly accessible). Build a simple dashboard showing permit approval timelines.

**Revenue reality:**
- Realistic Year 1: $0-10K (free tool with premium features)
- Realistic Year 3: $30K-200K (if you build a niche data product)
- Time to first dollar: 6-12 months

**Required modifications:**
1. Don't try to cover 30,000 jurisdictions. Start with Pittsburgh + 4 comparable cities (Cleveland, Cincinnati, St. Louis, Baltimore — similar size, similar challenges).
2. Build a free "How long does your permit take?" tool. This is a lead magnet.
3. Target data center developers specifically — they're the hottest construction segment and need permit timeline predictions for site selection.
4. Revenue from data reports/consulting, not SaaS subscriptions.
5. Acknowledge that PermitFlow is the 800-lb gorilla and position as intelligence/analysis, not workflow.

**Single biggest risk:** PermitFlow ($91M funded) builds the intelligence layer as a product feature.

**Growth potential:** MEDIUM
**Confidence in assessment:** HIGH

---

## Concept 8: VoiceGraph — TEAM 2
**VERDICT: YELLOW (Proceed with Modifications)**

**What's right:**
- Voice AI is genuinely exploding in 2026.
- There IS no analytics standard for voice AI products.
- The "Mixpanel for voice AI" positioning is clear and compelling.
- CMU's Language Technologies Institute is world-class.
- Building an SDK for Twilio Voice, Vapi, and Retell AI is technically feasible.

**What's wrong (be brutal):**
- Observe.AI ($400M+ valuation) already does voice AI analytics for contact centers and was named a Leader in IDC MarketScape 2025-2026. They're expanding from human call analytics to AI voice agent analytics.
- Hamming AI specifically tests and monitors AI voice agents — "simulating thousands of calls before launch to auditing every live conversation in production." This is a direct competitor the report missed.
- Balto, Cogito (acquired by Verint), Level AI, and others are in this space.
- Year 1 revenue of $450K from "150 teams at ~$250/mo" requires selling to 150 voice AI teams — most of which don't exist yet or are still in pilot phase.
- Voice AI platforms (Vapi, Retell) will build their own analytics dashboards. SDK wrappers can be commoditized.
- The voice AI training data licensing ($500K-5M/yr) assumes you have enough data AND that voice AI companies need external data (they have their own).

**Tomorrow morning test:** YES. You could start building an analytics SDK for Vapi or Retell today. These platforms have public APIs and developer communities.

**Revenue reality:**
- Realistic Year 1: $0-10K
- Realistic Year 3: $30K-200K (if voice AI market grows as projected)
- Time to first dollar: 6-12 months

**Required modifications:**
1. Focus on ONE voice AI platform (Vapi, which has the largest developer community) rather than all three.
2. Build a free analytics dashboard first. Show voice AI developers metrics they can't see today.
3. Don't target enterprise contact centers — Observe.AI and others own that. Target indie voice AI builders and small teams.
4. The "voice UX playbook" (what interruption handling patterns work best) is the real value proposition. Build this with community data.
5. Revenue from premium analytics features, not data licensing.

**Single biggest risk:** Voice AI platforms (Vapi, Retell, Bland) build native analytics.

**Growth potential:** MEDIUM
**Confidence in assessment:** MEDIUM

---

## Concept 9: FactoryLens — TEAM 2
**VERDICT: RED (Kill It)**

**What's right:**
- Manufacturing analytics is a real market.
- CMU Robotics Institute is the #1 advantage in the world for this.
- The a16z American Dynamism thesis supports this.
- Pittsburgh's manufacturing base provides pilot customers.

**What's wrong (be brutal):**
- This requires HARDWARE. Edge devices, cameras, sensors, deployment, installation, maintenance. A student with $5K cannot build and deploy hardware at manufacturing facilities.
- The competitive landscape is BRUTAL: Sight Machine ($100M+ raised), Augury ($300M+ raised), Tulip ($200M+ raised), Elementary ML, Cognex ($8B+ market cap), Keyence ($100B+ market cap). These companies have been doing manufacturing vision for years.
- "50 production lines at $1K/mo" in year 1 requires deploying hardware in 50 factories. Each deployment requires: site visit, factory layout assessment, hardware installation, calibration, training, and ongoing support. One person cannot do 50 deployments.
- Manufacturing environments are harsh (heat, dust, vibration). Consumer cameras fail quickly. You need industrial-grade equipment.
- Factory access requires NDAs, safety certifications, liability insurance, and relationship building with plant managers who are risk-averse.
- "Edge hardware sold at cost ($500-2K)" means you need working capital for hardware inventory. At 50 units, that's $25K-100K upfront.
- Over 70% of manufacturers plan to deploy AI-based visual inspection within 18 months — but they'll choose established vendors, not a student's prototype.

**Tomorrow morning test:** NO. You can't deploy cameras in a factory tomorrow. You can't even get past the security desk.

**Revenue reality:**
- Realistic Year 1: $0
- Realistic Year 3: $0-30K (maybe one pilot installation)
- Time to first dollar: 12-24 months

**Single biggest risk:** Hardware business requires capital, manufacturing access, and field service capabilities that a student doesn't have.

**Growth potential:** LOW (for a student; HIGH for a funded team)
**Confidence in assessment:** HIGH

---

## Concept 10: ClaimGraph — TEAM 2
**VERDICT: RED (Kill It)**

**What's right:**
- Insurance claims processing is a massive market ($900B+ in premiums).
- Cross-carrier intelligence is a genuine differentiator.
- The knowledge graph approach is technically interesting.

**What's wrong (be brutal):**
- Insurance data is among the MOST regulated data in the US. State insurance commissioners regulate data handling. You cannot build a cross-carrier claims database without navigating 50 different state regulatory frameworks.
- Tractable ($1B+ valuation) already does AI claims assessment. CCC Intelligent Solutions ($7B market cap) dominates auto claims. Verisk ($40B market cap) provides claims analytics. These are enormous companies with deep industry relationships.
- "Partner with independent adjusting firms" — adjusting firms are bound by carrier contracts that restrict data sharing. They can't hand you claims data.
- "Free claims document digitization" — who pays for the AI inference costs? Processing 1,000 claims through GPT-4 vision costs $500-5,000.
- Insurance enterprise sales require deep industry expertise, regulatory compliance, and typically 12-24 month sales cycles.
- Year 1 revenue of $800K from "15 adjusting firms + 5 small carriers" is fantasy for a student with no insurance industry experience.
- The cross-carrier data sharing model raises antitrust concerns. Carriers sharing claims data could be seen as coordinated action.

**Tomorrow morning test:** NO. You have no insurance industry connections, no access to claims data, and no understanding of state insurance regulations.

**Revenue reality:**
- Realistic Year 1: $0
- Realistic Year 3: $0
- Time to first dollar: Unknown — no viable path for a student

**Single biggest risk:** Regulatory barriers (50 state insurance regulators) make this impossible without deep industry expertise.

**Growth potential:** LOW (for a student; MEDIUM for an industry expert)
**Confidence in assessment:** HIGH

---

## Concept 11: TalentGraph — TEAM 2
**VERDICT: RED (Kill It)**

**What's right:**
- Skills-based hiring IS a major trend (85% of employers adopting in 2025).
- LinkedIn's self-reported data IS a known problem.
- CMU's CS career placement IS a natural first market.

**What's wrong (be brutal):**
- LinkedIn has 900M+ users, $16B+ revenue, and Microsoft's resources. If verified skills were easy, they'd have built it. The problem is that skills verification at scale is HARD.
- Eightfold AI ($2.1B valuation), iMocha, TestGorilla, SeekOut, and many others already do skills-based hiring and assessment. This market has 10+ well-funded competitors.
- Handshake ($3.5B valuation) already owns the college recruiting platform space. They have CMU career services integration.
- "Integrate with GitHub, Figma, Kaggle to auto-verify skills" — GitHub already has contribution graphs and profile READMEs. Integrating with these platforms requires partnership agreements that a student can't establish.
- The cold-start problem is devastating. Professionals won't join a skills platform with no recruiters. Recruiters won't pay for a platform with no professionals. Two-sided marketplace dynamics are the hardest business model in tech.
- Year 1 revenue of $300K from "50 recruiter seats" means selling to 50 recruiting teams — a full-time enterprise sales job.
- "Skills to compensation mapping" requires salary data, which is jealously guarded. Levels.fyi took years to build this with user contributions.

**Tomorrow morning test:** SORT OF. You could build a "verified skills portfolio" website. But nobody would use it without a critical mass of users.

**Revenue reality:**
- Realistic Year 1: $0
- Realistic Year 3: $0-20K
- Time to first dollar: 18-24 months

**Single biggest risk:** Two-sided marketplace cold-start problem is nearly impossible to overcome as a solo student.

**Growth potential:** LOW (for a student; the winner in this space will be LinkedIn or a $100M+ funded startup)
**Confidence in assessment:** HIGH

---

## Concept 12: BuildingOS — TEAM 2
**VERDICT: RED (Kill It)**

**What's right:**
- Buildings DO consume 35% of US electricity.
- Cross-building learning IS a real differentiator.
- The ESG mandate for building energy measurement is real.

**What's wrong (be brutal):**
- BrainBox AI was acquired by Trane Technologies (a $60B+ company) in 2025. They do exactly this — AI overlay for HVAC optimization on existing BMS.
- PassiveLogic, 75F ($55M raised), Enertiv, Cohesion, and Switch Automation already compete in this space.
- Johnson Controls, Siemens, and Schneider Electric dominate BMS with decades of installed base. They're all adding AI analytics.
- Connecting to building systems (BACnet, Modbus, LonWorks) requires physical access to building mechanical rooms, specialized integration hardware, and deep HVAC/controls knowledge.
- "UPMC's 800+ facilities as an anchor customer" — UPMC has existing BMS contracts with major vendors. A student cannot displace these.
- Year 1 revenue of $500K from "50 buildings" requires deploying in 50 buildings, each needing site visits, BMS integration, and ongoing monitoring. This is physically impossible for one person.
- HVAC optimization requires mechanical engineering expertise, not just CS skills.

**Tomorrow morning test:** NO. You can't connect to a building management system tomorrow. You don't have physical access or BACnet integration tools.

**Revenue reality:**
- Realistic Year 1: $0
- Realistic Year 3: $0
- Time to first dollar: Unknown — requires significant capital and partnerships

**Single biggest risk:** BrainBox AI/Trane Technologies (a $60B company) already does this.

**Growth potential:** LOW (for a student)
**Confidence in assessment:** HIGH

---

## Concept 13: ContractMind — TEAM 2
**VERDICT: YELLOW (Proceed with Major Modifications)**

**What's right:**
- The legal AI market IS growing rapidly ($4.3B funding in 2025).
- Harvey AI's $5B valuation proves demand.
- Contract benchmarking data ("what terms are market standard") IS a genuine gap.
- A "paste your contract, get a risk score" tool is buildable and useful.
- Low go-to-market difficulty for targeting startups.

**What's wrong (be brutal):**
- Ironclad ($3.2B valuation), Juro ($1B+), Evisort (acquired by Workday), Luminance, Kira (acquired by Litera), and Spellbook are all well-funded contract AI platforms. Harvey AI has $5B valuation.
- The contract analysis market has 9+ established AI tools just for contract review.
- "License anonymized contract benchmarking data to law firms, PE firms" — getting enough contracts to make benchmarks meaningful requires thousands of contracts. This takes years.
- Legal data carries confidentiality obligations. Users won't paste sensitive contracts into an unknown student's tool unless there are strong security and privacy guarantees.
- "Analyze CMU's own vendor contracts" — university procurement contracts are not representative of typical business negotiations.
- Year 1 revenue of $400K from "200 teams at ~$150/mo" requires significant marketing and sales effort.

**Tomorrow morning test:** YES. You could build a simple contract review tool using Claude/GPT-4 APIs today. "Paste a contract, get a summary of key terms, unusual clauses, and risk flags." This is a real product.

**Revenue reality:**
- Realistic Year 1: $0-15K (freemium users, a few paid subscriptions)
- Realistic Year 3: $30K-150K (if the tool gains traction)
- Time to first dollar: 3-6 months

**Required modifications:**
1. Don't try to compete with Ironclad, Harvey, or Juro. They have billions in funding.
2. Focus on ONE narrow use case: startup founder contract review. "Is this term sheet fair?" "Is this vendor contract standard?"
3. Build a free tool that gives instant risk scores. Monetize with premium explanations and redlining suggestions.
4. The benchmarking data is the long-term play — but you need thousands of users first. Don't lead with it.
5. Security and privacy are critical. Use self-hosted/local processing if possible, or get SOC 2 compliance (expensive).

**Single biggest risk:** Harvey AI, Ironclad, or Spellbook builds the same feature.

**Growth potential:** MEDIUM (as a niche tool for startups; LOW chance of reaching $14M ARR)
**Confidence in assessment:** HIGH

---

# COMBINED RANKING

## All 28 ideas ranked by (Feasibility for a student) x (Market potential)

| Rank | Idea | Team | Verdict | Feasibility | Market Potential | Score |
|------|------|------|---------|-------------|------------------|-------|
| 1 | Debug-a-thon Data Engine | T1-#6 | GREEN | 9/10 | 6/10 | 54 |
| 2 | Agent Negotiation Corpus | T1-#10 | YELLOW | 8/10 | 6/10 | 48 |
| 3 | Academic-to-Industry Signal | T1-#14 | YELLOW | 8/10 | 5/10 | 40 |
| 4 | Urban Metamorphosis Tracker | T1-#9 | YELLOW | 7/10 | 6/10 | 42 |
| 5 | SpecSheet | T2-#3 | YELLOW | 7/10 | 6/10 | 42 |
| 6 | ContractMind | T2-#13 | YELLOW | 7/10 | 5/10 | 35 |
| 7 | FloorPlan AI | T2-#5 | YELLOW | 7/10 | 5/10 | 35 |
| 8 | VoiceGraph | T2-#8 | YELLOW | 6/10 | 6/10 | 36 |
| 9 | AI Compliance Factory | T1-#7 | YELLOW | 6/10 | 5/10 | 30 |
| 10 | SynthBench | T2-#6 | YELLOW | 6/10 | 6/10 | 36 |
| 11 | PermitFlow Intelligence | T2-#7 | YELLOW | 5/10 | 7/10 | 35 |
| 12 | Last Pre-AI Generation Study | T1-#2 | YELLOW | 4/10 | 8/10 | 32 |
| 13 | Ghost Records Digitization | T1-#12 | YELLOW | 5/10 | 5/10 | 25 |
| 14 | Expert Brain Drain Capture | T1-#4 | YELLOW | 4/10 | 6/10 | 24 |
| 15 | AgentLedger | T2-#1 | YELLOW | 5/10 | 4/10 | 20 |
| 16 | Drama Emotion Foundry | T1-#3 | RED | 2/10 | 6/10 | 12 |
| 17 | CarbonTrace | T2-#4 | RED | 3/10 | 3/10 | 9 |
| 18 | TalentGraph | T2-#11 | RED | 2/10 | 5/10 | 10 |
| 19 | Music-as-Biomarker | T1-#11 | RED | 2/10 | 4/10 | 8 |
| 20 | Bridge Health Oracle | T1-#1 | RED | 1/10 | 6/10 | 6 |
| 21 | FactoryLens | T2-#9 | RED | 2/10 | 7/10 | 14 |
| 22 | GridMind | T2-#2 | RED | 3/10 | 3/10 | 9 |
| 23 | BuildingOS | T2-#12 | RED | 1/10 | 5/10 | 5 |
| 24 | ClaimGraph | T2-#10 | RED | 1/10 | 6/10 | 6 |
| 25 | AV Curb Interaction | T1-#13 | RED | 1/10 | 5/10 | 5 |
| 26 | UPMC Clinical Study | T1-#15 | RED | 1/10 | 7/10 | 7 |
| 27 | Campus Sensor Grid | T1-#5 | RED | 2/10 | 3/10 | 6 |
| 28 | Design Collision Lab | T1-#8 | RED | 3/10 | 2/10 | 6 |

---

# TOP 5 RECOMMENDATIONS

## 1. Debug-a-thon Data Engine (Team 1, #6) — START HERE

**Why it's #1:** Highest feasibility of any idea. A CS undergrad at CMU can organize a debugging competition next month. No hardware, no partnerships, no IRB (if you skip think-aloud protocols), no capital required. The data gap (debugging PROCESS, not just debugging RESULTS) is real and validated by Microsoft Research's Debug-gym (August 2025).

**Specific next steps for tomorrow morning:**
1. Email CMU ACM, Women in CS, SCS student council proposing a "Debug-a-thon" event
2. Create 5 bugs in a Python codebase (use well-known open-source projects)
3. Set up OBS for screen recording, create a participant consent form
4. Book a CMU classroom for a Saturday afternoon event
5. Budget: $50 for pizza, $100 for prizes. Total: $150.

**First revenue target:** After 3 events, package the annotated debugging process data and pitch to Cursor, Sourcegraph, or JetBrains. Target: $5K-20K for the first dataset.

**12-month vision:** Monthly events at CMU, expanded to 2-3 other universities. 500+ debugging sessions captured. Published research paper. 2-3 paying data customers.

---

## 2. Agent Negotiation Corpus (Team 1, #10) — STRONG SECOND

**Why it's #2:** Pure software project with no external dependencies. A strong CS student can build a multi-agent testbed in their dorm room. The multi-agent AI trend is real and growing fast. No IRB, no partnerships, no hardware.

**Specific next steps for tomorrow morning:**
1. Install LangChain and CrewAI
2. Design 3 multi-agent scenarios (coordination, negotiation, resource allocation)
3. Build logging infrastructure for inter-agent messages
4. Run 100 interaction sessions and start analyzing failure modes
5. Budget: $50-200/month for API costs (OpenAI, Anthropic)

**First revenue target:** Publish findings as a research paper or blog post. If it gains traction, offer hosted benchmarking as a service. Target: $0-5K in year 1 (research grants or small data sales).

---

## 3. SpecSheet — BOM Cost Comparison Tool (Team 2, #3) — FASTEST TO REVENUE

**Why it's #3:** Clear, buildable product (BOM cost comparison) with an immediate user base (CMU ECE students). Free APIs available (Octopart, Digi-Key). Can monetize through distributor affiliate fees quickly.

**Specific next steps for tomorrow morning:**
1. Sign up for Octopart API (free tier)
2. Build a simple web app: paste a BOM, get price comparisons across distributors
3. Share with CMU ECE senior design teams
4. Budget: $0 (free APIs, free hosting on Vercel/Netlify)

**First revenue target:** Affiliate referral fees from distributors when engineers buy through your links. Target: $1K-5K in year 1 from affiliate revenue.

---

## 4. Urban Metamorphosis Tracker (Team 1, #9) — BEST DATA PLAY

**Why it's #4:** WPRDC public data is genuinely excellent and freely accessible. The "Neighborhood Velocity Index" is a concrete, buildable product. Real estate professionals pay for neighborhood intelligence.

**Specific next steps for tomorrow morning:**
1. Download WPRDC property sales, building permits, and 311 request datasets
2. Build a simple Python script aggregating these into a "neighborhood change score" per census tract
3. Create a weekly email newsletter: "Pittsburgh Neighborhood Intelligence Report"
4. Budget: $0 (free data, free tools)

**First revenue target:** Newsletter sponsorship from local real estate agents. Target: $2K-10K in year 1.

---

## 5. Academic-to-Industry Signal Translator (Team 1, #14) — MOST INTELLECTUALLY INTERESTING

**Why it's #5:** All public data, no partnerships required, high intellectual interest. If the signal proves real, VCs would genuinely pay for it. Strong alignment with CMU's research identity.

**Specific next steps for tomorrow morning:**
1. Pull CMU's publication data from OpenAlex (free API)
2. Cross-reference with Crunchbase (free tier has limited data) or SEC EDGAR for startup formations by CMU authors
3. Build a simple dashboard: "CMU papers most likely to spawn startups"
4. Publish as a blog post
5. Budget: $0

**First revenue target:** Newsletter or report sold to VC firms. Target: $5K-20K in year 1 if the signal proves predictive.

---

# IDEAS TO KILL (and why)

| Idea | Team | Primary Kill Reason |
|------|------|-------------------|
| Bridge Health Oracle | T1-#1 | Cannot deploy IoT sensors on public bridges as a student. $100K+ capital required. |
| Drama Emotion Foundry | T1-#3 | $50K-200K capital needed for actors, MoCap lab, equipment. Hume AI ($50M+ funded) is a direct competitor. |
| Campus Sensor Grid | T1-#5 | Can't access institutional WiFi/energy data. Moderate moat. No clear buyer. |
| Design Collision Lab | T1-#8 | Research project, not a startup. No identifiable paying customer. |
| Music-as-Biomarker | T1-#11 | $20K-50K for EEG headbands. FDA/HIPAA barriers. Spotify ToS violations. |
| AV Curb Interaction | T1-#13 | $100K+ for LiDAR equipment. AV companies already have better data. |
| UPMC Clinical Study | T1-#15 | Cannot access hospital environment as an undergrad. HIPAA/IRB barriers insurmountable. |
| GridMind | T2-#2 | Pearl Street Technologies (CMU-founded) was acquired by Enverus in 2025. The opportunity has been taken. |
| CarbonTrace | T2-#4 | SEC climate disclosure rule killed by Trump admin. No US regulatory driver. 30+ competitors. |
| FactoryLens | T2-#9 | Hardware business requiring $100K+ capital and factory access. 5+ well-funded competitors ($100M-300M raised). |
| ClaimGraph | T2-#10 | 50-state insurance regulation. No industry access. Tractable ($1B+), CCC ($7B), Verisk ($40B) dominate. |
| TalentGraph | T2-#11 | Two-sided marketplace cold-start problem. LinkedIn ($900M users), Eightfold ($2.1B), Handshake ($3.5B) dominate. |
| BuildingOS | T2-#12 | BrainBox AI acquired by Trane ($60B). Physical access to building systems required. |

---

# IDEAS THAT NEED MAJOR REWORK (and what specifically needs to change)

## 1. Last Pre-AI Generation Study (T1-#2)
- **Problem:** Can't run as independent commercial venture due to IRB, IP, and equipment access requirements.
- **Rework:** Reframe as a faculty-partnered research project. Find a HCII professor as PI. Start with a 20-person pilot using only screen recording (no eye-tracking, no keystroke logging). Apply for SURG grant. Negotiate IP ownership upfront. Aim to publish a paper first, then explore data licensing.

## 2. Expert Brain Drain Capture (T1-#4)
- **Problem:** Manufacturing access, employer IP concerns, and domain expertise gaps.
- **Rework:** Drop UPMC/clinical entirely. Focus exclusively on RETIRED workers (no employer permission needed). Start with Rivers of Steel (small nonprofit, accessible). Frame as cultural preservation first, commercial second. Apply for NEH grants. Build knowledge graphs from existing oral history archives before trying to create new ones.

## 3. AgentLedger (T2-#1)
- **Problem:** 20+ competitors. Langfuse/ClickHouse ($15B) will dominate general observability.
- **Rework:** Abandon the platform ambition entirely. Build a SINGLE tool: an EU AI Act Article 10 compliance report generator for agent systems. Open-source it. Revenue from consulting, not SaaS. Target the August 2026 deadline.

## 4. SynthBench (T2-#6)
- **Problem:** Benchling ($6.1B), protocols.io, and 12+ competitors in lab software.
- **Rework:** Don't build another lab notebook. Build a protocol SEARCH ENGINE powered by outcome data. "What protocol gives the best yield for X expression system?" Start with iGEM teams exclusively. The protocol-outcome database is the moat, not the protocol editor.

## 5. ContractMind (T2-#13)
- **Problem:** 9+ funded AI contract review tools. Harvey AI ($5B), Ironclad ($3.2B).
- **Rework:** Don't build a contract lifecycle platform. Build a simple, free "Contract Risk Scorer" tool — paste a contract, get instant analysis. Target startup founders specifically (YC, TechStars companies). Monetize with premium features ($20-50/mo). The benchmarking database is the long game.

---

# META-OBSERVATIONS FOR THE STUDENT

## What both research teams got wrong:

1. **Partnership fantasy.** "Partner with UPMC," "Partner with Safety21," "Partner with Waymo" — these are not real strategies for a 20-year-old student. Large institutions don't partner with students. They partner with funded companies, faculty PIs, or other institutions. Every idea that requires an institutional partnership should be treated with extreme skepticism.

2. **Revenue hallucination.** Both teams projected Year 1 revenues of $300K-$1.2M. The reality: most student startups make $0-10K in year 1. The ones that succeed do so by having a free/cheap product with massive adoption, then monetizing later. The $18M Year 3 ARR projections are a 1-in-1,000 outcome.

3. **Moat overestimation.** Data moats sound compelling in theory. In practice, any large tech company (Google, Microsoft, OpenAI) can replicate most data collection efforts with 100x the resources. The only truly defensible moats are: (a) time-locked data that can't be collected later, (b) regulatory-mandated data access, or (c) network effects that compound.

4. **Physical-world data bias.** Both teams romanticized physical-world data (bridges, factories, buildings, cars). Physical-world data collection requires capital, partnerships, and physical access that a student doesn't have. Software-based data products are far more feasible for a solo founder.

5. **Market size confusion.** Citing the "smart campus WiFi analytics market ($2.14B)" or "emotion recognition market ($136.2B)" as if the student's product addresses the entire market. The addressable market for a student's product is typically 0.01-0.1% of the total market size cited.

## What the student should actually do:

1. **Start with the Debug-a-thon.** It's the most feasible idea, can be started this week, and has a clear path to value. If it works, great. If it doesn't, you've lost $150 and a few weekends.

2. **Build software, not hardware.** Every idea requiring physical infrastructure, sensors, or on-site deployment should be deprioritized. Focus on ideas that are pure software with public data.

3. **Publish first, sell second.** The best path to revenue for a CMU student is: build something interesting -> publish a paper or blog post -> get attention -> sell data/consulting/tools. Academic credibility IS the go-to-market strategy.

4. **Embrace being a student.** Your advantage isn't partnerships or capital — it's being at CMU with access to brilliant peers, free compute, free office hours with world-class professors, and no financial obligations. Use these advantages. Run events. Build communities. Do research that couldn't be done outside a university.

5. **Pick ONE idea and go deep.** The opportunity cost of working on a mediocre idea is NOT working on a great one. Choose the idea you're most excited about from the top 5, commit to it for 3 months, and then evaluate. Don't spread yourself across multiple ideas.

---

*This audit was deliberately harsh. Some of these ideas could become massive companies with the right team, funding, and timing. But the question is not "could this be a great company?" — the question is "can a single 20-year-old CMU student make this work with $5K and limited time?" That bar is much, much higher.*
