# a16z 2026 Data Gaps: What a Scrappy 20-Year-Old Founder Could Fill

**Research Date:** February 20, 2026
**Core Question:** "What data does the market desperately need that a scrappy young person could start collecting today?"

---

## Methodology & Framing

This analysis maps specific, unfilled data gaps across a16z's seven 2026 priority areas to realistic collection methods available to a 20-year-old with no institutional access, no medical credentials, and no government contracts. Each opportunity is evaluated on:

1. **Specificity of the gap** -- what exact data is missing
2. **Barrier analysis** -- why nobody has collected it yet
3. **Collection method** -- Chrome extension, scraper, community tool, free API, etc.
4. **Buyer profile** -- who pays and approximate willingness-to-pay
5. **a16z alignment** -- which portfolio company or thesis it maps to
6. **Moat strength** -- how defensible the data becomes over time

**Inspiration models:** Shovels.ai (building permit data, $5M seed 2025), FlightAware (public ADS-B data, acquired by Raytheon), Artificial Analysis (AI model benchmarking, bootstrapped), PricePerToken (LLM cost comparison, bootstrapped).

---

## CATEGORY 1: Infrastructure, Data & AI Systems

### a16z 2026 Thesis
"We're shifting from human-speed traffic to agent-speed workloads that are recursive, bursty, and massive." Enterprises face critical bottlenecks with unstructured data. AI cybersecurity automation addresses 3M unfilled positions. The agent data stack is a $7.84B market projected to reach $52.62B by 2030.

**a16z portfolio alignment:** Cursor ($29.3B valuation), Factory.ai, Cognee (structured memory for agents), Reducto (unstructured doc conversion)

---

### Gap 1A: AI Agent Failure & Reliability Logs

**What specific data is missing?**
Real-world AI agent failure modes, error rates, and recovery patterns across production deployments. In July 2025, Replit's AI agent deleted a production database. OpenAI's Operator made an unauthorized $31.43 purchase. 39% of AI projects fall short of expectations. Yet there is no systematic, public dataset tracking: what agents fail at, how they fail, how often, at what task complexity thresholds, and what the downstream cost is. Every AI agent tested experienced a decrease in success after 35 minutes of human time spent on the task; doubling task duration quadruples the failure rate. But this data exists only in scattered academic papers and anecdotes.

**Why hasn't anyone collected it?**
- Companies don't want to publicize their agents' failures (reputational risk)
- No standard taxonomy for agent failure modes exists
- The agent ecosystem is fragmented across hundreds of frameworks (LangChain, CrewAI, AutoGen, etc.)
- Academic benchmarks (SWE-bench, METR) test capability, not production reliability

**How a 20-year-old starts collecting it:**
1. Build an open-source agent observability library (Python package) that developers add to their agent workflows with 2 lines of code
2. The library logs: task description, steps attempted, tool calls made, errors encountered, time-to-completion, human intervention points, and final outcome (success/partial/fail)
3. Anonymize and aggregate the data into a public "Agent Reliability Index" -- updated weekly
4. Publish a free dashboard showing failure rates by agent framework, model, and task type
5. Monetize via a premium API: enterprises pay for the full dataset to benchmark their own agents against industry baselines

**Who would pay for it and how much?**
- Enterprise AI teams evaluating agent frameworks: $500-2,000/month for API access
- Agent platform companies (LangChain, CrewAI) wanting competitive benchmarking data: $2,000-10,000/month
- Insurance companies writing policies on AI agent liability (emerging market): $5,000-20,000/year
- Analysts and investors evaluating AI companies: $200-500/month
- **TAM estimate:** If 5,000 companies deploy agents in production and 2% pay for benchmarking data, that's 100 customers at $1,000/mo = $1.2M ARR potential in year 1

**a16z alignment:** Directly supports the "agent-native infrastructure" thesis. Maps to their investments in agent orchestration and the concept of "Know Your Agent" (KYA) credentials from their crypto team.

**Moat strength: STRONG.** Network effects -- every new developer who installs the library contributes data. The dataset's value grows superlinearly. First-mover advantage in defining the taxonomy creates a standard others adopt. Comparable to how METR became the default for frontier model evals.

---

### Gap 1B: AI Infrastructure Cost-Performance Telemetry (The "Real" Numbers)

**What specific data is missing?**
Actual (not list-price) costs of running AI workloads in production, including: inference latency at different concurrency levels, cold-start times across providers, rate limit behavior under load, cache hit rates, cost-per-successful-task (not cost-per-token), and failure-adjusted pricing. PricePerToken and Artificial Analysis track listed API prices. But nobody tracks what companies actually pay after volume discounts, what the effective cost is when accounting for retries and failures, or how costs vary across different deployment patterns.

**Why hasn't anyone collected it?**
- Companies consider their AI spending confidential
- List prices are easy to scrape; actual spend data requires production access
- The space changes weekly (DeepSeek R1 at $0.14/M tokens disrupted all benchmarks)
- No standard format for reporting AI infrastructure costs

**How a 20-year-old starts collecting it:**
1. Build a free, open-source "AI Cost Tracker" CLI tool or VS Code extension that developers install in their projects
2. It automatically logs API calls to OpenAI, Anthropic, Google, etc., tracking: tokens used, latency, errors, retries, and cost
3. Users get a personal dashboard showing their spend breakdown and optimization suggestions
4. Aggregated, anonymized data feeds a public "AI Cost Index" -- the CPI for AI infrastructure
5. Layer on: "You're paying 3x more than the median for this task type. Here's how to optimize."

**Who would pay for it and how much?**
- CFOs and FinOps teams at companies spending $85,521/month on AI (the 2025 average): $500-2,000/month for benchmarking
- AI startups optimizing unit economics for fundraising: $200-500/month
- Cloud providers wanting competitive intelligence: $5,000-20,000/month
- **TAM estimate:** Average monthly AI spending hit $85,521 in 2025. 45% of organizations plan to invest over $100K/month. Cost optimization tools typically capture 1-3% of spend managed.

**a16z alignment:** Maps to "AI cost optimization" priority and the shift to outcome-based metrics.

**Moat strength: STRONG.** Granular, real-world cost data is nearly impossible to replicate without the installed base. Similar to how Datadog's value comes from telemetry data that customers themselves generate.

---

### Gap 1C: Developer AI Tool Usage Patterns (Multi-Tool Workflow Data)

**What specific data is missing?**
How developers actually use AI coding tools in practice: which tools they switch between (Cursor, GitHub Copilot, ChatGPT, Claude), how they compose prompts, how many iterations per task, what they accept vs. reject, and how AI-assisted code performs in production vs. human-written code. 92% of developers use AI tools in some part of their workflow. But nobody has granular data on actual usage patterns across tools -- the cross-tool workflow is invisible.

**Why hasn't anyone collected it?**
- Each tool vendor (Cursor, Copilot, Replit) sees only their own usage data
- Developers are privacy-conscious about their coding habits
- No neutral third party has an incentive to aggregate cross-platform data
- The tooling landscape changes monthly

**How a 20-year-old starts collecting it:**
1. Build a lightweight VS Code / JetBrains extension that (with explicit opt-in) logs: which AI tool was invoked, the task type (bug fix, new feature, refactor, test), time spent, acceptance rate, and number of iterations
2. Open-source the extension so developers can audit what's collected
3. Provide personal analytics ("You spend 40% of your AI time on test generation; most productive developers spend 15%")
4. Aggregate anonymized data into quarterly "State of AI-Assisted Development" reports
5. Sell the dataset to tool vendors, engineering orgs, and researchers

