# Vertical SaaS Research Direction (2026)

## Executive answer
If you want one clear direction: **build vertical B2B SaaS first**, not B2C.

Reason: enterprise workflows are already adopting AI, but most firms are stuck in pilot mode and need workflow-specific systems that produce measurable ROI and compliance outcomes.[1] Vertical software also remains a recognized top cloud category with strong value concentration.[2]

## What "vertical" means here
A true vertical SaaS play has all three:
1. Narrow ICP (e.g., specialty clinics, MEP subcontractors, mid-size law firms).
2. Domain-specific workflow engine (not a generic copilot wrapper).
3. Proprietary domain data moat (events -> interventions -> outcomes).

## Ranked opportunities (vertical-only)

## 1) Healthcare Prior Authorization Orchestration (B2B)
- **ICP:** specialty clinics and physician groups with high PA volume (GI, oncology, rheumatology, cardiology).
- **Why now:** CMS final rule forces API-based prior-auth workflows with 2026/2027 compliance milestones.[3]
- **Pain evidence:** physicians still report ~39 PA requests/physician/week and ~13 staff hours/week on PA.[4]
- **Data moat:** denial reason graph by payer-plan-procedure, required documentation patterns, appeal success probabilities.
- **Moat effect:** each submission/denial cycle improves decision and packet quality.
- **Main risk:** HIPAA + payer integration complexity.

## 2) Construction Rework Intelligence (B2B)
- **ICP:** MEP subcontractors and mid-market general contractors.
- **Why now:** productivity gap remains severe; US construction productivity fell 30% (1970-2024) while broader productivity more than doubled.[5]
- **Commercial proof:** Procore reached $1.323B revenue in 2025 (+15% YoY), showing strong vertical software budget depth in construction.[6]
- **Data moat:** RFI/submittal/change-order signal + actual rework outcomes + cost/time impact labels.
- **Moat effect:** model learns project-context-specific failure signatures competitors don’t have.
- **Main risk:** messy field data and low process standardization.

## 3) Legal Intake-to-Workflow Intelligence (B2B)
- **ICP:** mid-size law firms (20+ staff) with high intake and matter triage load.
- **Why now:** legal AI adoption has accelerated sharply; Clio reports 93% AI adoption in mid-sized firms.[7]
- **Additional signal:** Thomson Reuters reports GenAI usage in legal rising from 14% (2024) to 26% (2025), with many firms lacking governance.[8]
- **Data moat:** intake quality signals, matter routing choices, drafting/review edits, matter outcomes, cycle times.
- **Moat effect:** proprietary case-type playbooks + conversion/turnaround benchmarks by practice niche.
- **Main risk:** confidentiality and model risk policy requirements.

## 4) P&C Insurance Claims/Underwriting Intelligence (B2B)
- **ICP:** regional P&C carriers and TPAs.
- **Why now:** Guidewire reported FY2025 revenue +23% and ARR above $1B, showing active modernization spend in this vertical.[9]
- **Data moat:** claim attributes, adjuster interventions, recovery outcomes, fraud/false-positive labels.
- **Moat effect:** better triage and leakage reduction from institution-specific outcome feedback.
- **Main risk:** long enterprise cycles and data-sharing friction.

## 5) Logistics Exception Autopilot (B2B)
- **ICP:** import-heavy SMB brands + 3PL operators.
- **Why now:** US logistics costs remain large ($2.3T, 8.7% of GDP) and freight volatility persists.[10][11]
- **Data moat:** lane/carrier exception events -> intervention selected -> downstream OTIF/margin impact.
- **Moat effect:** exception policy engine compounds via real intervention outcomes.
- **Main risk:** integration heterogeneity across shippers, forwarders, and ERPs.

## 6) Freelancer Tax/Compliance OS (B2C vertical, prosumer)
- **ICP:** US freelance knowledge workers selling services via platforms and direct invoices.
- **Why now:** large and AI-active freelancer base; Upwork reports 64M freelancers and $1.27T earnings contribution (2023 data point).[12]
- **Regulatory catalyst:** IRS reinstated 1099-K filing threshold to >$20,000 and >200 transactions, increasing confusion around self-reporting obligations across channels.[13]
- **Data moat:** transaction categorization corrections, deduction patterns, audit trail quality, filing outcomes.
- **Moat effect:** longitudinal user correction graph improves categorization and compliance confidence.
- **Main risk:** lower willingness to pay vs B2B and seasonality in usage.

