# Gen Z UX Design Patterns & Principles Research
## Mobile App Design Guide for 2024-2025

---

## 1. UX Patterns Gen Z Loves

### Core Design Philosophy
Gen Z apps share a common DNA: **authenticity over polish, function over decoration, intimacy over broadcast.** The most successful Gen Z apps (BeReal, Locket, Gas, NGL, Dispo) reject the hyper-curated aesthetic of millennial-era apps in favor of raw, real, low-pressure interactions.

### Pattern Breakdown by App

**BeReal**
- **One action, one moment**: The entire app revolves around a single daily notification that gives you 2 minutes to capture both front and rear cameras simultaneously
- **Stripped-down UI**: Prioritizes function over unnecessary UI elements. No filters, no editing, no likes count
- **Time constraint as feature**: The 2-minute window creates urgency and authenticity -- you can't stage a photo
- **Dual camera capture**: Shows both what you see and what you look like, reinforcing the "unfiltered" brand promise

**Locket Widget**
- **Home screen as the product**: The widget IS the app -- photos from friends appear directly on your home screen without opening anything
- **Ambient connection**: Creates a feeling of closeness without the compulsive need to open an app and scroll
- **Small group constraint**: Limited to ~20 close friends, removing the follower/like race entirely
- **Platform-native integration**: Uses iOS widgets as the core UX, not just a feature -- the widget is the indispensable centerpiece
- **90M+ downloads** driven by this single, simple idea

**Gas (Anonymous Compliments)**
- **Positive-only anonymity**: Unlike NGL or other anonymous apps, Gas only allows compliments via multiple-choice polls
- **Constraint-driven design**: You don't write messages -- you pick from pre-written compliments about specific people
- **Notification as dopamine**: "Someone said you have the best smile in class" drives instant emotional reward
- **School-based network**: Tied to specific schools, creating a natural, trusted community boundary

**NGL (Anonymous Q&A)**
- **Single-feature focus**: One inbox, one link, one type of interaction
- **Cross-platform shareability**: The "send me anonymous messages" link is designed to be shared on Instagram Stories
- **Curiosity as engagement**: The anonymity creates an irresistible urge to check responses

### What Makes These Apps "Feel Right"

| Principle | Implementation | Why It Works |
|-----------|---------------|--------------|
| **Single-feature focus** | Each app does ONE thing exceptionally well | Reduces cognitive load; instant understanding |
| **Authenticity by design** | Constraints (timers, no filters, anonymous) force realness | Gen Z is exhausted by performative social media |
| **Intimate over broadcast** | Small groups, close friends, school-only | 43% of Gen Z prefer invite-only features over public posts |
| **Gesture-heavy navigation** | Swipe-based interactions, minimal button UI | Feels native to how Gen Z uses phones |
| **Ephemeral/time-bound content** | Disappearing stories, daily resets, time-limited windows | Reduces pressure of permanent content |
| **Widget/notification-first** | Value delivered before you even open the app | Meets users where they are (home screen) |

### Actionable Design Recommendations
1. **Identify your ONE core interaction** and make it impossibly simple -- if it takes more than one tap to do the main thing, simplify
2. **Use constraints as features**: time limits, character limits, group size limits all increase authenticity and reduce decision fatigue
3. **Design for the home screen and notification tray** -- your app's value should be visible before opening it
4. **Build for close friend groups (5-20 people)**, not follower counts
5. **Prioritize gesture-based navigation** over button-heavy interfaces

---

## 2. Onboarding That Works

### The Data
- **77% of daily active users stop using an app within the first 3 days**
- Day 1 retention: Android 22.6%, iOS 25.6%
- "Immediate uninstallers" (0-1 days) are driven by mismatched expectations, poor onboarding, and intrusive permission requests

### Best Practices from Viral Gen Z Apps

**TikTok's Zero-Friction Model**
- Lets users browse content **immediately without signing up**
- Users experience value before any friction occurs
- Account creation only required when they try to interact (like, comment, follow)
- This "value-first, account-second" pattern is the gold standard

