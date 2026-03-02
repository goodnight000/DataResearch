# Data Moat Startup Ideas for a CMU Engineering Undergrad

> Based on a16z's "Fruits of the Walled Garden" thesis and "What a16z wants founders building in 2026"
> Research conducted February 2026
> **v3 — Complete rewrite after deep-dive into CMU data infrastructure, trojan horse strategies, and 2026 market trends**

---

## How to Read This Document

This is the third major version. Previous versions focused on domain-specific data (lab data, health data, manufacturing data). The user found those underwhelming.

**What changed:** This version focuses on **process data** — instrumenting workflows that currently happen in the dark. The key insight: the most valuable data isn't in any particular domain; it's in the PROCESS that people go through within domains. Debugging, interviewing, learning, prompting, evaluating — these processes generate enormous value that's immediately lost because nobody captures it.

**The trojan horse principle:** Build a tool people WANT to use. The data collection is a byproduct, not the purpose. Duolingo doesn't sell language lessons — it sells the world's largest dataset on how humans learn. The lessons are the trojan horse.

---

## The Right Way to Think About Moats

**A data moat doesn't avoid competition — it makes competition irrelevant.**

The question: **"Can a well-funded competitor with $100M replicate our data within 2 years?"**

- **UNASSAILABLE**: Data cannot be obtained at any price
- **STRONG**: 3-5+ years to replicate, requires relationships/position competitors don't have
- **MODERATE**: Real advantage but time-limited; must convert into product value fast
- **WEAK**: Replicable in 6-12 months

**What's different about 2026:** Models are commoditized (inference costs dropped 280x in 2 years). The defensible advantage has shifted entirely to proprietary data. $211B in AI VC deployed globally in 2025 — investors now filter aggressively for proprietary data advantages.

---

## Table of Contents

