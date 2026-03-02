# FEASIBILITY FRAMEWORK FOR SOLO/SMALL-TEAM APP DEVELOPMENT (Gen Z Target)
## Brutally Honest Assessment -- February 2026

---

## 1. TECHNICAL FEASIBILITY FOR A SOLO DEVELOPER

### What AI/ML APIs Are Actually Reliable Enough for Production?

**RELIABLE (Ship with confidence):**
- **Text generation/analysis** (Claude Sonnet 4.5, GPT-4o): Hallucination rates down to ~6% on GPT-5.2, Claude maintains stability through long operations. For text-based features (summarization, rewriting, Q&A, analysis), these are production-ready.
- **OCR/Text extraction**: >95% accuracy on printed text. Open-source OCR models in 2026 claim 95% on document parsing. Reliable for receipts, documents, business cards.
- **Text classification/sentiment**: Highly reliable. Standard NLP task that works well.
- **Code generation/assistance**: Strong for scaffolding, boilerplate, simple functions. Less reliable for complex logic.

**MOSTLY RELIABLE (Use with guardrails):**
- **Image understanding/description** (Claude Vision, GPT-4V): Good at describing what's in a well-lit, clear photo. Struggles with poor lighting, unusual angles, small objects, closely spaced items.
- **Structured data extraction from text**: Works well with clear formats, less reliable with messy/ambiguous inputs.
- **Translation**: Good for common languages, weaker for less common ones.