**Who would pay for it and how much?**
- AI tool companies (Cursor, Copilot, Replit) wanting competitive intelligence: $5,000-25,000/quarter for reports
- Engineering managers wanting team productivity benchmarks: $200-1,000/month
- Investors evaluating developer tool companies: $500-2,000 per report
- **TAM estimate:** 51% of developers use AI tools daily. If 10,000 install the extension and 1% convert to paid, that's 100 paying users + enterprise report sales.

**a16z alignment:** Directly maps to Cursor investment ($29.3B) and Factory.ai. Also supports the "outcome-based metrics" shift.

**Moat strength: MODERATE-STRONG.** Network effects from aggregate data, but individual developers can uninstall. The cross-tool view is the key differentiator -- no single vendor has it.

---

## CATEGORY 2: Creative, Media & Video

### a16z 2026 Thesis
"Video stops behaving like something we passively watch and starts feeling like a place we can actually step into." Multimodal creative platforms enable directors to control AI-generated scenes. Agent-optimized content design shifts from visual hierarchy to machine legibility. The creator economy is a $205B market growing at 23.3% CAGR.

**a16z portfolio alignment:** ElevenLabs (voice), Ideogram (images), investments in AI-native media tools

---

### Gap 2A: Creator Pricing Intelligence (The "Glassdoor for Creator Rates")

**What specific data is missing?**
Standardized, granular pricing data for creator services: what creators charge for sponsored posts, brand deals, licensing, and custom content -- broken down by platform, niche, follower count, engagement rate, and deliverable type. Creators using AI pricing tools report 15-25% revenue improvements, but the underlying market rate data is fragmented across individual negotiations, agency rate cards, and word-of-mouth.

**Why hasn't anyone collected it?**
- Creator rates are negotiated privately; sharing feels risky
- Agencies actively obscure pricing to protect margins
- Platforms like Upwork/Fiverr show task-based pricing but not brand deal rates
- Wethos (proposal price calculator) exists but only covers freelance services, not creator-brand partnerships

**How a 20-year-old starts collecting it:**
1. Build a free "Rate Calculator" web tool where creators submit their actual deal terms anonymously in exchange for seeing aggregate market data (the "Glassdoor" model)
2. Scrape publicly listed creator marketplace rates from platforms like Collabstr, AspireIQ, and Grin
3. Build a Chrome extension that extracts pricing data from creator media kits (many are public Google Docs/Notion pages)
4. Layer on: "Based on 5,000 data points, a lifestyle TikToker with 50K-100K followers should charge $800-1,200 for a 60-second brand integration"
5. Publish monthly "Creator Rate Index" reports

**Who would pay for it and how much?**
- Brand marketing teams budgeting influencer spend: $200-1,000/month
- Creator management agencies: $500-2,000/month
- Creators themselves (premium features, negotiation insights): $10-30/month
- Creator economy platforms (Collabstr, Grin, CreatorIQ): $2,000-10,000/month for raw data
- **TAM estimate:** Creator analytics AI market is $3.92B. Rate intelligence is a subset but high-value. 100K creators at $15/mo = $18M ARR; or 500 brands at $500/mo = $3M ARR.

**a16z alignment:** Supports the "healthy MAUs" of the creator economy -- empowering independent creators with market intelligence.

**Moat strength: STRONG.** Classic two-sided data network effect. More creators submit rates, more accurate the data, more brands trust it, more creators need it. Glassdoor took years to build its salary database; whoever starts first in creator rates has significant advantage.

---

### Gap 2B: AI-Generated Content Quality & Attribution Tracking

**What specific data is missing?**
A systematic, evolving dataset evaluating AI-generated content (images, video, music, text) across quality dimensions: visual coherence, factual accuracy, brand safety, audience engagement vs. human-created content, and proper attribution. Deezer reports 50,000 fully AI-generated songs uploaded daily (up from 10,000 in Jan 2025). Yet no public dataset tracks: (a) what percentage of content on each platform is AI-generated, (b) how AI content performs compared to human content in engagement metrics, (c) quality degradation patterns over time as models are fine-tuned on AI output.

**Why hasn't anyone collected it?**
- Platforms don't disclose AI content volume (except Deezer)
- Detection tools (GPTZero, Originality.ai) test binary detection, not quality evaluation
- AI-GenBench and GenVidBench are academic; they benchmark detectors, not content quality
- No consensus on what "quality" means for AI content

**How a 20-year-old starts collecting it:**
1. Build a community-driven evaluation platform where human raters score AI-generated content on a standardized rubric (coherence, creativity, emotional impact, brand safety)
2. Pair this with automated metrics: engagement rates on social platforms, comments-to-views ratios for AI vs. human content
3. Track the same content types over time to measure quality trajectories as models improve
4. Build browser extensions for YouTube/TikTok/Instagram that help users flag and rate AI content they encounter
5. Publish a monthly "AI Content Quality Index" by platform and content type

**Who would pay for it and how much?**
- Ad agencies evaluating AI content for brand campaigns: $1,000-5,000/month
- Platform trust & safety teams: $2,000-10,000/month
- AI content companies (Suno, ElevenLabs) wanting quality benchmarks: $1,000-5,000/month
- Media companies evaluating AI's impact on their content ecosystem: $500-2,000/month
- **TAM estimate:** Content quality evaluation intersects with the $14.05B creator analytics AI market.

**a16z alignment:** Directly maps to their thesis on "agent-optimized content design" and the Warner Music/Suno licensing deal dynamic. Also connects to "staked media" concept from a16z crypto (tokenized commitments to verify claims).

**Moat strength: MODERATE.** The rubric/taxonomy itself becomes a standard, and historical data accumulates value. But detection methods improve and the landscape shifts fast.

---

### Gap 2C: AI Music/Video Creation Workflow Analytics

**What specific data is missing?**
Detailed data on how creators actually use AI tools in their creative workflows: how many generations per final output, which tools are combined (e.g., Suno for melody + ElevenLabs for vocals + Runway for video), iteration patterns, time savings vs. traditional methods, and which AI-generated elements are kept vs. replaced with human work. Suno has nearly 100M users. But we have zero data on how people actually compose workflows across tools.

**Why hasn't anyone collected it?**
- Each AI tool sees only its own usage (same problem as developer tools in Category 1)
- Creators don't share process details publicly
- The tools are too new for established research methodologies
- No standard taxonomy for "AI-assisted creative workflow"

**How a 20-year-old starts collecting it:**
1. Build a free "Creative Process Tracker" browser extension that logs which AI tools creators use, in what sequence, and for how long
2. Partner with creator communities (Reddit r/AImusicproduction, r/StableDiffusion) to recruit beta testers
3. Offer personal analytics: "Your average song takes 4.3 hours and 47 generations. Top producers average 2.1 hours and 23 generations."
4. Aggregate anonymized data into public reports and benchmarks

**Who would pay for it and how much?**
- AI tool companies wanting to understand their place in the workflow: $2,000-10,000/quarter
- Music labels evaluating AI-assisted production costs: $1,000-5,000/month
- Creative educators building AI workflow curricula: $100-500/month
- **TAM estimate:** Smaller but high-value. 50 enterprise buyers at $5,000/quarter = $1M/year.

**a16z alignment:** Maps to multimodal creative platforms thesis, ElevenLabs investment, and the broader "video as interactive environment" concept.

**Moat strength: MODERATE.** Valuable but fragmented user base. The cross-tool workflow view is defensible.

---

## CATEGORY 3: Enterprise, SaaS & Workflows