### Tier 1: Highest Conviction (Build one of these)
1. [Agent Failure Observatory](#1-agent-failure-observatory) — **STRONG MOAT** | a16z: Multi-agent orchestration
2. [Technical Interview Intelligence](#2-technical-interview-intelligence) — **STRONG MOAT** | a16z: AI-native marketplaces
3. [Debug Diary (Developer Struggle Tracking)](#3-debug-diary-developer-struggle-tracking) — **STRONG MOAT** | a16z: AI-native dev tools

### Tier 2: Strong Ideas (Good alternatives)
4. [AI Prompt Versioning for Research Teams](#4-ai-prompt-versioning-for-research-teams) — **MODERATE-STRONG** | a16z: AI data stacks
5. [Office Hours Intelligence](#5-office-hours-intelligence) — **MODERATE-STRONG** | a16z: AI-native education
6. [Student Health + Performance Correlator](#6-student-health--performance-correlator) — **MODERATE-STRONG** | a16z: Preventive health
7. [Model Evaluation & Red-Teaming Platform](#7-model-evaluation--red-teaming-platform) — **STRONG MOAT** | a16z: AI infrastructure

### Tier 3: Interesting But Harder
8. [Lab Notebook Digitizer](#8-lab-notebook-digitizer) — **MODERATE** | a16z: Autonomous labs
9. [Game Playtest Analytics](#9-game-playtest-analytics) — **MODERATE** | a16z: AI game dev
10. [GPU/Compute Job Intelligence](#10-gpucompute-job-intelligence) — **STRONG MOAT** | a16z: AI cost optimization

### Kept From Previous Research (Revised)
11. [Lab Data OS (Jupyter Extension)](#11-lab-data-os-jupyter-extension) — **STRONG** | a16z: Autonomous labs
12. [Patient Recovery (PT Clinic Bypass)](#12-patient-recovery-pt-clinic-bypass) — **MODERATE-STRONG** | a16z: Preventive health

### [Final Rankings & Recommendation](#final-rankings)
### [CMU Data Infrastructure Reference](#cmu-data-infrastructure-reference)
### [Sources](#sources)

---

## 1. Agent Failure Observatory

**a16z alignment**: #4 (AI-native data stacks for agents), #14 (Multi-agent orchestration)
**Data moat pattern**: Embedded observation — you're the debugging tool, so you see every failure
**Moat rating: STRONG** | Time for competitor to replicate: **2-3 years** (data compounds with each failure logged)
**Execution feasibility: 8/10**

### The Opportunity

Only **24% of organizations** have successfully scaled AI agents to production. 354 companies have raised **$228B+ collectively** in the agent space, and most can't debug their systems. A single agentic "goal" can trigger recursive fan-out of **5,000+ sub-tasks** (Deloitte). The industry was not architected for this.

Nobody has structured data on **how multi-agent systems fail**. LangSmith ($160M raised) and Arize ($131M) see production traces, but they see WORKING systems. The failure data — coordination breakdowns, infinite loops, hallucination cascades, context window overflows, tool-use errors — is where the real value lives.

### The Trojan Horse

**What users think they're getting:** An open-source observability tool for multi-agent systems — trace agent interactions, visualize coordination patterns, debug failures faster.

**What the tool actually produces:** The world's first structured dataset of how multi-agent systems fail. Every failure mode, every coordination pattern, every performance trace. This is the debugging knowledge graph that makes ALL future agent platforms better.

### Why the Moat Is Real

1. **You see failures nobody else sees.** Production observability tools (LangSmith, Arize) primarily capture successful runs. Your tool is specifically designed to capture and diagnose FAILURES — the data that's most valuable for improving agents.

2. **Temporal compounding.** Agent architectures evolve rapidly. Failure data from 2026 (early multi-agent era) becomes historically irreplaceable — a competitor starting in 2028 can't recover 2026-2027 failure patterns.

3. **Network effects across organizations.** When Company A's agent fails in a way your tool has seen 500 times before (from other users), you can diagnose it instantly. Each failure logged makes the tool more valuable for every user.

4. **The Datadog precedent.** Datadog ($40B+ market cap) was built on the insight that observability data is priceless. This is Datadog for the agent era, and the agent market is growing faster than cloud did.

### Why a CMU Student Specifically

- **CMU students are building multi-agent systems daily** — for courses, research, hackathons, side projects
- **CMU's ML/NLP faculty** (Graham Neubig, Yonatan Bisk, etc.) run labs that push agent architectures to their limits
- **Instrument CMU projects first** — you have a captive user base of the world's best CS students breaking the hardest agent systems
- **Open-source credibility** — a tool from a CMU student has academic trust that a startup from an unknown doesn't

### How to Start

| Step | Timeline | What Happens |
|------|----------|-------------|
| Build core tracer on OpenTelemetry with agent-specific schema | Weeks 1-4 | Working prototype that traces LangChain/CrewAI/AutoGen agents |
| Deploy to 3-5 CMU ML projects (your own + friends') | Weeks 5-8 | First real failure data starts flowing |
| Open-source on GitHub with good docs | Week 9 | Wider adoption begins |
| Add failure pattern recognition (powered by your growing dataset) | Months 3-6 | The AI layer that makes the tool 10x better than raw tracing |

### Market Context

| Signal | Data Point |
|--------|-----------|
| Agent market size | $7.84B (2025) → $52.62B by 2030 |
| Agent companies funded | 354 companies, $228B+ collectively |
| Success rate | Only 24% scale to production |
| Agent observability funding | LangSmith $160M, Arize $131M, Braintrust $80M |
| The gap | Nobody captures structured FAILURE data |

### Revenue Path

1. **Year 1:** Free, open-source tool. Build adoption in research and startup communities.
2. **Year 2:** Premium features — automated failure diagnosis, cross-org benchmarks, private deployment.
3. **Year 3:** The failure pattern database becomes the product. License to agent platform companies, sell diagnostic intelligence to enterprises.

---

## 2. Technical Interview Intelligence

**a16z alignment**: #25 (AI-native marketplaces), #13 (AI-powered sales/RevOps — applied to recruiting)
**Data moat pattern**: Trust-gated community data — only flows through trusted networks
**Moat rating: STRONG** | Time for competitor to replicate: **3+ years** (longitudinal cohort data is irreplaceable)
**Execution feasibility: 9/10**

### The Opportunity

CMU CS students do **20-50+ technical interviews** per person during recruiting season. They already informally debrief with friends in group chats. Nobody structures this data.

Glassdoor has interview questions. Levels.fyi has salary data. **Nobody has the full arc**: what topics were tested → what follow-up questions came when you got something partially right → what preparation actually helped → what the offer looked like → whether you got a return offer → what the team culture was actually like.

### The Trojan Horse

**What users think they're getting:** Better interview preparation through structured debriefs and peer comparison. "For Google L4 systems design interviews, candidates who practiced X and Y had 3x better outcomes than those who practiced Z."

**What the tool actually produces:** The most detailed technical hiring dataset in existence — question types by company/role/level, preparation effectiveness data, offer negotiation outcomes, return offer rates, and company-team-level employer brand intelligence.

### Why the Moat Is Real

1. **Trust network is everything.** Students share honest interview debriefs with peers they trust — not with random platforms. A CMU-built, CMU-endorsed tool has credibility a generic startup doesn't.

2. **CMU students interview at EVERY top tech company.** The cross-company coverage from a single CMU cohort is extraordinary. Stanford skews startups. MIT skews quant/defense. CMU blankets the entire tech industry.

3. **Longitudinal tracking.** Class of 2026 + 2027 + 2028 creates a time series of how technical hiring evolves. Starting later means missing this evolution.

4. **Qualitative data is unreplicable.** Salary data can be scraped from other sources. Mentor quality, project quality, team culture, and return offer rates CANNOT. This requires trust-based voluntary contribution.

### Why a CMU Student Specifically

- **You ARE the user** — you're going through this process right now
- **~400 CS students per class**, averaging 15-20 interviews each during recruiting = **6,000-8,000 interviews per cohort**
- Getting 5% participation = 300-400 structured debriefs in month 1
- **Natural viral spread** — CMU students share with friends at Stanford, MIT, Berkeley through interview prep groups

### How to Start

| Step | Timeline | What Happens |
|------|----------|-------------|
| Build structured debrief web app (5-10 min per interview) | Weeks 1-3 | Simple forms with structured fields |
| Launch in CMU CS channels during fall recruiting (Sep-Nov) | Week 4 | Immediate adoption — everyone is interviewing |
| Show aggregate insights once 50+ debriefs logged | Week 6 | "Google's ML interviews focus 60% on system design" — the hook |
| Expand to peer universities via shared recruiting pipelines | Months 3-6 | When CMU and Stanford students both interview at Google, both want the data |

### Revenue Path

1. **Year 1:** Free tool, collect data, build trust within CMU network
2. **Year 2:** Sell anonymized hiring intelligence to recruiting companies (Karat: $110M raised) and employer brand consultants
3. **Year 3:** Sell directly to companies — "Your ML intern offers are 15% below Meta for CMU talent"

### Risks & Mitigations

- **Companies send cease-and-desist** → Anonymize company-specific data, focus on aggregate patterns
- **Glassdoor/Blind builds this** → They've had years and haven't. Their user base is different (experienced professionals, not students)
- **Levels.fyi expands** → Their early-career data is thin and they don't capture qualitative dimensions

---

## 3. Debug Diary (Developer Struggle Tracking)

**a16z alignment**: #3 (AI-native developer tools)
**Data moat pattern**: Process capture — instrumenting the dark matter of software development
**Moat rating: STRONG** (strongest of all ideas if trust is established)
**Execution feasibility: 7/10** (privacy concerns lower this)

### The Opportunity

GitHub has the world's largest dataset of WORKING code. Stack Overflow has the world's largest dataset of QUESTIONS about code. **Nobody has the dataset of ATTEMPTS** — the failed approaches, wrong hypotheses, debugging paths that led nowhere, and the moment of insight that finally resolved the bug.

Developers spend **35-50% of their time debugging**. This process generates enormous data that's immediately lost. Cursor ($29.3B valuation, $500M ARR) generates code — but nobody captures the *corrections* dataset that makes all coding agents better.

### The Trojan Horse

**What users think they're getting:** A VS Code extension that detects when you're stuck (repeated failed compilations, excessive tab-switching, undo-redo cycles) and offers contextual debugging help. After the session, it generates a "struggle report" showing where you spent time and patterns in your debugging approach.

**What the tool actually produces:** The world's first structured dataset of HOW developers debug — error-to-resolution mappings, debugging pattern taxonomies, tool effectiveness data (do they go to Stack Overflow, docs, or ChatGPT? which actually unblocks them faster?), and developer skill progression data.

### Why the Moat Is Real

1. **This data literally doesn't exist anywhere.** GitHub has final code. Stack Overflow has questions. Nobody has the space between "I have a bug" and "I fixed it."

2. **IDE-level instrumentation is required.** You can't observe debugging patterns from code diffs alone. You need to be IN the IDE watching the process. This requires the user to install your tool.

3. **CMU CS students write harder code than almost anyone.** 15-213 (Computer Systems), 15-410 (OS Design), 15-451 (Algorithm Design) — the debugging data from these courses is uniquely rich because the problems are uniquely hard.

4. **Temporal irreplaceability.** How developers debug in 2026 (early AI-assisted era) vs. 2028 (mature AI) creates a one-time longitudinal dataset.

### Why a CMU Student Specifically

- CMU CS students spend enormous time debugging legendary courses — they'd love a tool that helps
- A tool built by a fellow student, open-source, is more trusted than a corporate surveillance product
- Distribute through TA recommendations and CS student channels
- The debugging data from CMU's hardest CS courses is uniquely valuable

### How to Start

| Step | Timeline | What Happens |
|------|----------|-------------|
| Build VS Code extension tracking "struggle signals" | Weeks 1-6 | Detect repeated compilations, excessive search, long pauses |
| Open-source with local-first architecture (data stays on machine unless opted in) | Week 6 | Trust is everything — transparency from day 1 |
| Deploy to 50-100 CMU CS students | Weeks 7-10 | First debugging process data starts flowing |
| Add contextual debugging suggestions powered by aggregate data | Months 3-6 | The AI layer that makes the tool genuinely useful |

### Revenue Path

1. **Year 1:** Free, open-source extension. Build trust and adoption.
2. **Year 2:** Sell aggregated debugging intelligence to AI coding tool companies (Cursor, Copilot, Codeium) — the corrections dataset that makes their tools better.
3. **Year 3:** Enterprise debugging analytics — "Your team spends 40% of debugging time on type errors preventable by TypeScript adoption."

### The Privacy Challenge (Why It's 7/10 Not 9/10)

Developers are rightly nervous about tools that watch them code. This MUST be:
- **Open-source** — full transparency about what's collected
- **Local-first** — data stays on your machine unless you explicitly opt in to sharing
- **Aggregated only** — no individual session data shared, only patterns
- **Immediately valuable** — the debugging help must be genuinely useful, not just surveillance

---

## 4. AI Prompt Versioning for Research Teams

**a16z alignment**: #4 (AI-native data stacks), #1 (Cleaning unstructured enterprise data)
**Data moat pattern**: Expert process capture — how the world's best researchers use AI
**Moat rating: MODERATE-STRONG** | Time for competitor to replicate: **2-3 years**
**Execution feasibility: 8/10**

### The Concept

"Git for prompts" designed for research teams. Version-control prompts, share prompt libraries within your lab, track which prompts produce which outputs on which models, collaboratively refine prompts for specific research tasks.

### The Data

AI labs have billions of prompts from CONSUMERS. What they don't have: structured data on how RESEARCHERS use their models — the tasks, evaluation criteria, iterative refinement, and domain-specific adaptations. This data is worth more per-prompt than consumer data by orders of magnitude.

**What you'd collect:** Prompt-response-evaluation pipelines across models × research domains, prompt evolution through iteration, cross-domain transfer patterns, model performance on real research tasks (not synthetic benchmarks).

### Why CMU

CMU NLP/ML labs (Graham Neubig, Yonatan Bisk, etc.) are among the heaviest LLM users in academia. Many labs already have ad-hoc prompt libraries in shared Google Docs. The tool replaces something they're already doing badly.

**Start:** 3-5 ML/NLP labs at CMU → expand to other top CS programs via research collaborations. MVP: VS Code extension + web dashboard. 2-3 months.

---

## 5. Office Hours Intelligence

**a16z alignment**: #17 (AI-native universities and learning systems)
**Data moat pattern**: Pedagogical process capture — what explanations work for what confusions
**Moat rating: MODERATE-STRONG** | Time for competitor to replicate: **2-3 years** (data compounds each semester)
**Execution feasibility: 9/10**

### The Concept

Replace chaotic 50+ student office hours queues with structured question submission, TA matching, wait time estimation. Students submit context (what they've tried, what error they're seeing). System triages, matches to TAs with relevant expertise, enables group sessions for similar questions.

### The Data

**The most granular "where students get stuck and what explanations work" dataset ever created.** Not just "students struggle in 15-213" but "students struggle with pointer arithmetic specifically when transitioning from Java to C, and the most effective explanation involves analogy X."

Also: TA teaching effectiveness data, curriculum design intelligence (if 80% of office hours questions in Week 7 are about the same concept, the lecture needs redesign), and learning prerequisite graphs.

### Why CMU

CMU courses like 15-213 (Intro to Computer Systems) routinely have **50+ student office hours queues**. The pain is visceral and daily. Get ONE high-volume course to adopt → near-universal adoption within that course → expand to 2-3 more per semester.

**Revenue:** Sell the "explanation effectiveness" dataset to AI tutoring companies (Khanmigo, etc.) or build your own AI tutor trained on "what a CMU TA would say when you're stuck on pointer arithmetic."

---

## 6. Student Health + Performance Correlator

**a16z alignment**: #16 (Preventive health platforms for "healthy MAUs"), #26 (Consumer health/wellness)
**Data moat pattern**: Cross-modal correlation — combining data streams nobody else can combine
**Moat rating: MODERATE-STRONG** | Time for competitor to replicate: **NEVER** (requires university data access)
**Execution feasibility: 7/10**

### The Concept

A wellness app that syncs with wearables (Oura, Apple Watch, Fitbit) AND academic systems to create the **only dataset in the world** correlating biometric data with granular academic outcomes.

**Apple Health+ launches in 2026** but has NO academic performance correlation. **Oura raised $900M** but can't access university data. You'd be first.

### The Data

Sleep patterns + HRV + exercise + meal timing + stress markers + exam scores + project deadlines + grade trajectories + social activity patterns. This three-way correlation (health × academic × social) is the holy grail for both health tech and EdTech.

### Why CMU

- 15,000+ students, many already wearing wearables
- High-pressure environment creates dramatic health-performance correlations
- CMU pioneered intelligent tutoring systems — this is the health counterpart
- **No company can get this data without a university partnership.** You ARE at the university.

### The Catch

IRB approval likely needed for correlating health + academic data. Requires faculty advisor. But this is straightforward research protocol, not UPMC-level institutional bureaucracy. Timeline: 2-4 months with a willing faculty sponsor.

---

## 7. Model Evaluation & Red-Teaming Platform

**a16z alignment**: #6 (AI infrastructure cost optimization), #2 (Cybersecurity automation)
**Data moat pattern**: Aggregated evaluation — the cross-model evaluation dataset
**Moat rating: STRONG** | Time for competitor to replicate: **2-4 years**
**Execution feasibility: 7/10** (technically complex)

### The Concept

"CI/CD for AI model evaluation." Upload a model or connect an API, define evaluation criteria, run structured test suites, compare results across models. Standardized templates (factuality, safety, bias, code generation, reasoning) plus custom evaluations.

### The Data

The most comprehensive **cross-model evaluation dataset** outside major AI labs. Not synthetic benchmarks — real evaluations by researchers for their specific use cases. Plus red-teaming data (adversarial attacks, failure modes) and model regression tracking across versions.

### Why Now

EU AI Act and NIST AI Framework create **regulatory demand** for standardized evaluation. The platform that establishes the evaluation standard has enormous leverage — analogous to how S&P became the standard for credit ratings.

### Why CMU

CMU has leading AI safety researchers (Zico Kolter, Aditi Raghunathan). Academic credibility matters — researchers share adversarial attacks only through trusted platforms. Existing tools (LM Harness, Inspect AI) are tools, not platforms. The aggregation is the moat.

---

## 8. Lab Notebook Digitizer

**a16z alignment**: #22 (Autonomous scientific labs), #23 (Industrial data capture)
**Data moat pattern**: Digitization moat — converting analog to structured digital
**Moat rating: MODERATE** | Time for competitor to replicate: **2-3 years**
**Execution feasibility: 6/10**

### The Concept

AI-powered tool that converts handwritten/PDF lab notes into structured, searchable, reproducible experiment data. **Lila Sciences raised $550M** for autonomous labs — they need historical experiment data to train on. Nobody has it in structured form.

### Why CMU

Direct access to chemistry, materials science, bio labs. ~70% of labs still use paper notebooks (only ~30% ELN adoption). You're filling a vacuum, not displacing Benchling.

### The Catch

Requires lab-by-lab adoption. Handwriting OCR + domain-specific extraction is technically challenging. But the data — structured historical experiment procedures + results — is exactly what the autonomous lab wave needs.

---

## 9. Game Playtest Analytics

**a16z alignment**: #11 (AI-powered game development)
**Data moat pattern**: Behavioral capture — what's fun, what's frustrating, what makes players quit
**Moat rating: MODERATE** | Time for competitor to replicate: **2-3 years**
**Execution feasibility: 7/10**

### The Concept

Plug-and-play analytics SDK for game prototypes. The AI gaming market is projected at **$51B by 2033**, and tools can generate games — but can't evaluate them. Nobody has structured playtest data at scale.

### Why CMU

**Entertainment Technology Center (ETC)** produces dozens of game prototypes per semester. Captive market with high-quality game design students. The playtesting data (player behavior, engagement heatmaps, frustration signals, session data) is gold for AI game dev tools.

---

## 10. GPU/Compute Job Intelligence

**a16z alignment**: #6 (AI infrastructure cost optimization)
**Data moat pattern**: Operational capture — you're the scheduler, so you see every training job
**Moat rating: STRONG** | Time for competitor to replicate: **3+ years** (requires being on clusters)
**Execution feasibility: 7/10**

### The Concept

A better job scheduler for shared GPU clusters that understands ML workloads. Predicts runtime based on model architecture, optimizes queue ordering, provides cost estimates. Solves the universal grad student complaint: "I submitted my job 3 hours ago and have no idea when it'll run."

### The Data

**The most detailed dataset of ML training characteristics in existence:** model architecture, dataset size, hyperparameters, GPU type, training time, convergence behavior, memory usage, failure modes. Not from papers (final results only) but from the FULL training lifecycle including all failed runs.

### Why CMU

CMU has some of the most heavily used GPU clusters in academia. **296 NVIDIA H100 GPUs** on the ORCHARD cluster. The Pittsburgh Supercomputing Center (PSC) with Bridges-2 and Neocortex. Every grad student has complained about SLURM.

**Start:** Build as a SLURM wrapper/extension. Students install via pip. Zero cluster-admin buy-in needed initially.

### Revenue

Sell training efficiency benchmarks to cloud providers (AWS, GCP, Azure), GPU companies (NVIDIA), and ML infrastructure startups (Modal, Anyscale, Lambda). "A Vision Transformer with X parameters on Y data typically converges in Z hours on A100s" — this doesn't exist as a structured dataset.

---

## 11. Lab Data OS (Jupyter Extension)

*Revised from previous research*

**a16z alignment**: #22 (Autonomous scientific labs), #1 (Cleaning unstructured enterprise data)
**Moat rating: STRONG** | Execution feasibility: 7/10

### Revised Strategy (Post-Audit)

Don't build a full ELN. Build a **Jupyter notebook extension** that auto-logs experiment metadata, parameters, and results. Researchers already live in Jupyter. Zero behavior change.

**Combine with DMSP compliance generator** — NSF requires Data Management Plans for all grants. Build the compliance tool → capture structured metadata about all funded research at CMU.

**Focus on materials science** — CMU's MSE department is world-class. Materials experiments are highly parameterized (temperature, pressure, composition, time). Cross-lab comparison is especially valuable here.

**Benchling moat note (corrected):** Benchling has 200K+ academic users at 7,500+ institutions. They CHOOSE not to aggregate academic data due to enterprise reputation risk, but COULD change. The moat is real but not permanent — you have a 2-3 year window.

---

## 12. Patient Recovery (PT Clinic Bypass)

*Revised from previous research*

**a16z alignment**: #16 (Preventive health platforms)
**Moat rating: MODERATE-STRONG** | Execution feasibility: 5/10

### Revised Strategy (Post-Audit)

Skip UPMC institutional bureaucracy. Partner directly with **3-5 independent PT clinics** in Pittsburgh. Build a free patient outcome tracking tool (pain scores, mobility metrics, recovery milestones). Collect structured recovery data with patient consent.

**Why it works:** PT clinics desperately need outcome tracking for insurance reimbursement. They're small enough to make decisions quickly. You generate proprietary clinical outcomes data without touching UPMC.

**Key corrections:** Pittsburgh NOT in CMS TEAM geography. PatientIQ is now 10M+ patients (not 1.4M). No precedent for CMU undergrads accessing PHDA clinical data.

---

## Final Rankings

### Ranked by MOAT STRENGTH × EXECUTION FEASIBILITY × MARKET TIMING

| Rank | Idea | Moat | Exec (1-10) | Why This Rank |
|------|------|------|-------------|--------------|
| **1** | **Agent Failure Observatory** | STRONG | 8 | $228B in agent funding, 76% failure rate, nobody captures failure data. You build the Datadog of agents. |
| **2** | **Technical Interview Intelligence** | STRONG | 9 | Easiest to build, strongest demand, most natural network effects. Launch this month. |
| **3** | **Debug Diary** | STRONG | 7 | Strongest data moat of all ideas. The "dark matter" of software development. Privacy is the gating risk. |
| **4** | **Lab Data OS (Jupyter)** | STRONG | 7 | Revised from previous research. Jupyter extension + DMSP trojan horse. Materials science focus. |
| **5** | **Office Hours Intelligence** | MOD-STRONG | 9 | Most visceral daily pain point at CMU. "Where students get stuck" data is gold for AI tutoring. |
| **6** | **AI Prompt Versioning** | MOD-STRONG | 8 | Perfect timing — every researcher struggling with prompts NOW. Expert process data AI labs don't have. |
| **7** | **GPU/Compute Job Intelligence** | STRONG | 7 | Training characteristics dataset doesn't exist. But requires cluster adoption. |
| **8** | **Model Eval / Red-Teaming** | STRONG | 7 | Regulatory tailwinds (EU AI Act). But technically complex to build well. |
| **9** | **Health + Performance Correlator** | MOD-STRONG | 7 | Only dataset correlating biometrics with academic outcomes. Needs IRB. Apple/Oura can't get this. |
| **10** | **Lab Notebook Digitizer** | MODERATE | 6 | Lila Sciences ($550M) needs this data. But handwriting OCR + domain extraction is hard. |
| **11** | **Game Playtest Analytics** | MODERATE | 7 | $51B market. ETC is captive market. But gaming analytics is niche. |
| **12** | **Patient Recovery (PT Clinics)** | MOD-STRONG | 5 | High ceiling but slow execution. PT clinic adoption takes time. |

### The Recommendation

**If you want to ship THIS MONTH and start collecting data immediately:**
→ **#2 Technical Interview Intelligence.** Trivially simple to build. Massive demand during recruiting season. Natural viral spread. The qualitative data (mentorship quality, return offer rates, team culture) can't be found anywhere else.

**If you want the highest-ceiling venture-scale outcome:**
→ **#1 Agent Failure Observatory.** The multi-agent market is $228B+ in funding and 76% of deployments fail. Debugging data for agents is as valuable as Datadog's data was for cloud infrastructure. Open-source it, seed with CMU projects, become the standard.

**If you want the strongest data moat that competitors literally cannot replicate:**
→ **#3 Debug Diary.** The debugging process data — the space between "I have a bug" and "I fixed it" — doesn't exist anywhere. If you solve the privacy/trust challenge, this is the most defensible dataset of all.

**The meta-strategy: build TWO of these in parallel.** Interview Intelligence (#2) is so fast to build that you could launch it alongside Agent Failure Observatory (#1) or Debug Diary (#3). One generates revenue signals quickly; the other builds a deep moat slowly.

---

## CMU Data Infrastructure Reference

### Data Sources You Can Access Today

| Resource | What It Is | Access |
|----------|-----------|--------|
| **LearnSphere / DataShop** | 705K+ hours of learning data, 1,466 datasets, 358K students | Free account at pslcdatashop.web.cmu.edu |
| **ESDR (Environmental Sensor Data)** | Live environmental sensor data, EPA + citizen sensors | Public REST API: esdr.cmucreatelab.org |
| **WPRDC** | Pittsburgh civic data (property, 311, crime, transit) | Open API: data.wprdc.org |
| **Argoverse 2** | 6M LiDAR frames, 20K driving scenarios, HD maps | Free download: argoverse.org |
| **ScottyLabs APIs** | CMU scheduling, directory, course data | Register at apis@cmu |
| **KiltHub** | 672+ datasets, 20K+ entries | Public: kilthub.cmu.edu |
| **SmellPGH** | Crowdsourced odor reports + weather data | CC0 license: smellpgh.org |
| **Autolab** | Open-source auto-grading, used by 5K+ CMU students | Open source: autolabproject.com |

### Programs That Grant Proprietary Data Access

| Program | Data Access | How to Get In |
|---------|------------|---------------|
| **Heinz College Capstone** | PNC clickstream, FDA FAERS, Honda telematics, PA gov databases | Enroll in or collaborate with Heinz capstone courses |
| **PA Data Impact Lab (90-780)** | Commonwealth of PA + federal government administrative databases | Heinz College course enrollment |
| **99P Labs (Honda)** | Trip info, driving behaviors, safety device usage, vehicle attributes | Through CMU capstone or direct partnership proposal |
| **CyLab IoT Initiative** | IoT security data, campus testbed, corporate partner data (AWS, Nokia, Infineon) | Contact CyLab faculty member |
| **Traffic21 / Metro21** | Smart traffic data (Surtrac), municipal partnerships | Join research projects or Smart Mobility Challenge |
| **CMU-Africa** | Satellite data, digital health data, IoT data for agriculture | Participate in Kigali campus research |

### CMU Startup Infrastructure

| Resource | What It Provides |
|----------|-----------------|
| **Project Olympus** (Swartz Center) | Startup incubation, mentoring, space |
| **McGinnis Venture Competition** | $60K in investments |
| **CMU VentureBridge** | $25K minimum pre-seed funding |
| **CTTEC** | IP commercialization (50+ spinoffs in 5 years) |
| **CMU IP Policy** | Student-created IP → student owns, CMU gets non-exclusive license, 120-day commercialization decision |

### Compute Resources

| Resource | Specs |
|----------|-------|
| **ORCHARD Cluster** | 296 NVIDIA H100 GPUs (Google Cloud partnership, 2-year pilot) |
| **PSC Bridges-2** | Petascale HPC |
| **PSC Neocortex** | Selected for NAIRR Pilot |
| **TRACE Cluster** | College of Engineering researchers |

---

## What Changed From Previous Versions

| v1/v2 Focus | v3 Focus |
|-------------|----------|
| Domain-specific data (labs, health, manufacturing) | Process data (debugging, interviewing, evaluating, prompting) |
| Required institutional access (UPMC, CERT, NREC) | Trojan horse tools anyone can build |
| Faculty advisors, IRB, institutional buy-in needed | Launch this month as a student |
| Data value in domain content | Data value in process metadata — the "how," not the "what" |
| Competitors were enterprise incumbents | Competitors are either absent or didn't think of this angle |

---

## Sources

### Market Data & Funding (2025-2026)
- Anysphere (Cursor): $29.3B valuation, $500M ARR, $2.3B Series B
- Oura: $900M raised (2025)
- Lila Sciences: $550M total funding (autonomous labs)
- Runway: $315M at $5.3B valuation (Feb 2026)
- Agent companies: 354 companies, $228B+ collectively
- Agent success rate: 24% (Deloitte)
- LangSmith: $160M raised, $1.25B valuation
- Arize AI: $131M raised
- Vega Security: $120M Series B (Feb 2026)
- AI gaming market: $3.28B (2024) → $51B by 2033
- Total AI VC 2025: $211B globally (up 85% YoY)

### a16z Research
- [Big Ideas 2026 Part 1](https://a16z.com/newsletter/big-ideas-2026-part-1/)
- [Big Ideas 2026 Part 2](https://a16z.com/newsletter/big-ideas-2026-part-2/)
- [Big Ideas 2026 Part 3](https://a16z.com/newsletter/big-ideas-2026-part-3/)
- [Fruits of the Walled Garden](https://a16z.com/fruits-of-the-walled-garden/)

### CMU Resources
- [LearnSphere / DataShop](https://pslcdatashop.web.cmu.edu/)
- [ESDR](https://esdr.cmucreatelab.org/)
- [WPRDC](https://data.wprdc.org/)
- [ScottyLabs](https://github.com/ScottyLabs)
- [KiltHub](https://kilthub.cmu.edu/)
- [CyLab](https://www.cylab.cmu.edu/)
- [Traffic21](https://www.cmu.edu/traffic21/)
- [Metro21](https://www.cmu.edu/metro21/)
- [CREATE Lab](https://www.cmucreatelab.org/)
- [CMU-Africa Research](https://www.africa.engineering.cmu.edu/research/)
- [Swartz Center / Project Olympus](https://www.cmu.edu/swartz-center-for-entrepreneurship/)
- [CTTEC Startups](https://www.cmu.edu/cttec/startups/)
- [ORCHARD Cluster](https://www.cmu.edu/computing/services/research/cloud-cluster/)
- [PSC](https://www.psc.edu/)

### Precedent Companies
- Datadog ($40B+ market cap) — observability data moat
- Cursor/Anysphere ($29.3B) — keystroke data from useful editor
- Oura ($5.2B+) — biometric data from useful ring
- Tesla ($800B+) — driving data from useful car
- Duolingo ($1B+ revenue) — learning data from useful app
- W&B (acquired $1.7B) — ML experiment data from free academic tool

### Detailed Research Files
- [Trojan Horse Tool Ideas](trojan_horse_tool_ideas.md) — 15 detailed trojan horse concepts with rankings
- [a16z 2026 Data Moat Research](a16z_data_moat_research_2026.md) — Full market analysis across all 7 a16z categories
- [CMU Data Advantages Research](CMU_Data_Advantages_Research.md) — CMU-specific datasets and infrastructure