## Direction call: B2B vs B2C
- **Default recommendation:** choose **B2B vertical** first.
- **Best first bet:** `Healthcare PA orchestration` or `Construction rework intelligence`.
- **When to choose B2C instead:** only if you can acquire users cheaply through a built-in channel (creator/freelancer communities) and can monetize with strong retention by month 3.

## Your best 2-track strategy

## Track A (primary): Vertical B2B
- Build one workflow wedge with immediate dollar ROI.
- Instrument every decision event and outcome from day one.
- Sell “time saved + denials/rework prevented + cash impact.”

## Track B (optional hedge): Vertical B2C
- Launch only after B2B wedge or as a separate thin team.
- Avoid broad consumer positioning; stay profession-specific.

## CMU execution wedge (first 90 days)
1. Recruit 5-10 design partners through CMU network + alumni for one chosen vertical.
2. Ship a metadata-first event schema: `context -> recommendation -> action -> outcome`.
3. Run a concierge+software hybrid to get ground-truth labels quickly.
4. Publish one benchmark report from pilot data (anonymized).
5. Convert 2 pilots to paid with explicit KPI contracts.

## 90-day success KPI and kill criteria
- **Success KPI:** at least one core workflow metric improves >=20% (turnaround time, denial rate, rework hours, exception resolution).
- **Kill criteria:**
  - fewer than 3 active weekly users per design partner by week 8, or
  - no measurable KPI lift versus baseline by week 12.

## Why this is the right macro posture
AI infrastructure value is concentrating fast, so generic wrappers are weak. Your edge is to own a hard-to-copy, vertical outcome dataset while incumbents are still mostly scaling from pilots.[1][2]

## Sources
1. McKinsey, *The State of AI: Global Survey 2025* (88% use AI, most still in pilots): https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai
2. Bessemer, *Cloud 100 Benchmarks 2025* (AI/sector value mix, vertical software category, multiples): https://www.bvp.com/atlas/the-cloud-100-benchmarks-report
3. CMS, *Interoperability and Prior Authorization Final Rule (CMS-0057-F)*: https://www.cms.gov/newsroom/fact-sheets/cms-interoperability-and-prior-authorization-final-rule-cms-0057-f
4. AMA, *Fixing prior auth: Nearly 40 prior authorizations a week is way too many*: https://www.ama-assn.org/practice-management/prior-authorization/fixing-prior-auth-nearly-40-prior-authorizations-week-way
5. Goldman Sachs Research, *Productivity Stagnation in Construction* (Feb 3, 2026): https://www.goldmansachs.com/insights/goldman-sachs-research/productivity-stagnation-in-construction-industry
6. Procore, *Q4 and Full Year 2025 Financial Results*: https://www.procore.com/press/procore-announces-fourth-quarter-and-full-year-2025-financial-results
7. Clio, *2025 Legal Trends for Mid-Sized Law Firms*: https://www.clio.com/about/press/clios-2025-legal-trends-for-mid-sized-law-firm-report/
8. Thomson Reuters, *GenAI adoption nearly doubles in professional services* (Apr 2025): https://www.thomsonreuters.com/en/press-releases/2025/april/from-incubation-to-integration-generative-ai-adoption-nearly-doubles-as-professional-services-reach-crossroads
9. Guidewire, *Q4 and Fiscal Year 2025 Financial Results*: https://ir.guidewire.com/news-releases/news-release-details/guidewire-announces-fourth-quarter-and-fiscal-year-2025
10. CSCMP/Kearney/Penske, *2025 State of Logistics* summary ($2.3T, 8.7% GDP): https://cscmp.org/CSCMP/CSCMP/Educate/State_of_Logistics_Report.aspx
11. U.S. DOT BTS, *Dec 2025 Freight Transportation Services Index*: https://www.bts.gov/newsroom/december-2025-freight-transportation-services-index-tsi-fell-06-november-2025-and-rose-04
12. Upwork, *Freelance Forward 2023 press release* (64M freelancers; $1.27T contribution): https://www.upwork.com/press/releases/upwork-study-finds-64-million-americans-freelanced-in-2023-adding-1-27-trillion-to-u-s-economy
13. IRS, *Form 1099-K threshold FAQs (Oct 23, 2025)*: https://www.irs.gov/newsroom/irs-issues-faqs-on-form-1099-k-threshold-under-the-one-big-beautiful-bill-dollar-limit-reverts-to-20000
