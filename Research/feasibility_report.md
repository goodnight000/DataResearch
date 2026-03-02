# Feasibility Verification Report: 15 App Ideas for Solo Dev + TikTok Marketing

*Assessed February 2026 by the Feasibility Verification Team*
*Evaluation criteria: solo developer, 1-2 week MVP, Gen Z target, TikTok/Reels distribution*

---

## Scoring Legend

- **Technical Feasibility (1-5):** 1 = impossible in 2 weeks, 5 = trivially achievable
- **Overall Verdict:** GREEN (build it), YELLOW (proceed with caution), RED (skip or rethink)

---

# FINANCIAL & CAREER IDEAS

---

## 1. GigPulse -- Real-Time Multi-Income Tracker for Side Hustlers

**Concept:** Connects to bank/manual entry, categorizes by gig, shows daily earning rate.

### Technical Feasibility: 2/5

A manual-entry-only version is trivially buildable (5/5). But the moment you promise "connects to bank," you enter a world of pain. The Plaid API -- the de facto standard for bank connections -- requires a business entity, compliance review, and approval process that takes **weeks to months**, not days. Plaid charges $0.30-$0.50 per connection, and the free tier is extremely limited. MX, Yodlee, and Finicity have even more onerous onboarding. You cannot demo bank connection on TikTok without actually having it work.

**Fallback:** A manual-entry-only tracker is a 5/5 build but becomes a glorified spreadsheet with zero wow factor.

### API/Platform Risks
- **Plaid:** Requires business registration, compliance review, SOC 2 awareness. Approval is not instant. Sandbox mode exists but production access is gated.
- **Apple Financial APIs:** No native iOS API for bank transaction reading.
- **Open Banking (EU):** Not applicable to US Gen Z audience.
- If you go manual-entry only, you lose the core value proposition -- the "real-time" part.

### Demo Feasibility: 2/5
A manual tracker demo is boring. "Look, I typed in my earnings!" does not make a compelling TikTok. The wow moment ("it automatically pulls from Uber, DoorDash, Venmo") requires bank API integration you probably will not have. If you fake it in a demo, you violate App Store guideline 2.3 (misleading metadata) and erode trust.

### Scalability Risk: LOW
If manual-entry only, this is a local-first app. Trivially scalable. If bank-connected, Plaid costs scale linearly and can become expensive fast ($0.30-0.50 per user per connected account).

### App Store Risk: MEDIUM-HIGH
Financial apps trigger extended review. Apple requires clear disclosures about financial data handling. If you connect to banks, you need a robust privacy policy and potentially PCI DSS awareness. The App Store team flags financial apps for additional scrutiny per the research.

### Market Feasibility: MEDIUM
The pain is real -- 58% of Gen Z has a side hustle, 36% work multiple jobs. But the competitive landscape is brutal: Copilot Money, Monarch, YNAB, and even Mint's successors all target multi-income tracking. A manual-entry-only MVP competes with the Notes app.

### Monetization Feasibility: LOW-MEDIUM
Budgeting apps have notoriously high churn. Willingness to pay for a tracker (not an advisor) is low. Copilot charges $12/month and struggles to retain users. Premium features (AI insights, reports) could work but add development time.

### Network Effect Dependency: NONE
Single-player app. No cold start problem. This is good.

### RED FLAGS
- Bank API onboarding is a multi-week blocker that makes 1-2 week MVP impossible for the core feature.
- Without bank connection, this is an undifferentiated expense tracker.
- Financial apps have the highest churn rates in the App Store.
- Competing against well-funded incumbents (Copilot has $7M+ in funding).

### OVERALL VERDICT: RED
The bank-connected version cannot be built in 2 weeks. The manual-entry version is not differentiated enough to go viral on TikTok. Skip this unless you are willing to commit months to Plaid integration and compliance.

---

## 2. SplitSync -- Smart Ongoing Roommate Expense Tracker

**Concept:** Running balances, uneven rent, shared groceries.

### Technical Feasibility: 4/5

This is essentially a CRUD app with some math. SwiftUI + SwiftData for local storage, Firebase/Supabase for shared household data. Running balances, percentage-based splits, and grocery categorization are straightforward arithmetic. The MVP could be built in 5-7 days.

### API/Platform Risks
- **Minimal.** No external APIs required for core functionality.
- Firebase Realtime DB or Supabase for shared household sync is well-documented and fast to integrate.
- Push notifications (Firebase Cloud Messaging) for reminding people who owe money -- standard, 2-4 hours.
- Optional: Receipt OCR via OpenAI Vision to auto-extract grocery items. Adds wow factor, adds 1-2 days.

### Demo Feasibility: 3/5
Decent but not spectacular. "Look how easy it is to split rent unevenly" is useful but not visually exciting. The TikTok hook would need to be situational comedy ("when your roommate says they don't owe for utilities") rather than product-driven. Receipt scanning demo could be the hook.

### Scalability Risk: LOW
Small group app (2-6 people per household). Even with millions of downloads, each "group" is tiny. Firebase free tier handles this easily. Cost at 500K users: ~$50-200/month.

### App Store Risk: LOW
No financial transactions through the app (just tracking), no regulated financial advice. Straightforward approval.

### Market Feasibility: MEDIUM-HIGH
The pain is REAL. 27% of Gen Z renters struggle with rent, 31% live at home (many with cost-sharing arrangements). Splitwise exists and dominates, but it is bloated, ugly, and designed for one-off splits, not ongoing household management. The "running balance" angle is a genuine gap.

### Monetization Feasibility: LOW-MEDIUM
Splitwise is free for basic features. Hard to charge for expense splitting when the incumbent is free. Premium could include: AI receipt scanning, monthly settlement reports, integration with Venmo/Zelle deeplinks. Willingness to pay: maybe $2-3/month, which is tough.

### Network Effect Dependency: HIGH
**This is the fatal flaw.** Every user needs their roommates to also download the app. If your roommate uses Splitwise or a spreadsheet, SplitSync is useless. Classic cold start problem for group utility apps. Splitwise solved this over 10+ years. You cannot solve it with a TikTok video.

### RED FLAGS
- **Splitwise** is the 800-pound gorilla. It has massive network effects, brand recognition, and is "good enough."
- Requires ALL household members to adopt. One holdout kills the experience.
- Expense tracking apps are not shareable content -- you will not see someone posting their rent split on TikTok.
- Low willingness to pay in a category where the leader is free.

### OVERALL VERDICT: YELLOW
Technically easy to build, genuine pain point, but the network effect dependency and Splitwise dominance make this a very hard sell via TikTok. Would only work if the receipt-scanning AI angle creates a genuinely differentiated demo moment.

---

## 3. SaveStreak -- Micro-Saving with Duolingo-Style Streaks

**Concept:** Save $1-5/day, streak resets if you miss.

### Technical Feasibility: 3/5

The gamification layer (streaks, badges, animations) is straightforward -- 3-5 days in SwiftUI. The problem is the actual "saving" mechanism. Where does the money go?

**Option A: Just tracking** -- User manually confirms they saved. This is buildable in days but has no teeth. It is a glorified checkbox.

