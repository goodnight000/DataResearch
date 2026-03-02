# V2 Feasibility Verification Report: 15 App Ideas

*Assessed February 2026 by the Feasibility Verification Team*
*Evaluation criteria: solo developer, 1-2 week MVP, Gen Z target, TikTok/Reels distribution*
*Methodology inherited from V1 feasibility report; scoring recalibrated with 5 dimensions*

---

## Scoring Legend

| Dimension | 1 | 3 | 5 |
|-----------|---|---|---|
| **Technical Feasibility** | Impossible in 2 weeks | Tight but achievable | Trivially buildable |
| **Stickiness** | One-time use, novelty fades | Weekly use for a few months | Daily use for months/years, habit-forming |
| **Monetization Viability** | Gen Z will never pay | Some will pay, unclear conversion | Clear free-to-paid path, proven willingness |
| **TikTok Demo Quality** | Cannot demo compellingly | Decent hook, needs explanation | Instant "wow" in under 10 seconds |

**Verdict Scale:** GREEN (build it), YELLOW (proceed with caution), RED (skip or fundamentally rethink)

---

## CREATOR'S REJECTION CRITERIA (from prior rounds)

Ideas are auto-penalized if they are:
- **One-time use** (no recurring engagement loop)
- **Dependent on subjective AI accuracy** (AI must guess something with no ground truth)
- **Overdone categories** (yet another meditation app, habit tracker, journal)
- **Lacking monetization depth** (no clear path from free to paid)

These criteria are applied ruthlessly throughout.

---

# FINANCIAL / CAREER / ADMIN

---

## 1. Deadlines -- Return/Trial/Warranty/Subscription Deadline Tracker

**Concept:** Scan receipts/emails, extract dates, get reminders before deadlines expire. Shows cumulative "money saved" from deadlines you caught.

### Scores

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Technical Feasibility | 3/5 | Receipt OCR via OpenAI Vision is reliable. Email scanning requires Mail plugin or Gmail API, both of which add weeks. Manual entry MVP is buildable in 5-7 days. |
| Stickiness | 4/5 | Deadlines are ongoing -- subscriptions renew, warranties expire, return windows close. The app stays relevant as long as you buy things. Not daily use, but weekly/monthly with high-value moments. |
| Monetization Viability | 3/5 | Free: 5 deadlines tracked. Premium: unlimited + auto-scan + analytics. $3-4/month is plausible because the app literally saves you money -- "this app saved me $847 this year" justifies the cost. But the willingness to pay for a reminder app is unproven. |
| TikTok Demo Quality | 4/5 | "I almost forgot to return this $200 jacket. This app reminded me 2 days before the window closed." Money-saving content performs extremely well on TikTok. The "money saved" counter is a shareable flex. Receipt scanning has visual demo appeal. |

### Key Technical Risks
- **Email scanning is the hard part.** Gmail API requires OAuth, server-side token management, and Google's app verification process (weeks). Apple Mail has no public API for third-party access. The "scan your emails" promise cannot be delivered in an MVP.
- **Receipt OCR** via OpenAI Vision is reliable for printed receipts but struggles with faded, crumpled, or handwritten receipts. Accuracy is "good enough" but not perfect.
- **Reminder delivery:** Local notifications are reliable but iOS can suppress them. Push notifications require a backend.
- **Fallback MVP:** Manual entry + photo of receipt + OCR date extraction. This is buildable in 5-7 days and avoids the email scanning problem entirely.

### Key Business Risks
- **Competition:** AnyList (grocery focus), Bobby (subscription tracker), Truebill/Rocket Money (subscription management with bank connection). The subscription-tracking space is crowded. The "all deadlines" angle (returns, warranties, trials, subscriptions) is broader but less focused.
- **Retention cliff:** Users who set up their deadlines may forget the app exists until a reminder fires. Low daily engagement = low visibility = easy to delete.
- **Market size:** Strong for anyone who shops online regularly (most Gen Z), but the "I need an app for this" threshold is high when Calendar reminders exist.

### RED FLAGS
- **Email scanning cannot be built in 2 weeks.** The MVP must be manual entry + receipt photo OCR. If you promise email scanning in marketing, you are overpromising.
- **Calendar app competition.** "Just set a reminder in your calendar" is the free, zero-download alternative. The delta must be large enough to justify a separate app.
- **The "money saved" metric is speculative.** Did the user actually return the item because of the reminder, or would they have remembered anyway? The metric feels good but is unprovable.

### OVERALL VERDICT: YELLOW

Solid utility with genuine recurring value -- people always have active deadlines. The "money saved" counter is a strong TikTok hook. But the MVP without email scanning is just a specialized reminder app, and the competition from Calendar + existing subscription trackers is real. Build this only if the receipt-scanning UX is genuinely delightful and the "money saved" gamification creates a habit loop that plain reminders do not.

---

## 2. CareerOS -- Comprehensive Job Toolkit (Ghost Detection as TikTok Wedge)

**Concept:** Ghost job detection as the viral entry point, expanding into: application tracker, interview prep, salary data, networking manager.

### Scores

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Technical Feasibility | 3/5 | Ghost detection (paste text + GPT analysis) is a 3-5 day build. Application tracker is another 3-5 days. Interview prep and salary data each add 3-5 days. The FULL suite is a 3-4 week build, not 1-2 weeks. MVP must be ghost detection + tracker only. |
| Stickiness | 4/5 | Job searching is a multi-month intensive activity. During an active search, users would use this daily. But once employed, usage drops to zero until the next job search. Seasonal stickiness, not perpetual. |
| Monetization Viability | 4/5 | Job seekers in active search mode have high urgency and willingness to pay. $5-8/month during a search is competitive with LinkedIn Premium ($30/month). Free: 3 ghost scans/day + basic tracker. Premium: unlimited scans + interview prep + salary benchmarks. Clear conversion path. |
| TikTok Demo Quality | 5/5 | Ghost detection is a perfect TikTok moment. "I pasted this LinkedIn job and the AI said it's been reposted 4 times with no hire -- 91% likely ghost." Outrage content + utility = viral gold. This is the V1 GhostJob concept with a bigger product wrapper. |

### Key Technical Risks
- **Ghost detection accuracy:** Same concern from V1 -- AI is making educated guesses, not verifiable determinations. No ground truth dataset. But the V1 report concluded this is manageable with disclaimers.
- **Salary data:** Where does it come from? Levels.fyi has an API (limited), Glassdoor's API is deprecated, BLS data is free but generic. Building a salary database is not a 2-week task. Could use AI to estimate salary ranges from job description text (GPT is decent at this), but accuracy is approximate.
- **Web scraping for job board data:** LinkedIn, Indeed actively block scrapers. "Paste the job description" is the only reliable input method.
- **Scope creep is the real risk.** A "comprehensive toolkit" is a 2-month build. The MVP MUST be ghost detection + basic tracker only.

### Key Business Risks
- **Seasonal usage:** Job seekers churn out when employed. LTV is capped by average job search duration (3-6 months). This means high acquisition cost relative to lifetime value unless you add features for employed users (networking, career growth).
- **LinkedIn is the gorilla.** LinkedIn Premium, LinkedIn Job Tracker, and LinkedIn's own AI features are direct competitors with 1B+ users and massive data advantage.
- **Ghost detection is the wedge, not the product.** If ghost detection alone is the product, it is the V1 GhostJob idea (already rated GREEN). The "OS" expansion adds scope risk without proportionally adding value in the MVP phase.

### RED FLAGS
- **Building the "OS" in 2 weeks is impossible.** The name implies a comprehensive suite, but the MVP will be one feature (ghost detection) with a basic tracker bolted on. If you market "CareerOS" and deliver "GhostScan + a list," users will feel misled.
- **LinkedIn's data moat is insurmountable.** LinkedIn knows who is hiring, who applied, who was hired. You have none of this data. Any feature beyond ghost detection and basic tracking will feel hollow compared to LinkedIn.
- **Interview prep via AI is a ChatGPT wrapper.** Apple may reject under Guideline 4.2 (minimum functionality) if the interview prep is just "ask GPT to give you interview questions."

### OVERALL VERDICT: YELLOW

The ghost detection wedge is GREEN (validated in V1). The "OS" expansion is where it gets dangerous. Do not build the OS. Build the ghost detector with a basic application tracker, ship it, and only expand if retention data justifies it. Calling it "CareerOS" before building the OS is a branding trap that sets user expectations you cannot meet. Recommend: ship as a focused ghost detection + tracker app under a tighter name, expand later.