**UNRELIABLE (Don't build core features on this):**
- **Precise object counting in images**: AI still misses small or closely spaced objects.
- **Identifying EVERYTHING in a fridge photo**: Confirmed -- this is still unreliable. Poor lighting, overlapping items, unusual containers = frequent misidentification. The user was RIGHT to reject FridgeCook.
- **Handwriting recognition**: Still significantly below human accuracy, especially cursive.
- **AI-generated content detection**: Accuracy often below 50% for mixed/paraphrased content.
- **Real-time video analysis on mobile**: Computationally expensive, battery drain, latency issues.
- **Anything requiring 100% accuracy**: AI is probabilistic. If a single wrong answer causes real harm (medical, financial, legal), you need human oversight.

### Mobile Framework Recommendations

| Framework | Best For | MVP Build Time | Learning Curve |
|-----------|----------|---------------|----------------|
| **React Native + Expo** | JS devs, fastest MVP | 3-5 days (simple), 2-4 weeks (medium) | 1-2 months if you know JS |
| **Flutter** | Best performance, single codebase | 1-2 weeks (simple), 3-6 weeks (medium) | 2-3 months (must learn Dart) |
| **SwiftUI** | iOS-only, premium feel | 1-2 weeks (simple), 3-6 weeks (medium) | 2-3 months |

**Recommendation**: React Native + Expo for MVP speed. You can always rebuild later if you hit scale.

### Backend Services: Cost at Scale

| Service | Free Tier | 10K Users/mo | 100K Users/mo | 1M Users/mo |
|---------|-----------|-------------|--------------|-------------|
| **Supabase** | Generous free tier | $35-75/mo | $100-200/mo | $500-1,500/mo |
| **Firebase** | Good free tier | $50-150/mo | $200-600/mo | $1,000-5,000/mo |
| **Vercel + Planetscale** | Free tiers exist | $20-50/mo | $100-300/mo | Varies widely |

**Warning on Firebase**: Poorly optimized Firestore queries can trigger millions of reads. A single misconfigured listener can generate $500+ in unexpected charges. Supabase is typically 4-5x cheaper at equivalent usage.

### AI API Costs Per Request (2026)

| Model | Input Cost/1M tokens | Output Cost/1M tokens | Cost per avg request (~1K tokens) |
|-------|---------------------|----------------------|----------------------------------|
| **Claude Haiku 4.5** | $1 | $5 | ~$0.003-0.006 |
| **Claude Sonnet 4.5** | $3 | $15 | ~$0.009-0.018 |
| **Claude Opus 4.5** | $5 | $25 | ~$0.015-0.030 |
| **GPT-4o** | $5 | $15 | ~$0.010-0.020 |

**Cost optimization**: Prompt caching (90% savings on repeated context) and batch API (50% discount) can dramatically reduce costs. At 100K users making 5 requests/day with Claude Haiku: ~$1,500-3,000/month in API costs alone.

**Critical math**: If your app relies heavily on AI and you have 100K users, AI API costs alone can be $1,500-5,000+/month BEFORE server costs. Your monetization MUST cover this.

### Realistic Build Times for a Solo Developer

| App Complexity | Description | Build to MVP | Build to v1.0 |
|---------------|-------------|-------------|---------------|
| **Simple** | Single-feature utility, no backend | 1-2 weeks | 1-2 months |
| **Medium** | 3-5 features, auth, backend, basic AI | 4-8 weeks | 2-4 months |
| **Complex** | Social features, real-time, heavy AI, media | 3-6 months | 6-12 months |

---

## 2. ADOPTION FRICTION ANALYSIS

### The Brutal Funnel: TikTok to Active User

| Stage | Conversion Rate | Cumulative |
|-------|----------------|-----------|
| Sees TikTok ad/viral video | 100% | 100% |
| Watches past 2 seconds | 30.7% | 30.7% |
| Clicks through to profile/link | 0.73-0.84% CTR | ~0.8% |
| Clicks app store link from profile | 10-30% | ~0.08-0.24% |
| Actually downloads app | 1.5-3% of link clicks | ~0.001-0.007% |
| Opens app Day 1 | ~70-80% of downloads | ~0.001-0.006% |
| Returns Day 7 | 10-15% of openers | ~0.0001-0.0009% |
| Still active Day 30 | 5-7% of openers | ~0.00005-0.0004% |

**Translation**: For every 1 MILLION people who see your TikTok, maybe 10-70 download the app, and 0.5-4 are still using it after 30 days. Organic/viral content performs better than ads, but the funnel is still brutal.

**Paid acquisition cost**: $1.75-4.00 per install via TikTok ads.

### Retention by Category (Day 1 / Day 7 / Day 30)

| Category | Day 1 | Day 7 | Day 30 |
|----------|-------|-------|--------|
| **Finance/Banking** | 30.3% | ~18% | 11.6% |
| **News** | 35.9% (iOS) | ~15% | ~8% |
| **Gaming** | 28.7-32.2% | ~12% | 2.3-5.4% |
| **Shopping** | 24.5% | ~12% | 5.6% |
| **Social Media** | 26.3% | ~12% | 3.9% |
| **Health & Fitness** | ~20% | ~10% | ~4% |
| **Education** | ~18% | ~8% | ~2% |

**Key insight**: Finance apps have the BEST Day 30 retention (11.6%) because they solve ongoing, recurring problems (checking balances, tracking spending). Education apps have the WORST (2%) because motivation fades. This is the vitamin vs. painkiller distinction in action.

### Network Effect Apps vs. Standalone Value Apps

**Why network-effect-dependent apps almost always fail for indie devs:**
- You must reach "critical mass" before the app has any value
- Before critical mass, every user has a bad experience ("there's nobody here")
- Each user who churns makes it harder for the next user to stay
- Marketing spend is essentially wasted until critical mass is hit
- Even well-funded startups fail at this (Google+, Ello, Peach, etc.)

**The user was RIGHT to reject TouchGrass**: Getting friends to download is the single hardest growth challenge in apps. You're essentially asking each user to do your marketing for them, AND their experience is bad until their friends comply.

**Standalone value apps succeed because:**
- Every single download = a satisfied user (if the app is good)
- Word-of-mouth is genuine ("I use this, it's great") vs. coerced ("please download this so I can use it")
- You can iterate and improve with even 100 users
- Marketing ROI is immediate and measurable

---

## 3. WILL GEN Z ACTUALLY PAY? MONETIZATION FEASIBILITY

### What Gen Z Pays For

Gen Z spends an average of ~$305/month on subscriptions (3x what Gen X spends). 93% have at least one subscription. But here's WHERE that money goes:

| Category | % of Gen Z Paying | Willingness |
|----------|------------------|------------|
| Music streaming (Spotify, Apple Music) | 59% | Very high |
| Video streaming (Netflix, etc.) | 82% | Very high |
| Gaming subscriptions | 46% | High |
| Social media premium | 24% | Growing |
| Productivity/utility apps | Low single digits | Low unless "painkiller" |

**The uncomfortable truth**: Gen Z pays for ENTERTAINMENT and CONTENT, not tools. They'll pay $10.99/month for Spotify without blinking but agonize over $4.99/month for a productivity app. The exception is when the tool solves an URGENT, RECURRING problem.

### Free-to-Paid Conversion: The Real Numbers

| Model | Median Conversion Rate | Notes |
|-------|----------------------|-------|
| **Hard paywall** (pay before using) | 12.1% | Higher conversion but fewer downloads |
| **Freemium** (free core, paid premium) | 2.2% | More downloads but much lower conversion |
| **Free trial** (7-day) | ~30-40% trial-to-paid | But only ~5-10% of users start trials |
| **Free trial** (30-day) | ~45.7% trial-to-paid | Highest conversion but longest wait for revenue |

**Critical insight**: 80-90% of all trial starts happen on Day 0. If your onboarding doesn't demonstrate value in the first session, you've lost them.

### Revenue Math for Indie Developers

**Scenario: 10,000 downloads, freemium model at $6.99/month**
- Active users after 30 days: 500-700 (5-7% retention)
- Users who convert to paid: 11-15 (2.2% of active users)
- Monthly revenue: $77-105
- Apple/Google take 30%: $54-74 net
- AI API costs for free users: potentially $200-500/month
- **Result: You're LOSING money**

**Scenario: 100,000 downloads, freemium at $6.99/month**
- Active users after 30 days: 5,000-7,000
- Paid users: 110-154
- Monthly revenue: $769-1,077
- After Apple/Google cut: $538-754
- AI API costs: $1,500-3,000/month
- **Result: Still potentially losing money if AI-heavy**

**Scenario: 100,000 downloads, freemium at $6.99/month, AI only for paid users**
- Paid users: 110-154
- Monthly revenue after store cut: $538-754
- AI API costs (paid users only, ~5 requests/day): $50-150/month
- Server costs: $100-200/month
- **Result: $188-404/month profit. Barely survivable.**

**The breakeven reality**: You typically need 500-1,000 paying subscribers at $5-7/month to make a modest living ($2,000-4,000/month after costs and store cuts). At a 2.2% freemium conversion rate, that means 23,000-45,000 monthly active users. At 5-7% Day 30 retention, that means 330,000-900,000 total downloads to reach that point.

### Real Indie Developer Revenue Data (2025)

- **Top performer**: Marc Lou's portfolio = $124K/month across 11+ products (exceptional outlier)
- **Strong performer**: Bannerbear = ~$50K/month (B2B SaaS, not a mobile app)
- **Median indie developer**: Shipped 8 products, earned $1,464 TOTAL in a year
- **Harsh stat**: 92% of indie apps fail in their first year
- **Distribution**: 67% of developers compete for less than 20% of store revenues

---

## 4. COMPETITION FEASIBILITY

### Category-by-Category Competition Analysis

**Personal Finance (Entrenched players: Mint/Credit Karma, YNAB, Robinhood, Venmo)**
- Winner-take-most dynamics due to data network effects (more transaction data = better insights)
- Regulatory complexity (financial data handling)
- Gap opportunity: Niche demographics (Gen Z-specific budgeting), specific use cases (splitting rent, tracking subscriptions specifically)

**Productivity (Entrenched players: Notion, Todoist, Apple Notes, Google Keep)**
- Fragmented market -- room for multiple players IF you have a clear differentiator
- Gap opportunity: Hyper-specific productivity (e.g., "productivity for ADHD," "productivity for freelancers")

**Health/Wellness (Entrenched players: MyFitnessPal, Headspace, Calm, Apple Health)**
- Fragmented market with room for niche players
- Gap opportunity: Specific conditions, specific demographics, specific approaches not well-served

**Career Tools (Entrenched players: LinkedIn, Indeed, Glassdoor)**
- LinkedIn is winner-take-all for networking but NOT for job prep, resume help, skill building
- Gap opportunity: Interview prep, resume optimization, salary negotiation, career switching

**Content Creation (Entrenched players: Canva, CapCut, Adobe)**
- Highly fragmented, always room for specialized tools
- Gap opportunity: Platform-specific optimization, niche content types, AI-powered shortcuts

### Where Solo Developers Can Actually Compete

1. **Niches too small for big companies to care about** -- A $5M/year market is irrelevant to Google but life-changing for a solo dev
2. **Speed of innovation** -- You can ship a new AI feature in days; big companies take months
3. **Opinionated design** -- Big apps serve everyone; you can serve one specific persona perfectly
4. **Categories where "good enough" beats "best"** -- Users don't need the best note app, they need one that fits their specific workflow

### Winner-Take-All vs. Fragmented Markets

| Market Type | Examples | Solo Dev Opportunity |
|-------------|----------|---------------------|
| **Winner-take-all** | Social networks, ride-sharing, messaging | Almost zero |
| **Winner-take-most** | Search, maps, e-commerce | Very low |
| **Oligopoly** (3-5 players) | Streaming, dating, finance | Low-medium (must be differentiated) |
| **Fragmented** | Productivity, health, education, creation tools | Medium-high |
| **Long tail** | Niche utilities, specific-use tools | Highest opportunity |

---

## 5. APP STORE FEASIBILITY

### Rejection Rates and Common Pitfalls

Apple rejected ~25% of 7.77 million submissions in 2024. Top rejection reasons:

1. **Guideline 2.1 -- App Completeness (40%+ of rejections)**: Broken flows, crashes, poor performance, incomplete features. Fix: Test extensively before submission.
2. **Privacy violations**: Raw data requests without justification, missing privacy policy, incorrect App Privacy labels. Fix: Have a privacy policy, justify every data request.
3. **Misleading metadata**: Screenshots that don't match the actual app, inflated descriptions. Fix: Be honest.
4. **Bugs/crashes**: Apps that freeze during onboarding, fail on network transitions. Fix: Test on real devices, including old ones.
5. **Copycat concerns**: Apps that too closely resemble existing popular apps.

### Approval Timeline

- **Standard review**: 24-48 hours (most common)
- **During peak seasons** (holidays, WWDC): Can double to 4-7 days
- **After rejection + resubmission**: Another 24-48 hours
- **Expedited review** (emergency fixes): Available but not guaranteed

### ASO: What Actually Matters

1. **Keywords**: 65% of App Store downloads come from keyword searches. Half are generic searches ("fitness tracker"). Choose keywords people actually search for.
2. **Screenshots**: Apple NOW reads text in your screenshot captions and uses those keywords for ranking. Your screenshots are both a conversion tool AND a discovery tool. Update 2-4x per year.
3. **Ratings**: Below 3.5 stars = significantly reduced visibility. Above 4.0 = measurable ranking boost. Prompt for ratings AFTER a positive experience, never during onboarding.
4. **App name + subtitle**: Most impactful metadata fields. Use your primary keyword here.
5. **First 3 screenshots**: Most users never scroll past these. Front-load your best value proposition.

---

## 6. FEASIBILITY RED FLAGS

### App Ideas That SOUND Good But Consistently Fail

1. **"Uber for X" apps** -- Require simultaneous supply AND demand. Two-sided marketplaces are the hardest business model to bootstrap.
2. **Social apps requiring friends to join first** -- The "empty room" problem kills these before they start.
3. **Habit trackers without a unique hook** -- The app category with the highest abandonment rate. Everyone downloads one in January; nobody uses it by February.
4. **"I'll be the cheaper version of X"** -- Price is almost never the reason someone switches. Incumbent advantages (data lock-in, habit) are too strong.
5. **Apps that require daily use to provide value** -- Unless you solve a truly daily problem (like banking or messaging), most people won't open your app every day.
6. **Gamified everything** -- Gamification creates initial excitement but rarely sustains engagement. Once the novelty wears off, you need real value underneath.
7. **AI wrapper apps** -- "ChatGPT but for [thing]" -- the moat is zero. OpenAI/Anthropic/Google can add your feature natively at any time.

### Death Patterns for Indie Apps

1. **Scope creep death**: Started as a 3-month project, became 18 months, burned out before launch
2. **Distribution death**: Great app, zero marketing plan, nobody knows it exists
3. **Pricing death**: Charged too little ($2-3/mo), needed 10x the users to survive, couldn't reach them
4. **API dependency death**: Built on a third-party API that changed pricing/terms/availability
5. **Retention death**: Viral launch, 50K downloads in a week, 200 users by month 2
6. **Cost death**: AI API costs scaled faster than revenue, bled money with every new user

### Vitamin vs. Painkiller Diagnostic

**Your app is a VITAMIN (risky) if:**
- Users would shrug if it disappeared tomorrow
- The problem it solves is "nice to have" not "need to fix"
- Users need to be educated about WHY they need it
- The value is long-term/abstract ("become a better person")
- There's no specific moment of pain that triggers usage

**Your app is a PAINKILLER (safer bet) if:**
- Users would be frustrated/panicked if it disappeared
- It solves a problem users are ALREADY trying to solve (with worse tools)
- Users actively search for solutions to this problem
- The value is immediate and concrete ("save $50 right now")
- There's a specific trigger event ("I just got a bill I can't afford")

**The best apps are painkillers that BECOME addictive habits**: Solving an acute pain that recurs frequently enough to build habitual usage.

---

## 7. FEASIBILITY RATINGS BY CATEGORY

### Rating Criteria
- **Build Complexity** (1=easy, 10=hard): How hard is it for one person to build?
- **Monetization Potential** (1=low, 10=high): Will people actually pay?
- **Competition** (1=brutal, 10=wide open): How entrenched are incumbents?
- **Adoption Friction** (1=high friction, 10=frictionless): How easy is first-time value delivery?
- **Overall Feasibility** (weighted average favoring monetization and adoption)

### Category Ratings

#### 1. AI-Powered Career Tools
| Factor | Score | Notes |
|--------|-------|-------|
| Build Complexity | 6/10 | AI APIs do heavy lifting, but need quality prompts and UX |
| Monetization | 8/10 | Career = money. People pay for things that help them earn more |
| Competition | 6/10 | LinkedIn dominates networking but NOT job prep/coaching |
| Adoption Friction | 7/10 | Standalone value, clear trigger events (job hunting) |
| **OVERALL** | **7/10** | **Strong category. Painkiller for active job seekers. Risk: seasonal demand.** |

#### 2. Personal Finance Tools
| Factor | Score | Notes |
|--------|-------|-------|
| Build Complexity | 4/10 | Financial data APIs are complex, regulatory concerns |
| Monetization | 6/10 | Gen Z cares about money but hates paying for money tools (ironic) |
| Competition | 3/10 | Mint, YNAB, Robinhood have massive data moats |
| Adoption Friction | 5/10 | Requires linking bank accounts = high trust barrier for new apps |
| **OVERALL** | **4.5/10** | **Hard category. High competition, trust barrier, regulatory risk. Only viable in very specific niches.** |

#### 3. Health/Wellness Tracking
| Factor | Score | Notes |
|--------|-------|-------|
| Build Complexity | 5/10 | HealthKit integration, data visualization, but manageable |
| Monetization | 5/10 | Crowded, users expect free, Calm/Headspace dominate willingness-to-pay |
| Competition | 4/10 | Apple Health + wearables handle basics. Need clear differentiation |
| Adoption Friction | 6/10 | Standalone value, but low Day 30 retention (~4%) |
| **OVERALL** | **5/10** | **Viable only with a VERY specific niche (e.g., PCOS tracking, ADHD management). Generic wellness = death.** |

#### 4. Content Creation Tools
| Factor | Score | Notes |
|--------|-------|-------|
| Build Complexity | 6/10 | Depends on type. Text tools = easier. Video/image = harder |
| Monetization | 7/10 | Creators invest in tools that help them earn. Clear ROI story |
| Competition | 5/10 | Canva/CapCut dominate broad market, but niches exist |
| Adoption Friction | 8/10 | Strong standalone value. Clear "I made this" moment |
| **OVERALL** | **6.5/10** | **Good category if you find a niche. Platform-specific tools (TikTok caption generator, LinkedIn post optimizer) can work well.** |

#### 5. Learning/Education Apps
| Factor | Score | Notes |
|--------|-------|-------|
| Build Complexity | 5/10 | Content creation is the hard part, not the tech |
| Monetization | 4/10 | WORST Day 30 retention of any category (~2%). Motivation fades |
| Competition | 4/10 | Duolingo, Khan Academy, Coursera are entrenched |
| Adoption Friction | 6/10 | Standalone value, but classic "vitamin" territory |
| **OVERALL** | **4.5/10** | **Extremely hard to retain users. "I should learn X" =/= "I will learn X every day." Avoid unless you have a genuinely novel engagement mechanic.** |

#### 6. Side Hustle/Freelance Management
| Factor | Score | Notes |
|--------|-------|-------|
| Build Complexity | 6/10 | Invoicing, time tracking, client management -- many features needed |
| Monetization | 7/10 | Freelancers understand paying for business tools. Clear ROI |
| Competition | 5/10 | Fragmented. No dominant player for Gen Z freelancers specifically |
| Adoption Friction | 6/10 | Need to be actively freelancing to find value |
| **OVERALL** | **6/10** | **Decent if targeted at a specific freelancer niche (e.g., Depop sellers, Etsy creators, TikTok UGC creators).** |

#### 7. Dating/Relationship Tools
| Factor | Score | Notes |
|--------|-------|-------|
| Build Complexity | 3/10 | Two-sided marketplace, safety/moderation concerns, trust issues |
| Monetization | 6/10 | People pay for dating, but acquisition costs are extreme |
| Competition | 2/10 | Tinder/Hinge/Bumble have MASSIVE network effects |
| Adoption Friction | 2/10 | Classic network effect dependency. Useless without other users |
| **OVERALL** | **3/10** | **Almost impossible for a solo dev. Even well-funded startups (Coffee Meets Bagel, The League) struggle against incumbents. Avoid.** |

#### 8. Productivity/Organization
| Factor | Score | Notes |
|--------|-------|-------|
| Build Complexity | 5/10 | Can start simple and expand |
| Monetization | 5/10 | Gen Z expects productivity tools to be free (Google, Apple, Notion free tier) |
| Competition | 3/10 | Notion, Todoist, Apple Notes -- very crowded generic space |
| Adoption Friction | 7/10 | Standalone value, low switching cost (but also low switching cost AWAY) |
| **OVERALL** | **5/10** | **Only viable with extreme specificity. "Productivity for X persona" not "productivity for everyone." The generic space is a graveyard.** |

#### 9. Shopping/Deal Finding
| Factor | Score | Notes |
|--------|-------|-------|
| Build Complexity | 5/10 | Price tracking APIs, affiliate integration, notifications |
| Monetization | 6/10 | Affiliate revenue + Gen Z loves deals. Can monetize without subscriptions |
| Competition | 4/10 | Honey (PayPal), RetailMeNot, Rakuten have scale advantages |
| Adoption Friction | 7/10 | Clear standalone value ("I saved $X"), strong trigger moments |
| **OVERALL** | **5.5/10** | **Affiliate model means you don't need users to pay, which is good. But competing with browser extensions and entrenched players is hard. Niche-specific (e.g., thrift/resale deals, student discounts only) could work.** |

#### 10. Self-Improvement/Personal Development
| Factor | Score | Notes |
|--------|-------|-------|
| Build Complexity | 5/10 | Journals, trackers, prompts -- straightforward tech |
| Monetization | 4/10 | Peak vitamin territory. "I should improve myself" fades fast |
| Competition | 5/10 | Fragmented but also saturated (thousands of journal/gratitude apps) |
| Adoption Friction | 6/10 | Easy first use, terrible long-term retention |
| **OVERALL** | **4/10** | **The "New Year's Resolution" category. Downloads spike in January, churn by February. Very hard to build a business on. Unless tied to a concrete outcome (career, money, health diagnosis), avoid.** |

---

## FEASIBILITY QUICK-CHECK: EVALUATE ANY APP IDEA

### The 10-Question Kill Screen

Score each 1-5. If total < 25, strongly reconsider. If total < 20, kill the idea.

1. **Does it deliver value to a SINGLE user on Day 1?** (No friends/network needed)
2. **Is it solving a problem people are ALREADY trying to solve?** (Not educating them about a new problem)
3. **Would users notice and be frustrated if it disappeared?** (Painkiller test)
4. **Can you build an MVP in under 6 weeks?** (Solo dev timeline reality)
5. **Can you describe the value in one sentence a 19-year-old would repeat to a friend?** (Viral potential)
6. **Is there a natural trigger event that drives someone to open the app?** (Not just "I should use this")
7. **Can you monetize without needing 100K+ users?** (Revenue reality)
8. **Are AI API costs manageable if every free user generates requests?** (Cost death prevention)
9. **Is the competitive landscape fragmented (not winner-take-all)?** (Room to exist)
10. **Does the category have >5% Day 30 retention benchmarks?** (Retention floor)

### The Revenue Sanity Check

Before building, fill in these numbers:
- Realistic downloads in Month 1: ___
- Day 30 retention rate (use category benchmark): ___
- Monthly active users = Downloads x Retention: ___
- Paid conversion rate (use 2.2% for freemium): ___
- Paying users = MAU x Conversion: ___
- Monthly revenue = Paying users x Price: ___
- Apple/Google cut (30%): ___
- AI API costs per month: ___
- Server costs per month: ___
- **Net monthly revenue**: ___

If net monthly revenue at realistic download numbers doesn't cover your basic expenses within 6-12 months, the unit economics don't work.

### The "Would I Actually Use This?" Gut Check

Ask 10 people in your target demographic (not friends/family who will lie to be nice):
1. "Do you currently have this problem?" (Not "would you have this problem")
2. "What do you currently do about it?" (If "nothing," it might not be a real pain point)
3. "Would you pay $7/month for this?" (Watch their face, not their words)
4. "Would you download this app right now if I sent you the link?" (Measure follow-through, not intent)

---

## KEY TAKEAWAYS: THE FEASIBILITY HIERARCHY

### MOST FEASIBLE for a solo dev targeting Gen Z:
1. **AI-powered career tools** (7/10) -- Painkiller, clear trigger, people pay for career advancement
2. **Content creation tools** (6.5/10) -- Standalone value, creators invest in their craft, niche-friendly
3. **Side hustle/freelance tools** (6/10) -- Clear ROI for users, niche opportunities abound

### MODERATELY FEASIBLE:
4. **Shopping/deal finding** (5.5/10) -- Affiliate model avoids "will they pay?" problem
5. **Productivity** (5/10) -- Only with extreme niche focus
6. **Health/wellness** (5/10) -- Only with specific condition/demographic focus

### LEAST FEASIBLE:
7. **Learning/education** (4.5/10) -- Retention cliff is a business killer
8. **Personal finance** (4.5/10) -- Trust barriers, regulatory complexity, entrenched competition
9. **Self-improvement** (4/10) -- Peak vitamin, terrible retention
10. **Dating/relationships** (3/10) -- Network effects make this nearly impossible for a solo dev

### THE GOLDEN RULE:
**Build something one person would pay $7/month for on Day 1, not something a million people would "totally download" but never open again.**

---

## SOURCES

- [AI API Pricing Comparison 2026 - IntuitionLabs](https://intuitionlabs.ai/articles/ai-api-pricing-comparison-grok-gemini-openai-claude)
- [Claude Sonnet 4.6 vs GPT-5 Developer Benchmark - SitePoint](https://www.sitepoint.com/claude-sonnet-4-6-vs-gpt-5-the-2026-developer-benchmark/)
- [React Native vs Flutter 2026 - MobiLoud](https://www.mobiloud.com/blog/react-native-vs-flutter)
- [Flutter vs React Native vs SwiftUI 2026 - Index.dev](https://www.index.dev/skill-vs-skill/swiftui-vs-flutter-vs-react-native)
- [Supabase vs Firebase Pricing - GetMonetizely](https://www.getmonetizely.com/articles/supabase-vs-firebase-which-baas-pricing-model-actually-saves-you-money-2cc4f)
- [Supabase Pricing 2026 Complete Breakdown - MetaCTO](https://www.metacto.com/blogs/the-true-cost-of-supabase-a-comprehensive-guide-to-pricing-integration-and-maintenance)
- [Gen Z Consumer Trends - PwC](https://www.pwc.com/us/en/industries/consumer-markets/library/gen-z-consumer-trends.html)
- [Gen Z Spending Statistics 2026 - PassiveSecrets](https://passivesecrets.com/gen-z-vs-millennials-spending-statistics/)
- [Gen Z Subscription Habits - Recurly](https://recurly.com/press/gen-z-fickle-subscription-habits-a-double-edged-sword-for-subscription-services/)
- [Gen Z Boosts Subscription Economy - Visa](https://corporate.visa.com/en/sites/visa-perspectives/trends-insights/gen-z-boosts-subscription-economy-tripling-spend-from-older-generations.html)
- [Gen Z Subscribes 26% More - Bango/TheWrap](https://www.thewrap.com/gen-z-most-subscribed-generation-study-bango/)
- [App Retention Benchmarks 2026 - Enable3](https://enable3.io/blog/app-retention-benchmarks-2025)
- [Mobile App Retention Benchmarks 2025 - UXCam](https://uxcam.com/blog/mobile-app-retention-benchmarks/)
- [Mobile App Retention - Business of Apps](https://www.businessofapps.com/guide/mobile-app-retention/)
- [TikTok Ads App Download Conversion - Napolify](https://napolify.com/blogs/news/tiktok-ads-app-download-conversion)
- [State of Subscription Apps 2025 - RevenueCat](https://www.revenuecat.com/state-of-subscription-apps-2025/)
- [Free Trial Conversion Rates - Adapty](https://adapty.io/blog/trial-conversion-rates-for-in-app-subscriptions/)
- [Top Indie Apps Revenue - Market Clarity](https://mktclarity.com/blogs/news/indie-apps-top)
- [Indie Developer 2025 Recap - Roman Koch](https://medium.com/@romankoch/my-2025-recap-as-an-indie-developer-6846593eaad6)
- [Bootstrapped Indie App Growth - Octospark](https://octospark.ai/blog/bootstrapped-indie-app-growth-strategies-zero-to-100k)
- [Apple App Store Rejection Reasons 2025 - Twinr](https://twinr.dev/blogs/apple-app-store-rejection-reasons-2025/)
- [App Store Optimization Complete Guide 2025 - Udonis](https://www.blog.udonis.co/mobile-marketing/mobile-apps/complete-guide-to-app-store-optimization)
- [App Store Algorithm Change 2025 - Appfigures](https://appfigures.com/resources/guides/app-store-algorithm-update-2025)
- [Why App Projects Fail - Foresight Mobile](https://foresightmobile.com/blog/why-app-projects-fail-before-launch)
- [Solo Dev Projects Fail - Medium](https://medium.com/@yogxworld/this-is-why-most-solo-dev-projects-fail-ec544baa76ab)
- [Vitamin vs Painkiller - StartupAspire](https://medium.com/@startupaspire/are-you-solving-a-vitamin-or-a-painkiller-problem-an-in-depth-exploration-fd242ad7b470)
- [Underserved Markets and Niches 2026 - Market Clarity](https://mktclarity.com/blogs/news/list-underserved-niches)
- [Image Recognition Tools 2026 - AIMultiple](https://research.aimultiple.com/image-recognition-software/)
- [OCR Technology State 2026 - AIMultiple](https://research.aimultiple.com/ocr-technology/)
- [App Store Statistics 2026 - SQ Magazine](https://sqmagazine.co.uk/app-store-statistics/)
- [Network Effects Manual - NFX](https://www.nfx.com/post/network-effects-manual)