**Option B: Actual money movement** -- Requires Plaid + a banking partner (like Astra, Beam) or Stripe. Same multi-week onboarding problem as GigPulse. Regulatory nightmare (money transmission laws vary by state).

**Option C: Apple Pay / savings account integration** -- Apple's High-Yield Savings (via Goldman) has no public API for third-party apps.

### API/Platform Risks
- Money movement APIs require extensive compliance (FinCEN registration, state money transmitter licenses in some cases).
- Plaid onboarding: weeks to months.
- Without actual money movement, the "save" action is purely psychological -- which can still work (Duolingo streaks are psychological too) but reduces stickiness.

### Demo Feasibility: 4/5
The streak mechanic is inherently TikTok-friendly. "Day 47 of my saving streak" is relatable, shareable content. The Duolingo comparison is instantly understood. The UI can be very playful and cozy. Even without real money movement, the tracking/streak mechanic demos well.

### Scalability Risk: LOW
If tracking-only (no money movement), this is a local-first app. Zero backend cost. iCloud sync for cross-device. Trivially scalable.

### App Store Risk: LOW-MEDIUM
If tracking-only: low risk. If money movement: triggers extended financial app review, requires extensive disclosures.

### Market Feasibility: HIGH
48% of Gen Z feels financially insecure. 24% have no budget. The micro-saving concept resonates -- small daily amounts feel achievable. Duolingo has trained this generation to respond to streaks. Acorns validated the micro-saving market ($4.7B+ in assets under management).

### Monetization Feasibility: MEDIUM
Premium features: custom streak goals, savings challenges, social streaks with friends, annual savings reports. $2-4/month subscription is plausible. The Duolingo model (free with ads, premium for no ads + features) works here.

### Network Effect Dependency: LOW
Works as a single-player app. Social streaks (competing with friends) are a nice-to-have but not required. Good.

### RED FLAGS
- Without real money movement, it is a fancy habit tracker -- the "saving" is on the honor system.
- Acorns, Qapital, and Digit already do automated micro-saving with actual money movement.
- Streak fatigue is real -- Duolingo users increasingly resent the streak guilt mechanic.
- "Saving $1/day" sounds great on TikTok but saves $365/year, which Gen Z may find trivial given their financial pressures.

### OVERALL VERDICT: YELLOW
The tracking-only version is buildable and demo-friendly but lacks the teeth of real money movement. The streak mechanic is proven to drive engagement, and the TikTok content angle is strong. Proceed if you accept it is a gamified tracker, not a real fintech product. Could work well as a "gateway" app that builds an audience before adding actual financial features later.

---

## 4. GhostJob -- AI Ghost/Fake Job Listing Detector

**Concept:** Paste a job URL, AI analyzes if it is a ghost/fake listing. Gives legitimacy score.

### Technical Feasibility: 4/5

Core loop: user pastes URL -> app scrapes job listing text -> sends to OpenAI GPT-4.1 with a well-crafted prompt -> returns a "legitimacy score" with reasoning. This is textbook Pattern 1 from the technical research (AI + data = "magic"). Buildable in 3-5 days.

### API/Platform Risks
- **Web scraping:** Job boards (LinkedIn, Indeed, Glassdoor) actively block scrapers. LinkedIn will 403 your requests, Indeed uses anti-bot measures. You will need to fall back to "paste the job description text" instead of "paste the URL and we scrape it."
- **OpenAI API:** Reliable for text analysis. Cost per analysis: ~$0.002-0.01 (GPT-4.1-mini). At scale, manageable.
- **Accuracy concern:** The AI CANNOT actually verify if a job is real. It can only analyze linguistic patterns, posting date, company verification, etc. The "legitimacy score" is fundamentally a guess. This is AI generating "confident but wrong answers on multi-step logic" -- flagged as unreliable in the technical research.

### Demo Feasibility: 5/5
This is excellent TikTok content. "I pasted this job listing and the AI said it was 87% likely to be fake -- here's why." Outrage content performs extremely well on TikTok. Every Gen Z job seeker has experienced ghost jobs (71% per the research). The reveal moment is inherently shareable. This follows the Cal AI playbook: one input -> one dramatic output.

### Scalability Risk: LOW-MEDIUM
Each analysis costs ~$0.002-0.01 in API calls. At 500K users making 2-3 analyses/day: $1,000-5,000/day in OpenAI costs. Mitigate by caching analyses for the same job URL, rate-limiting free tier.

### App Store Risk: LOW
No regulated content. Advisory tool. Ensure disclaimer that the score is an estimate, not a guarantee.

### Market Feasibility: VERY HIGH
71% of Gen Z has encountered ghost jobs. 60% cannot find a job. This solves an acute, emotionally charged pain point. The problem is universally understood and deeply frustrating. Search "ghost jobs" on TikTok -- millions of views of people ranting about this exact issue.

### Monetization Feasibility: MEDIUM-HIGH
Free tier: 3-5 scans/day. Premium: unlimited scans, detailed breakdowns, company reputation database, job application tracker. $4-7/month. Job seekers in active search mode have high urgency and willingness to pay for tools that save time. Indeed and LinkedIn charge employers; this charges the other side.

### Network Effect Dependency: LOW
Single-player utility. Works from day one with one user. Optional: community-sourced ghost job database builds a data moat over time (every scan contributes to a dataset of confirmed ghost vs. real jobs). This is a genuine flywheel.

### RED FLAGS
- **Accuracy is the fundamental risk.** If the AI incorrectly labels a real job as fake (or vice versa), users lose trust instantly. There is no ground truth dataset for ghost jobs. The AI is making educated guesses.
- **Legal risk:** If you label a specific company's posting as "fake" and they are a real employer, you could face defamation claims. Need strong disclaimers.
- **Scraping risk:** If you promise "paste any URL," you will quickly find that major job boards block scraping. The fallback (paste text manually) reduces the magic.
- **Seasonality:** Job searching is cyclical. Engagement may spike during hiring seasons and crater during summer.

### OVERALL VERDICT: GREEN
Despite the accuracy concerns, this is the strongest TikTok-first idea in the financial/career category. The demo moment is perfect (one input, one dramatic output), the pain point is universally felt, and the build is achievable in under a week. Launch with strong disclaimers ("AI estimate, not a guarantee"), use "paste job description" instead of URL scraping for MVP, and build the community ghost job database as the real long-term moat. The accuracy does not need to be perfect -- it needs to be useful enough that people share their results.

---

## 5. SkillSprint -- 10-Minute AI-Personalized Daily Skill Micro-Challenges

**Concept:** AI generates daily personalized skill challenges for career growth.

### Technical Feasibility: 4/5

Onboarding quiz -> user selects career goals -> GPT generates daily 10-minute micro-challenges. SwiftUI + OpenAI API + local storage for progress tracking. Buildable in 5-7 days.

### API/Platform Risks
- **OpenAI API:** Reliable for generating structured educational content. Cost per daily challenge generation: ~$0.005. Manageable.
- **Quality consistency:** LLMs can generate repetitive, generic, or occasionally bizarre challenges. Requires heavy prompt engineering and possibly a curated fallback library.
- Risk of "minimum functionality" App Store rejection (Guideline 4.2) if the app feels like a thin ChatGPT wrapper.