---

## 3. Adulting -- Life Admin Copilot

**Concept:** Phone scripts for difficult calls, checklists by life stage (first apartment, new job, etc.), document templates, recurring reminders. Curated content, not AI-generated.

### Scores

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Technical Feasibility | 5/5 | This is a content app with reminders. No AI APIs, no external data dependencies, no backend required. SwiftUI + local storage + push notifications. The engineering is trivial. The WORK is content creation -- writing scripts, building checklists, curating templates. That is editorial effort, not engineering. 5-7 days of coding, but potentially weeks of content creation. |
| Stickiness | 3/5 | Life admin tasks are episodic, not daily. You need a phone script when you need one, not every day. Checklists are used once per life event. This creates bursty, infrequent usage -- weeks of nothing, then a day of intense use. Low daily engagement means high churn risk. |
| Monetization Viability | 3/5 | Free: basic checklists + a few scripts. Premium: full library + document templates + custom reminders. $3-5/month. But the content is static -- once you have the checklist for "first apartment," you do not need it again. The subscription must continuously deliver new value, which means continuous content creation. |
| TikTok Demo Quality | 4/5 | "I didn't know how to call my insurance company so I used this app's phone script and it literally told me exactly what to say." Relatable, specific, actionable. The "adulting is hard" meme resonates deeply with Gen Z. Individual scripts/checklists can each be a separate TikTok. |

### Key Technical Risks
- **Essentially none.** This is the lowest technical risk idea on the entire list. The risk is entirely in content quality and completeness.
- **Content creation at scale:** You need hundreds of scripts, checklists, and templates to justify a subscription. Writing, testing, and maintaining this content is an ongoing editorial effort.
- **Content accuracy:** Phone scripts for insurance claims, tax filing, medical billing, etc. need to be ACCURATE. Bad advice in a script could lead to real financial or medical harm. This is not AI hallucination risk -- it is editorial quality risk.

### Key Business Risks
- **wikiHow, Google, Reddit already exist.** "How to call your insurance company" is a Google search, not an app download. The app must provide enough value beyond a web search to justify its existence.
- **Content commoditization:** Any script or checklist you create can be copied by competitors or posted on social media for free.
- **Life stage targeting limits TAM at any given time.** Only a fraction of your audience is moving into their first apartment, starting a new job, or filing taxes at any given moment.
- **The "curated not AI" positioning is a double-edged sword.** It avoids AI accuracy issues but means you must manually create and maintain all content, which does not scale.

### RED FLAGS
- **Stickiness is the fundamental concern.** Life admin is not a daily habit -- it is a series of one-time tasks. Once you have set up your apartment, you do not need the "first apartment" checklist again for years. This conflicts with the subscription model.
- **The "phone script" concept is brilliant but narrow.** How many difficult phone calls does a person make per month? Maybe 2-3? That is not enough to sustain daily engagement.
- **Content creation is the bottleneck, not code.** A solo developer who is also the sole content creator will burn out maintaining a comprehensive content library.
- **Risk of being a "reference app" that sits unused.** Like a dictionary app -- valuable in theory, opened once a month.

### OVERALL VERDICT: YELLOW

The phone scripts concept is genuinely clever and differentiated -- nobody else is doing "here's exactly what to say when you call your landlord about a broken heater." The TikTok content writes itself. But the episodic usage pattern is a stickiness killer, and the subscription model requires continuous content creation that a solo dev may not sustain. Consider launching as a one-time purchase ($5-10) rather than subscription, or focus the subscription on a narrower vertical (e.g., "medical billing scripts only") where the content library is manageable and the pain point is intense enough to justify ongoing payment.

---

## 4. GigTax -- Side Hustle Estimated Tax Calculator

**Concept:** Manual income entry, real-time estimated tax liability, quarterly payment reminders, deduction tracker.

### Scores

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Technical Feasibility | 5/5 | Tax math is deterministic (federal brackets, SE tax, state tax). No AI, no external APIs, no scraping. SwiftUI + local storage + hardcoded tax tables + reminder notifications. Buildable in 4-6 days. This is a calculator with a good UI. |
| Stickiness | 4/5 | Side hustlers need to track income continuously and check quarterly estimates regularly. The quarterly tax deadline cycle (Jan 15, Apr 15, Jun 15, Sep 15) creates natural recurring engagement. Between deadlines, income logging keeps users returning. 58% of Gen Z has a side hustle -- the audience is enormous. |
| Monetization Viability | 4/5 | Free: basic federal estimate. Premium ($4-6/month or $30/year): state taxes, deduction optimizer, export for tax filing, multi-gig breakdown, year-over-year comparison. Tax season creates urgency that drives conversion. People will pay to avoid a tax surprise. |
| TikTok Demo Quality | 3/5 | "I made $3,200 on Etsy this month and this app instantly told me I owe $487 in taxes." Useful but not visually dramatic. Tax content does well on TikTok (FinTok is massive), but the demo is a calculator, not a spectacle. The hook is the "surprise" of how much you owe. |

### Key Technical Risks
- **Tax law accuracy is critical.** Incorrect tax estimates could lead users to underpay (IRS penalties) or overpay (lost money). Tax brackets change annually. State tax laws vary wildly. The app needs annual updates every January when new tax tables are published.
- **Disclaimer requirements:** Must clearly state "this is an estimate, not tax advice" to avoid liability. Cannot replace a CPA.
- **State tax complexity:** 50 states, each with different income tax rules, some with no income tax at all. Supporting all states in an MVP is a significant content/logic effort. MVP should start with federal only + top 10 states.
- **Self-employment tax (Schedule SE) is tricky.** The 15.3% SE tax calculation has nuances (Social Security wage base cap, 92.35% multiplier) that must be implemented correctly.

### Key Business Risks
- **TurboTax, H&R Block, and the IRS Free File program are incumbents.** But these are designed for annual filing, not ongoing quarterly estimation. The "real-time liability as you earn" angle is genuinely differentiated.
- **Seasonal engagement risk:** Tax anxiety peaks in Q1 (filing season) and around quarterly deadlines. Summer months may see low engagement.
- **Regulatory concern:** Tax-related apps may trigger extended App Store review. The financial app category flag from V1's research applies here.
- **Keeper Tax** is the closest direct competitor -- AI-powered freelancer tax app. They have raised $20M+ in funding. But Keeper focuses on expense categorization and auto-filing, not real-time liability estimation.

### RED FLAGS
- **Liability risk is real.** If your tax math is wrong and a user underpays, they face IRS penalties. You face potential lawsuits. The disclaimer must be bulletproof, and the math must be rigorously tested.
- **Annual maintenance burden.** Tax tables change every year. The app requires mandatory updates every January. Miss an update and the estimates are wrong all year.
- **"Just use a spreadsheet" objection.** The IRS publishes Form 1040-ES worksheets for free. A dedicated app needs to be significantly better than a spreadsheet to justify its existence.
- **Not inherently viral.** Tax calculators are useful but not exciting. The TikTok demo moment is weaker than most other ideas on this list.

### OVERALL VERDICT: GREEN

This is the sleeper hit of the list. The technical build is dead simple (deterministic math, no APIs, no AI). The audience is massive (58% of Gen Z has a side hustle). The pain point is acute (unexpected tax bills). The monetization path is clear (tax anxiety drives willingness to pay). The stickiness is strong (quarterly recurring engagement cycle). The TikTok demo is adequate, not spectacular, but FinTok content consistently performs well. The main risks (liability, annual maintenance, competition from Keeper) are all manageable. This is not glamorous, but it is a solid, defensible business.

---

## 5. Nudge -- Friendship Maintenance Tracker

**Concept:** Tracks last contact with people. Reminds you before friendships fade. "47 days since you talked to Sarah." Adjustable frequency per person.

