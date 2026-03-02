# Creative Data Collection Opportunities for a CMU Data-Moat Startup (2026)

## Team 1 Research Report — Creative Data Collection

**Date:** February 23, 2026
**Focus:** 15 genuinely novel data collection opportunities that leverage CMU's unique position, Pittsburgh's infrastructure, and emerging 2026 market gaps

---

## Executive Context

a16z's Big Ideas 2026 declares that the AI zeitgeist is shifting from compute constraints to **data constraints**, with critical industries as "wellsprings of latent, unstructured data." Industrial companies with existing physical infrastructure generate data at near-zero marginal cost. The synthetic data market hit $587M in 2026, and by year-end, synthetic data will account for 60% of AI training data — but real-world, high-fidelity data remains the bottleneck. The EU AI Act (August 2, 2026 deadline) now requires full data provenance, quality metrics, and bias documentation for high-risk AI systems — creating massive compliance demand for curated, well-documented datasets.

---

## Opportunity 1: Pittsburgh Bridge Health Oracle

### [Infrastructure Decay Fingerprinting via Sensor Fusion]

**Data Type:** Multi-modal structural health data from Pittsburgh's 446 bridges — vibration signatures, strain gauge readings, thermal imaging, acoustic emission, corrosion rates, traffic load patterns, and environmental exposure metrics, fused with historical maintenance records from WPRDC open datasets.

**Collection Method:**
1. Partner with CMU's Civil & Environmental Engineering department (which already does structural monitoring research) and Safety21 to deploy low-cost IoT sensor arrays on 10-20 pilot bridges
2. Use CMU Robotics Institute drone capabilities for periodic LiDAR/thermal flyovers
3. Scrape and merge WPRDC's existing Pittsburgh bridge datasets (already public) with PennDOT inspection records
4. Build a time-series database correlating sensor readings with known deterioration events
5. Expand to Allegheny County's broader bridge inventory (1,800+ bridges)

**Why It's Valuable:** The US has 46,000+ structurally deficient bridges. Departments of Transportation spend billions annually on inspections but lack predictive models. Engineering firms (WSP, AECOM, Jacobs) and insurance companies need bridge deterioration prediction data. State DOTs receiving federal infrastructure funding (2021 Infrastructure Act allocated $40B for bridges) need data-driven prioritization. Fraunhofer IIS just released cost-effective monitoring solutions in 2026 — the market is ready.

**Moat Strength:** STRONG — Pittsburgh has more bridges per capita than any US city. The combination of bridge density, harsh weather (freeze-thaw cycles), age diversity (some bridges from the 1800s), and CMU's engineering expertise creates an unreplicable collection environment. The dataset compounds over time as deterioration is a slow process.

**CMU Advantage:** Safety21's $20M federal grant for transportation safety research; Civil & Environmental Engineering structural health monitoring labs; Robotics Institute drone/sensor platforms; WPRDC open data partnership; Auton Lab for anomaly detection ML.

**Timeline:** 6 months to pilot sensor deployment, 12 months to first commercially valuable dataset, 24+ months to predictive models with validated accuracy.

**Legal/Ethical:** Bridges are public infrastructure — no privacy concerns. Sensor deployment may require city/county permits. Partner through Safety21 for institutional backing.

**Creative Factor:** Nobody has systematically fused real-time IoT sensor data with historical records across an entire city's bridge network to create a bridge-by-bridge deterioration fingerprint library. Pittsburgh is the only city where this is feasible at meaningful scale due to bridge density.

---

## Opportunity 2: The Last Pre-AI Generation Study

### [Longitudinal Cognitive Workflow Transition Dataset]

**Data Type:** Paired before/after workflow data capturing how the same students perform identical cognitive tasks with and without AI tools — including problem decomposition strategies, information retrieval paths, error patterns, time allocation, metacognitive self-assessments, and quality metrics across disciplines (CS, writing, design, engineering, business).

**Collection Method:**
1. Design a 12-month IRB-approved longitudinal study through CMU's HCII (Human-Computer Interaction Institute)
2. Recruit 200+ CMU students across 5+ departments as paid participants
3. Administer standardized cognitive tasks (debugging, essay writing, design critique, proof construction, data analysis) in both AI-free and AI-assisted conditions
4. Capture screen recordings, eye-tracking data, think-aloud protocols, keystroke dynamics, and tool-switching patterns
5. Administer periodic surveys on AI tool adoption, self-efficacy, and metacognitive awareness
6. Track the same cohort over 2-3 semesters as AI integration deepens

**Why It's Valuable:** AI usage among university students hit 92% in 2026, up from 66% in 2024. Education companies (Pearson, Coursera, Khan Academy, CMU's own Learnvia), EdTech VCs, and policymakers desperately need data on how AI changes learning — not just adoption rates, but the actual cognitive shifts. This data becomes exponentially more valuable over time because the "pre-AI baseline" disappears permanently. No one will be able to collect this data in 3 years.

**Moat Strength:** UNASSAILABLE — This is time-locked data. The 2024-2027 window is the last moment when students exist who learned foundational skills without AI. CMU's cross-disciplinary structure (engineering + arts + business + CS in one university) makes it the ideal capture site. Once this generation graduates, the dataset cannot be replicated.