### Demo Feasibility: 2/5
This is the weak link. "Watch me do a 10-minute challenge" is not a 30-second TikTok hook. The payoff is longitudinal (career growth over months), not instant. You cannot show impressive results in a demo. Compare to GhostJob: one input, one dramatic output. SkillSprint has no single "wow" moment. It is a slow-burn engagement app.

### Scalability Risk: LOW-MEDIUM
Daily challenge generation via OpenAI is cheap per user. Cache popular challenges. At 500K users: ~$2,500/day if generating unique daily challenges. Mitigate by generating challenges in batches and assigning from a pool.

### App Store Risk: MEDIUM
"Minimum functionality" risk is real. Apple may see this as a ChatGPT wrapper. You need genuine app logic beyond just displaying AI text -- progress tracking, streaks, skill trees, certificates.

### Market Feasibility: MEDIUM
Career anxiety is high among Gen Z. But "daily skill challenges" competes with a universe of learning platforms: Duolingo (for languages), Brilliant (for STEM), LinkedIn Learning, Coursera micro-courses. The differentiation is thin.

### Monetization Feasibility: MEDIUM
Subscription model: free daily challenge, premium for unlimited + personalized tracks + progress analytics. $5-8/month. Comparable to Duolingo Plus pricing. But Duolingo has 10+ years of content curation. Your AI-generated challenges need to be MUCH better than "ask ChatGPT."

### Network Effect Dependency: LOW
Single-player app. Optional social features (challenge friends) are nice-to-have.

### RED FLAGS
- **No TikTok moment.** This is the killer. You cannot make a compelling 30-second video about "I did a career skill challenge today." The virality engine for TikTok-first marketing is broken.
- Competes with established learning platforms that have massive content libraries.
- AI-generated educational content can be generic and uninspiring.
- "Career growth" is an abstract benefit -- hard to show concrete results.
- High churn risk: daily commitment apps lose 30%+ users within 90 days per the research.

### OVERALL VERDICT: RED
Good concept, wrong distribution channel. SkillSprint is a content-driven engagement app that needs months of retention, not a TikTok viral moment. The demo problem is fatal for a TikTok-first strategy. If you build this, you would need a completely different marketing approach (YouTube long-form, LinkedIn, email newsletters). Skip for this specific strategy.

---

# DIGITAL WELLNESS & SOCIAL IDEAS

---

## 6. FocusCreature -- Cozy Focus Timer with Dynamic Island Creature

**Concept:** Creature builds a project while you focus. Uses Dynamic Island. Leave the app = project destroyed.

### Technical Feasibility: 5/5

This is textbook Tier 1 from the technical research. SwiftUI + ActivityKit (Dynamic Island) + custom animations + Core Haptics. The technical research explicitly calls out "Ghost Mode Focus Timer" with Dynamic Island as a recommended MVP (5-8 days build time). Focus Friend already proved this exact concept works.

### API/Platform Risks
- **Dynamic Island:** Only available on iPhone 14 Pro and later. As of early 2026, this covers roughly 60-65% of active US iPhones. Not universal, but your target demo (Gen Z, TikTok users) skews toward newer phones.
- **Screen Time API (DeviceActivityMonitor):** Apple's Screen Time API has strict limitations. You CANNOT detect which app the user switches to. You CAN detect when your app goes to background via standard `scenePhase` or `UIApplication` lifecycle -- which is sufficient for "leave = destroyed."
- **ActivityKit:** Well-documented, stable. Live Activities on lock screen + Dynamic Island. Straightforward implementation.
- No backend required. Fully local.

### Demo Feasibility: 5/5
This is a perfect TikTok demo. Show the cute creature building something on the Dynamic Island. Show the destruction animation when you leave. The cozy aesthetic generates screenshots. Focus Friend already proved this EXACT format goes viral. The Dynamic Island demo always gets views because most people have never seen a third-party app use it.

### Scalability Risk: NONE
Fully local app. Zero backend. Zero API costs. Scales to infinity at zero cost.

### App Store Risk: LOW
Focus timers are a well-established category. No controversial features. No regulated content. The only risk is the "minimum functionality" guideline -- but Dynamic Island + animations + creature customization provides sufficient functionality.

### Market Feasibility: VERY HIGH
46% of Gen Z is actively trying to limit screen time. Digital detox market growing 50x to $19.4B by 2032. Focus Friend validated this exact concept. Brick and Bloom proved people will pay $40+ for focus tools. The pain point is massive and the timing is perfect.

### Monetization Feasibility: HIGH
- Free: Basic creature + basic environments
- Premium ($3-5/month or $20/year): More creatures, custom environments, detailed focus statistics, friend leaderboards
- One-time creature packs: $1-3 each (impulse purchases)
- This follows the "cozy game" monetization model which is proven on mobile.
- Focus Friend and Forest both monetize successfully in this space.

### Network Effect Dependency: NONE
Pure single-player app. Optional social features (share focus streaks, creature collections) are viral amplifiers but not requirements.

### RED FLAGS
- **Focus Friend already exists and does almost exactly this.** You are entering a validated but competitive space. Your creature/aesthetic needs to be meaningfully different.
- **Forest (by Seekrtech)** is the OG in this space with 10M+ downloads. Focus Friend is the newer viral entrant.
- Differentiation is critical. "Another focus timer with a cute creature" is not enough. You need a unique hook (specific creature mechanics, unique Dynamic Island interactions, cozy storytelling element).
- Dynamic Island exclusivity means ~35-40% of iPhone users cannot use the core feature.