### Scores

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Technical Feasibility | 4/5 | Contacts framework for importing friends, local storage for tracking, local notifications for reminders. Optional: parse call logs (CallKit does NOT expose cellular call history to third-party apps) or iMessage (not accessible). MVP is manual "I contacted this person" tap + reminders. 5-7 days. |
| Stickiness | 4/5 | Friendships are ongoing. The app creates a persistent guilt/motivation loop -- you always have someone you have not contacted in a while. The reminder cycle never ends. This has Duolingo-streak energy but for relationships. Weekly engagement at minimum. |
| Monetization Viability | 3/5 | Free: track 10 people. Premium ($3-4/month): unlimited contacts, priority levels, relationship insights, contact notes, birthday/event reminders. The value proposition is emotional ("don't lose your friends") which can drive conversion, but "a reminder to text people" is hard to charge for when a recurring Calendar event is free. |
| TikTok Demo Quality | 4/5 | "It's been 47 days since I talked to Sarah and I didn't even realize." The guilt/realization moment is emotionally compelling and deeply relatable. "I'm a bad friend" content resonates with Gen Z's anxiety about maintaining relationships. The dashboard showing neglected friendships is visually impactful. |

### Key Technical Risks
- **No automatic contact detection.** iOS does not allow third-party apps to read call logs, iMessage history, or WhatsApp message timestamps. The user must manually log each contact ("I talked to Sarah today"). This friction is the core UX challenge.
- **Contacts framework:** Can import names and phone numbers. Cannot determine recency of communication.
- **Workaround for auto-detection:** Some apps ask for notification access and parse incoming message notifications. This is fragile, privacy-invasive, and Apple could block it at any time.
- **Notification fatigue:** If the app reminds you about 15 friends you have not contacted, it becomes anxiety-inducing rather than helpful. Smart batching and prioritization are critical UX design challenges.

### Key Business Risks
- **The manual logging problem is existential.** If every contact requires a manual tap, many users will stop logging after a week. The app becomes stale with outdated data, and the reminders become meaningless. This is the classic "data entry fatigue" problem that kills personal CRM apps.
- **Competition:** Clay, Dex, Monica CRM, and UpHabit all exist in the personal CRM / relationship management space. Most have struggled with retention precisely because of the manual entry problem.
- **Emotional backlash:** "You haven't talked to Sarah in 47 days" can trigger guilt, anxiety, or sadness rather than motivation. The app could become a source of stress rather than connection.

### RED FLAGS
- **Manual logging friction will kill retention.** This is the #1 killer of every personal CRM app ever built. Dex, Monica, Clay -- all have struggled with this. Without automatic contact detection (which iOS does not allow), users must manually tap "I contacted this person" after every interaction. Most will not.
- **Overlap with idea #14 (ContactBook).** These are essentially the same concept from different angles. Nudge is the reminder layer; ContactBook is the information layer. One app, not two.
- **The "friendship guilt" angle could backfire.** Gen Z already reports high anxiety about relationships. An app that quantifies friendship neglect could worsen this anxiety rather than resolve it.
- **Reminder apps have a well-documented retention problem.** Users disable notifications, ignore the app, and eventually delete it -- the same pattern that plagues all reminder-based tools.

### OVERALL VERDICT: YELLOW

The emotional hook is strong and the TikTok demo is compelling. But the manual logging problem is a known killer for this entire app category. Every personal CRM before this one has struggled with the same friction. The app works beautifully in theory and in a TikTok demo, but breaks down in practice when users stop logging contacts after week two. Build this only if you have a genuinely novel approach to reducing logging friction (e.g., widget that shows one friend per day with a single tap to log, integration with Shortcuts to auto-log after opening a messaging app, or AI-assisted detection from notification center). Without solving the logging problem, this is another personal CRM that looks great in a demo and dies in month two.

---

# SOCIAL / WELLNESS / HEALTH

---

## 6. SleepDebt -- Cumulative Sleep Deficit Tracker

**Concept:** Tracks not just nightly sleep, but cumulative sleep debt over weeks/months. HealthKit integration. Friend competition on who has the lowest debt.

### Scores

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Technical Feasibility | 5/5 | HealthKit sleep data is well-documented and reliable. Cumulative debt is simple arithmetic (target hours - actual hours, summed over time). Friend leaderboard via Firebase is standard. Buildable in 4-6 days. No external APIs beyond HealthKit. |
| Stickiness | 4/5 | Sleep is daily. The debt metaphor creates a persistent number that users want to reduce -- like a financial debt that motivates repayment. Checking your sleep debt becomes a morning ritual. The competitive leaderboard adds social stickiness. |
| Monetization Viability | 3/5 | Free: basic debt tracking + weekly summary. Premium ($3-4/month): detailed analytics, debt payoff plan, friend leaderboards, historical trends, Apple Watch complication. Sleep is a category where people pay (Sleep Cycle charges $40/year, Pillow charges $5/month). |
| TikTok Demo Quality | 4/5 | "I've accumulated 47 hours of sleep debt this month -- that's almost two full days I haven't slept." The number is shocking and shareable. The friend competition angle ("my sleep debt is lower than yours") creates organic sharing. Health data visualizations perform well on TikTok. |

### Key Technical Risks
- **HealthKit sleep data quality varies.** Users without an Apple Watch get less accurate sleep data (iPhone motion detection is rougher). Apple Watch users get detailed sleep stages, but the target Gen Z audience may not all own Apple Watches.
- **"Sleep debt" science is debated.** Some sleep researchers argue that cumulative sleep debt does not linearly accumulate -- your body partially recovers. Presenting a raw cumulative number may be scientifically misleading. Need disclaimers.
- **Friend leaderboard requires Firebase backend.** Adds complexity but is well-documented (2-3 days).

### Key Business Risks
- **Sleep Cycle, Pillow, AutoSleep are established.** The sleep tracking category is mature. Differentiation is the "debt" metaphor, which is novel but could be copied by incumbents in an update.
- **Apple's native Sleep app is improving.** Every iOS update adds more sleep features. Apple could add a "sleep debt" metric natively, killing the app's differentiation overnight.
- **The competitive leaderboard could promote unhealthy behavior.** If users compete to have the lowest sleep debt, they might oversleep or misrepresent data. Social competition around health metrics has documented negative effects.

### RED FLAGS
- **Single-metric app risk.** The entire app is one number (cumulative sleep debt). Once users see their number, what keeps them coming back? The number changes daily, but the interaction is thin. Risk of becoming a "check and close" app with 10-second sessions.
- **Apple Watch dependency for accuracy.** Without Apple Watch, sleep data is less reliable, and the debt calculation becomes approximate. This limits the effective audience.
- **The debt metaphor could cause anxiety.** "You owe 47 hours of sleep" sounds stressful. Users who cannot improve their sleep (parents, shift workers, students during finals) may find the app demoralizing.

### OVERALL VERDICT: YELLOW