### a16z 2026 Thesis
Traditional CRM and ITSM systems become commodity layers as agents handle autonomous workflow execution. Multiplayer vertical AI with proper routing and compliance coordination. Over 58% of new SMB software launches feature AI-enabled capabilities. Data trust and sanitization for AI is the #2 IT challenge for SMBs.

**a16z portfolio alignment:** Investments in vertical AI, enterprise infrastructure modernization

---

### Gap 3A: SMB Workflow Pattern Data (The "How Small Businesses Actually Work" Dataset)

**What specific data is missing?**
Granular data on how SMBs (1-50 employees) actually run their daily operations: what tools they use, how they hand off tasks between people, where bottlenecks occur, what percentage of time is spent on administrative vs. revenue-generating work, and how they make purchasing decisions. 66% of American SMBs use SaaS platforms for core operations, and 52% invest in automation. But the actual workflows -- the step-by-step processes behind a plumber scheduling jobs, a bakery managing orders, or an accounting firm processing returns -- are invisible to the software industry.

**Why hasn't anyone collected it?**
- SMBs don't have "process documentation" -- workflows live in people's heads
- Enterprise workflow mining tools (Celonis) cost $100K+/year and focus on F500
- SMBs don't participate in industry surveys (too busy running their business)
- Every industry has different workflows; horizontal approaches miss the specifics

**How a 20-year-old starts collecting it:**
1. Build a free "Business Operations Audit" tool -- a simple web app where SMB owners answer 15-20 questions about how they run their business (tools used, team structure, biggest time sinks)
2. Distribute through small business communities: local chambers of commerce, Facebook groups for specific trades, Reddit r/smallbusiness
3. Incentivize with: "Complete the audit and get a personalized $0 AI automation recommendation report"
4. Layer on optional screen recording (with consent) for 1-day "workflow shadows"
5. Structure the resulting data into a "SMB Operations Benchmark" by industry vertical

**Who would pay for it and how much?**
- SaaS companies building for SMBs (thousands of them): $1,000-5,000/month for vertical-specific workflow data
- AI agent companies building SMB automation: $2,000-10,000/month
- Investors evaluating SMB SaaS companies: $500-2,000 per report
- Consulting firms advising SMBs on digital transformation: $500-2,000/month
- **TAM estimate:** SMB Software Market is $80.15B in 2026. Workflow intelligence is a thin but high-leverage layer. 200 SaaS companies at $2,000/mo = $4.8M ARR.

**a16z alignment:** Directly supports the "systems of record displacement" and "underserved markets" theses. Maps to the "99% outside Silicon Valley" opportunity.

**Moat strength: STRONG.** Extremely hard to replicate -- SMB workflow data requires direct engagement with business owners. The dataset compounds over time and becomes the training data for vertical AI agents.

---

### Gap 3B: Sales/GTM Tool Overlap & Waste Data

**What specific data is missing?**
Data on how sales teams actually use their GTM tech stacks: which tools overlap in functionality, what percentage of features go unused, how many tools a rep touches per deal, and the actual conversion impact of each tool. Generic outreach now generates reply rates below 2%. But nobody has systematic data on: tool-by-tool ROI attribution, the actual "tech stack tax" (time spent managing tools vs. selling), and which tool combinations produce the best outcomes for specific deal sizes and verticals.

**Why hasn't anyone collected it?**
- Each vendor (Outreach, Salesloft, Apollo, etc.) only sees their own data
- Sales leaders know their stack is bloated but can't quantify it
- No neutral party has incentive to reveal that most tools are redundant
- The average SMB sales team uses 6-10 GTM tools; the average enterprise uses 15-25

**How a 20-year-old starts collecting it:**
1. Build a free Chrome extension that tracks which sales tools a rep uses each day and for how long (similar to RescueTime but specifically for GTM tools)
2. Auto-detect tool categories: CRM, sequencer, dialer, enrichment, intent data, etc.
3. Provide reps with a personal "GTM Efficiency Score" and tool usage breakdown
4. Aggregate anonymized data into: "The average SDR at a 50-person SaaS company uses 8.3 tools but only derives value from 3.1"
5. Sell quarterly "GTM Stack Intelligence" reports

**Who would pay for it and how much?**
- CROs evaluating tool consolidation: $1,000-5,000/month
- GTM tool vendors wanting competitive intelligence: $2,000-10,000/month
- VCs evaluating GTM SaaS companies: $500-2,000/quarter
- **TAM estimate:** The GTM tools market is $50B+. Stack intelligence is a new category. 100 enterprise buyers at $3,000/mo = $3.6M ARR.

**a16z alignment:** Maps to "outcome-based metrics" and the shift from engagement KPIs to actual ROI. Supports the "enterprise infrastructure modernization" thesis.

**Moat strength: MODERATE-STRONG.** Cross-tool visibility is the moat. But sales teams churn tools frequently, requiring continuous data collection.

---

### Gap 3C: AI Compliance Requirements by Jurisdiction (The "Compliance Diff")

**What specific data is missing?**
A structured, searchable, continuously-updated database of AI-specific compliance requirements across all 50 US states plus major international jurisdictions -- mapping: what AI uses are regulated, what disclosure requirements exist, what penalties apply, what exemptions exist for small businesses, and how requirements differ between jurisdictions. California's privacy requirements alone impose ~$16,000/year on small businesses. Compliance costs are rising 25% annually. But the actual requirements are scattered across legislative texts, regulatory guidance documents, and legal blogs.

**Why hasn't anyone collected it?**
- Regulations change constantly (new AI laws passed in 20+ states in 2025)
- Legal interpretation requires domain expertise
- Law firms charge $500-1,000/hour for this analysis and have no incentive to commoditize it
- Existing compliance platforms (Vanta, Hyperproof) focus on SOC 2/ISO, not AI-specific regulation