### OVERALL VERDICT: GREEN
This is the most technically feasible, demo-friendly, and market-validated idea on the entire list. The only risk is differentiation from Focus Friend and Forest. If you can find a unique creature mechanic (e.g., creatures that evolve based on your focus patterns, creatures that interact with each other across users' phones, creatures that build a persistent world over weeks), this is a strong build. The TikTok demo writes itself.

---

## 7. DeadPlan -- Anti-Flake Hangout Coordinator with Deposits

**Concept:** Everyone puts in $1-5 deposit. Flakers lose money to attendees.

### Technical Feasibility: 2/5

The coordination feature (polls, scheduling) is easy -- 3-5 days. The deposit/payment system is the nightmare. You are building a payment escrow system. This requires:

1. Stripe Connect or equivalent for holding and distributing funds
2. Handling refund logic (what if the event is cancelled? what if everyone flakes?)
3. Regulatory compliance for holding other people's money
4. Apple's 30% cut on in-app purchases -- Apple considers this a digital service

### API/Platform Risks
- **Apple IAP vs. Stripe:** If deposits are processed as in-app purchases, Apple takes 30%. A $3 deposit becomes $2.10 after Apple's cut. This destroys the economics.
- **Apple Policy:** Apple explicitly prohibits using non-IAP payment methods for digital goods/services. Deposits for events are a gray area. You WILL face rejection if you try to use Stripe directly.
- **Stripe Connect:** Requires business entity, compliance paperwork, and a weeks-long approval process for marketplace/escrow use cases.
- **Money transmission laws:** Holding and redistributing user deposits may require money transmitter licenses in certain states. This is not a trivial legal concern.

### Demo Feasibility: 4/5
The concept is instantly understandable and emotionally resonant. "Finally, no more flaky friends." The TikTok hook is strong: show the app, show the deposit, show the flaker losing money. Comedy gold. But the demo requires the payment system to actually work, which is the part you cannot build in 2 weeks.

### Scalability Risk: MEDIUM
Payment processing scales with Stripe but incurs per-transaction fees. At scale, the small transaction sizes ($1-5) mean fees eat a significant percentage.

### App Store Risk: HIGH
Apple's IAP policy will almost certainly require deposits to go through IAP (30% cut). This has killed numerous similar concepts. The App Store review team will flag this. Appeals take weeks.

### Market Feasibility: HIGH
The "flake" problem is universally felt among Gen Z. 98% of "we should hang out" messages never happen per the research. The pain is real and deeply emotional.

### Monetization Feasibility: LOW
The app itself makes money from flakers (but that's the redistribution mechanism, not revenue). You could charge a per-event fee, but adding fees on top of deposits feels extractive. Subscription for premium features (larger groups, analytics) is possible but the user base needs to be massive.

### Network Effect Dependency: CRITICAL
**This is the fatal flaw.** Every single hangout requires ALL participants to have the app, create accounts, and connect payment methods. Your friend group needs 100% adoption. One person refusing to download kills the entire value proposition. This is the hardest possible cold start problem.

### RED FLAGS
- **Payment escrow is a regulated financial activity.** You are not building an app; you are building a fintech product. Solo dev cannot handle this compliance burden.
- **Apple's 30% IAP cut** destroys micro-deposit economics.
- **100% group adoption required.** This is nearly impossible to achieve through TikTok marketing.
- **Social dynamics:** People who are already flaky will refuse to download an app that punishes flaking. The people who download it are already reliable -- so you are solving a problem for people who do not have it.
- **Friendship damage:** Real money creates real conflict. "My friend lost $3 because she was sick" is a terrible user experience.
- **Moral hazard:** Wealthy friends do not care about losing $3. Broke friends cannot afford the deposit. The mechanic fails across economic lines.

### OVERALL VERDICT: RED
Sounds great in theory. Fails on every practical axis: regulatory burden, Apple IAP policy, 100% network adoption requirement, and the social dynamics of mixing money and friendship. The people most likely to download this app are the reliable friends who do not need it. Skip entirely.

---

## 8. WalkTalk -- Walking Phone Call Scheduler with Step Tracking

**Concept:** Both phones track steps during call. Streaks for consistent walking calls.

### Technical Feasibility: 3/5

Step tracking via HealthKit is straightforward. The tricky part is detecting that a phone call is active AND tracking steps simultaneously. iOS does not provide a public API to detect active phone calls from a third-party app (CallKit is for VoIP apps, not for monitoring cellular calls). You would need to use the CallKit framework, which is designed for VoIP providers, not for passive monitoring.

**Workaround:** User manually starts a "walk talk" session in the app, then makes the call separately. This is clunky and breaks the seamless experience.

### API/Platform Risks
- **HealthKit:** Step data access is straightforward, well-documented.
- **CallKit limitations:** Cannot passively detect cellular phone calls. Can only manage VoIP calls.
- **Background execution:** iOS is aggressive about killing background apps. Tracking steps while the user is on a phone call (different app) requires Background Modes entitlement for location/health, which Apple scrutinizes.
- **Dual-phone coordination:** Requires both users to have the app AND start sessions simultaneously. Needs a backend for syncing session state.

### Demo Feasibility: 2/5
"I tracked my steps while on a phone call" is not visually exciting. The streaks mechanic is fine but not demo-worthy. There is no single "wow" moment in a 30-second TikTok. You would need to show split-screen of two people walking and talking, which requires staged production.

### Scalability Risk: LOW
HealthKit is local. Firebase for session sync is minimal. Low cost at scale.

### App Store Risk: MEDIUM
HealthKit access requires clear justification. Background location tracking raises red flags. Apple may question why a "phone call" app needs health data access.

### Market Feasibility: LOW-MEDIUM
Walking is healthy. Phone calls are good for connection. But the intersection is extremely niche. How many Gen Z users are regularly making phone calls AND wanting to track walking during those calls? Gen Z actively avoids phone calls (telephobia research shows 50%+ anxiety about calls). This app targets an intersection of two behaviors, one of which Gen Z actively dislikes.

### Monetization Feasibility: LOW
Hard to justify a subscription for step tracking during calls. No clear premium tier that adds meaningful value.

### Network Effect Dependency: HIGH
Requires pairs of users. Both people need the app. The value proposition for the second person ("download this app so I can track our walk") is weak.

### RED FLAGS
- **Gen Z hates phone calls.** 908% increase in social anxiety treatment. Telephobia is a documented phenomenon. Building an app that requires phone calls for a generation that avoids them is fundamentally misaligned.
- Cannot detect phone calls passively on iOS -- the core mechanic is broken by platform limitations.
- The manual "start session" workaround is friction that kills casual adoption.
- Extremely niche intersection of two behaviors.

### OVERALL VERDICT: RED
Platform limitations break the core mechanic, the target audience avoids phone calls, the demo is unimpressive, and the niche is too small. Skip.

---

## 9. MoodSnap -- 3-Second Daily Mood Check-In with Pattern Reveals

**Concept:** Tap emoji for mood. After 2 weeks, reveals patterns vs sleep, screen time, weather.

### Technical Feasibility: 5/5

This is textbook Tier 1. Tap an emoji -> store locally -> after N entries, query HealthKit for sleep data, use WeatherKit for weather correlation, Screen Time API for screen time data. Display patterns with Swift Charts. Buildable in 4-6 days.

### API/Platform Risks
- **HealthKit (sleep data):** Well-documented, reliable. Requires user permission.
- **WeatherKit:** Apple's weather API. Free tier: 500K calls/month. Reliable.
- **Screen Time API:** **This is the critical risk.** Apple's Screen Time API (DeviceActivityMonitor, ManagedSettings) is part of the Family Controls framework and is **designed for parental controls and self-monitoring apps**. Access requires a specific entitlement, and Apple has been RESTRICTIVE about granting it. Many developers report being denied the Screen Time API entitlement. If denied, you lose the "screen time correlation" feature.
- **Workaround for Screen Time:** Ask users to manually input their daily screen time (available in Settings > Screen Time). Clunky but functional.

### Demo Feasibility: 4/5
The "reveal" moment after 2 weeks is compelling: "I tracked my mood for 14 days and here's what I learned -- I'm always sad on Tuesdays when I sleep less than 6 hours." This is shareable, relatable content. But the 2-week delay before the payoff is a problem for TikTok demos -- you would need to show a pre-filled account or time-lapse.

### Scalability Risk: NONE
Fully local app. HealthKit, WeatherKit (free tier), no backend. Zero cost at scale.

### App Store Risk: LOW-MEDIUM
Mood tracking is a sensitive health category. Apple may require a higher age rating. Must not make diagnostic claims ("you have depression") -- keep it observational ("you tend to feel lower on days with less sleep"). Screen Time entitlement approval is uncertain.

### Market Feasibility: HIGH
94% of Gen Z reports mental health challenges. Self-awareness tools are in demand. The 3-second daily input is perfectly calibrated for short attention spans. Mood tracking apps (Daylio, Bearable) have proven market demand. The pattern-reveal mechanic is the differentiator.

### Monetization Feasibility: MEDIUM
Free: Basic mood tracking + weekly pattern summary. Premium ($3-5/month): Detailed correlations, export data, custom tracking categories, AI-generated insights. Daylio charges $4/month and has 10M+ downloads.

### Network Effect Dependency: NONE
Pure single-player app. Optional sharing of mood patterns could be a viral mechanic.

### RED FLAGS
- **Screen Time API entitlement may be denied by Apple.** This removes one of the three correlation pillars.
- **Daylio and Bearable** are established competitors with years of data and features.
- The 2-week delay before "the magic happens" means many users will churn before ever seeing the value. The research shows 30% of mental health app users abandon within 90 days -- imagine how many abandon in 14 days before seeing any insight.
- **Correlation is not causation.** Showing "you feel bad when it rains" is interesting but not actionable. Users may find the insights shallow.

### OVERALL VERDICT: YELLOW
Technically trivial, genuine market demand, but the 2-week delay before payoff creates a retention cliff. The competitive landscape is crowded (Daylio, Bearable, How We Feel). If you build this, you need an onboarding hook that provides SOME value on day one (not just "come back in 14 days"). Consider showing aggregate anonymized patterns from other users immediately to give a taste of what is coming. The TikTok demo can work if you show the reveal moment, but you need to get users past the first 14 days.

---

## 10. CalmCall -- AI Phone Call Practice for Social Anxiety

**Concept:** Practice ordering food, calling doctor, etc. with AI voice.

### Technical Feasibility: 3/5

This requires real-time voice conversation with an AI, which the technical research explicitly flags as HIGH RISK for demos: "Latency makes it feel unnatural, interruptions are poorly handled." You would need:

1. Speech-to-text (Whisper API or on-device Speech framework)
2. AI response generation (OpenAI GPT-4.1)
3. Text-to-speech (ElevenLabs or OpenAI TTS)
4. All of this with sub-500ms round-trip latency to feel like a real phone call

**Alternative:** OpenAI Realtime API (voice-to-voice) launched in late 2024/2025. This handles the full pipeline but is expensive (~$0.06/minute for audio input + output) and has been reported as occasionally glitchy with interruptions and turn-taking.

Build time with OpenAI Realtime API: 7-10 days. Build time with custom pipeline: 10-14 days.

### API/Platform Risks
- **OpenAI Realtime API:** Newest API, less battle-tested. Pricing is per-minute and adds up fast. Latency varies by load.
- **Custom STT + LLM + TTS pipeline:** Latency is the killer. Each hop adds 200-500ms. Total round-trip can easily exceed 1-2 seconds, which feels unnatural for a "phone call."
- **On-device Speech framework:** Apple's on-device STT is decent but not as accurate as Whisper, especially for diverse accents.

### Demo Feasibility: 5/5
If the voice AI works smoothly, this is an INCREDIBLE TikTok demo. "I practiced calling my doctor with an AI and now I'm not scared anymore." The before/after narrative is powerful. The 908% increase in social anxiety treatment is the cultural backdrop. The demo is emotionally compelling and instantly understandable.

BUT: If there is noticeable latency, awkward pauses, or the AI misunderstands the user, the demo falls apart. The technical risk directly threatens the demo quality.

### Scalability Risk: HIGH
Real-time voice AI is expensive. OpenAI Realtime API at ~$0.06/minute, with average 3-minute practice sessions:
- 500K users x 1 session/day x 3 minutes x $0.06 = **$90,000/day**
- This is financially catastrophic without aggressive monetization or rate limiting.
- Even with a custom pipeline: Whisper + GPT + TTS at scale is $10,000-30,000/day for 500K daily active users.

### App Store Risk: MEDIUM
Mental health adjacent. Must not claim therapeutic benefits. Needs strong disclaimers. AI disclosure requirements (November 2025 rules) apply. Could trigger extended health category review.

### Market Feasibility: VERY HIGH
908% increase in social anxiety treatment among Gen Z. 86% experience menu anxiety. Colleges are literally teaching phone call courses. The pain point is massive, well-documented, and emotional. No existing app directly addresses this specific use case.

### Monetization Feasibility: HIGH
This is a tool people would pay for. $5-10/month subscription is reasonable for anxiety management. Compare to therapy ($150+/session) or Headspace ($13/month). The value proposition is clear and the alternative (actual therapy) is expensive. Free tier: 2-3 practice calls/day. Premium: unlimited + custom scenarios + progress tracking.

### Network Effect Dependency: NONE
Pure single-player. AI is the other party. No cold start problem.

### RED FLAGS
- **Voice AI latency is the make-or-break risk.** If it does not feel like a real phone call, the entire premise collapses.
- **Cost at scale is potentially catastrophic.** $90K/day for voice AI at 500K users. You MUST have aggressive rate limiting and fast monetization.
- **Ethical risk:** If someone uses this for a real emergency (suicidal ideation, actual medical crisis) and the AI gives bad advice, you face serious liability.
- **Habituation gap:** Practicing with an AI and doing it in real life are fundamentally different. Users may practice endlessly without ever making a real call, creating dependency rather than solving the problem.
- **Whisper hallucination risk:** The technical research flags that Whisper can fabricate words never spoken. In an anxiety-practice context, this could be deeply unsettling.

### OVERALL VERDICT: YELLOW
The market need is enormous and the TikTok demo potential is excellent -- IF the voice AI works smoothly. The two critical risks are (1) voice latency ruining the experience and (2) API costs at scale being financially unsustainable. This is a high-risk, high-reward idea. Build a prototype first and ruthlessly test the voice interaction quality before committing. If the voice experience is smooth, this could be the breakout hit. If it is laggy, it will be embarrassing. Consider launching with text-based practice first (much cheaper, more reliable) and adding voice as a premium feature.

---

# DAILY LIFE & CREATIVE IDEAS

---

## 11. OrderFor -- Pre-Decides Restaurant Order Based on Preferences

**Concept:** Pulls nearby menus, recommends what to get based on preferences.

### Technical Feasibility: 2/5

The recommendation engine is easy (GPT + user preferences). The MENU DATA is the impossible part. There is no comprehensive, reliable, freely available API for restaurant menus in the US.

- **Yelp API:** Does not include menu items or prices.
- **Google Places API:** Includes some menu links (URLs to restaurant websites) but not structured menu data.
- **Grubhub/DoorDash/Uber Eats APIs:** Not publicly available for third-party consumption. These are closed ecosystems.
- **MenuPages, Allmenus:** Incomplete coverage, outdated data, no reliable API.
- **OpenMenu:** Defunct or extremely limited.

You would need to scrape restaurant websites individually, which is legally and technically problematic at scale.

### API/Platform Risks
- **No reliable menu data API exists.** This is the fundamental blocker.
- Google Places API can get you restaurant names, locations, ratings, and sometimes a menu URL -- but not structured menu items.
- Building a menu database is a multi-year, multi-team effort (this is why DoorDash and Uber Eats are billion-dollar companies -- the data is the moat).

### Demo Feasibility: 2/5
If you hard-code menus for 10 popular chain restaurants, you can fake a demo. But real-world usage requires comprehensive menu coverage. The moment a user opens the app near a local restaurant with no menu data, the experience is broken. "Menu not available" is the most likely screen.

### Scalability Risk: HIGH
Menu data requires constant maintenance (menus change seasonally, prices fluctuate). This is an operational burden, not a scaling problem.

### App Store Risk: LOW
No controversial features.

### Market Feasibility: MEDIUM
86% of Gen Z experiences "menu anxiety." The pain point is real. But the existing solution is Google Maps reviews + photos. The delta between "look at Google Maps photos" and "app tells me what to order" may not be large enough to drive downloads.

### Monetization Feasibility: LOW
Hard to charge for restaurant recommendations when Google, Yelp, and social media are free. Could partner with restaurants for promoted recommendations, but that is an ad-supported model requiring sales infrastructure.

### Network Effect Dependency: LOW
Single-player utility. But the menu database is a chicken-and-egg problem.

### RED FLAGS
- **No menu data API.** Full stop. This is a data problem, not a code problem. You cannot build an MVP that works in the real world without structured menu data, and that data does not exist in an accessible format.
- Even if you scrape menus, they go stale within weeks.
- Chain restaurants (McDonald's, Chipotle) have known menus but are the least interesting use case.
- The "AI recommends your order" moment is underwhelming if it recommends something obvious.

### OVERALL VERDICT: RED
The app cannot work without menu data, and no reliable menu data source exists for a solo developer. This is a data infrastructure problem disguised as an app idea. Skip unless you are willing to build or partner with a menu data provider, which is a company-scale effort, not a 2-week MVP.

---

## 12. PhoneScore -- Daily Screen Time Report Card with Friend Leaderboards

**Concept:** 0-100 score based on screen time. Friend leaderboards. Shareable like Wordle.

### Technical Feasibility: 3/5

The concept is simple. The platform limitation is the blocker.

**Screen Time API access:** As discussed in the MoodSnap assessment, Apple's Screen Time API (DeviceActivityMonitor) is part of the Family Controls framework. Apple is RESTRICTIVE about granting this entitlement. Many developers are denied. Without it, you cannot programmatically read screen time data.

**Workaround:** Ask users to screenshot their Screen Time page and use OCR (Vision framework) to extract the data. This is clunky but technically works. Alternatively, manually input screen time. Both workarounds add friction that kills the "daily automatic" feel.

### API/Platform Risks
- **Screen Time API entitlement:** High risk of Apple denial. This is the single biggest technical blocker.
- **HealthKit (for phone pickups):** HealthKit does not track screen time or phone pickups directly.
- **Firebase for leaderboards:** Straightforward, cheap, well-documented.
- Alternative approach: Use the "Screen Time" shortcut automation to auto-trigger your app, but this requires user setup and is fragile.

### Demo Feasibility: 4/5
The Wordle-style shareable card is proven viral. "My PhoneScore today: 73/100" with a color-coded grid is instantly understandable and shareable. Friend leaderboards add competitive drive. The demo format is excellent. But the demo requires the data to flow automatically, which depends on the Screen Time entitlement.

### Scalability Risk: LOW-MEDIUM
Firebase leaderboards are cheap. Score calculation is local. Moderate Firebase read costs for leaderboards at scale, but paginated leaderboards keep costs manageable.

### App Store Risk: HIGH
Screen Time entitlement approval is uncertain. Additionally, Apple may see this as competitive with their own Screen Time features, which creates political risk within the review process. Apple has a history of rejecting apps that replicate or extend built-in features (see: battery management apps, flashlight apps in the early days).

### Market Feasibility: HIGH
75% of Gen Z feels they spend too much time on phones. 46% actively limiting screen time. Wordle proved that daily shareable scores drive massive organic growth (K-factor > 1). The competitive leaderboard angle adds social pressure that complements the personal motivation.

### Monetization Feasibility: MEDIUM
Free: Daily score + basic leaderboard. Premium ($3-4/month): Detailed breakdowns, weekly trends, custom challenges, larger friend groups, historical data. The "gamification of self-improvement" model works (Duolingo, Strava).

### Network Effect Dependency: MEDIUM
The leaderboard feature needs friends. But the core score works solo. The app is useful alone but MUCH better with friends. This is a healthy dynamic (like Strava or Wordle) -- single-player viable, multiplayer enhanced.

### RED FLAGS
- **Apple Screen Time entitlement may be denied.** If denied, the core automatic scoring mechanic is broken.
- **Apple competitive risk.** Apple could see this as competing with their built-in Screen Time dashboard and reject it.
- **Screenshot/OCR workaround** is fragile and adds significant friction.
- **Strava already does this for fitness.** The pattern is proven but the screen-time-specific version may be seen as derivative.
- **Guilt fatigue:** Daily scoring of phone usage could become stressful rather than motivational. The line between "fun competition" and "daily shame" is thin.

### OVERALL VERDICT: YELLOW
Excellent concept with a proven viral mechanic (Wordle-style sharing + leaderboards). The Screen Time API entitlement is the critical uncertainty. If you can get the entitlement, this is a GREEN. If not, the manual-input/screenshot workaround may be too much friction. Recommend: apply for the entitlement immediately, and design the app so it works with manual input as a fallback, but the automatic version is the real product.

---

## 13. DoomBreak -- Detects Doom-Scrolling, Sends Funny Interventions

**Concept:** Detects doom-scrolling via Screen Time APIs, sends funny notifications.

### Technical Feasibility: 2/5

Same Screen Time API entitlement problem as PhoneScore, but WORSE. DoomBreak needs to detect REAL-TIME app usage (user has been on Instagram for 20 minutes), not just aggregate daily data. This requires:

1. **DeviceActivityMonitor:** Can set time-limit thresholds for apps and trigger events when crossed. This IS the right API -- but requires the Family Controls entitlement that Apple restricts.
2. **Background monitoring:** The app needs to run in the background and detect when the user hits scrolling thresholds in other apps. iOS severely limits background execution for non-navigation, non-audio, non-VoIP apps.

Without the entitlement, there is no workaround. You cannot build this app without Apple's restricted Screen Time API.

### API/Platform Risks
- **Family Controls / DeviceActivityMonitor entitlement:** REQUIRED, RESTRICTED. Many developers denied.
- **Background execution:** Apple kills background processes aggressively. Your monitoring code may not run when needed.
- **Push notifications:** Local notifications from a background process require careful handling. The app may not wake up to send them.
- **User notification fatigue:** iOS allows users to silence notifications easily. After the first few funny interruptions, users will disable them.

### Demo Feasibility: 3/5
The concept is funny and relatable. "My app just called me out for doom-scrolling" is shareable content. The humor angle is strong. But the demo requires the real-time detection to work seamlessly, which depends entirely on the restricted API.

### Scalability Risk: NONE
Fully local app. No backend needed. Zero cost at scale.

### App Store Risk: VERY HIGH
- Family Controls entitlement may be denied.
- Apple may see this as competitive with their own Screen Time Limits feature.
- Sending intrusive notifications that interrupt other app usage could be flagged as poor user experience.
- If the "funny interventions" include any user-generated content, moderation requirements apply.

### Market Feasibility: MEDIUM-HIGH
The doom-scrolling problem is real and widely discussed. "Popcorn brain" is a recognized phenomenon. But existing solutions (iOS Focus modes, app limits, Brick, Bloom) already address this. DoomBreak's differentiation is humor -- which is a thin moat.

### Monetization Feasibility: LOW
One-time purchase ($2-3) or small subscription. Hard to justify recurring payment for notifications. The humor angle means the content gets stale -- users will tire of the same jokes.

### Network Effect Dependency: NONE
Single-player. No cold start problem.

### RED FLAGS
- **Cannot be built without Apple's restricted Screen Time API.** This is a binary blocker -- either you get the entitlement or the app cannot exist.
- **Apple competitive risk is higher than PhoneScore** because this directly replicates a core Screen Time feature (app time limits with notifications).
- **Notification fatigue will kill retention.** Users will mute the notifications within a week, and then the app has no delivery mechanism.
- **Humor shelf life is short.** Funny notifications the first time become annoying by the 10th time. You would need an enormous library of interventions, constantly updated.
- Focus Friend, Forest, Brick, and Bloom already own this space with different mechanics.

### OVERALL VERDICT: RED
Binary platform dependency (restricted API) + direct competition with Apple's built-in features + notification fatigue = skip. Even if you get the entitlement, the long-term retention is poor because humor-based notifications have a short shelf life. The idea is funny but not buildable or sustainable.

---

## 14. NightOut -- Real-Time Friend Coordination for Going Out

**Concept:** Quick polls, location sharing, venue suggestions.

### Technical Feasibility: 3/5

Polls: simple (Firebase Realtime DB, 1-2 days). Location sharing: MapKit + Core Location + Firebase, 2-3 days. Venue suggestions: Google Places API or Yelp API, 1-2 days. The individual pieces are all straightforward. The challenge is integrating them into a cohesive real-time experience in 2 weeks, with polished UI for each feature.

Total estimated build time: 10-14 days for a working MVP. Tight but possible.

### API/Platform Risks
- **Location sharing:** Requires "always" or "while using" location permission. "Always" is increasingly hard to get approved (Apple scrutinizes this). "While using" means the app must be foregrounded.
- **Google Places API:** Free tier: limited. $17 per 1,000 requests for Place Details. At scale with 500K users browsing venues: $5,000-20,000/month.
- **Firebase Realtime DB:** Well-suited for real-time group coordination. But real-time group features generate high read/write volumes -- Firebase cost trap per the technical research. A single viral night (Saturday) could spike costs.
- **Push notifications:** Essential for "your friend voted" and "everyone is at the bar." Standard FCM implementation.

### Demo Feasibility: 3/5
Hard to demo a coordination app in 30 seconds because the value is in the GROUP experience, not the individual experience. You would need multiple phones in the demo, showing coordination happening in real time. This is producible but requires more effort than a single-phone demo.

### Scalability Risk: HIGH
Real-time location sharing + group messaging + venue lookups = expensive at scale. Firebase real-time for millions of simultaneous Saturday-night users is a cost bomb. The usage pattern is extremely spiky (Friday and Saturday nights), which is the worst case for auto-scaling cost management.

### App Store Risk: LOW-MEDIUM
Location sharing apps are common. Need clear location usage descriptions. Nothing controversial.

### Market Feasibility: MEDIUM
The "coordinating a night out is painful" problem is real. But the solutions already exist: iMessage group chats, Instagram Close Friends stories, Snapchat Map, Google Maps sharing. Gen Z already has a workflow for this -- it is just fragmented across apps. The question is whether a dedicated app is enough better to justify downloading.

### Monetization Feasibility: LOW
Hard to charge for coordination that iMessage does for free. Venue partnerships (promoted venues) require sales infrastructure. Subscription for premium features (larger groups, analytics) is a stretch.

### Network Effect Dependency: CRITICAL
**Same fatal flaw as DeadPlan.** Every person in the friend group needs the app. One holdout and the group reverts to iMessage. You are competing with the default messaging app on every iPhone. This is an almost impossible cold start problem.

### RED FLAGS
- **Competing with iMessage.** This is arguably the hardest competition in the entire iOS ecosystem. Every iPhone user already has a group coordination tool that everyone in their friend group already uses.
- **100% group adoption required.** The value disappears if even one friend does not have the app.
- **Spiky usage pattern** (weekend nights only) makes retention metrics look terrible and costs unpredictable.
- **Location sharing privacy concerns** are a growing sensitivity among Gen Z.
- Snapchat Map already does the location-sharing part. Google Maps does shared location. Yelp does venue suggestions.
- This combines 3 features that already exist in separate apps, but none of those apps have cold start problems because they already have users.

### OVERALL VERDICT: RED
Critical network effect dependency + competing with iMessage + spiky usage + no clear monetization. Every feature already exists in apps that people already have. The aggregation thesis ("one app for everything night-out") sounds nice but cannot overcome the cold start problem. Skip.

---

## 15. PriceSnap -- Camera-Based Product Price Comparison

**Concept:** Point camera at product, AI identifies it, finds cheaper prices online/nearby.

### Technical Feasibility: 2/5

Product identification via camera is achievable (OpenAI Vision, Google Lens, or barcode scanning). The impossible part is **real-time price comparison data.**

- **No public API provides universal real-time product pricing.** Amazon's Product Advertising API is restricted and heavily rate-limited. Google Shopping API was deprecated years ago. Walmart, Target, and other retailers do not offer public pricing APIs.
- **Barcode scanning** can identify UPC codes, but translating UPC -> current prices at multiple retailers requires a pricing database that does not exist for free.
- **Web scraping retailers** violates their Terms of Service and they actively block it (anti-bot measures, CAPTCHAs, IP blocking).
- **Google Shopping tab scraping:** Possible but fragile, legally gray, and will break.

### API/Platform Risks
- **Price data is the fundamental blocker.** No reliable, affordable, comprehensive source of real-time product prices exists for a solo developer.
- **Amazon Product Advertising API:** Requires an Associates account, has strict rate limits (1 request/second), and Amazon can revoke access at any time.
- **OpenAI Vision for product identification:** Works well for common products but unreliably for niche items.
- **Barcode scanning (Vision framework):** Fast and reliable on-device. But barcode -> price data is the broken link.

### Demo Feasibility: 3/5
The "point, identify, compare" demo is visually impressive if it works. But a demo with a few hard-coded products does not reflect real-world performance. The moment you scan a product not in your database, the experience is "product not found" or "no price data available."

### Scalability Risk: HIGH
Price data API calls (if you can even get them) are expensive. Maintaining a product+price database is operationally intensive. Prices change hourly.

### App Store Risk: LOW
No controversial features. Standard camera + data display app.

### Market Feasibility: HIGH
Gen Z is price-sensitive (48% financially insecure, living paycheck to paycheck). The desire to find cheaper options is universal and strong.

### Monetization Feasibility: MEDIUM
Affiliate links to retailers (Amazon Associates, etc.) provide commission on purchases. This is a proven monetization model (Honey, Capital One Shopping). But requires the price data infrastructure to work first.

### Network Effect Dependency: NONE
Single-player utility. No cold start problem.

### RED FLAGS
- **No reliable price data source.** This is the same category-killer as OrderFor's menu data problem. The app's core feature depends on data that is not freely or cheaply available.
- **Google Lens already does this.** Point your camera at a product with Google Lens and it identifies it and shows shopping results. You are building a worse version of a free Google feature.
- **Honey and Capital One Shopping** already solve online price comparison (as browser extensions). You are competing with well-funded incumbents.
- **Barcode scanning apps exist** (ShopSavvy, BuyVia) and have struggled to maintain comprehensive pricing databases despite years of effort and funding.
- Real-time pricing across retailers is a data pipeline problem that requires engineering teams, not a solo dev.

### OVERALL VERDICT: RED
Google Lens already does this for free. Price data APIs do not exist in a usable format for solo developers. Companies with entire engineering teams (ShopSavvy, BuyVia, Honey) have struggled with this data problem. A solo dev cannot solve it in 2 weeks. Skip.

---

# SUMMARY RANKINGS

## Tier 1: GREEN -- Build These

| Rank | App | Technical | Demo | Market | Verdict |
|------|-----|-----------|------|--------|---------|
| 1 | **FocusCreature** | 5/5 | 5/5 | Very High | GREEN |
| 2 | **GhostJob** | 4/5 | 5/5 | Very High | GREEN |

## Tier 2: YELLOW -- Proceed with Caution

| Rank | App | Technical | Demo | Market | Key Risk |
|------|-----|-----------|------|--------|----------|
| 3 | **CalmCall** | 3/5 | 5/5 | Very High | Voice AI latency + cost at scale |
| 4 | **MoodSnap** | 5/5 | 4/5 | High | Screen Time API entitlement + 2-week payoff delay |
| 5 | **SaveStreak** | 3/5 | 4/5 | High | Without real money movement, just a habit tracker |
| 6 | **PhoneScore** | 3/5 | 4/5 | High | Screen Time API entitlement (binary blocker) |
| 7 | **SplitSync** | 4/5 | 3/5 | Medium-High | Splitwise dominance + network effect dependency |

## Tier 3: RED -- Skip or Fundamentally Rethink

| Rank | App | Technical | Demo | Market | Fatal Flaw |
|------|-----|-----------|------|--------|------------|
| 8 | **SkillSprint** | 4/5 | 2/5 | Medium | No TikTok demo moment |
| 9 | **DoomBreak** | 2/5 | 3/5 | Medium-High | Restricted API is binary blocker + Apple competition |
| 10 | **GigPulse** | 2/5 | 2/5 | Medium | Bank API onboarding takes months |
| 11 | **NightOut** | 3/5 | 3/5 | Medium | Competing with iMessage + 100% group adoption required |
| 12 | **DeadPlan** | 2/5 | 4/5 | High | Payment escrow regulation + network effect + Apple IAP 30% cut |
| 13 | **WalkTalk** | 3/5 | 2/5 | Low-Medium | Gen Z hates phone calls + cannot detect calls on iOS |
| 14 | **PriceSnap** | 2/5 | 3/5 | High | No price data API + Google Lens already does this |
| 15 | **OrderFor** | 2/5 | 2/5 | Medium | No menu data API exists |

---

# STRATEGIC RECOMMENDATIONS

## The Obvious Build: FocusCreature

FocusCreature checks every box. Technical feasibility is the highest on the list (no APIs, no backend, no compliance). The demo is tailor-made for TikTok (Dynamic Island + cute creature + destruction animation). The market is massive and growing (50x projected growth in digital detox). Monetization is proven (creature packs + subscription). The only risk is differentiation from Focus Friend and Forest, which is a design challenge, not a technical one.

**Action:** Start building immediately. Focus differentiation effort on a unique creature mechanic that Focus Friend does not have.

## The High-Upside Bet: GhostJob

GhostJob is the strongest idea for TikTok virality. The demo format is perfect (one input -> one dramatic output, same as Cal AI and Umax). The pain point is emotionally charged and universally felt. The technical build is 3-5 days. The accuracy concern is real but manageable with strong disclaimers. The community ghost job database creates a genuine data moat over time.

**Action:** Build and launch fast. Use "paste job description" (not URL) for MVP to avoid scraping issues. Invest in prompt engineering for accuracy. Add community verification layer in V2.

## The Dark Horse: CalmCall

CalmCall has the highest market need of any idea on the list (908% increase in social anxiety treatment) and the most emotionally compelling TikTok demo. The risk is entirely technical (voice AI quality) and financial (API cost at scale). If you can make the voice interaction feel natural and manage costs with aggressive rate limiting, this could be the breakout hit.

**Action:** Build a voice prototype FIRST (1-2 days). Test the OpenAI Realtime API quality. If it feels natural, commit to the full build. If it is laggy, pivot to text-based practice as the MVP and add voice as premium later.

## The Portfolio Play

Based on the Blake Anderson playbook (3 apps, $10M+ combined revenue), consider building 2-3 of the GREEN/YELLOW ideas simultaneously:

1. **FocusCreature** (safe bet, proven category)
2. **GhostJob** (highest viral potential, unique positioning)
3. **MoodSnap** or **SaveStreak** (simple to build, different audience segment)

This diversifies risk and maximizes the chance that at least one app catches a TikTok trend wave.

---

# APPENDIX: COMMON FAILURE PATTERNS IDENTIFIED

1. **The Data Dependency Trap** (OrderFor, PriceSnap, GigPulse): Apps whose core value depends on external data that does not exist in an accessible format. No amount of clever code can overcome missing data.

2. **The Network Effect Death Spiral** (DeadPlan, NightOut, SplitSync): Apps that require 100% group adoption to function. The people who download the app are the enthusiasts; the people who need to download it are the reluctant friends. This gap is nearly impossible to close via TikTok marketing.

3. **The Platform Gatekeeper** (DoomBreak, PhoneScore, MoodSnap): Apps whose core feature depends on Apple granting a restricted API entitlement. Binary risk that cannot be mitigated through engineering.

4. **The Demo Gap** (SkillSprint, WalkTalk, GigPulse): Apps whose value is longitudinal (builds over weeks/months) but whose marketing channel (TikTok) demands instant gratification. If you cannot show the "wow" in 30 seconds, TikTok marketing will not work.

5. **The Incumbent Moat** (SplitSync vs Splitwise, PriceSnap vs Google Lens, GigPulse vs Copilot): Apps entering categories where well-funded incumbents have spent years building network effects, data, and brand recognition. A solo dev MVP cannot compete on features; it must compete on positioning, niche, or distribution channel.