**CMU Advantage:** HCII's world-class HCI research infrastructure; CoALA Lab studying how AI augments human thinking; Learnvia (CMU's new AI learning platform launched January 2026 with Gates Foundation); cross-department student population; existing eye-tracking and screen recording labs; IRB infrastructure for human subjects research.

**Timeline:** 3 months to design and gain IRB approval, 6 months to first wave of data, 18 months for longitudinal paired comparisons.

**Legal/Ethical:** Requires IRB approval and informed consent. All data must be anonymized. Partner with HCII and CoALA Lab for institutional legitimacy. Compensate participants fairly.

**Creative Factor:** This isn't a survey about AI use — it's a precise cognitive fingerprint of the human mind in transition. The before/after pairing within the same individuals makes it uniquely powerful. Think of it as the "Rosetta Stone" for understanding what AI does to human cognition.

---

## Opportunity 3: Drama-to-Data Emotion Foundry

### [Professional-Grade Multi-Modal Emotion Training Data from CMU Drama]

**Data Type:** High-fidelity, multi-modal emotional expression data — 4K facial video, spatial audio, motion capture, physiological signals (heart rate, galvanic skin response), and expert-annotated emotion labels — produced by trained actors performing calibrated emotional scenarios across cultures, ages, and contexts.

**Collection Method:**
1. Partner with CMU School of Drama (one of the top 5 drama programs globally) to recruit MFA acting students
2. Use CMU's motion capture lab (140+ subjects already captured, 12 Vicon cameras at 120Hz) and the Entertainment Technology Center's capture facilities
3. Design 50+ emotional scenarios ranging from subtle (professional disappointment, polite disagreement) to extreme (grief, euphoria) with cultural variations
4. Capture simultaneous multi-modal data: face (4K), body (mocap), voice (spatial audio), and physiology (wearable biosensors)
5. Have drama faculty and psychology researchers co-annotate with granular emotion labels (not just "happy/sad" — use Plutchik's wheel + valence-arousal-dominance model)
6. Generate both "performed" and "naturalistic" variations of each emotion

**Why It's Valuable:** The global emotion recognition market is valued at $136.2B (projected by 2031). Current emotion datasets are garbage — lab-controlled images of people making exaggerated faces. The market needs nuanced, naturalistic, multi-modal data. Buyers include automotive (driver monitoring), healthcare (mental health screening), entertainment (virtual characters), customer service (sentiment detection), and security. Vision Transformers and Graph Neural Networks (GNN-FER) are advancing rapidly but are starved for quality training data.

**Moat Strength:** STRONG — No other university has a world-class drama conservatory, motion capture lab, computer science school, and psychology department all on the same campus. Trained actors produce dramatically better emotion data than crowdsourced performers. The multi-modal fusion (face + body + voice + physiology simultaneously) is nearly impossible to replicate at scale.

**CMU Advantage:** School of Drama (top 5 nationally); Entertainment Technology Center (joint CS + Fine Arts venture); Graphics Lab motion capture database; HCII emotion/affect research; Psychology department; Frank-Ratchye STUDIO for Creative Inquiry.

**Timeline:** 3 months to design protocol and recruit actors, 6 months to first dataset release, ongoing expansion.

**Legal/Ethical:** Actors are paid professionals performing — strong consent framework. Need model releases for commercial licensing. Ensure cultural diversity in scenarios and performers. IRB review for physiological data collection.

**Creative Factor:** Turning CMU's drama program — usually seen as unrelated to tech — into a data production engine. Professional actors are to emotion data what professional athletes are to sports analytics: orders of magnitude better than amateurs.

---

## Opportunity 4: Retiring Expert Brain Drain Capture Network

### [Structured Tacit Knowledge Extraction from Pittsburgh's Industrial Workforce]

**Data Type:** Structured decision-tree data, troubleshooting heuristics, failure-mode recognition patterns, and contextual reasoning captured from retiring manufacturing experts, steelworkers, and skilled tradespeople — encoded as expert system knowledge graphs with video demonstrations.

**Collection Method:**
1. Partner with Rivers of Steel (Pittsburgh heritage organization already running oral history projects with steelworkers) and the Manufacturing Institute
2. Develop a structured interview protocol that goes beyond oral history — use scenario-based elicitation: "The furnace temperature is reading X, the slag looks Y, what do you do?"
3. Deploy during the last 6 months of each expert's career (when companies are most motivated to cooperate)
4. Use multimodal capture: video of the expert explaining + annotated diagrams + decision trees extracted by AI from transcripts
5. Build knowledge graphs linking symptoms -> diagnoses -> actions -> outcomes
6. Start with Pittsburgh's remaining steel/manufacturing base, expand to UPMC's retiring senior clinicians

**Why It's Valuable:** Fortune 500 companies lose $31.5B annually from knowledge attrition (Deloitte). 27% of manufacturing workers are over 55 and retiring post-pandemic. The Manufacturing Institute calls this a "knowledge crisis." Companies like Siemens, GE, and US Steel need structured expert knowledge for AI training. This data is literally disappearing — every retiring expert represents an irreplaceable loss.

**Moat Strength:** UNASSAILABLE — This knowledge exists only in human brains and vanishes upon retirement. Pittsburgh's industrial heritage means concentration of deep manufacturing expertise found nowhere else. Rivers of Steel's existing relationships with steelworker communities provide access no outsider could replicate. The dataset grows more valuable as the experts die/retire.

**CMU Advantage:** Robotics Institute (industrial automation context); Tepper School of Business (organizational knowledge management research); Rivers of Steel partnership; Pittsburgh's manufacturing heritage; UPMC partnership for clinical knowledge capture.

**Timeline:** 2 months to establish partnerships with Rivers of Steel and local manufacturers, 6 months to first structured knowledge bases, ongoing as pipeline matures.

**Legal/Ethical:** Requires consent from both the expert and their employer. No proprietary process data should be captured without employer approval. Partner with legal counsel for IP considerations. Oral history projects have established ethical frameworks (Penn State's USW oral history project is a precedent).

**Creative Factor:** Transforms a cultural preservation activity (oral history) into a structured data product. The shift from narrative to decision-tree format is what makes this commercially valuable rather than merely archival.

---

## Opportunity 5: Campus as a Living Sensor Grid

### [Hyperlocal Behavioral-Environmental Fusion Dataset]

**Data Type:** Fused dataset linking campus WiFi movement patterns, building energy consumption, air quality readings (indoor + outdoor), noise levels, weather microclimate data, and anonymized aggregate behavioral patterns (library usage, dining patterns, transit use) — all at building-level or room-level granularity.

**Collection Method:**
1. Partner with CMU Facilities Management to access anonymized, aggregated WiFi connection data (device counts per access point, not individual tracking)
2. Deploy CMU CREATE Lab's environmental sensors (air quality, noise, temperature) in 20+ campus buildings
3. Pull building energy data from CMU's existing smart building systems
4. Integrate with CMU shuttle/transit data and ParkPGH parking data
5. Layer in WPRDC open data: air quality forecasts, weather, 311 service requests
6. Build temporal models: how does foot traffic correlate with energy use, air quality, noise, and weather?

**Why It's Valuable:** Smart campus WiFi analytics is a $2.14B market growing at 18.7% CAGR. Real estate developers, smart city planners, and facility management companies (JLL, CBRE, Cushman & Wakefield) pay premium for behavioral-environmental fusion data. Building energy data is becoming a core real estate investment signal — 85% of real estate investors are increasing PropTech spending by 2026. This data demonstrates how buildings actually function under real occupancy, which is far more valuable than design-phase models.

**Moat Strength:** MODERATE — Other campuses could replicate, but CMU's specific combination of CREATE Lab sensor infrastructure, existing smart building systems, and WPRDC integration creates a 12-18 month head start. The real moat is the longitudinal dataset that accumulates.

**CMU Advantage:** CREATE Lab environmental sensor expertise (Speck sensors, ESDR data repository, Smell PGH app); existing smart building infrastructure; WPRDC data partnership; HCII for behavioral analytics; proximity to Pittsburgh's open data ecosystem.

**Timeline:** 3 months to deploy additional sensors and establish data pipelines, 6 months to first meaningful temporal dataset, 12+ months for seasonal patterns.

**Legal/Ethical:** Critical to use only aggregate, anonymized WiFi data — never individual device tracking. Follow FERPA guidelines for student data. CMU IRB review for any behavioral components. Transparent opt-out mechanisms.

**Creative Factor:** Most campus data projects look at one dimension. Fusing behavioral, environmental, and energy data at building-level granularity creates a "digital twin" of how a knowledge-worker campus actually functions — applicable to every corporate campus, hospital complex, and government facility.

---

## Opportunity 6: The Debug-a-thon Data Engine

### [Event-Generated Software Debugging Process Datasets]

**Data Type:** Complete debugging process recordings — screen captures, IDE interactions, search queries, Stack Overflow/documentation visits, hypothesis formation (think-aloud), code changes, test runs, blind alleys, and resolution paths — captured during structured debugging competitions with bugs of known difficulty.

**Collection Method:**
1. Organize monthly "Debug-a-thon" events at CMU (partner with SCS, ECE, and campus coding clubs)
2. Pre-plant bugs of calibrated difficulty across multiple languages/frameworks in realistic codebases
3. Equip participants with screen recording + IDE telemetry + think-aloud audio capture
4. Record the complete debugging journey: initial observation -> hypothesis -> investigation -> (failure) -> new hypothesis -> resolution
5. Post-event, have experts annotate debugging strategy quality and identify where each debugger went wrong or succeeded
6. Scale to other universities via partnership (make it a competitive league)

**Why It's Valuable:** Current debugging datasets capture only the fix (commit diffs), not the process. Software companies (GitHub, JetBrains, Sourcegraph, Cursor) building AI coding assistants need process data to train tools that actually help debug, not just autocomplete. The "thinking process" data is what's missing from all current code datasets. Developer tools is a $50B+ market where debugging is the #1 time sink.

**Moat Strength:** STRONG — The event format creates a controlled data collection environment that's impossible to replicate from passive observation. The calibrated bug difficulty + expert annotation creates ground truth that no amount of GitHub mining can match. A competitive league structure creates network effects — more participants = better data = more participants.

**CMU Advantage:** CMU SCS is a top-3 CS program; massive pool of skilled CS students; existing hackathon culture; SCS faculty who study software engineering and debugging; potential partnership with JetBrains (which has CMU relationships).

**Timeline:** 1 month to design first event, 3 months to run 3 events with 50+ participants each, 6 months to publishable dataset, ongoing monthly events.

**Legal/Ethical:** Participants consent to recording as condition of entry. No proprietary code — use open-source codebases with planted bugs. Prize incentives align participant interests.

**Creative Factor:** Flipping the hackathon model — instead of building new things, you're deconstructing broken things. The data captured (the debugging journey) is the product, not the solution.

---

## Opportunity 7: AI Compliance Evidence Factory

### [EU AI Act-Ready Data Provenance and Documentation Templates]

**Data Type:** Structured compliance documentation packages — data provenance chains, bias audit results, statistical property reports, quality metrics, and conformity assessment templates — generated by actually running AI systems through the EU AI Act's Article 10 requirements and documenting every step.

**Collection Method:**
1. Build a small team of CMU ML students + Heinz College policy students to systematically audit 50+ popular open-source AI models against EU AI Act Article 10 data requirements
2. Document: Where did the training data come from? What are its statistical properties? What bias exists? How was it labeled? What geographic/demographic gaps exist?
3. Create standardized templates and tooling for each documentation requirement
4. Generate "compliance evidence packages" that show exactly what documentation looks like for each model type
5. Open-source the methodology, sell the pre-built compliance packages and tooling

**Why It's Valuable:** The EU AI Act's August 2, 2026 deadline requires high-risk AI systems to have full data governance documentation. Few organizations maintain the data provenance, quality metrics, and bias testing documentation the Act requires. Compliance consulting is a multi-billion dollar market. Organizations can reduce audit cycles by 70% with pre-built evidence packages.

**Moat Strength:** MODERATE — The methodology is replicable, but first-mover advantage in building the reference library of compliance packages creates a de facto standard. The dataset of "what compliance looks like" for 50+ model types becomes the benchmark.

**CMU Advantage:** Heinz College (public policy + technology policy); CyLab Security and Privacy Institute (presenting at NDSS 2026); ML department (one of the best in the world); cross-disciplinary teams uniquely positioned to bridge technical and regulatory requirements.

**Timeline:** 2 months to build methodology, 4 months to audit first 20 models, 6 months to commercial tooling.

**Legal/Ethical:** Auditing open-source models raises no legal issues. Compliance templates must be reviewed by actual legal counsel (partner with Heinz College legal scholars). Clear disclaimers that templates are starting points, not legal advice.

**Creative Factor:** Instead of waiting for the compliance industry to emerge, you're generating the reference dataset of "what good compliance looks like" — becoming the training data for the compliance industry itself.

---

## Opportunity 8: Cross-Discipline Design Collision Lab

### [Human Collaboration Pattern Data from Structured Interdisciplinary Sprints]

**Data Type:** Multi-stream collaboration data — communication patterns, role evolution, conflict resolution strategies, idea provenance tracking, decision-making protocols, and outcome quality metrics — captured during structured sprints pairing students from radically different CMU disciplines (Robotics + Drama, Architecture + ML, Music Tech + Biology).

**Collection Method:**
1. Design 48-hour "Collision Sprints" that pair 4-6 students from 2-3 wildly different departments around a real problem
2. Equip teams with communication logging (Slack/Discord capture with consent), periodic video check-ins, structured reflection surveys
3. Track idea provenance: which discipline contributed what insight, when did cross-pollination occur, what jargon barriers existed
4. Measure outcomes against disciplinary baselines: did the cross-disciplinary team produce more novel solutions?
5. Run monthly with different discipline pairings, building a matrix of "collaboration compatibility" data

**Why It's Valuable:** The human-AI collaboration market is $37.12B in 2025, growing to $1T+ by 2035 at 39.2% CAGR. But before we can build effective human-AI teams, we need to understand human-human collaboration across expertise boundaries. Corporate innovation teams at McKinsey, IDEO, BCG, and Google X pay heavily for collaboration methodology. This data reveals the mechanics of cross-disciplinary innovation — something no one has systematically studied at this granularity.

**Moat Strength:** MODERATE — CMU's unique breadth (CS + Robotics + Drama + Architecture + Design + Music Tech + Business all on one campus) is rare. The specific interdisciplinary combinations and controlled sprint format create a unique dataset. However, other schools could eventually replicate.

**CMU Advantage:** Entertainment Technology Center (already a joint CS + Fine Arts venture, proving this model works); School of Design; Architecture department; unique departmental breadth; IDeATe network (Integrative Design, Arts, and Technology); Frank-Ratchye STUDIO for Creative Inquiry.

**Timeline:** 1 month to design sprint format, 2 months to run first 3 sprints, 6 months for pattern analysis.

**Legal/Ethical:** IRB approval required. Informed consent for communication logging. All data anonymized before analysis. Participants benefit from the experience (portfolio piece + interdisciplinary skills).

**Creative Factor:** CMU is one of the only places where you can pair a roboticist with a dramaturg and a computational biologist in the same building. This data captures the "innovation recipe" that companies spend millions trying to understand.

---

## Opportunity 9: Pittsburgh Urban Metamorphosis Tracker

### [High-Frequency Neighborhood Transformation Data]

**Data Type:** Multi-source neighborhood change indicators at block-level granularity — property transaction velocities, business opening/closing rates, demographic shifts, rent changes, new construction permits, street-level visual change (Google Street View + custom imagery), Yelp/Google review sentiment shifts, transit usage changes, and community sentiment via local news NLP.

**Collection Method:**
1. Aggregate WPRDC open data: property sales, building permits, 311 requests, code violations, business licenses
2. Build automated scrapers for Zillow/Redfin listings, Yelp business openings/closings, and local news
3. Deploy periodic street-level photo surveys (smartphones or CMU Robotics drones) in 10 target neighborhoods
4. Train computer vision models to detect visual indicators of change (new construction, renovations, storefront changes, public art)
5. Build a composite "Neighborhood Velocity Index" updated weekly
6. Validate against known gentrification research (Pittsburgh Neighborhood Project, PHRESH study)

**Why It's Valuable:** Pittsburgh ranks 8th nationally for gentrification, with 20% of census tracts gentrified 2000-2013. Real estate investors, community development organizations, municipal planners, and impact investors need early-warning neighborhood change signals. Current data (Census, ACS) is 2-3 years delayed. Weekly-updated neighborhood intelligence is worth enormous premium. PropTech funding hit $16.7B in 2025.

**Moat Strength:** STRONG — Pittsburgh's combination of rapid neighborhood change, excellent open data infrastructure (WPRDC), ongoing academic studies (PHRESH, Pittsburgh Neighborhood Project), and CMU presence creates unique ground truth. The longitudinal accumulation creates compounding value. Methodology can be franchised to other cities but Pittsburgh data is the reference standard.

**CMU Advantage:** WPRDC partnership; CMU's Heinz College urban planning programs; Center for Urban and Social Research at Pitt (close partner); CREATE Lab community data tools; Robotics Institute for computer vision on street imagery.

**Timeline:** 2 months to build data pipelines, 4 months to first Neighborhood Velocity Index, 12 months for validated predictive models.

**Legal/Ethical:** Uses only public data and public-space imagery. No individual tracking. Community organizations should be partners, not just data subjects. Share findings with community groups to avoid extractive dynamic.

**Creative Factor:** Current gentrification detection relies on lagging Census data. This creates a real-time, block-by-block dashboard of urban transformation — a Bloomberg Terminal for neighborhood change.

---

## Opportunity 10: Agent Negotiation Corpus

### [Multi-Agent AI Interaction Protocol Data]

**Data Type:** Complete interaction logs from AI agents negotiating, collaborating, and conflicting with each other — including message content, protocol adherence, failure modes, recovery strategies, negotiation outcomes, latency patterns, and trust/verification exchanges — across multiple agent frameworks (LangChain, CrewAI, AutoGen, Google A2A protocol).

**Collection Method:**
1. Build a "Multi-Agent Arena" testbed at CMU where different AI agent systems are given cooperative and competitive tasks
2. Log every inter-agent message with full metadata (protocol used, latency, retries, failures)
3. Design scenarios: supply chain coordination, research collaboration, resource allocation, adversarial negotiation
4. Test across multiple frameworks: A2A, MCP, ACP, and custom protocols
5. Analyze failure modes: when do agent negotiations break down? What causes cascading failures?
6. Include human-in-the-loop scenarios to capture human-agent-agent dynamics

**Why It's Valuable:** Multi-agent AI is the consensus 2026 trend. Enterprise supply chains, autonomous vehicles, and complex workflows are deploying multi-agent systems. But nobody has systematic data on how agents actually interact in the wild. Agent communication now includes "Agent Certificates" and encrypted handshakes — security testing data is critical. Companies building agent orchestration (Microsoft, Google, Anthropic, LangChain) need interaction failure data to improve protocols.

**Moat Strength:** MODERATE-STRONG — First-mover advantage in creating a systematic multi-agent interaction corpus. The testbed itself becomes a moat as more agent developers use it for benchmarking. The failure-mode taxonomy becomes an industry reference.

**CMU Advantage:** ML department; Software Engineering Institute (SEI) for system reliability research; CyLab for security testing of agent protocols; existing agent research groups; strong relationships with Microsoft Research, Google, and Anthropic.

**Timeline:** 2 months to build testbed, 4 months to first interaction corpus, ongoing expansion as new agent frameworks emerge.

**Legal/Ethical:** No human subjects (agent-only interactions). Open-source agent frameworks can be tested freely. Need to be careful about proprietary API terms of service for commercial agent platforms.

**Creative Factor:** Everyone is building agents; nobody is systematically studying how they talk to each other. This is the "packet capture" equivalent for the agent era — fundamental infrastructure data that everyone will need.

---

## Opportunity 11: Music-as-Biomarker Dataset

### [Music Interaction Data Correlated with Cognitive and Emotional States]

**Data Type:** Temporal data linking music listening patterns (genre, tempo, key, lyric sentiment, listening duration, skip behavior), music creation/performance patterns, and concurrent physiological + cognitive state measurements (EEG, heart rate variability, galvanic skin response, reaction time, working memory performance).

**Collection Method:**
1. Partner with CMU's Music Technology program (joint Music + CS + ECE venture) and Psychology department
2. Recruit 100+ participants who wear lightweight EEG headbands and smartwatches during daily music listening over 8 weeks
3. Capture what they listen to (Spotify API integration), how they interact with it (skips, repeats, volume changes), and concurrent physiological data
4. Include subset of music students performing/composing with real-time physiological capture
5. Administer daily micro-surveys on mood, stress, sleep quality, and cognitive self-assessment
6. Build temporal models: can music listening patterns predict next-day mood or cognitive performance?

**Why It's Valuable:** Digital therapeutics is a $5.5B+ market. Spotify has 600M+ users but limited biomarker data. Music therapy is evidence-based but lacks large-scale quantitative data linking specific music features to physiological outcomes. Mental health startups, music streaming services, wearable companies (Apple, Garmin), and pharmaceutical companies developing digital therapeutics would pay for this data.

**Moat Strength:** STRONG — CMU's Music Technology program is one of the few in the world that bridges music + CS + engineering. The longitudinal, multi-modal nature of this dataset (8 weeks of paired music + physiology data) creates a dataset that's extremely expensive and slow to replicate.

**CMU Advantage:** Music and Technology program (joint Music + CS + ECE); Psychology department with cognitive measurement expertise; existing EEG/physiological measurement labs; Computer Music Research group in CS; interdisciplinary culture.

**Timeline:** 3 months to design study and gain IRB approval, 5 months for 8-week data collection, 9 months to analysis and first dataset release.

**Legal/Ethical:** IRB approval required. Spotify API use must comply with terms of service. Physiological data is sensitive — strong anonymization required. HIPAA may apply if health claims are made.

**Creative Factor:** Music is universal but its biomarker potential is almost entirely untapped at scale. This dataset sits at the intersection of entertainment, health, and neuroscience — a triple-play that no single discipline has tackled with multi-modal data.

---

## Opportunity 12: Municipal Ghost Records Digitization Pipeline

### [AI-Powered Digitization of Pittsburgh's Analog Government Records]

**Data Type:** Structured, searchable digital records extracted from Pittsburgh's analog municipal archives — including handwritten building inspection records, paper zoning variance applications, historical property tax records, pre-digital police blotter entries, paper-based health department records, and historical infrastructure plans.

**Collection Method:**
1. Partner with the City of Pittsburgh, Allegheny County, and WPRDC to identify the highest-value undigitized record categories
2. Recruit CMU CS students to build OCR + handwriting recognition pipelines (leveraging CMU's strong ML capabilities)
3. Use LLMs for entity extraction, normalization, and linking across record types
4. Start with building permits and property records (highest commercial value)
5. Build a public-access portal (extending WPRDC) and a premium API for structured queries
6. Apply for SLFRF (Coronavirus State and Local Recovery Funds) — municipalities have until December 31, 2026 to spend these funds, and digitization is an eligible use

**Why It's Valuable:** McKinsey estimates digitization could unlock $3.5T in government/public sector economic value. The National Archives plans to digitize 500M analog records by 2026. Municipalities have ARPA/SLFRF funding that must be spent by December 2026 — they need turnkey digitization solutions now. Real estate companies, title insurance firms, historians, and urban planners would pay for structured historical property/building data.

**Moat Strength:** MODERATE — The digitization technology is not unique, but the structured Pittsburgh dataset itself becomes a moat. First to digitize these records captures the market. The methodology/pipeline can be franchised to other cities.

**CMU Advantage:** Top ML capabilities for OCR/handwriting recognition; WPRDC partnership for data distribution; Heinz College for government partnerships; existing relationship with City of Pittsburgh.

**Timeline:** 2 months to identify and access record sets, 4 months to build extraction pipeline, 8 months to first meaningful record set digitized.

**Legal/Ethical:** Government records are generally public. Need formal data access agreements with city/county. Some records may contain personal information requiring redaction (pre-digital records may have SSNs, etc.).

**Creative Factor:** Combining the urgency of expiring federal funds (SLFRF deadline: Dec 2026) with CMU's ML capabilities to rescue analog data that's literally rotting in municipal basements. The time pressure creates a natural sales cycle.

---

## Opportunity 13: AV Curb Interaction Dataset

### [Autonomous Vehicle x Urban Infrastructure Edge-Case Data]

**Data Type:** Detailed interaction data between autonomous vehicles and urban infrastructure edge cases — double-parked cars, construction zones, bus stops, bike lane conflicts, pedestrian jaywalking patterns, pothole avoidance maneuvers, bridge deck transitions, and Pittsburgh-specific challenges (steep hills, narrow streets, unusual intersections like the Birmingham Bridge approach).

**Collection Method:**
1. Partner with Safety21 and Waymo (which just announced Pittsburgh expansion) to define critical urban interaction scenarios
2. Deploy dashcam + LiDAR equipped vehicles (or partner with Uber AV Labs, which just launched to collect driving data) on Pittsburgh's most challenging roads
3. Focus on edge cases: the specific scenarios where AV systems struggle and need more training data
4. Catalog Pittsburgh's unique driving challenges (446 bridges, 712 sets of city steps, >30% grade hills, weather extremes)
5. Build an annotated taxonomy of urban interaction types with frequency and difficulty ratings
6. Offer to AV companies as a "Pittsburgh Difficulty Benchmark" — if your AV can handle Pittsburgh, it can handle anywhere

**Why It's Valuable:** Waymo is expanding to triple its markets by end of 2026. Uber AV Labs is specifically collecting driving data for partners. The autonomous vehicle industry needs diverse, challenging scenario data. Pittsburgh's terrain, weather, and infrastructure create a "maximum difficulty" driving environment. USDOT's new National Automated Vehicle Safety Data Repository requires crash data within 30 days — companies need pre-incident scenario data for safety validation.

**Moat Strength:** STRONG — Pittsburgh's unique driving environment (hills, bridges, weather, narrow streets, complex intersections) cannot be replicated. No other city offers this specific combination of AV-challenging features. Safety21's $20M federal grant provides institutional backing.

**CMU Advantage:** Safety21's federal grant and AV industry relationships; Robotics Institute (birthplace of autonomous driving — Navlab); DRIVE Lab for driverless vehicle research; PennSTART testing facility coming online in 2026; Waymo's Pittsburgh expansion creates ready buyers.

**Timeline:** 3 months to establish partnerships and begin data collection, 6 months to first annotated dataset, ongoing expansion.

**Legal/Ethical:** Public road recording is legal but requires clear data policies. Must anonymize all pedestrian/driver faces and license plates. Partner through Safety21 for regulatory compliance.

**Creative Factor:** Positioning Pittsburgh as the "boot camp" for autonomous vehicles — the hardest city in America to drive autonomously. The data moat is literally geographic.

---

## Opportunity 14: Academic-to-Industry Signal Translator

### [Research Paper Citation Networks Mapped to Commercial Outcomes]

**Data Type:** A structured mapping connecting academic research trajectories (citation bursts, author collaborations, funding sources, methodology shifts) to downstream commercial outcomes (startup formations, patent filings, acquisition targets, product launches, industry adoption curves) — creating a predictive model for "which research becomes commercially valuable."

**Collection Method:**
1. Build automated pipelines to connect: OpenAlex/Semantic Scholar citation data + USPTO patent filings + Crunchbase startup data + SEC filings + LinkedIn career moves (public profiles)
2. Create temporal linkage: trace the path from seminal paper -> citing papers -> patent applications -> startup incorporation -> funding rounds -> product launch -> enterprise adoption
3. Train models to identify "citation velocity" patterns that predict commercial translation
4. Focus initial scope on CMU's research output (massive dataset already) and expand to other top CS/engineering programs
5. Validate predictions against known historical patterns (e.g., transformer architecture paper -> GPT -> OpenAI's $100B+ valuation)

**Why It's Valuable:** VCs need better deal sourcing — identifying commercially promising research before competitors. Corporate R&D teams need technology scouting. University tech transfer offices need prioritization signals. Deep tech investors (Lux Capital, DCVC, In-Q-Tel) would pay significant premium for early signals of commercially viable research. The Microsoft Academic Graph alone has 120M+ publications — the raw data exists, but the academic-to-commercial linkage doesn't.

**Moat Strength:** MODERATE-STRONG — The linkage database compounds over time and becomes more predictive with more data points. First-mover advantage in building the "academic research -> commercial outcome" mapping creates a reference dataset. CMU's research output provides a rich starting point.

**CMU Advantage:** Massive research output across CS, ML, Robotics, Biology; SwansonCenter for tech transfer; proximity to research data; Tepper School for business/VC connections; alumni network in startups and VC.

**Timeline:** 3 months to build initial data pipelines, 6 months to first predictive models covering CMU output, 12 months to expand to top-20 research universities.

**Legal/Ethical:** Uses only public data (published papers, public patents, public SEC filings, Crunchbase). No privacy concerns. Must respect API rate limits and terms of service for data sources.

**Creative Factor:** Academic citation analysis and startup scouting exist in separate worlds. Bridging them creates a "research futures market" signal — the Bloomberg Terminal of deep tech investing.

---

## Opportunity 15: UPMC Clinical AI Workflow Observational Study

### [Clinician Decision-Making Data in AI-Augmented vs. Traditional Clinical Settings]

**Data Type:** Anonymized observational data on clinician decision-making workflows — time to diagnosis, information retrieval patterns, consultation patterns, AI tool usage/override rates, diagnostic confidence levels, and outcome data — comparing AI-augmented and traditional clinical workflows within UPMC's system.

**Collection Method:**
1. Leverage the Pittsburgh Health Data Alliance (CMU + Pitt + UPMC) — $10-20M/year for data-driven health research
2. Work with UPMC clinicians to design an IRB-approved observational study comparing decision-making in AI-augmented vs. traditional workflows
3. Capture: time-stamped clinical workflow logs (anonymized), AI recommendation acceptance/rejection rates, clinician confidence surveys, and downstream outcome data
4. Focus on 3-5 clinical domains where UPMC is deploying AI tools (radiology, pathology, clinical decision support)
5. Build temporal models: how does clinician behavior change over months of AI tool exposure?

**Why It's Valuable:** AI in healthcare is the highest-value vertical — a16z notes healthcare AI companies are quickly surpassing $100M ARR. But adoption requires evidence that AI actually improves decisions. Health systems, FDA regulators, and medical device companies need human-factors data showing how clinicians interact with AI recommendations. The global human-AI collaboration market is $37B in 2025. This data directly addresses the #1 barrier to healthcare AI adoption: clinician trust.

**Moat Strength:** STRONG — UPMC is one of the largest health systems in the US (~40 hospitals). The Pittsburgh Health Data Alliance is a unique tri-institutional structure (CMU + Pitt + UPMC) with dedicated funding. Few startups have access to health system workflow data at this scale with academic research support.

**CMU Advantage:** Pittsburgh Health Data Alliance with $10-20M/year funding; Center for Machine Learning and Health (CMLH); CMU-Pitt MD-PhD program; shared neuroscience and MRI research facilities; existing clinical collaboration framework with UPMC, AHN, and Mayo Clinic.

**Timeline:** 4 months for IRB approval and study design, 8 months for data collection, 14 months for first publishable dataset.

**Legal/Ethical:** Stringent IRB approval required. HIPAA compliance mandatory — all patient data fully de-identified. Study must go through UPMC's research governance. Published findings should benefit the clinical community. Consider patient advocate involvement in study design.

**Creative Factor:** Most healthcare AI research focuses on the algorithm. This focuses on the human using the algorithm — capturing the "last mile" of AI adoption that determines whether $190B in AI healthcare investment actually improves patient care.

---

## Summary Comparison Matrix

| # | Opportunity | Data Type | Moat | Timeline | CMU Advantage |
|---|-----------|-----------|------|----------|---------------|
| 1 | Bridge Health Oracle | Structural sensor + historical | STRONG | 12 mo | Safety21, 446 bridges |
| 2 | Last Pre-AI Generation | Cognitive workflow transitions | UNASSAILABLE | 6-18 mo | HCII, CoALA, time-locked |
| 3 | Drama Emotion Foundry | Multi-modal emotion | STRONG | 6 mo | Drama + MoCap + CS |
| 4 | Expert Brain Drain Capture | Tacit knowledge graphs | UNASSAILABLE | 6 mo | Rivers of Steel, manufacturing |
| 5 | Campus Sensor Grid | Behavioral-environmental fusion | MODERATE | 6-12 mo | CREATE Lab, smart buildings |
| 6 | Debug-a-thon Engine | Debugging process data | STRONG | 3 mo | SCS top-3, hackathon culture |
| 7 | AI Compliance Factory | Provenance + audit packages | MODERATE | 4-6 mo | Heinz + CyLab + ML |
| 8 | Design Collision Lab | Collaboration pattern data | MODERATE | 2-6 mo | ETC, cross-department breadth |
| 9 | Urban Metamorphosis Tracker | Neighborhood change signals | STRONG | 4-12 mo | WPRDC, Heinz, CREATE Lab |
| 10 | Agent Negotiation Corpus | Multi-agent interaction logs | MOD-STRONG | 4 mo | SEI, CyLab, ML dept |
| 11 | Music-as-Biomarker | Music + physiology fusion | STRONG | 9 mo | Music Tech program |
| 12 | Ghost Records Digitization | Structured municipal archives | MODERATE | 8 mo | ML, WPRDC, SLFRF funding |
| 13 | AV Curb Interaction Data | Urban AV edge-case scenarios | STRONG | 6 mo | Safety21, DRIVE Lab, Waymo |
| 14 | Academic-to-Industry Signal | Citation -> commercial mapping | MOD-STRONG | 6-12 mo | Research output, Tepper |
| 15 | UPMC Clinical AI Workflow | Clinician decision-making | STRONG | 14 mo | PHDA, CMLH, UPMC access |

---

## Top-Tier Recommendations (If Forced to Choose 5)

1. **#2 Last Pre-AI Generation Study** — Time-locked, UNASSAILABLE moat, addresses the hottest topic in education
2. **#4 Retiring Expert Brain Drain Capture** — UNASSAILABLE moat, $31.5B annual problem, Pittsburgh-specific advantage
3. **#3 Drama Emotion Foundry** — $136.2B market, CMU has the only drama-school-meets-CS-meets-mocap setup
4. **#13 AV Curb Interaction Data** — Perfectly timed with Waymo expansion, Safety21 funding, and PennSTART opening
5. **#6 Debug-a-thon Engine** — Fastest to market (3 months), addresses a core gap in AI coding assistant training

---

## Key Themes Across All Opportunities

1. **Time-locked data** (#2, #4) creates the strongest moats — data that can only be collected NOW
2. **Physical-world data** (#1, #3, #5, #13) is what a16z calls the frontier — AI labs can't generate it from their offices
3. **Cross-discipline fusion** (#3, #8, #11) leverages CMU's unique breadth in ways no single-department university can match
4. **Pittsburgh-specific geography** (#1, #9, #12, #13) creates data that is literally place-locked
5. **Regulatory tailwinds** (#7, #12, #15) create urgent buyer demand with hard deadlines (EU AI Act Aug 2026, SLFRF Dec 2026)