**BeReal's Learn-by-Doing Onboarding**
- 4-slide carousel explains the concept (though many users skip it)
- The real onboarding is the **first notification**: BeReal simulates the experience during setup, making users actually do the action rather than just read about it
- Permission requests come with **clear, honest explanations** ("contacts are only used to connect with friends")
- Trust-building language at every permission gate

**Key Onboarding Patterns**

| Pattern | Description | Best For |
|---------|-------------|----------|
| **Value-First** | Let users experience the core feature before signup | Content/discovery apps |
| **Learn-by-Doing** | Walk users through the actual action during onboarding | Action-oriented apps |
| **Social Login** | One-tap signup via Apple, Google, or social accounts | All Gen Z apps |
| **Progressive Disclosure** | Start with ONE feature, reveal complexity over time | Feature-rich apps |
| **Gamified Onboarding** | Progress bars, rewards, achievements during setup | Habit/productivity apps |
| **Contact-Gate** | Request contacts early (with trust language) to show immediate social value | Social apps |

### Time-to-Value Benchmarks
- **Ideal: Under 30 seconds** to first meaningful experience
- **Maximum: Under 60 seconds** before users see why they downloaded
- **Critical moment**: First session must include ONE complete action cycle
- If onboarding takes more than 3 screens before value, you're losing users

### Actionable Design Recommendations
1. **Let users DO the core thing before creating an account** (TikTok model)
2. **Maximum 3 onboarding screens** -- ideally 0 (let the product teach itself)
3. **Offer social login / Apple Sign In** as the primary (ideally only) signup method
4. **Front-load the "aha moment"** -- show what makes you different within 15 seconds
5. **Be radically transparent about permissions** -- explain WHY in plain language
6. **Personalize during onboarding** with a quick (2-3 question) segmentation flow if needed
7. **Use progress indicators** if onboarding has multiple steps -- "Step 2 of 3" reduces abandonment

---

## 3. Retention Mechanics

### Streaks: The Nuclear Retention Weapon

Streaks are the single most powerful retention tool in mobile apps for Gen Z. The psychology is simple: **loss aversion** -- users don't want to break a chain they've invested days/weeks building.

**Case Studies:**
- **Duolingo**: 55% retention rates through streak mechanics and XP rewards; users complete an average of 15 lessons/week vs. 3 for traditional language apps
- **Snapchat**: Streaks are a "trophy of loyalty" for Gen Z, with 1000-day streaks serving as social currency and proof of friendship depth
- **Swiggy**: "Swiggy Streaks" reward consecutive-day ordering, expanded into delivery tracking with real-time gamified animations

**Streak Design Principles:**
- Make the streak visible and prominent (not hidden in settings)
- Send "streak at risk" notifications before it breaks
- Consider "streak freeze" as a premium feature (monetization + retention)
- Tie streaks to social identity ("show friends your streak")

### Beyond Streaks: Full Retention Toolkit

| Mechanic | How It Works | Effectiveness |
|----------|-------------|---------------|
| **Daily notifications (timed)** | BeReal's random daily notification creates appointment viewing | Creates habitual app opening |
| **Social proof & FOMO** | Show what friends are doing ("3 friends posted today") | Up to 60% higher session stickiness |
| **Leaderboards** | Competitive ranking among friends or globally | Works best for fitness, learning, productivity |
| **Progress systems (XP/levels)** | Visible progression through experience points | Makes abstract effort feel tangible |
| **Unlockable content** | New features/content gated behind engagement milestones | Curiosity-driven return visits |
| **Real-time challenges** | Time-limited group challenges or events | Creates urgency + social bonding |
| **Personalized nudges** | AI-driven reminders based on individual behavior patterns | Reduces notification fatigue |
| **Collection mechanics** | Badges, achievements, sticker albums | Completionism drives engagement |

### Gen Z-Specific Preferences
- **Simplicity over complexity**: Gamification mechanics should be straightforward, not requiring extensive instructions
- **Social validation**: Rewards that can be shared/showcased on social media are more motivating than private achievements
- **Competition in small groups**: Friend-group leaderboards > global leaderboards
- **Meaningful progress**: Gen Z can detect "empty" gamification -- the progress needs to connect to real value