Technically trivial, strong daily engagement hook via the debt metaphor, and the friend competition adds virality. But it is a single-metric app in a crowded sleep category, and the "debt" number could easily become a feature inside an existing sleep app rather than a standalone product. The TikTok demo is strong ("look at my horrifying sleep debt"). Build this if you can make the debt metaphor feel genuinely motivating (not guilt-inducing) and the friend competition genuinely fun (not toxic). Consider bundling with LifeWrapped (#12) as a broader health data visualization play.

---

## 7. FocusQuest -- Focus Timer as Solo RPG

**Concept:** Focus sessions = XP and loot. Character classes, skill trees, quest narratives. Deep progression system.

### Scores

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Technical Feasibility | 3/5 | The timer is trivial. The RPG system is the scope risk. Character classes, skill trees, quest narratives, loot tables, progression curves -- this is game design, not app development. A minimal version (XP + levels + basic loot) is 7-10 days. A "deep progression" system with branching skill trees and quest narratives is 3-4 weeks minimum. The MVP must be ruthlessly scoped. |
| Stickiness | 5/5 | This is the stickiest idea on the entire list. RPG progression systems are the most proven retention mechanic in all of software. Skill trees, loot anticipation, level-ups, quest completion -- these are the same mechanics that keep people playing games for thousands of hours. Applied to focus sessions, this could create genuinely addictive productivity. |
| Monetization Viability | 5/5 | Free: one character class, basic progression. Premium ($4-6/month): additional classes, cosmetic loot, expanded skill trees, quest lines, stat tracking. This is the exact monetization model that makes mobile games billions. Cosmetic purchases + progression gating is the most proven mobile monetization model in existence. Battle passes, seasonal content, limited-time quests -- the playbook is well-established. |
| TikTok Demo Quality | 5/5 | "I studied for 3 hours and my mage leveled up and unlocked a legendary staff." The visual payoff of character progression, loot drops, and skill tree unlocks is inherently screen-recordable. RPG aesthetic + productivity = novel combination that stands out. The "show off my character build" angle creates organic sharing. |

### Key Technical Risks
- **Scope is the enemy.** "Deep progression" means designing balanced skill trees, writing quest narratives, creating art assets for loot/characters, tuning XP curves. This is game design, and bad game design kills games. A solo dev trying to build a balanced RPG progression system in 2 weeks will produce something shallow that feels unfinished.
- **Art assets:** Character classes, loot items, environments -- these need visual representation. Either invest in pixel art / vector art (time-consuming) or use a minimal/abstract aesthetic (risk of looking cheap). AI-generated art could work for placeholder assets.
- **Progression balancing:** If XP is too easy, users reach max level in a week and churn. If too hard, they feel unrewarded and churn. Balancing requires playtesting and iteration, which is hard to do pre-launch.
- **Dynamic Island / Live Activities:** A focus timer with RPG elements on the Dynamic Island (showing your character's progress in real-time) would be a killer differentiator and is technically straightforward.

### Key Business Risks
- **Forest and Focus Friend own the "gamified focus" space.** Forest has 10M+ downloads. Focus Friend went viral. But neither has DEEP progression -- Forest plants trees (simple), Focus Friend has basic creature evolution. FocusQuest's RPG depth is the differentiator.
- **V1's FocusCreature (rated GREEN) is the simpler version of this idea.** FocusQuest is the ambitious version. More upside but more execution risk.
- **Sustainability of content.** Once users complete all quests and unlock all loot, what keeps them engaged? Live-service games solve this with seasonal updates, but that is an ongoing content burden for a solo dev.

### RED FLAGS
- **Scope creep will kill the MVP timeline.** A solo dev saying "deep progression with skill trees and quest narratives" in 2 weeks is fantasy. The MVP must be: one character class, linear progression (XP + levels), simple loot drops, no branching narratives. The "deep" part comes in updates.
- **Game design is a different skill than app development.** Designing a balanced, compelling RPG progression system requires game design expertise. A bad progression system (too grindy, too shallow, unbalanced) will feel worse than no progression at all.
- **The "productivity RPG" niche is emerging.** Habitica has existed for years (RPG-ified habits) with moderate success but never broke through to mainstream. The focus-timer-specific angle may have more mainstream appeal, but Habitica's trajectory is cautionary.

### OVERALL VERDICT: GREEN

Highest stickiness and monetization potential on the entire list. The RPG progression model is the most proven retention and monetization mechanic in mobile software, and applying it to focus sessions is a genuinely novel intersection. The TikTok demo is outstanding -- character builds, loot drops, and level-ups are inherently shareable. The risk is entirely in scope management. **The MVP must be ruthlessly minimal:** one character class, linear XP/levels, simple loot table, basic timer. Ship that in 7-10 days, then layer in depth (more classes, skill trees, quests) in updates guided by retention data. This is the V1 FocusCreature concept with dramatically more monetization depth and long-term stickiness.

---

## 8. Capsule -- Time Capsules with Friends

**Concept:** Lock photos/messages/predictions with friends. Set a future open date. Nobody can peek. Open together on the future date.

### Scores

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Technical Feasibility | 4/5 | Photo/message storage + date-locked reveal. Firebase/Supabase for storage and auth. Client-side encryption to prevent peeking (including by you, the developer). Shareable invite links. Buildable in 7-10 days. The "lock" mechanic is simply withholding decryption keys until the target date. |
| Stickiness | 2/5 | This is the critical weakness. Users create a capsule, then have NOTHING to do until the open date (weeks/months/years away). There is no daily interaction. The app sits dormant between creation and opening. The only engagement is the open event itself. This is fundamentally episodic, not habitual. |
| Monetization Viability | 2/5 | Free: 3 capsules. Premium: unlimited capsules, video support, larger groups, premium themes. But how much will people pay monthly for an app they open twice (create and reveal)? The interaction frequency cannot justify a subscription. One-time capsule purchase ($1-2) might work but limits revenue. |
| TikTok Demo Quality | 4/5 | "We made a time capsule 6 months ago and just opened it -- we had NO idea how much would change." The reveal moment is emotionally powerful and highly shareable. But you need to wait 6 months to film that TikTok. The CREATION demo is much weaker ("look, I'm putting photos in a digital box"). |

### Key Technical Risks
- **Storage costs at scale.** Photos and videos require significant storage. Firebase Storage free tier is 5GB. At 500K users with 5 photos each = ~25TB. Cloud storage at that scale is $500-2,000/month minimum.
- **The "no peeking" guarantee is a trust problem.** How do users know you (the developer) cannot access their capsules? End-to-end encryption is the answer, but implementing it correctly is non-trivial. If you mess it up and someone's private messages leak, the app is dead.
- **Notification reliability for open dates.** If a capsule is set to open in 6 months, will the user still have the app installed? Will push notifications still be enabled? The open event is the entire value, and if the user misses it, the experience is ruined.

### Key Business Risks
- **Usage gap is fatal for retention metrics.** App Store algorithms favor apps with daily engagement. An app that users open twice (create, then reveal months later) will have terrible retention numbers, poor App Store ranking, and high uninstall rates.
- **Competition:** Bttly, Time Capsule apps, even Instagram's "Memories" feature. The concept has been attempted many times with limited success, precisely because of the engagement gap.
- **The reveal moment depends on ALL participants still having the app.** If one friend deletes the app before the open date, the shared experience is broken. This is a slow-motion version of the network effect problem.

### RED FLAGS
- **The engagement gap is the killer.** No daily or weekly interaction = no habit = no retention = no subscription revenue. This is structurally a one-time-use app disguised as a recurring concept.
- **The best TikTok content (the reveal) cannot be created for months after download.** This breaks the TikTok marketing flywheel. You cannot show "before and after" content if the "after" is 6 months away.
- **Storage costs grow linearly with users** and capsules are retained indefinitely (you cannot delete them before the open date). This creates an ever-growing cost burden with no corresponding revenue from dormant users.
- **Directly violates the creator's rejection criteria: one-time use.** Creating a capsule is a one-time action. Opening it is a one-time action. There is no recurring engagement loop between these events.

### OVERALL VERDICT: RED

The reveal moment is emotionally powerful, but the engagement gap between creation and reveal is fatal. This is structurally a one-time-use app (create, wait months, open) with no daily or weekly interaction loop. Storage costs grow indefinitely, retention metrics will be terrible, and the TikTok marketing flywheel is broken because the best content requires months to produce. This directly conflicts with the creator's stated rejection criteria against one-time use apps.

---

## 9. TapTrack -- NFC Habit Tracker

**Concept:** Physical NFC tags on objects. Tap phone to tag to log a habit. Widget shows progress. Streaks.

### Scores

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Technical Feasibility | 5/5 | Core NFC framework is well-documented. Read/write NFC tags is straightforward. Widget (WidgetKit) for progress display is standard. Streaks + local storage (SwiftData) is trivial. No backend needed. 5-7 days. V1 research explicitly flagged NFC apps as high-novelty, achievable builds. |
| Stickiness | 3/5 | Habit trackers live or die on daily engagement, and TapTrack's physical tap mechanic could help (tangible action > tapping a screen). But habit trackers are the most churned app category on iOS. Streaks help, but streak fatigue is documented (Duolingo). The NFC novelty fades after the first week. |
| Monetization Viability | 2/5 | Free: 3 habits. Premium ($2-3/month): unlimited habits, advanced analytics, custom widgets, streak recovery. But habit trackers have the lowest willingness-to-pay of any productivity category. Streaks Pro charges $2/month and struggles. The NFC angle adds novelty but not monetary value. Alternatively: sell NFC tag packs through the app (physical product revenue), but that requires e-commerce logistics. |
| TikTok Demo Quality | 5/5 | The physical tap is a PERFECT TikTok moment. "I tap my water bottle every time I drink, and my phone tracks it automatically." The physicality of NFC is inherently video-friendly. Most people have never seen a non-Apple-Pay NFC interaction. V1 research rated NFC apps as "very high" viral potential because physical demos are engaging. |

### Key Technical Risks
- **NFC tag availability.** Users need to buy NFC tags separately. NTAG215 stickers cost ~$0.50 each on Amazon, but this is an extra purchase step that creates friction. The app should work WITHOUT NFC tags too (screen-tap fallback), with NFC as the premium physical experience.
- **iPhone NFC limitations.** iPhones can read NFC tags in the background (since iPhone XS), but WRITING to NFC tags requires the app to be open. Reading is the primary interaction and works seamlessly.
- **Tag placement UX.** Where do users put the tags? On a water bottle, gym bag, toothbrush, medication? The app needs to guide setup clearly, or users will buy tags and not know what to do with them.
- **Older iPhone support.** NFC background tag reading requires iPhone XS (2018) or later. This covers most Gen Z phones but not all.

### Key Business Risks
- **Habit tracker fatigue.** This is the most overdone app category on the App Store. Hundreds of habit trackers exist. Streaks, Habitica, HabitBear, Done, Productive, Atoms, Grow -- the list is endless. The NFC angle is novel but the CATEGORY is saturated.
- **The NFC novelty wears off.** After the first week, tapping a physical tag to log a habit feels the same as tapping a button on a screen. The friction is slightly different but the experience converges. The differentiation is aesthetic, not functional.
- **The creator specifically flagged "overdone categories" as a rejection criterion.** Habit tracking is arguably the single most overdone category in iOS productivity apps.

### RED FLAGS
- **This is a habit tracker.** The creator's rejection criteria explicitly call out "overdone categories." Habit tracking is the textbook overdone category. The NFC gimmick is novel for a TikTok demo but does not fundamentally change the product category.
- **NFC tags as a requirement creates friction.** Users must buy physical tags, stick them on objects, and program them. This is fun for tech enthusiasts but alienating for casual users. Without tags, it is just another habit tracker with a widget.
- **Monetization ceiling is very low.** Habit tracker premium tiers rarely exceed $2-3/month, and conversion rates are poor. The TAM for "people willing to pay for a habit tracker + buy NFC tags" is small.
- **Stickiness data from existing habit trackers is grim.** Average habit tracker retention at 90 days is under 10%. NFC novelty does not solve the fundamental behavioral problem that people abandon habit tracking.

### OVERALL VERDICT: YELLOW

The TikTok demo is outstanding -- physical NFC taps are inherently viral and novel. But underneath the NFC novelty, this is a habit tracker, which is the most oversaturated and high-churn category on the App Store. The NFC angle is a distribution advantage (great TikTok content), not a retention advantage (tapping a tag is not stickier than tapping a screen after week one). Build this only if you treat NFC as the marketing hook but invest the real design effort into solving the habit tracker retention problem that every competitor has failed to crack. If you cannot solve retention, the TikTok downloads will convert to uninstalls within 30 days.

---

## 10. SideQuest -- Daily Real-Life Micro-Challenges

**Concept:** Daily challenges that break your comfort zone. Community shows how others completed the challenge. Filmable = UGC pipeline.

### Scores

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Technical Feasibility | 3/5 | Daily challenge delivery is trivial (local or server-side). The UGC community (photo/video submissions, feed, moderation) is the scope risk. A basic version (daily challenge + photo submission + simple feed) needs Firebase Storage + Firestore + moderation tools. 10-14 days for MVP. The moderation requirement (App Store Guideline 1.2) adds mandatory complexity. |
| Stickiness | 3/5 | Daily challenges create a recurring engagement loop. But "comfort zone" challenges have a burnout curve -- users who are introverted or anxious (a large portion of Gen Z) may find daily challenges stressful rather than fun. The UGC feed adds social stickiness (see what others did), but requires critical mass of contributors. |
| Monetization Viability | 3/5 | Free: daily challenge + view community. Premium ($3-5/month): challenge history, custom difficulty, challenge streaks, exclusive challenges, badges. The social/community angle could justify subscription. Alternatively, brand-sponsored challenges (e.g., "Nike challenge: run a mile and film it") for B2B revenue, but that requires a sales team. |
| TikTok Demo Quality | 5/5 | This IS a TikTok content engine. Each daily challenge is a potential TikTok video. "The app told me to compliment 5 strangers today -- here's what happened." The UGC pipeline means users create marketing content for you. This is the most TikTok-native idea on the list. |

### Key Technical Risks
- **Content moderation is mandatory and hard.** App Store Guideline 1.2 requires report/block mechanisms for any UGC. At scale, you need automated moderation (OpenAI moderation API, or Google's Content Safety API) plus human review. A solo dev cannot moderate thousands of daily submissions manually.
- **Challenge quality and safety.** "Break your comfort zone" challenges could range from wholesome ("talk to a stranger") to dangerous ("do something you're scared of on a highway"). You are liable for the challenges you generate. Legal exposure if someone gets hurt doing a challenge.
- **UGC storage costs.** Photos and videos from thousands of users = significant Firebase Storage costs. Video is especially expensive (a 30-second video is ~15MB).
- **Cold start for community feed.** The community feed is empty on day one. Without submissions to browse, the social feature feels broken. You need to seed content.

### Key Business Risks
- **The UGC moderation burden scales linearly.** More users = more submissions = more moderation work. This is explicitly flagged in V1 research as Tier 3 (risky for 2 weeks) -- "anything requiring user-generated content moderation at scale."
- **Challenge burnout.** Users who accept a daily challenge for 2 weeks straight will likely burn out, especially on "comfort zone" challenges that require social interaction or public acts. The churn curve for daily-challenge apps is steep.
- **Liability for challenge outcomes.** If a challenge leads to injury, harassment, or other harm, you face legal exposure. "The app told me to do it" is a real liability concern.
- **Competition:** Dare apps, truth-or-dare games, and daily prompt apps exist but none have achieved massive scale. The category has been attempted and has not produced a breakout hit.

### RED FLAGS
- **UGC moderation at scale is a solo-dev killer.** The V1 research explicitly places UGC moderation apps in Tier 3 (risky for 2 weeks). You cannot automate moderation perfectly, and a single offensive submission that goes unmoderated can get your app pulled from the App Store.
- **Safety liability is serious.** If someone films themselves doing a dangerous challenge inspired by your app and gets hurt, you face both legal and PR risk. "Comfort zone" is vague enough to encompass genuinely dangerous activities.
- **The TikTok content pipeline is a double-edged sword.** Users filming challenges creates great marketing, but it also creates situations where people do increasingly extreme things for views. This is the same dynamic that created TikTok's "challenge culture" problems (Tide Pod challenge, etc.).
- **Challenge freshness requires continuous content creation.** You need a new compelling challenge every day, indefinitely. This is an editorial treadmill that never stops.

### OVERALL VERDICT: YELLOW

The TikTok synergy is the strongest of any idea on this list -- the app literally generates TikTok content as its core loop. But UGC moderation, safety liability, and the editorial treadmill of daily challenge creation are serious operational burdens for a solo dev. The cold start problem for the community feed and the challenge burnout curve further complicate retention. Build this only if you start with a NO-UGC version (daily challenge + personal completion tracking, no community feed) and add the community layer only after reaching enough users to ensure the feed is not empty. The UGC community is the vision, but the MVP should be a solo challenge tracker.

---

# PRODUCTIVITY / LIFESTYLE / STUDENT

---

## 11. GradeGuard -- Grade Calculator + "What Do I Need on the Final"

**Concept:** Enter grades and weights. Calculate current grade. Answer "what do I need on the final to get an A." Recurring every semester.

### Scores

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Technical Feasibility | 5/5 | Pure deterministic math. No APIs, no AI, no backend. SwiftUI + local storage. Weighted average calculations and reverse-solving for target grades. A competent dev builds this in 2-3 days. This is the simplest app on the entire list. |
| Stickiness | 3/5 | Students use this actively during the semester (check grades after each assignment), with a peak during finals. But usage is zero during summer and winter breaks. Semester-driven engagement: high for 4 months, dead for 2 months, repeat. Recurring but seasonal. |
| Monetization Viability | 3/5 | Free: basic grade calculation for one class. Premium ($2-3/month or $10/semester): unlimited classes, GPA tracker, semester-over-semester trends, "what if" scenario planning, transcript builder. Students will pay during finals desperation. $10/semester pricing aligns with usage patterns. |
| TikTok Demo Quality | 5/5 | "I need a 94% on the final to keep my A -- this app just ruined my day." The emotional reaction to seeing the number is perfect short-form content. Every student has Googled "what do I need on my final." The answer, presented dramatically, is instant TikTok gold. Finals season content is cyclical and reliable. |

### Key Technical Risks
- **Literally none.** This is arithmetic with a good UI. The only "risk" is building something too simple to justify being an app (App Store Guideline 4.2: minimum functionality). Adding features like GPA tracking, multi-semester history, and "what if" scenarios should clear this bar.

### Key Business Risks
- **GradeCalc and similar apps already exist.** This is not a new concept. Multiple grade calculators are on the App Store. But most are old, ugly, and ad-infested. A clean, modern SwiftUI version with good TikTok marketing could capture the market.
- **Seasonal usage means seasonal revenue.** Subscriptions churn over summer break. Semester-based pricing ($10/semester) may be more appropriate than monthly.
- **TAM is limited to students.** Once someone graduates, the app is permanently useless. The audience constantly churns out (graduation) and must be continuously replenished (new freshmen). This is a treadmill, not a flywheel.
- **Web calculators are free.** "Final grade calculator" websites exist and require no download. The app must offer enough value beyond a web calculator (multi-class tracking, persistence, notifications when grades are posted) to justify a download.

### RED FLAGS
- **This is a calculator.** The creator's rejection criteria mention "lacking monetization depth." A grade calculator has a low ceiling for premium features. How much can you charge for arithmetic? The $2-3/month subscription is plausible during finals season but hard to justify year-round.
- **Seasonal revenue volatility.** Revenue spikes in April-May (finals) and November-December (finals), and craters in June-August. Subscription-based revenue models struggle with this pattern.
- **Student audience has the lowest willingness to pay of any demographic.** They are price-sensitive, ad-tolerant, and accustomed to free tools.
- **Graduation churn is permanent.** Every May, you lose ~25% of your user base permanently. You must acquire new students every fall to maintain revenue.

### OVERALL VERDICT: GREEN

Dead-simple technical build (2-3 days), outstanding TikTok demo moment (finals anxiety is universal), and genuinely recurring seasonal usage. Yes, it is "just a calculator," but the "what do I need on the final" moment is so emotionally charged and so universally experienced that TikTok distribution could drive massive downloads. The monetization ceiling is real -- this is not a $10M/year app. But as a portfolio piece that costs almost nothing to build and maintain, with reliable seasonal TikTok content every finals period, this is a strong low-risk addition. Use semester-based pricing ($10/semester or $15/year) instead of monthly to align with actual usage patterns.

---

## 12. LifeWrapped -- Monthly Spotify-Wrapped-Style Reports from HealthKit/Calendar Data

**Concept:** Monthly reports presenting HealthKit + Calendar data in a beautiful, shareable, Spotify-Wrapped-style format. Objective data, not AI interpretation.

### Scores

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Technical Feasibility | 4/5 | HealthKit data access is straightforward. Calendar data (EventKit) is straightforward. The CHALLENGE is the design -- Spotify Wrapped's appeal is 90% visual design and 10% data. Beautiful animated cards, smooth transitions, shareable image generation -- this requires strong UI/animation skills. SwiftUI can do it, but "Wrapped-quality" design takes time. 7-10 days. |
| Stickiness | 2/5 | Monthly reports mean monthly usage -- at best, users open the app once a month when the report drops. Between reports, there is zero reason to open the app. This is the Capsule problem (idea #8) on a shorter timescale. 12 interactions per year is not a habit. |
| Monetization Viability | 2/5 | Free: basic monthly report. Premium ($3-4/month): detailed breakdowns, shareable cards, year-in-review, custom time periods. But paying monthly for something you use monthly feels like a bad deal. Annual pricing ($15-20/year) makes more sense but limits revenue. |
| TikTok Demo Quality | 5/5 | Shareable health data cards are PERFECT for TikTok/Instagram Stories. "My January wrapped: I walked 180 miles, slept 6.2 hours average, had 47 meetings." The Wrapped format is universally understood and inherently shareable. This is designed for social sharing. |

### Key Technical Risks
- **Design quality is the make-or-break.** If the reports look like a health dashboard, nobody shares them. If they look like Spotify Wrapped, everyone shares them. This is a design challenge, not an engineering challenge. A solo dev who is not a strong visual designer may struggle to hit the quality bar.
- **HealthKit data varies by device.** Apple Watch owners get rich data (heart rate, workouts, sleep stages). iPhone-only users get steps and some sleep data. The reports need to gracefully handle sparse data without looking empty.
- **Calendar access (EventKit) is straightforward but some users have sparse calendars.** If a user does not use Apple Calendar, the calendar portion of the report is empty.
- **Shareable image generation:** Creating beautiful shareable card images from SwiftUI views is doable but requires careful rendering. UIGraphicsImageRenderer or ImageRenderer (iOS 16+).

### Key Business Risks
- **Spotify Wrapped works because Spotify has 12 months of rich, emotionally resonant data (your music taste).** HealthKit data is less emotionally interesting. "You walked 12,000 steps on average" is less shareable than "Your top artist was Billie Eilish." The data needs creative presentation to be interesting.
- **Competition from Apple itself.** Apple's Health app already shows trends and summaries. Every iOS update adds more data visualization. Apple could release their own "Health Year in Review" feature.
- **Monthly frequency kills subscription economics.** The LTV of a user who interacts once a month is very low. High churn between months.

### RED FLAGS
- **Monthly usage frequency cannot support a subscription business.** Users interact with the app 12 times a year at most. This is closer to "one-time use" (each monthly report is a one-time view) than daily engagement. Directly conflicts with the creator's rejection criteria.
- **The "Wrapped" format is being commoditized.** Banks, fitness apps, and other services are all doing "your year in review" now. The format is becoming cliche.
- **HealthKit data is not emotionally resonant enough.** Spotify Wrapped works because music is deeply personal and identity-forming. "Your average resting heart rate was 68 bpm" does not hit the same. The creative challenge of making health data feel personal and shareable is substantial.
- **This is a feature, not a product.** "Monthly health summary" is a feature that any health app could add. It does not justify a standalone app with a subscription.

### OVERALL VERDICT: RED

The TikTok shareability is excellent, but everything else is problematic. Monthly usage frequency cannot support a subscription. The Wrapped format is being commoditized. HealthKit data lacks the emotional resonance of music data. And "monthly health summary" is a feature that Apple or any health app could trivially add. This is a beautifully shareable novelty that users open 12 times a year -- directly conflicting with the creator's rejection of one-time-use apps. Consider this as a FEATURE inside another app (e.g., SleepDebt's monthly report) rather than a standalone product.

---

## 13. WardrobeLog -- Track Daily Outfits via Photo

**Concept:** Photo of outfit each day. Over time: cost-per-wear, items you never wear, wardrobe analytics, outfit calendar.

### Scores

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Technical Feasibility | 4/5 | Camera capture + local photo storage + manual tagging of items + cost-per-wear arithmetic. SwiftUI + SwiftData + Camera. No external APIs for core features. Optional: AI outfit tagging via OpenAI Vision (adds 1-2 days). 7-10 days for MVP with manual tagging. |
| Stickiness | 4/5 | Daily outfit photos create a daily habit loop -- same mechanic as a photo journal but with utility. The analytics improve with more data, creating a snowball effect. "Cost per wear" becomes more meaningful the longer you use the app. Fashion-conscious Gen Z users (a large segment) would find this genuinely useful. |
| Monetization Viability | 3/5 | Free: basic outfit logging + 30-day history. Premium ($3-5/month): full analytics, cost-per-wear dashboard, "what haven't I worn" alerts, wardrobe value calculator, outfit suggestions based on history. Fashion is a category where Gen Z spends heavily and cares deeply. Willingness to pay is higher than for a generic tracker. |
| TikTok Demo Quality | 4/5 | "I tracked every outfit for 3 months and this jacket cost me $0.47 per wear while this dress cost me $85 per wear because I wore it once." The cost-per-wear reveal is surprising and shareable. Fashion content is among the top-performing categories on TikTok. The outfit calendar visual is aesthetically appealing. |

### Key Technical Risks
- **Photo storage at scale.** Daily full-resolution outfit photos = ~3-5MB each = ~150MB/month per user. At 500K users, that is 75TB/month of new photos. If stored locally, fine (user's device). If cloud-synced, extremely expensive. Local-first with iCloud sync is the only viable approach.
- **Manual tagging friction.** Users must tag which items they are wearing in each photo (shirt: $40, pants: $60, shoes: $120). This manual step is tedious. AI auto-tagging via OpenAI Vision could help but adds cost and is imperfect.
- **Outfit repeat detection.** Detecting when someone wears the same item in different outfits requires either manual tagging or AI image analysis. Manual tagging is reliable but tedious. AI detection is approximate.

### Key Business Risks
- **The daily photo habit is the core risk.** Will people actually take a full-body outfit photo every single day? This requires a mirror, decent lighting, and 30 seconds of effort. Some fashion-conscious users will love this; most will do it for a week and stop.
- **Competition:** Acloset, Cladwell, YourCloset, GetWardrobe -- the wardrobe tracking category exists but none have achieved mainstream traction. This is either a signal that the market is underserved or that the concept does not resonate broadly.
- **Niche audience.** Wardrobe analytics appeals strongly to fashion-conscious users but may not resonate with the broader Gen Z audience. The TAM is real but narrower than health or productivity.

### RED FLAGS
- **Daily photo habit requires high motivation.** The drop-off rate for "take a photo every day" apps is steep. Day 1: exciting. Day 14: chore. Day 30: forgotten. This is the same problem that kills photo journals, food tracking apps, and other daily-photo-input apps.
- **Cost-per-wear requires honest cost input.** Users must enter what they paid for each item. Many will not remember, will not bother, or will not want to confront how much they spend on clothes.
- **The category has been attempted without breakout success.** Multiple wardrobe apps exist with limited traction. The "no one has cracked this" problem may indicate a fundamental market issue, not an opportunity.
- **Storage costs if cloud-synced are prohibitive.** Must be local-first, which means losing data if the user changes phones (unless iCloud synced, which has size limits).

### OVERALL VERDICT: YELLOW

The cost-per-wear insight is genuinely novel and highly TikTok-shareable. Fashion content performs exceptionally well on social media. But the daily-photo-logging habit is a proven retention killer, the category has been attempted without breakout success, and the audience is narrower than most other ideas on this list. Build this only if you are confident in the fashion-focused Gen Z audience AND can make the daily photo step feel effortless (one-tap photo from widget, auto-detect items via AI, minimal manual input). The "after 3 months" reveal content is outstanding, but getting users to 3 months is the hard part.

---

## 14. ContactBook -- Personal CRM for Social Life

**Concept:** Remember context about everyone. Tags, notes, conversation history, relationship timeline. Search by attributes ("who told me about that restaurant").

### Scores

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Technical Feasibility | 4/5 | Contacts framework for importing names. Local database (SwiftData) for notes, tags, metadata. Search/filter by attributes. Optional: AI-powered "smart search" (OpenAI for natural language queries). 5-7 days for MVP. |
| Stickiness | 3/5 | Users who actively maintain the CRM will use it frequently. But the manual data entry burden is extreme. Every social interaction requires opening the app and logging details. Realistically, most users will enter data enthusiastically for a week and then stop. |
| Monetization Viability | 2/5 | Free: 20 contacts. Premium ($3-5/month): unlimited contacts, smart search, relationship analytics, export. Personal CRM apps (Clay, Dex) charge $10-20/month but target professionals, not Gen Z social life. Gen Z willingness to pay for a contact notebook is very low. |
| TikTok Demo Quality | 3/5 | "I forgot who told me about that restaurant so I searched my app and found it was Jake from that party in October." Useful but not visually exciting. The demo is a search bar returning a result. Not the kind of content that stops a scroll. |

### Key Technical Risks
- **Same manual entry problem as Nudge (#5).** Without automatic context capture, every piece of information must be manually typed by the user. This is the known killer of every personal CRM app.
- **Overlap with Nudge (#5) is near-total.** Nudge = reminders to contact people. ContactBook = notes about people. These are the same app. Building both is redundant.
- **Search quality.** "Who told me about that restaurant" requires either precise tagging (user-maintained) or AI semantic search (expensive, potentially inaccurate). The value proposition hinges on search quality.

### Key Business Risks
- **Clay ($10/month), Dex ($12/month), Monica (free/self-hosted) are direct competitors.** Clay raised $8M and targets professionals. Dex is popular among networking-heavy users. Both struggle with retention due to the manual entry problem -- and they target people who are MOTIVATED to maintain relationships professionally. Gen Z social use is even less motivated.
- **"Just use the Notes app" objection.** Many people already keep notes about people in their phone's Notes app or in the contact's "Notes" field. The delta between a dedicated CRM and existing tools must be large.

### RED FLAGS
- **Manual data entry kills every personal CRM.** This is the same fundamental problem as Nudge (#5), and the graveyard of personal CRM apps is large. Clay, Dex, Monica, Hippo, Covve, FullContact -- all have struggled with the same issue. If the incumbents with millions in funding cannot solve the data entry problem, a solo dev MVP will not solve it either.
- **Near-duplicate of Nudge (#5).** The creator should pick one or merge them. They cannot both exist as separate apps.
- **Gen Z is the wrong audience for a CRM.** CRM tools appeal to networkers, salespeople, and professionals who manage hundreds of relationships. Gen Z manages their social life through Instagram DMs, Snapchat, and group chats. A structured database of friends feels sterile and over-engineered for social relationships.
- **The search use case ("who told me about X") is rare.** How often does someone need to search their social contacts by attribute? Once a month? Less? The core use case is too infrequent to build a daily habit.

### OVERALL VERDICT: RED

This is the same idea as Nudge (#5) from a different angle, and it inherits all of Nudge's problems (manual data entry, personal CRM graveyard, reminder fatigue) while adding a worse TikTok demo and lower monetization potential. Personal CRMs are a well-documented graveyard of failed apps. The manual entry problem is unsolved, and Gen Z is the wrong audience for a structured relationship database. The creator should merge the useful elements of this (context notes about people) into Nudge and skip ContactBook as a standalone app.

---

## 15. PlanDrop -- Group Plan Maker via Shareable Links

**Concept:** Create a plan (time + activity options). Share a link. Friends vote in their browser (no app needed). Find overlap.

### Scores

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Technical Feasibility | 4/5 | Plan creation in-app + shareable web link (server-side rendering or Firebase Dynamic Links) + web-based voting page + overlap calculation. Needs a lightweight web component (HTML/JS) for the browser voting experience. SwiftUI app + Firebase Hosting for web pages + Firestore for vote data. 7-10 days. |
| Stickiness | 2/5 | Plan-making is episodic, not daily. Users create a plan when they want to hang out, which is maybe 1-3 times per month. Between plans, the app sits unused. Low frequency = low retention = easy to forget and delete. |
| Monetization Viability | 2/5 | Free: basic plan with 5 voters. Premium ($2-3/month): larger groups, recurring plans, analytics. But who pays monthly for something they use twice a month? The usage frequency cannot support a subscription. One-time purchase or freemium with ads is more realistic. |
| TikTok Demo Quality | 3/5 | "I sent this link to my friend group and everyone voted on when to hang out -- no one had to download an app." The "no app needed" angle is a nice hook. But the demo is watching people vote on a link, which is not visually exciting. The payoff (overlap found!) is functional, not emotional. |

### Key Technical Risks
- **The web voting page must work perfectly on all mobile browsers.** Safari, Chrome, and in-app browsers (Instagram, TikTok) all render differently. Testing across browsers is time-consuming.
- **Firebase Dynamic Links are being deprecated** (January 2025 announced deprecation). Alternatives: custom deep links, Branch.io (has free tier), or roll your own URL shortener with Firebase Hosting.
- **The "no app needed" angle for voters is brilliant UX** but means the creator is the only person who needs the app. This limits viral install mechanics -- voters never download the app.

### Key Business Risks
- **When2meet, Doodle, and LettuceMeet already exist** and are free, web-based, no-download tools for group scheduling. When2meet is the de facto standard for "find a time that works." PlanDrop adds "activity voting" but the core scheduling overlap is already solved.
- **The "no app needed" feature is a growth trap.** If friends can vote without downloading the app, they have no reason to ever download it. Only plan creators need the app. Your growth is limited to people who actively organize hangouts, which is maybe 1-2 people per friend group.
- **iMessage and WhatsApp polls exist.** "When should we hang out? React with 1 for Friday, 2 for Saturday" is a zero-friction alternative that everyone already uses.
- **V1's NightOut (rated RED) had the same core problem.** Group coordination apps fail because they compete with messaging apps that already have everyone in the group.

### RED FLAGS
- **When2meet already does this perfectly and is free.** The scheduling overlap problem is solved. PlanDrop's differentiation (activity voting + mobile-native) is incremental, not transformative.
- **The "no app needed" feature means friends never download the app.** This is good UX but bad growth mechanics. You are building a tool where only organizers (a small minority of friend groups) become users.
- **Episodic usage (1-3x/month) cannot support a subscription.** The monetization model does not match the usage pattern.
- **This competes with the iMessage/WhatsApp poll, which requires zero downloads and zero friction.** The "just text the group chat" alternative is unbeatable.

### OVERALL VERDICT: RED

When2meet already solves scheduling overlap for free with no download. iMessage polls solve group voting with zero friction. PlanDrop's "no app needed for voters" is clever UX but means friends never download the app, killing growth. Episodic usage (a few times per month) cannot support a subscription. This is a solved problem with a marginally better UX, competing against free, zero-friction alternatives. Skip.

---

# SUMMARY RANKINGS

## Tier 1: GREEN -- Build These

| Rank | App | Tech | Sticky | Money | TikTok | Key Strength |
|------|-----|------|--------|-------|--------|-------------|
| 1 | **FocusQuest** | 3/5 | 5/5 | 5/5 | 5/5 | Highest stickiness + monetization of any idea. RPG progression is the most proven retention mechanic in software. |
| 2 | **GradeGuard** | 5/5 | 3/5 | 3/5 | 5/5 | Simplest build, strongest TikTok moment, reliable seasonal audience. Low ceiling but near-zero risk. |
| 3 | **GigTax** | 5/5 | 4/5 | 4/5 | 3/5 | Strongest business fundamentals. Real recurring need, deterministic output, defensible utility. Sleeper hit. |

## Tier 2: YELLOW -- Proceed with Caution

| Rank | App | Tech | Sticky | Money | TikTok | Key Risk |
|------|-----|------|--------|-------|--------|----------|
| 4 | **SleepDebt** | 5/5 | 4/5 | 3/5 | 4/5 | Single-metric app in crowded sleep category. Apple could add "sleep debt" natively. |
| 5 | **CareerOS** | 3/5 | 4/5 | 4/5 | 5/5 | Scope creep risk. The "OS" cannot be built in 2 weeks. Ship ghost detector + tracker only. |
| 6 | **WardrobeLog** | 4/5 | 4/5 | 3/5 | 4/5 | Daily photo habit is a proven retention killer. Fashion niche limits TAM. |
| 7 | **Deadlines** | 3/5 | 4/5 | 3/5 | 4/5 | Email scanning impossible in MVP. Competes with Calendar reminders. |
| 8 | **Nudge** | 4/5 | 4/5 | 3/5 | 4/5 | Manual logging friction kills every personal CRM. Merits merge with ContactBook. |
| 9 | **SideQuest** | 3/5 | 3/5 | 3/5 | 5/5 | UGC moderation at scale is a solo-dev killer. Safety liability. Launch without UGC first. |
| 10 | **TapTrack** | 5/5 | 3/5 | 2/5 | 5/5 | NFC demo is viral but underneath it is an overdone habit tracker. Low monetization ceiling. |
| 11 | **Adulting** | 5/5 | 3/5 | 3/5 | 4/5 | Episodic usage (life admin is not daily). Content creation bottleneck for solo dev. |

## Tier 3: RED -- Skip or Fundamentally Rethink

| Rank | App | Tech | Sticky | Money | TikTok | Fatal Flaw |
|------|-----|------|--------|-------|--------|------------|
| 12 | **LifeWrapped** | 4/5 | 2/5 | 2/5 | 5/5 | Monthly usage cannot support subscription. Feature, not a product. |
| 13 | **Capsule** | 4/5 | 2/5 | 2/5 | 4/5 | One-time use between create and reveal. Zero daily engagement. Storage costs grow forever. |
| 14 | **ContactBook** | 4/5 | 3/5 | 2/5 | 3/5 | Duplicate of Nudge. Personal CRM graveyard. Manual entry problem unsolved. |
| 15 | **PlanDrop** | 4/5 | 2/5 | 2/5 | 3/5 | When2meet exists for free. "No app needed" for friends means friends never download. |

---

# STRONGEST COMBINATIONS (Stickiness + Monetization + Virality + Feasibility)

## Best Overall: FocusQuest (#7)

**Combined Score: 18/20** (Tech 3, Sticky 5, Money 5, TikTok 5)

FocusQuest has the strongest combination across all four dimensions. RPG progression systems are the most proven retention and monetization mechanic in mobile software, and no focus timer has implemented deep RPG mechanics. The TikTok demo (character builds, loot drops, level-ups) is inherently shareable. The risk is scope management -- the MVP must be ruthlessly minimal.

**Why this wins:** Stickiness and monetization are the two hardest dimensions to solve. FocusQuest solves both by borrowing proven mechanics from mobile gaming. Everything else (technical build, TikTok demo) follows naturally.

## Best Low-Risk Entry: GradeGuard (#11)

**Combined Score: 16/20** (Tech 5, Sticky 3, Money 3, TikTok 5)

GradeGuard is the easiest build on the list (2-3 days), has an outstanding TikTok moment (finals anxiety), and a guaranteed recurring audience (new students every year). The ceiling is lower than FocusQuest, but the floor is much higher. This is a "ship in a weekend, market during finals" play.

**Why this is the safest bet:** Near-zero risk. The math cannot be wrong (deterministic). The audience is guaranteed (students exist). The TikTok content writes itself (finals anxiety). The investment is tiny (2-3 days of work).

## Best Business Fundamentals: GigTax (#4)

**Combined Score: 16/20** (Tech 5, Sticky 4, Money 4, TikTok 3)

GigTax has the strongest recurring need and the clearest willingness-to-pay signal. Tax anxiety is powerful enough to drive conversion, and the quarterly deadline cycle creates natural engagement. The TikTok demo is the weakest of the three, but FinTok content performs consistently well.

**Why this is the smartest business:** GigTax solves a problem where the cost of NOT solving it is an IRS penalty. When the alternative to your app is government fines, willingness to pay is high.

## Recommended Portfolio Strategy

Build in this order:

1. **GradeGuard** (2-3 days) -- Ship immediately. Zero risk. Test TikTok marketing mechanics and subscription pricing. Learn the App Store submission process.

2. **GigTax** (4-6 days) -- Ship next. Different audience (side hustlers vs. students). Stronger business fundamentals. Build while GradeGuard gains traction.

3. **FocusQuest** (7-10 days for MVP) -- The ambitious play. Requires more design/game-design effort. Build after the first two are live and you have learned what works on TikTok.

This portfolio covers three distinct audiences (students, side hustlers, productivity enthusiasts), avoids cannibalization, and sequences from lowest-risk to highest-upside.

---

# APPENDIX: FAILURE PATTERN ANALYSIS

## Patterns Identified Across V2 Ideas

### 1. The Engagement Gap (Capsule, LifeWrapped, PlanDrop)
Apps where the core value is delivered infrequently (monthly, once per time capsule, once per plan). No daily or weekly engagement loop. This directly conflicts with subscription monetization and App Store retention algorithms. If users touch your app less than weekly, they will eventually forget it exists.

### 2. The Manual Entry Death Spiral (Nudge, ContactBook, WardrobeLog)
Apps that require users to manually log information after every social interaction, outfit, or contact. Enthusiasm is highest on Day 1 and declines monotonically. By Day 14, most users have stopped logging, rendering the app's data incomplete and its insights useless. No solo dev has solved this problem; well-funded startups (Clay, Dex) have also struggled.

### 3. The "It's Just a Feature" Trap (LifeWrapped, SleepDebt, ContactBook)
Apps whose core functionality could be added as a single feature inside an existing, larger app. "Monthly health wrapped" is a feature for Apple Health. "Sleep debt" is a feature for Sleep Cycle. "People notes" is a feature for Apple Contacts. If a single update from an incumbent eliminates your entire app, you are building a feature, not a product.

### 4. The Overdone Category Penalty (TapTrack as habit tracker, Adulting as life admin)
Apps that add a novel interaction layer (NFC, curated scripts) but fundamentally live in saturated categories (habit tracking, life admin tools). The novel layer drives initial downloads via TikTok but does not solve the underlying retention problem of the category. After the novelty fades, you are competing with hundreds of existing apps on features and content.

### 5. The Scope Delusion (CareerOS, FocusQuest)
Apps whose names and descriptions promise comprehensive platforms but whose MVPs must be single-feature tools. "CareerOS" implies a full career management suite; the MVP is a ghost job scanner with a list. "FocusQuest" implies deep RPG progression; the MVP is a timer with XP. The risk is that marketing promises exceed what the MVP delivers, creating a trust gap with early users. Name your MVP honestly.