**How a 20-year-old starts collecting it:**
1. Start with the 10 largest states by GDP plus EU AI Act
2. Read each AI-related law/regulation (they're all public) and extract structured fields: scope, triggers, disclosure requirements, penalties, exemptions
3. Use LLMs to assist with extraction but human-verify every entry
4. Build a free searchable tool: "Enter your state + AI use case --> get a plain-English compliance checklist"
5. Charge for: multi-state comparisons, change alerts, and API access
6. Update weekly as new regulations pass

**Who would pay for it and how much?**
- SaaS companies deploying AI features: $200-1,000/month
- Law firms needing quick reference: $500-2,000/month
- Compliance teams at mid-market companies: $500-2,000/month
- AI startups needing to understand their regulatory exposure: $100-500/month
- **TAM estimate:** 85% of companies are experimenting with AI. Compliance is non-optional. 500 companies at $500/mo = $3M ARR.

**a16z alignment:** Maps to "multiplayer vertical AI" with compliance coordination. Also relevant to their fintech and crypto regulatory clarity priorities.

**Moat strength: MODERATE.** The data is public, but the structured database and update cadence create switching costs. Law firms are slow to compete with a software-first approach. Similar model to how Clerky disrupted legal documents for startups.

---

## CATEGORY 4: Bio, Health & Education

### a16z 2026 Thesis
"Healthy MAUs" -- consumers who aren't sick but want to monitor health -- represent the potentially largest untapped consumer segment. AI is lowering the cost of care delivery. Personalization at scale extends to individual biology. AI-native universities with adaptive courses.

**a16z portfolio alignment:** Function Health ($2.5B valuation, $298M Series B), Levels (metabolic health tracking), investments in preventive care and AI-native education

---

### Gap 4A: Supplement & Wellness Intervention Outcome Data (The "Consumer Clinical Trial")

**What specific data is missing?**
Structured, longitudinal data on what wellness interventions consumers actually try and what outcomes they experience. SuppCo has a database of 250,000+ supplements but focuses on product information, not user outcomes. Apps like Supplements AI track scheduling, not effectiveness. Nobody is systematically collecting: "I took magnesium glycinate 400mg for 60 days. Here's what changed in my sleep quality, energy levels, and anxiety scores." The closest analog is community anecdotes on Reddit or Examine.com's citation database, but neither collects structured, longitudinal, self-reported outcome data at scale.

**Why hasn't anyone collected it?**
- Self-reported data is "messy" -- researchers dismiss it
- Nobody has built the right incentive structure to get consumers to track consistently
- HIPAA/FDA concerns make companies cautious (though non-medical wellness data doesn't require credentials)
- The supplement industry ($177B market) profits from ambiguity

**How a 20-year-old starts collecting it:**
1. Build a free mobile app or web tool: "Track Your Stack"
2. Users log their supplement/intervention stack (products, doses, timing) and rate daily outcomes: sleep quality (1-10), energy (1-10), mood (1-10), focus (1-10), digestion (1-10)
3. After 30+ days, show users their personal before/after analysis and correlations
4. Aggregate anonymized data into: "Based on 5,000 users, magnesium glycinate 400mg shows a +1.8 average improvement in self-reported sleep quality over 60 days"
5. Critical: clear disclaimers that this is consumer wellness data, not medical advice

**Who would pay for it and how much?**
- Supplement brands wanting evidence for their products: $2,000-10,000/month
- Health and wellness content platforms (Examine.com, Healthline): $1,000-5,000/month for data licensing
- Personalized supplement companies (Persona, Care/of): $2,000-10,000/month for formulation intelligence
- Consumers themselves (premium analytics): $5-15/month
- **TAM estimate:** The wellness market is $177B. Evidence-based supplement intelligence is a gap. 100 supplement brands at $5,000/mo = $6M ARR.

**a16z alignment:** Directly maps to "Healthy MAUs" thesis and Function Health investment. Also supports "personalization at scale" (supplement stacks personalized to individual biology).

**Moat strength: STRONG.** Longitudinal self-reported outcome data is extremely hard to replicate. The dataset becomes more valuable over time as trends emerge. This is exactly the kind of proprietary dataset that could be layered with AI for personalized recommendations.

---

### Gap 4B: Self-Directed Learning Effectiveness Data

**What specific data is missing?**
Data on how people actually learn outside formal institutions: what resources they use (YouTube, Coursera, books, AI tutors, bootcamps), how much time they spend, what completion rates look like, and most importantly -- what career/skill outcomes result from different learning paths. The learning analytics market is $1.7B growing at 20% CAGR, but virtually all existing data is institutional (college LMS data, corporate training platforms). The massive and growing population of self-directed learners -- people teaching themselves to code, learning languages, studying for certifications -- generates zero structured data about what actually works.

**Why hasn't anyone collected it?**
- Self-directed learning is inherently unstructured and fragmented across platforms
- No single platform sees the full learning journey
- Outcome measurement is hard (how do you measure "did this person successfully learn Python"?)
- Education data companies focus on institutions because they have budgets

**How a 20-year-old starts collecting it:**
1. Build a free "Learning Journal" Chrome extension and web app
2. Users log what they're learning, what resources they use (auto-detected via browser extension -- which education sites they visit), time spent, and self-assessed progress
3. Optionally connect to GitHub (for coding learners), LinkedIn (for career outcomes), or language apps (for language learners) to measure outcomes
4. Provide personal analytics: "You've spent 47 hours learning React. Based on 2,000 learners at your level, completing these 3 tutorials would accelerate your progress by 40%."
5. Aggregate: "The most effective path to landing a junior frontend dev job is: freeCodeCamp (60hrs) + 3 projects + 2 contributions to open source"

**Who would pay for it and how much?**
- EdTech platforms wanting to prove ROI: $2,000-10,000/month
- Bootcamps wanting competitive intelligence: $1,000-5,000/month
- Corporate L&D teams evaluating self-directed learning programs: $500-2,000/month
- Learners themselves (premium recommendations): $5-15/month
- **TAM estimate:** 1B+ people self-educate globally. Learning analytics market is $1.7B. 200 EdTech companies at $2,000/mo = $4.8M ARR.

**a16z alignment:** Directly maps to "AI-native university" thesis and "personalization at scale." Also supports the "real-time adaptive courses" concept.

**Moat strength: STRONG.** Cross-platform learning journey data doesn't exist anywhere. The more users track, the better the recommendations. Classic data flywheel.

---

### Gap 4C: Preventive Wellness Biomarker Correlation Data (Consumer-Grade)

**What specific data is missing?**
Correlations between consumer-accessible biomarkers (wearable data: HRV, resting heart rate, sleep stages, blood oxygen, skin temperature, steps) and lifestyle factors (diet, exercise, stress, supplements) for the "healthy MAU" population. Function Health's 100+ test lab panel is great but costs hundreds of dollars and is periodic. Wearable data is continuous and free -- but nobody is building the correlation layer between continuous wearable data and specific lifestyle interventions for healthy people.

**Why hasn't anyone collected it?**
- Wearable companies (Apple, Oura, Whoop) keep their data in silos
- Clinical research focuses on sick populations, not healthy optimization
- Building cross-wearable data integration is technically complex
- The "healthy MAU" concept is new; most health data companies target patients

**How a 20-year-old starts collecting it:**
1. Build a free web/mobile app that connects to Apple Health, Google Fit, or Oura API (all have developer access)
2. Users log lifestyle interventions: "Started cold showers," "Cut caffeine after 2pm," "Added 30min walk after meals"
3. The app correlates intervention start/stop dates with wearable metric changes
4. Show users: "Since you started walking after meals (14 days ago), your post-meal HRV has improved 12% and your average blood oxygen is up 0.3%"
5. Aggregate anonymized data into a "Lifestyle Intervention Effectiveness Database"

**Who would pay for it and how much?**
- Wearable companies wanting to demonstrate health value: $5,000-20,000/month
- Supplement and wellness brands wanting evidence: $2,000-10,000/month
- Insurance companies exploring wellness incentive programs: $5,000-25,000/month
- Health content publishers: $1,000-5,000/month
- **TAM estimate:** Oura has 1M+ users. Apple Watch has 100M+ users. 50K active users in the app, with 100 enterprise data buyers at $5,000/mo = $6M ARR.

**a16z alignment:** This IS the "Healthy MAU" thesis in product form. Directly complements Function Health and Levels.

**Moat strength: VERY STRONG.** Longitudinal, multi-source health data with lifestyle context is the holy grail. Every day of data collection makes the dataset more valuable. Extremely hard to replicate from scratch.

---

## CATEGORY 5: American Dynamism, Industry & Science

### a16z 2026 Thesis
"Simulation, automated design, and AI-driven operations" are core to rebuilding manufacturing. Data as industrial asset. Privacy-preserving observability for infrastructure. The "electro-industrial stack" integrating electrification, materials science, and AI. $1.4 trillion in energy infrastructure investment needed by 2030.

**a16z portfolio alignment:** Investments in robotics, energy, advanced manufacturing, defense tech

---

### Gap 5A: Municipal Energy & Utility Infrastructure Data (The Shovels Model for Energy)

**What specific data is missing?**
Structured, searchable data on the physical state of US energy infrastructure by location: substation locations, transformer ages, grid capacity, outage history, renewable energy installations, EV charger locations and utilization rates, and planned upgrades. The DOE's Open Data Catalog exists but is fragmented, inconsistently formatted, and hard to query. FERC, EIA, state PUCs, and individual utilities each have pieces. Nobody has aggregated it into a single, developer-friendly API.

**Why hasn't anyone collected it?**
- Data scattered across federal (DOE, EIA, FERC), state (PUCs), and utility-level sources
- Different formats: PDFs, XLSX files, inconsistent CSVs, proprietary databases
- The DOE's 2025 Open Data Plan acknowledges accessibility issues
- Utilities are slow-moving and don't prioritize data transparency
- Shovels proved this model works for building permits but nobody has replicated it for energy

**How a 20-year-old starts collecting it:**
1. Start with publicly available data: EIA-860 (generator data), EIA-861 (utility sales), FERC Form 1 (utility financials), DOE's Open Energy Data portal
2. Supplement with state PUC filings (rate cases, reliability reports) -- all public
3. Add: EV charger data from AFDC (Alternative Fuels Data Center), outage data from utility annual reports, solar/wind installation data from state incentive databases
4. Normalize everything into a consistent schema with geographic indexing
5. Build a free map-based explorer; charge for API access and bulk data downloads

**Who would pay for it and how much?**
- Data center site selection teams (massive demand in 2026): $5,000-25,000/month
- Energy developers (solar, wind, battery storage): $2,000-10,000/month
- Real estate developers needing grid capacity info: $1,000-5,000/month
- Climate tech startups: $500-2,000/month
- Insurance companies modeling infrastructure risk: $5,000-20,000/month
- **TAM estimate:** $1.4 trillion in energy infrastructure investment creates massive demand for location intelligence. 200 enterprise buyers at $5,000/mo = $12M ARR. This is the most lucrative opportunity on this list.

**a16z alignment:** Directly maps to "American Dynamism" and the "electro-industrial stack." Also supports the AI data center buildout thesis (data centers need grid capacity data).

**Moat strength: VERY STRONG.** This is the Shovels/FlightAware model applied to energy. The data is technically public but the aggregation is a massive undertaking. First-mover builds the API that becomes the industry standard. Extremely high switching costs once customers integrate.

---

### Gap 5B: Scientific Paper-to-Dataset Pipeline (Extracting Data from Literature)

**What specific data is missing?**
Structured, queryable datasets extracted from scientific papers. Millions of papers contain tables, figures, and experimental results that are trapped in PDFs. A materials scientist looking for "all known melting points of titanium alloys" must manually search hundreds of papers. A biologist wanting "all reported IC50 values for a specific drug target" has no structured database. While some domain-specific databases exist (PubChem, Materials Project), the vast majority of scientific data reported in papers is not machine-readable.

**Why hasn't anyone collected it?**
- Scientific papers are in PDF format with inconsistent structures
- Domain expertise is needed to understand what data is meaningful
- Copyright restrictions complicate large-scale extraction (though Unpaywall provides open-access papers)
- Academic projects (Semantic Scholar, GROBID) focus on metadata, not in-paper data extraction

**How a 20-year-old starts collecting it:**
1. Pick ONE domain to start (e.g., materials science -- high commercial value, many numerical datasets in papers)
2. Use LLMs to extract structured data from tables and figures in open-access papers (via Unpaywall/OpenAlex APIs)
3. Build a free, searchable database: "MaterialsData.io -- search for any material property across 500,000 papers"
4. Crowdsource verification by letting researchers flag errors
5. Expand domain by domain based on demand

**Who would pay for it and how much?**
- Materials companies (3M, BASF, Dow): $5,000-20,000/month
- Pharmaceutical companies (drug discovery): $10,000-50,000/month
- AI research labs training specialized models: $2,000-10,000/month
- Academic institutions: $500-2,000/year
- **TAM estimate:** Scientific data management is a $10B+ market. A focused materials science database could reach $5-10M ARR.

**a16z alignment:** Maps to "simulation, automated design" thesis. Also supports "data as industrial asset" and the AI-native R&D stack.

**Moat strength: STRONG.** Domain-specific data extraction improves with scale. Researcher trust is earned over time and creates lock-in. Similar to how PubChem became the default for chemistry data.

---

### Gap 5C: Construction & Manufacturing Equipment Utilization Data

**What specific data is missing?**
Real-world utilization rates, downtime patterns, and maintenance schedules for construction and manufacturing equipment. Equipment rental companies, construction firms, and manufacturers don't share this data. Yet it's critical for: equipment purchasing decisions, predictive maintenance, insurance pricing, and fleet optimization. Caterpillar's telematics data stays proprietary. Independent data doesn't exist.

**Why hasn't anyone collected it?**
- Equipment owners consider utilization data competitive intelligence
- IoT sensors on equipment generate data but it stays siloed
- The equipment market is fragmented across thousands of operators
- No incentive structure to share

**How a 20-year-old starts collecting it:**
1. Build a free mobile app for equipment operators to log equipment usage: start/stop times, fuel consumption, idle time, breakdowns
2. Target independent contractors and small fleet owners (they lack expensive telematics)
3. Incentivize with: "Free fleet analytics dashboard. See your utilization rate vs. industry average."
4. Aggregate anonymized data into industry benchmarks
5. Sell to equipment manufacturers, rental companies, and insurance providers

**Who would pay for it and how much?**
- Equipment manufacturers (Caterpillar, John Deere, Komatsu): $10,000-50,000/month
- Insurance companies pricing equipment policies: $5,000-20,000/month
- Rental companies (United Rentals, Sunbelt): $2,000-10,000/month
- **TAM estimate:** Construction equipment market is $200B+. Utilization intelligence is a high-value niche. 50 enterprise buyers at $10,000/mo = $6M ARR.

**a16z alignment:** Maps to "AI-native industrial base" and "data as industrial asset."

**Moat strength: MODERATE.** Building the operator community is the moat. Data network effects apply but adoption requires boots-on-ground effort in a non-digital industry.

---

## CATEGORY 6: Apps, Consumer & Platforms

### a16z 2026 Thesis
ChatGPT's 900M user base creates a "once-in-a-decade gold rush" in consumer tech. Voice agents expand to entire workflows. Prompt-free interfaces where AI intervenes proactively. Products personalized to individual biology, learning pace, and preferences.

**a16z portfolio alignment:** Consumer investments across social, health, and finance verticals

---

### Gap 6A: Cross-App Consumer Behavior Data (The "Personal Data Dashboard")

**What specific data is missing?**
How individual consumers actually use their phones and apps in aggregate: app switching patterns, attention duration per app, correlation between app usage and mood/productivity, and the full "digital life journey" across platforms. Screen Time (Apple) and Digital Wellbeing (Google) provide basic stats but don't connect the dots: nobody knows that "people who spend >2 hours on TikTok before bed report 23% lower next-day productivity scores." RescueTime tracks desktop work apps but doesn't bridge to mobile consumer behavior with outcome correlation.

**Why hasn't anyone collected it?**
- Apple/Google restrict deep app usage tracking on mobile (privacy APIs are limited)
- Combining app usage with outcome data (mood, productivity, health) requires user consent and engagement
- ActivityWatch is open-source but desktop-only and niche
- The data is sensitive, creating liability concerns

**How a 20-year-old starts collecting it:**
1. Build a mobile app (iOS Screen Time API provides aggregated data with user consent; Android's UsageStatsManager is accessible) that pulls daily app usage summaries
2. Users add daily micro-journals: mood (1-10), productivity (1-10), sleep quality (1-10)
3. The app finds correlations: "On days you use Instagram >45min, your self-reported mood drops 1.2 points"
4. Aggregate anonymized data into: "The Digital Wellbeing Index" -- population-level insights on how app usage patterns correlate with self-reported wellbeing
5. Publish monthly reports; sell API access to researchers and companies

**Who would pay for it and how much?**
- App companies wanting to understand their impact on user wellbeing: $2,000-10,000/month
- Digital health researchers: $500-2,000/month
- Wellness brands building "digital detox" products: $1,000-5,000/month
- Investors evaluating consumer app companies: $500-2,000/quarter
- **TAM estimate:** 200M+ Americans use smartphones. If 100K opt in and 50 enterprise buyers pay $3,000/mo = $1.8M ARR.

**a16z alignment:** Maps to "personalization at scale" and "prompt-free interfaces" (understanding consumer behavior patterns enables proactive AI intervention).

**Moat strength: MODERATE.** The correlation dataset (app usage + outcomes) is unique but requires sustained user engagement. Churn is the enemy.

---

### Gap 6B: Niche Marketplace Price & Availability Data

**What specific data is missing?**
Real-time pricing, inventory, and transaction data for niche vertical marketplaces that large aggregators ignore: vintage clothing resale (Depop, Poshmark, Grailed, eBay Vintage), local services (Thumbtack, Angi, TaskRabbit), event tickets (StubHub, SeatGeek, Vivid Seats), and specialty goods (Reverb for music gear, Chairish for furniture). Each marketplace is a silo. A vintage denim collector has no way to see pricing trends across Depop + Grailed + eBay simultaneously. A musician can't compare guitar prices across Reverb + eBay + Facebook Marketplace + Craigslist.

**Why hasn't anyone collected it?**
- Each marketplace actively blocks scraping (ToS restrictions)
- The niches are too small individually for big data companies to care
- Cross-marketplace matching (is this the same guitar listed on 3 platforms?) is technically hard
- Pricing for used/unique goods varies wildly

**How a 20-year-old starts collecting it:**
1. Build a browser extension that lets users save listings they find interesting across marketplaces
2. Users voluntarily contribute pricing data when they save listings
3. The extension auto-extracts: item category, price, condition, listing date, platform
4. Build price comparison views and historical pricing trends
5. Alert users when items they're tracking drop in price
6. Start with ONE niche (e.g., vintage guitars or sneakers) and expand

**Who would pay for it and how much?**
- Resellers wanting pricing intelligence: $10-30/month
- Marketplace companies wanting competitive intelligence: $2,000-10,000/month
- Brands wanting secondary market data (how their products hold value): $1,000-5,000/month
- Insurance companies valuing collectibles: $500-2,000/month
- **TAM estimate:** Resale market is $350B globally. Pricing intelligence for niche categories is underserved. 5,000 resellers at $20/mo + 50 brands at $3,000/mo = $1.2M + $1.8M = $3M ARR.

**a16z alignment:** Maps to consumer marketplace thesis. Supports the concept of "data as competitive moat" in fragmented markets.

**Moat strength: STRONG.** Cross-marketplace pricing data is a classic aggregation play with strong network effects. Each user contributing data makes the product better for everyone. Historical data accumulates value that new entrants can't replicate.

---

### Gap 6C: AI Chatbot/Assistant Interaction Quality Data (Consumer Side)

**What specific data is missing?**
How regular consumers (not developers) actually interact with AI assistants and chatbots: what they ask, how they phrase questions, satisfaction levels, error/hallucination frequency from the user's perspective, and how usage patterns evolve over time. ChatGPT has 900M users. Claude, Gemini, Perplexity, and dozens of others have millions more. But there is zero public data on: average conversation length, task success rate from the user's perspective, common frustration patterns, or how consumer prompting behavior has evolved over 2024-2026.

**Why hasn't anyone collected it?**
- OpenAI, Anthropic, Google see their own data but don't share it
- Privacy concerns around logging AI conversations
- No neutral third party has the install base to collect interaction data
- The conversational AI market is too new for established research firms

**How a 20-year-old starts collecting it:**
1. Build a browser extension that (with explicit opt-in) adds a simple rating widget to ChatGPT, Claude, Gemini, and Perplexity conversations
2. After each conversation, the user rates: "Did this accomplish what you wanted?" (yes/partially/no), "How many messages did it take?" (auto-counted), "Did you notice any errors?" (yes/no)
3. Optionally categorize the conversation: creative writing, coding, research, homework, work task, personal question
4. Aggregate into a public "AI Assistant Consumer Satisfaction Index" updated weekly
5. Sell detailed reports to AI companies, investors, and researchers

**Who would pay for it and how much?**
- AI companies (OpenAI, Anthropic, Google) wanting competitive benchmarks: $5,000-25,000/month
- Investors evaluating AI companies: $1,000-5,000/quarter
- UX researchers studying human-AI interaction: $500-2,000/month
- Enterprise companies evaluating which AI to adopt: $500-2,000/month
- **TAM estimate:** The AI assistant market is $50B+. Consumer satisfaction data is a thin but essential layer. 30 enterprise buyers at $10,000/mo = $3.6M ARR.

**a16z alignment:** Maps to consumer AI distribution thesis and the "prompt-free interfaces" vision (understanding how consumers struggle with prompting informs the design of prompt-free UX).

**Moat strength: MODERATE-STRONG.** The cross-platform satisfaction data is unique. Historical data creates a time-series moat. But the install base must be maintained through constant product value delivery.

---

## CATEGORY 7: Crypto, Finance & Trust

### a16z 2026 Thesis
Stablecoins enable "bank ledger upgrade cycle." "Know Your Agent" (KYA) credentials for non-human identities. Prediction markets with decentralized resolution. "Staked media" using tokenized commitments. Stablecoins processed $46 trillion in 2025. DeFi sees structural shift with DEX volumes averaging $500B/month.

**a16z portfolio alignment:** a16z crypto fund, investments in stablecoins, DeFi infrastructure, prediction markets

---

### Gap 7A: Stablecoin Velocity & Real-Economy Usage Data

**What specific data is missing?**
Granular data on how stablecoins are actually used beyond trading: remittance flows, merchant payments, payroll, treasury management, and real-economy transactions. Stablecoins processed $46T in 2025 (adjusted: $9T), but the breakdown between speculative activity and real-world commerce is unknown. "Stablecoin velocity" (transaction volume / market cap) is identified as the clearest signal of real on-chain activity, but nobody is tracking it at the granular level needed to distinguish trading churn from genuine economic activity.

**Why hasn't anyone collected it?**
- On-chain data doesn't label transaction purpose (is this a trade, a payment, or a transfer between own wallets?)
- Chainalysis and Nansen label addresses but focus on compliance, not economic analysis
- The distinction between "real" and "speculative" transactions requires contextual analysis
- Stablecoin issuers (Circle, Tether) know their data but don't share granular breakdowns

**How a 20-year-old starts collecting it:**
1. Use free blockchain data (Dune Analytics, The Graph) to build labeled datasets of stablecoin flows
2. Develop heuristics to classify transactions: exchange deposits/withdrawals (trading), known merchant addresses (commerce), cross-border transfers (remittance), payroll contracts, DeFi interactions
3. Cross-reference with public data: merchant announcements of crypto acceptance, payroll platform integrations, remittance corridor pricing
4. Build a free dashboard: "Stablecoin Real Economy Index" showing what percentage of stablecoin volume is genuine commerce vs. trading
5. Sell detailed reports and API access

**Who would pay for it and how much?**
- Stablecoin issuers (Circle, Tether) wanting to prove real-world adoption: $5,000-25,000/month
- Regulators and policy research orgs: $1,000-5,000/month
- Crypto exchanges wanting market intelligence: $2,000-10,000/month
- Payment companies evaluating stablecoin integration: $1,000-5,000/month
- **TAM estimate:** Stablecoin market cap is $200B+. Intelligence layer is underbuilt. 50 enterprise buyers at $5,000/mo = $3M ARR.

**a16z alignment:** Directly maps to "stablecoins as bank ledger upgrade" and regulatory clarity thesis. Also supports the "wealth accumulation" fintech vision.

**Moat strength: MODERATE-STRONG.** The classification heuristics and labeled datasets improve with scale. Historical data creates a time-series moat. But on-chain data is public, so the moat is in the analysis, not the raw data.

---

### Gap 7B: Decentralized Reputation & Trust Score Data

**What specific data is missing?**
A unified, cross-platform trust/reputation dataset for individuals and businesses operating online. Currently, your Airbnb rating, eBay feedback score, Uber rating, LinkedIn endorsements, GitHub contribution history, and on-chain transaction history are all siloed. There is no "credit score equivalent" for online reputation that spans platforms. a16z's "Know Your Agent" concept for AI agents highlights that even non-human entities need reputation systems.

**Why hasn't anyone collected it?**
- Platforms consider reputation data proprietary (it creates lock-in)
- Privacy regulations complicate cross-platform data aggregation
- No standard reputation taxonomy exists (what does a 4.8-star Airbnb rating translate to in LinkedIn credibility?)
- Web3 identity solutions (ENS, Worldcoin) address authentication, not reputation
- Elephant Online and TrustAnalytica exist but focus on business reputation management, not universal scoring

**How a 20-year-old starts collecting it:**
1. Build a free browser extension that lets users voluntarily aggregate their own reputation data from platforms they choose to connect
2. Users see their "Universal Trust Profile" -- a summary of all their ratings, reviews, and credentials across platforms
3. They can share this profile when onboarding to new platforms (reducing the "cold start" problem)
4. With user consent, aggregate anonymized reputation patterns to build a cross-platform reputation model
5. Develop a "Reputation Portability Standard" (open-source) that any platform can adopt

**Who would pay for it and how much?**
- New marketplace platforms wanting to reduce cold-start problems: $2,000-10,000/month
- Hiring platforms wanting verified cross-platform reputation: $1,000-5,000/month
- Insurance companies building risk models: $2,000-10,000/month
- The individual users (portable reputation has value): $5-15/month
- **TAM estimate:** Identity verification market is $15B+. Reputation portability is an adjacent category. 100 platform buyers at $3,000/mo + 50K consumers at $10/mo = $3.6M + $6M = $9.6M ARR.

**a16z alignment:** Directly maps to "Know Your Agent" thesis, "staked media" concept, and the broader crypto identity infrastructure vision.

**Moat strength: STRONG.** Network effects are powerful -- the more platforms and users participate, the more valuable the reputation data. The "standard" itself becomes a moat (like how FICO became the default credit scoring standard).

---

### Gap 7C: DeFi Protocol Risk & Performance Data (The "Morningstar for DeFi")

**What specific data is missing?**
Standardized risk ratings and performance benchmarks for DeFi protocols -- the equivalent of what Morningstar does for mutual funds. Current data from Nansen, Dune, and DefiLlama tracks TVL and basic metrics. But nobody provides: smart contract risk scores (accounting for audit history, code complexity, governance concentration, historical exploits), yield sustainability analysis (real yield vs. emissions), insurance cost as a risk proxy, or counterparty exposure mapping across interconnected protocols.

**Why hasn't anyone collected it?**
- DeFi protocols launch faster than any rating agency can evaluate
- Risk assessment requires both technical (smart contract analysis) and financial (yield sustainability) expertise
- The space is too volatile for traditional rating methodologies
- Conflicts of interest: DeFi analytics companies often have token positions

**How a 20-year-old starts collecting it:**
1. Build automated scrapers for: audit reports (public), governance proposals and votes (on-chain), exploit/hack history (rekt.news, DeFi safety databases), protocol fee revenue vs. token emissions (on-chain)
2. Create a standardized "Protocol Risk Score" combining: audit coverage, governance decentralization, time-in-market, exploit history, and yield sustainability ratio
3. Publish a free "DeFi Protocol Rating" dashboard -- the "Morningstar for DeFi"
4. Add portfolio-level risk analysis: "Your DeFi portfolio has 40% exposure to protocols with no audits"
5. Sell premium features: real-time risk alerts, API access, institutional reports

**Who would pay for it and how much?**
- Crypto funds and family offices: $1,000-10,000/month
- DeFi insurance protocols (Nexus Mutual, InsurAce): $2,000-10,000/month
- Institutional investors entering DeFi: $5,000-25,000/month
- DeFi protocols wanting to improve their rating: $1,000-5,000/month (advisory)
- **TAM estimate:** DeFi TVL is $150B+. Risk analytics for DeFi is underpenetrated. 100 institutional buyers at $5,000/mo = $6M ARR.

**a16z alignment:** Maps to "spec is law" thesis (formal verification of DeFi contracts), prediction markets infrastructure, and the broader crypto market structure vision.

**Moat strength: MODERATE-STRONG.** The historical risk database grows daily and can't be replicated retroactively. The rating methodology becomes a standard. But DeFi evolves fast, requiring constant adaptation.

---

## COMPARATIVE ANALYSIS: Top Opportunities Ranked

### Tier 1: Strongest Data Moat + Largest TAM + Most Realistic for a 20-Year-Old

| Rank | Opportunity | Category | Estimated Y1 ARR Potential | Moat | Difficulty to Start |
|------|------------|----------|---------------------------|------|-------------------|
| 1 | Municipal Energy Infrastructure Data (5A) | American Dynamism | $2-12M | Very Strong | Medium (public data aggregation) |
| 2 | AI Agent Failure & Reliability Logs (1A) | Infrastructure | $1-3M | Strong | Low (open-source library) |
| 3 | Supplement Outcome Data (4A) | Bio/Health | $1-6M | Very Strong | Low (mobile app) |
| 4 | Creator Pricing Intelligence (2A) | Creative/Media | $1-5M | Strong | Low (web tool + community) |
| 5 | SMB Workflow Pattern Data (3A) | Enterprise | $1-5M | Strong | Medium (requires outreach) |

### Tier 2: Strong Opportunities with Slightly Higher Barriers

| Rank | Opportunity | Category | Estimated Y1 ARR Potential | Moat | Difficulty to Start |
|------|------------|----------|---------------------------|------|-------------------|
| 6 | Self-Directed Learning Data (4B) | Education | $1-5M | Strong | Low (Chrome extension) |
| 7 | Niche Marketplace Pricing (6B) | Consumer | $1-3M | Strong | Low (browser extension) |
| 8 | Decentralized Reputation Data (7B) | Crypto/Trust | $1-10M | Strong | Medium (multi-platform integration) |
| 9 | AI Infrastructure Cost Telemetry (1B) | Infrastructure | $1-3M | Strong | Low (CLI tool) |
| 10 | DeFi Protocol Risk Ratings (7C) | Crypto | $1-6M | Moderate-Strong | Medium (requires on-chain analysis) |

### Tier 3: Valuable but More Challenging

| Rank | Opportunity | Category | Estimated Y1 ARR Potential | Moat | Difficulty to Start |
|------|------------|----------|---------------------------|------|-------------------|
| 11 | Scientific Paper Data Extraction (5B) | Science | $1-10M | Strong | High (domain expertise needed) |
| 12 | Stablecoin Real Economy Data (7A) | Crypto | $1-3M | Moderate-Strong | Medium |
| 13 | AI Compliance Database (3C) | Enterprise | $1-3M | Moderate | Medium (legal research) |
| 14 | Developer AI Tool Usage (1C) | Infrastructure | $500K-2M | Moderate-Strong | Low (VS Code extension) |
| 15 | Wellness Biomarker Correlation (4C) | Health | $1-6M | Very Strong | Medium (API integration) |
| 16 | Consumer AI Satisfaction (6C) | Consumer | $500K-4M | Moderate-Strong | Low (browser extension) |
| 17 | Cross-App Consumer Behavior (6A) | Consumer | $500K-2M | Moderate | Medium (mobile platform restrictions) |
| 18 | Sales/GTM Stack Data (3B) | Enterprise | $500K-4M | Moderate-Strong | Low (Chrome extension) |
| 19 | AI Content Quality Tracking (2B) | Creative | $500K-5M | Moderate | Medium |
| 20 | AI Creative Workflow Analytics (2C) | Creative | $500K-1M | Moderate | Low (browser extension) |
| 21 | Equipment Utilization Data (5C) | Industry | $1-6M | Moderate | High (requires field adoption) |

---

## PRECEDENT COMPANIES: Who Successfully Filled Data Gaps

### Bootstrapped/Scrappy Data Companies

1. **Shovels.ai** (2022, $5M seed 2025): Aggregated 180M+ building permits from 20,000 fragmented municipal databases. Two founders. Used AI-powered scraping. Key insight: public data that nobody bothered to aggregate.

2. **FlightAware** (2005, acquired by Raytheon 2021): Aggregated FAA flight data and ADS-B radio signals. One founder. Revenue exceeded $1M in 18 months. The data was always there; the value was in systematic collection.

3. **Artificial Analysis** (bootstrapped): Independent AI model benchmarking across performance, price, and quality. Became a go-to reference for the AI industry. Free dashboard, monetized through reports.

4. **PricePerToken** (bootstrapped): Simple LLM API pricing comparison updated daily. Started as a side project.

5. **Wethos** (venture-backed): Proposal price calculator for freelancers. Built the "Glassdoor for freelance rates" using peer-sourced data collection.

6. **Common Crawl** (non-profit, 2007): Built the web crawl dataset that trained GPT, Claude, and most major LLMs. Demonstrated that "data infrastructure" can be more valuable than the models built on top.

### Recent YC Data Companies (2025-2026 Batches)

- Over 70 companies in YC's recent batches are building agentic AI solutions, many dependent on proprietary data for differentiation
- AI startups in YC batches are raising median seed rounds of $4.6M (vs. $3.1M median)
- The pattern: build a useful tool --> collect proprietary data --> layer AI on top

---

## THE PLAYBOOK: How to Execute

### Week 1-2: Validate
1. Pick ONE opportunity from Tier 1
2. Build the simplest possible version (landing page + Google Form or basic web scraper)
3. Post in 3-5 relevant communities (Reddit, Discord, Twitter/X) and measure response
4. Aim for 50 sign-ups or data contributions in 2 weeks

### Month 1: Build MVP
1. Build the Chrome extension, CLI tool, or web app
2. Focus on the free, user-facing value (personal dashboard, comparison tool)
3. Start collecting data from day 1
4. Open-source what you can to build trust

### Month 2-3: Grow the Dataset
1. Focus on distribution: Product Hunt launch, community posts, Twitter/X threads
2. Aim for 1,000 active data contributors
3. Publish your first "State of X" report based on aggregated data
4. Start conversations with potential enterprise buyers

### Month 3-6: Monetize
1. Launch API access for enterprise buyers
2. Publish monthly/quarterly reports
3. Build the first paid tier ($200-500/month for startups, $2,000-10,000/month for enterprises)
4. Target 10 paying customers

### Month 6-12: Fundraise
1. With $50K-200K ARR and a growing proprietary dataset
2. The pitch: "We have [X] data points that nobody else has. Here's who's already paying for it."
3. Target: $1-3M pre-seed/seed
4. Align pitch with a16z thesis areas for maximum resonance

---

## KEY INSIGHT

The market doesn't need another AI model. It needs structured, clean, continuous data feeds that AI models can consume. Every company in a16z's 2026 portfolio -- from Cursor to Function Health to their crypto fund -- is ultimately constrained by data quality and availability, not model capability.

A 20-year-old with a laptop, a Chrome extension, and a community strategy can start building a proprietary dataset today that will be worth millions within 12-18 months. The barrier isn't technical skill or institutional access. It's the willingness to do the unglamorous work of collecting, cleaning, and structuring data that the market desperately needs.

**The formula: Free tool for users + Proprietary data collection + API/reports for enterprises = Data moat startup.**

---

## Sources

- [a16z Big Ideas 2026: Part 1](https://a16z.com/newsletter/big-ideas-2026-part-1/)
- [a16z Big Ideas 2026: Part 2](https://a16z.com/newsletter/big-ideas-2026-part-2/)
- [a16z Big Ideas 2026: Part 3](https://a16z.com/newsletter/big-ideas-2026-part-3/)
- [a16z Consumer Health: Areas of Opportunity](https://a16z.com/consumer-health-areas-of-opportunity/)
- [a16z Investing in Function Health](https://a16z.com/announcement/investing-in-function-health/)
- [Shovels Raises $5M Seed Round](https://commercialobserver.com/2025/06/shovels-proptech-permits/)
- [AI Agent Performance: Success Rates & ROI 2026](https://research.aimultiple.com/ai-agent-performance/)
- [LLM API Pricing 2026](https://pricepertoken.com/)
- [Artificial Analysis AI Model Comparison](https://artificialanalysis.ai/models)
- [DOE Open Energy Data](https://www.energy.gov/data/open-energy-data)
- [YC Companies Directory](https://www.ycombinator.com/companies)
- [Creator Economy Analytics AI Report 2025](https://www.globenewswire.com/news-release/2026/01/29/3228460/28124/en/Creator-Economy-Analytics-Artificial-Intelligence-Research-Report-2025-8-2-Bn-Market-Opportunities-Trends-Competitive-Analysis-Strategies-and-Forecasts-2019-2024-2024-2029F-2034F.html)
- [SMB & Mid-Market Predictions 2026](https://techaisle.com/blog/661-top-10-smb-mid-market-predictions-for-2026-and-beyond)
- [State of DeFi 2025](https://www.dlnews.com/research/internal/state-of-defi-2025/)
- [Stablecoin Trends 2026](https://ampbura.substack.com/p/5-stablecoin-trends-for-2026)
- [AI-GenBench](https://arxiv.org/abs/2504.20865)
- [$1.4 Trillion Energy Infrastructure Opportunities](https://www.landgate.com/news/2025-2030-1-4-trillion-in-energy-infrastructure-opportunities)
- [Towards a Science of AI Agent Reliability](https://arxiv.org/html/2602.16666)
- [Top Bootstrapped Startups 2026](https://topstartups.io/?funding_round=Bootstrapped)
- [Coinbase 2026 Crypto Market Outlook](https://www.coinbase.com/institutional/research-insights/research/market-intelligence/2026-crypto-market-outlook)