### Actionable Design Recommendations
1. **Implement streaks from day 1** -- even a simple "3-day streak" creates behavioral momentum
2. **Make retention mechanics social** -- streaks, achievements, and progress should be shareable/visible to friends
3. **Use "streak freeze" as your first premium feature** -- it monetizes perfectly
4. **Send fewer, higher-quality notifications** -- Gen Z will turn off notification permissions if spammed
5. **Create "appointment content"** -- daily or weekly moments users anticipate (like BeReal's daily notification)
6. **Keep gamification simple**: straightforward rules, clear rewards, no complex point systems

---

## 4. Aesthetic Trends (2025)

### The Big Shift: Emotion Over Perfection

Gen Z design is fundamentally different from millennial design. Where millennials gravitated toward clean, muted, "Kinfolk magazine" aesthetics, Gen Z embraces **chaos, color, and emotional expressiveness**. The driving principle: **real > perfect.**

### Dominant Aesthetic Movements

**Neo-Brutalism (Dominant Trend)**
- Bold typography, raw layouts, clashing colors, visible grid structures
- Intentionally "unfinished" look that rejects over-stylized UI
- Electric yellows, fierce oranges contrasted with stark blacks and whites
- Merging with minimalism to create "bold yet restrained, raw yet refined" designs
- Signals authenticity and rebellion against corporate polish
- **Example apps**: Notion (subtle brutalist elements), various indie apps

**Bold Minimalism (Evolution)**
- Minimalism reimagined: large, edgy typography + oversized buttons + generous white space
- Not the muted minimalism of 2018 -- this is **high-contrast, statement-making simplicity**
- Functional necessity for Gen Z's fast-paced, information-overloaded life
- Clean layouts with ONE bold accent color

**Bento Grid Layouts**
- Modular, card-based layouts that group related content efficiently
- Practical AND aesthetic -- increases app retention through scannable organization
- Works across dashboards, profiles, settings, and content feeds
- Inspired by Apple's marketing design language

**Retro/Y2K Revival**
- Nostalgic callbacks to early 2000s web design, pixel art, and vintage interfaces
- Gradient-heavy, with metallic/chrome effects
- Often combined with modern functionality
- Appeals to Gen Z's ironic appreciation for pre-smartphone aesthetics

### Color Palette Trends
- **High contrast**: Vibrant, saturated colors that command attention
- **Neon accents**: Electric blues, hot pinks, acid greens on dark backgrounds
- **Anti-corporate**: Deliberate rejection of "tech blue" and corporate gray
- **Dark mode as default**: Gen Z overwhelmingly prefers dark interfaces
- **Gradients are back**: Rich, multi-stop gradients (not the subtle ones -- bold, visible ones)

### Typography Trends
- **Oversized, display-weight typefaces** for headers
- **Variable fonts** that shift weight dynamically
- **Mixed type styles**: Combining serif + sans-serif, or formal + handwritten
- **All-caps with wide tracking** for emphasis
- **Accessibility-first**: Legible sizes, clear hierarchy (Gen Z actually cares about this)

### Actionable Design Recommendations
1. **Default to dark mode** with a light mode option (not the reverse)
2. **Use one bold accent color** against a mostly neutral/dark palette
3. **Embrace generous white space** paired with oversized typography
4. **Implement bento grid layouts** for any dashboard/overview screens
5. **Make buttons big and obvious** -- oversized touch targets with clear affordances
6. **Add subtle motion/animation** -- micro-interactions on buttons, transitions between screens
7. **Avoid sterile corporate aesthetics** -- add personality through color, type, and layout choices
8. **Design for screenshots** -- your UI should look good when shared on social media

---

## 5. Social Features That Drive Sharing

### The Privacy Paradox
A critical insight: **Gen Z is going private**. 77% actively use privacy tools to filter who sees their content. 43% prefer invite-only features over public posts. This means sharing features must be designed for **selective, intimate sharing** -- not broadcast.

### Sharing Mechanics That Work

**Organic/Built-In Sharing**

| Feature | How It Works | Why It Drives Sharing |
|---------|-------------|---------------------|
| **Shareable link identity** | NGL's "send me anonymous messages" link shared on IG Stories | The product IS a shareable link |
| **Home screen widgets** | Locket photos appear on friends' home screens | Sharing happens passively, without effort |
| **Screenshot-worthy UI** | Results/achievements designed to be screenshotted and posted | Users become marketing channels |
| **Collaborative features** | Shared playlists, group challenges, co-created content | Inviting friends IS using the product |
| **Referral-as-feature** | "This only works with friends" -- the app requires friends to function | Virality is structural, not promotional |

**Referral & Growth Mechanics**
- **Double-sided rewards**: Both referrer and new user benefit (16% higher customer acquisition)
- **Simple share mechanics**: One-tap link/code sharing (must take under 3 seconds)
- **Social proof triggers**: "5 of your contacts are already here" messaging
- **Gated premium content**: "Unlock X by inviting 3 friends" (works if done tastefully)

**Content Amplification**
- Built-in screenshot/screen recording features
- Shareable "cards" with app branding (Spotify Wrapped, Duolingo achievements)
- Year-in-review/stats features that users want to share
- Template/format standardization that creates recognizable visual language on social media

### The "Invite-Only" Power Move
- 43% of Gen Z prefer invite-only features
- Exclusivity creates desire (see: Clubhouse launch, early Gmail)
- Waitlists with referral-based queue-jumping combine scarcity + virality
- "Close Friends"-style features create tiers of intimacy within the app

### Actionable Design Recommendations
1. **Design your core feature to require friends** -- make the app structurally viral (it only works with others)
2. **Create "shareable artifacts"** -- results, achievements, or content that look good when screenshotted and posted to Stories
3. **Add an app watermark to shared content** (subtle, not obnoxious) so every share is an ad
4. **Implement "X friends are already here"** during onboarding (with contact permission)
5. **Use waitlist + referral queue-jumping** for launch to create scarcity and organic invitations
6. **Build for "Close Friends" sharing** -- selective, intimate sharing > broadcast
7. **Make sharing take ONE tap** -- any additional step kills sharing rate

---

## 6. Anti-Patterns to Avoid

### Instant Uninstall Triggers

**The Data**: An average app loses 77% of active users within the first 3 days. "Immediate uninstallers" (within 0-1 days) are the largest group.

| Anti-Pattern | Impact | Stat/Evidence |
|-------------|--------|---------------|
| **Mismatched ad-to-experience** | Users feel deceived when app doesn't match the ad | #1 driver of 0-day uninstalls |
| **Intrusive permission requests** | Asking for camera, contacts, location all at once during onboarding | Dramatically increases immediate uninstalls |
| **Too many ads** | Aggressive, interruptive advertising | 15%+ of users cite this as primary uninstall reason |
| **Bugs & crashes** | Broken functionality, slow load times | Gen Z has zero tolerance for janky apps |
| **AI slop in feeds** | Algorithmically-generated low-quality content | Users describe social media as "not fun anymore" |
| **Privacy concerns** | Unclear data usage, excessive tracking | 74% of Gen Z are concerned about facial recognition; 77% actively use privacy tools |
| **Subscription traps** | Hard to cancel, hidden auto-renewals | 27% of Gen Z cite inability to easily pause/cancel as reason to leave |
| **Notification spam** | Too many push notifications, especially irrelevant ones | 28% of users uninstall because they feel "spammed" |
| **Slow performance** | Slow load times, laggy UI, heavy app size | Apps that load slowly or have confusing buttons get deleted instantly |
| **Forced account creation** | Requiring signup before showing any value | Users want to see what they're getting first |

### Mental Health & Digital Wellness Concerns
This is a growing and critical factor:
- Gen Z and Millennials are increasingly quick to recognize when apps contribute to burnout
- Increased anxiety, disrupted sleep, and decreased productivity prompt uninstalls
- There's a growing "quiet revolution" of young people deliberately leaving social media
- Apps perceived as manipulative or addictive face backlash

### The Dating App Warning
- Dating apps have the **highest uninstall rates** of any category
- More than half of Gen Z report burnout from dating apps (highest of any age group)
- The lesson: any app that creates more anxiety than value will be abandoned

### Actionable Design Recommendations
1. **Never ask for permissions you don't immediately need** -- request them in context ("to send you photos, we need camera access")
2. **Deliver on your marketing promise** -- the first 30 seconds of the app must match what the ad/TikTok showed
3. **Limit push notifications to 1-2 per day maximum** at first; let users opt up, not down
4. **Include a clear, easy subscription cancellation flow** -- Apple requires this, and Gen Z expects it
5. **Optimize for speed obsessively** -- target <2 second load times
6. **Add a "digital wellbeing" feature** (usage timer, break reminders) -- it builds trust even if rarely used
7. **Be transparent about data**: show a simple permission summary with visual cues instead of dense privacy policies
8. **Never show an ad before the user has experienced value** -- earn the right to monetize

---

## 7. MVP Scope for TikTok Demos

### What to Show in a TikTok Demo

**The Formula: Hook + Demo + Social Proof + CTA**

**Timing:**
- **Total video length**: 15-30 seconds performs best (30-45 seconds max for tutorial-style)
- **The hook**: First 1-3 seconds determine everything -- videos with compelling hooks increase watch-through rates by 40%
- **The demo**: 8-15 seconds showing the ONE core feature in action
- **The CTA**: 3-5 seconds ("link in bio", "available now", "join the waitlist")

### How Polished Does It Need to Look?

**The answer: Authentic > Polished**

- 79% of people say UGC (user-generated content) influences their buying decisions
- 90% trust UGC vs. only 4% who trust branded messages
- UGC posts achieve 28% higher engagement than branded content

**This means:**
- Your app MUST look polished (clean UI, smooth animations, no bugs visible)
- Your VIDEO should look casual/authentic (screen recording with voiceover > produced ad)
- The "I just built this cool thing" energy outperforms professional marketing
- Show the app running on a REAL phone, in a real setting

### MVP Feature Scope for a Compelling Demo

| Must Have | Nice to Have | Don't Need |
|-----------|-------------|------------|
| ONE core feature working smoothly | Polished onboarding flow | Settings page |
| Clean, attractive UI for the main screen | Social login | Full account management |
| Smooth animations/transitions | Push notification example | Edge case handling |
| Real data (not lorem ipsum) | Loading states | Analytics dashboard |
| Working on real device (not simulator) | Dark mode | Admin tools |

### TikTok Content Strategy for App Launch

**Content Types That Work:**
1. **"I built an app that..."** -- personal story + demo (highest engagement)
2. **Problem-solution format** -- "Why does [problem] exist? So I built [app]"
3. **Screen recording walkthroughs** -- casual, voiceover-driven demos
4. **Before/after** -- life without the app vs. life with it
5. **Friend reactions** -- film friends using it for the first time

**Posting Strategy:**
- 1-3 posts per day during launch period
- Peak times: 6-10 AM, 12-3 PM, 7-11 PM
- Use trending sounds where appropriate
- Dynamic captions and on-screen text always

**Hook Templates for App Demos:**
- "I built an app that [does X] and it's kind of insane"
- "POV: You finally have an app that [solves problem]"
- "Why has nobody made this app before?"
- "My friend group has been using this app for [X] and [surprising result]"
- "This app is about to change how you [activity]"

### Actionable Design Recommendations
1. **Build your MVP around ONE feature** that can be demo'd in 10 seconds of screen recording
2. **Make your UI screenshot/video-worthy** -- it needs to look good in a TikTok
3. **Record the demo as a screen recording with casual voiceover** -- not a polished ad
4. **Hook in first 2 seconds**: bold statement or question about the problem you solve
5. **Show the app on a real phone** -- simulator recordings feel fake
6. **End with scarcity**: "join the waitlist" > "download now" for pre-launch
7. **Post 3+ variations** of your demo to let TikTok's algorithm find your audience
8. **Budget: $0** -- organic TikTok content outperforms paid for app discovery

---

## 8. Monetization UX

### Gen Z Spending Reality

**Key stats:**
- Gen Z spends **$118/month on subscriptions** (a quarter pay for 6-10 subscriptions)
- They are **36% more likely** to make in-app microtransaction purchases
- Only **37% maintain all subscriptions** over a year (vs. 79% of Boomers) -- they churn fast
- They're willing to pay but demand clear value and **easy cancellation**
- **88% are willing to share personal data** for better personalized experiences

### Subscription Fatigue Is Real
- 27% cite inability to easily pause/cancel as a top reason to leave
- Gen Z are the generation most likely to be paying for a subscription they're NOT using
- They expect flexibility: pause, downgrade, seasonal plans

### Paywall Design That Converts

**When to Show the Paywall:**
- **During onboarding**: ~50% of trial starts happen here (Mojo case study) -- users are most motivated right after install
- **At success moments**: Right when users achieve something and want more
- **After feature discovery**: When users naturally encounter a premium feature
- **Never before value**: Users must experience the free product first

**Paywall Types & When to Use Them:**

| Type | Description | Best For | Conversion |
|------|-------------|----------|------------|
| **Soft paywall** | Free core features + premium extras locked | Social/utility apps | Lower but sustainable; builds trust |
| **Freemium with limits** | Full features but limited uses per day/week | Tools/productivity | 2-5% convert, top performers 6-8% |
| **Free trial (soft gate)** | Full access for 3-7 days, then paywall | Content/learning apps | Highest conversion when shown during onboarding |
| **Hard paywall** | No access without payment | Only for known brands with proven demand | Highest per-user revenue, lowest acquisition |

**Design Elements That Convert:**

1. **Transparent pricing**: Show monthly, yearly, and trial options clearly -- no hidden toggles
2. **Visual hierarchy**: Single primary CTA color guides attention to the purchase button
3. **Concise copy**: Short bullets (max 7) outlining benefits, not features
4. **Social proof**: "Join 50,000+ users" or friend activity
5. **Savings callout**: "Save 40% with annual" with clear price comparison
6. **Free trial emphasis**: "Try free for 7 days" should be the largest text
7. **Risk reduction**: "Cancel anytime" prominently displayed
8. **Soft pause screens**: Reminders about trial duration reduce auto-renewal anxiety

### Monetization Models That Don't Feel "Scammy"

**Locket's Model (50/50 Ads + Subscription)**
- Free version supported by ads
- "Locket Gold" (~$4/month) removes ads + unlocks extras
- Low price point reduces friction
- Clear value prop: "no ads + bonus features"

**The Freemium Sweet Spot:**
- Give away 80% of value for free
- Premium unlocks convenience, customization, or social features
- **Streak freeze** as a premium feature (Duolingo model) -- monetizes the retention mechanic
- **Cosmetic upgrades** (themes, icons, widgets) over feature gates

**What Feels Scammy (Avoid These):**
- Paywalls that appear before the user has done ANYTHING
- "Free trial" that auto-charges with no warning
- Hiding the close/dismiss button on paywall screens
- Premium features that feel like they should be basic (e.g., unlimited saves)
- Dark patterns on cancellation flows
- Price anchoring with an absurdly expensive option to make the real price look cheap

### A/B Testing Paywalls
- Top apps test paywalls frequently and see **30-50% conversion lifts** through optimized design/copy
- 80% of purchases happen at the **first paywall** shown -- optimize this above all
- Tools: Adapty, RevenueCat, Superwall, Purchasely for no-code paywall testing
- Test: pricing, copy, timing, design, trial length, and plan options

### Actionable Design Recommendations
1. **Start with freemium** -- give away enough value that users love the app before seeing a paywall
2. **Price at $3-5/month** (or $30-40/year) for Gen Z -- low enough to not trigger "subscription fatigue"
3. **Show the paywall at a success moment** ("You just completed 7 days! Unlock unlimited with Pro")
4. **Make cancellation dead simple** -- this builds trust and actually reduces churn
5. **Offer a "streak freeze" or similar retention-preserving premium feature** as your first paid offering
6. **Always include a free trial** with clear end-date messaging
7. **A/B test your paywall** from day one using RevenueCat or Adapty
8. **Consider ads + subscription hybrid** (Locket model) -- gives free users a reason to upgrade that feels fair

---

## Summary: The Gen Z UX Checklist

### Before Building
- [ ] Can you explain the app's value in one sentence?
- [ ] Does the core feature work with ONE tap/interaction?
- [ ] Is it designed for small groups (5-20 friends), not broadcast?
- [ ] Does it require friends to function (structural virality)?

### Onboarding
- [ ] Time to first value: under 30 seconds
- [ ] 3 or fewer onboarding screens
- [ ] Social login available (Apple/Google)
- [ ] Permissions requested in context with clear explanations
- [ ] No forced account creation before experiencing value

### Design
- [ ] Dark mode by default
- [ ] One bold accent color
- [ ] Oversized typography and touch targets
- [ ] Bento grid layout where applicable
- [ ] Screenshot-worthy UI (looks good when shared)
- [ ] Smooth micro-animations and transitions

### Retention
- [ ] Streak mechanic implemented
- [ ] Daily/regular "appointment" moment
- [ ] Progress visible and shareable
- [ ] Notifications: fewer than 2/day, high quality
- [ ] Social proof shown ("friends are active")

### Growth
- [ ] Sharing takes ONE tap
- [ ] Shareable artifacts (results/achievements designed for Stories)
- [ ] "X friends are already here" during onboarding
- [ ] Core feature requires inviting friends
- [ ] Waitlist with referral queue-jumping for launch

### Monetization
- [ ] 80% of value is free
- [ ] Paywall appears at success moments, not before value
- [ ] Pricing: $3-5/month or $30-40/year
- [ ] Free trial with clear duration messaging
- [ ] Easy cancellation flow
- [ ] A/B tested paywall design

### Anti-Patterns Avoided
- [ ] No permission-bombing during onboarding
- [ ] No ads before value delivered
- [ ] No subscription traps / dark patterns
- [ ] No slow load times (target <2s)
- [ ] No notification spam
- [ ] Marketing matches actual app experience

---

## Sources

### UX Patterns & Design Trends
- [How Gen Z is Redefining UI/UX Trends in Mobile Design](https://www.wildnetedge.com/blogs/how-gen-z-ui-ux-is-shaping-the-future-of-mobile-design)
- [Designing for Gen Z and UI Trends](https://www.sanjaydey.com/designing-for-gen-z-ui-trends-next-generation/)
- [Gen Z Design Aesthetics & Modern Branding](https://www.supercharged.studio/blog/gen-z-design-trends)
- [15 Gen Z Design Trends Dominating Modern Design](https://octet.design/journal/gen-z-design-trends/)
- [Design Hacks for Gen Z: Fonts, Captions, and Color Palette](https://medium.com/coax-software-blog/design-hacks-for-gen-z-fonts-captions-and-color-palette-5242ef6a8dd0)
- [UI/UX Design Trends in Mobile Apps for 2025](https://www.chopdawg.com/ui-ux-design-trends-in-mobile-apps-for-2025/)
- [9 Mobile App Design Trends for 2026](https://uxpilot.ai/blogs/mobile-app-design-trends)

### Onboarding
- [Mobile App Onboarding Best Practices](https://blog.usetiful.com/2025/07/mobile-app-onboarding-best-practices-to.html)
- [The Ultimate Guide to In-App Onboarding 2025](https://www.appcues.com/blog/in-app-onboarding)
- [The Ultimate Mobile App Onboarding Guide 2025](https://vwo.com/blog/mobile-app-onboarding-guide/)
- [User Onboarding in Mobile Apps 2025](https://be-dev.pl/blog/user-onboarding-in-mobile-apps-what-patterns-work-in-2025)
- [6 Product Lessons from BeReal](https://tearthemdown.medium.com/6-product-lessons-from-bereal-including-user-education-36564408b9c6)
- [BeReal UX Flow - Page Flows](https://pageflows.com/ios/products/bereal/)

### Retention & Gamification
- [App Gamification in 2025: Retention, ROI & Strategies](https://studiokrew.com/blog/app-gamification-strategies-2025/)
- [Streak Mechanism Key with Gen Z on Gamified News App](https://pressgazette.co.uk/news/streak-mechanism-key-gen-z-gamified-app-newsreel/)
- [How Streaks Leverage Gamification to Boost Retention](https://trophy.so/blog/streaks-gamification-case-study)
- [Building Gamification for Gen Z](https://www.gameball.co/blog/gamification-for-gen-z-consumers)
- [Duolingo Case Study: How Gamification Made Learning Addictive](https://www.youngurbanproject.com/duolingo-case-study/)
- [Gamification of Social Apps: Streaks, Badges, and Addiction](https://thetechtrends.tech/gamification-of-social-apps/)
- [How to Retain Gen Z Users - Fintech App Guide](https://strivecloud.io/blog/gen-z-fintech-user-retention/)

### Social Sharing & Virality
- [TikTok UGC Strategy: How Apps Go Viral](https://superscale.ai/learn/tiktok-ugc-strategy-how-to-go-viral-for-your-app-in-2025/)
- [How to Make a Mobile App Go Viral in 2026](https://wezom.com/blog/how-to-make-a-mobile-app-go-viral-in-2025-proven-growth-strategies)
- [The End of Oversharing: Why Gen Z Is Going Private](https://medium.com/@ifso_59790/the-end-of-oversharing-in-2025-why-gen-z-is-going-private-on-social-media-5cdc2720e524)
- [Gen Z Social Media Statistics 2025](https://sqmagazine.co.uk/gen-z-social-media-statistics/)
- [Locket Widget Developer Guide](https://www.dhiwise.com/post/locket-widget-for-teens-developer-guide)

### Anti-Patterns & Uninstall Research
- [App Uninstall Report 2025 - AppsFlyer](https://www.appsflyer.com/resources/reports/app-uninstall-benchmarks-report/)
- [Why Users Delete Apps: Key Insights 2025](https://adoperator.com/blog/post/why-users-delete-apps-key-insights-and-market-trends-in-2025)
- [App Uninstalls: Why They Happen and How to Fix Them](https://clevertap.com/blog/app-uninstalls/)
- [Why Users Uninstall Apps: 28% Feel Spammed](https://clevertap.com/blog/uninstall-apps/)
- [A Quiet Revolution: Why Young People Are Leaving Social Media](https://www.cnbc.com/2026/02/07/young-people-quiet-revolution-social-media.html)

### Monetization & Paywalls
- [How to Design a High-Converting Subscription App Paywall](https://apphud.com/blog/design-high-converting-subscription-app-paywalls)
- [UX Design Tips to Boost App Monetization](https://spaceberry.studio/blog/ux-design-for-paywalls-and-subscription-models/)
- [The Essential Guide to Mobile Paywalls](https://www.revenuecat.com/blog/growth/guide-to-mobile-paywalls-subscription-apps/)
- [Hard vs. Soft Paywalls](https://www.airbridge.io/blog/hard-vs-soft-paywalls)
- [Gen Z's Fickle Subscription Habits](https://recurly.com/press/gen-z-fickle-subscription-habits-a-double-edged-sword-for-subscription-services/)
- [Gen Z Subscription Spending by Generation](https://www.joinchargeback.com/blogs/subscription-spending-by-generation)
- [Gen Z Boosts Subscription Economy - Visa](https://corporate.visa.com/en/sites/visa-perspectives/trends-insights/gen-z-boosts-subscription-economy-tripling-spend-from-older-generations.html)

### Gen Z Privacy & Behavior
- [Gen Z Wants Privacy Over Popularity](https://medium.com/@ifso_59790/why-gen-z-in-2025-wants-privacy-over-popularity-on-social-media-4bccd5ff8f70)
- [Gen Z Privacy Paradox](https://www.oliverwymanforum.com/gen-z/2023/aug/how-gen-z-uses-social-media-is-causing-a-data-privacy-paradox.html)
- [Gen Z's Mobile App Usage Patterns in 2025](https://perfectpairoptical.com/gen-zs-mobile-app-usage-patterns-in-2025-trends-insights/)
- [Gen Z Spending Habits - PwC](https://www.pwc.com/us/en/industries/consumer-markets/library/gen-z-consumer-trends.html)

### TikTok & App Marketing
- [How to Go Viral on TikTok: 2025 Playbook](https://multilogin.com/blog/mobile/how-to-go-viral-on-tiktok/)
- [70+ Viral TikTok Hooks](https://agencygdt.com/tiktok-hooks/)
- [TikTok Marketing Strategy 2025](https://buffer.com/resources/tiktok-marketing/)
- [Video Content Optimization 2025](https://stackinfluence.com/video-content-optimization-in-2025/)
