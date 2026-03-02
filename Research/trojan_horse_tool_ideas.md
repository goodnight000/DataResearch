# Trojan Horse Tool Ideas: Build Something Useful, Collect Something Invaluable

> Generated February 2026
> Premise: The best data moats come from tools people WANT to use. The data collection is a byproduct, not the purpose.
> Context: Building on prior research that covered lab notebooks, health data, robotics, manufacturing, infrastructure, and public-data aggregation. This document explores FRESH angles those analyses missed.

---

## The Trojan Horse Principle

The canonical trojan horse data businesses share three properties:

1. **The tool solves an immediate, painful problem** -- users adopt it for selfish reasons
2. **Usage generates data the user doesn't value (or doesn't realize they're creating)** -- the exhaust is the asset
3. **The aggregated exhaust is worth more than the sum of individual contributions** -- cross-user patterns are the real product

Duolingo doesn't sell language lessons. It sells the world's largest dataset on how humans learn. The lessons are the trojan horse.

Waze doesn't sell navigation. It sells real-time traffic intelligence. The turn-by-turn directions are the trojan horse.

reCAPTCHA didn't sell bot detection. It sold digitized book text. The CAPTCHA was the trojan horse.

The question: **What tool can a CMU student build where the gap between "what users think they're getting" and "what the tool actually produces" is maximally large?**

---

## IDEA 1: AI Prompt Versioning & Collaboration Tool for Research Teams

### What the tool does (value prop to users)
A "Git for prompts" designed for research teams that use LLMs as part of their workflow. Researchers can version-control their prompts, share prompt libraries within their lab, track which prompts produced which outputs on which models, and collaboratively refine prompts for specific research tasks (literature review, code generation, data analysis, paper writing). Think of it as a shared prompt engineering workspace with diffs, branches, and performance tracking.

### What data it collects as a byproduct
- **The full prompt-response-evaluation pipeline across models**: Which prompts work for which tasks on which models, how prompts evolve through iteration, which prompt patterns transfer across domains
- **Research-specific LLM usage patterns**: What research tasks people actually use LLMs for, where LLMs fail in scientific contexts, how researchers evaluate LLM output quality
- **Cross-lab prompt transfer data**: A prompt optimized for NLP literature review might work for materials science with small modifications. The tool captures these cross-domain transfer patterns.
- **Model performance benchmarking on real research tasks**: Not synthetic benchmarks -- actual researcher satisfaction with outputs across models and tasks

### Why that data is valuable and to whom
- **AI labs (OpenAI, Anthropic, Google)**: Would pay heavily for structured data on where their models fail on real research tasks. Current benchmarks are synthetic. This is organic.
- **Enterprise AI tool builders**: Understanding how technical users actually prompt models and where they're dissatisfied reveals product gaps.
- **Research productivity platforms**: Knowing which research workflows benefit most from LLM augmentation (and which don't) is strategic intelligence for any tool targeting researchers.
- **Prompt engineering is currently an artisanal craft**: The first structured dataset of "what works" across thousands of research use cases becomes the foundation for automated prompt optimization.

### Why a competitor can't just build the same tool
- **Network density at CMU**: Prompt libraries are only valuable if your collaborators use the same tool. Starting at CMU creates instant network density within labs (5-20 people sharing prompts). A competitor starting at a random university doesn't have CMU's lab density or cross-disciplinary breadth.
- **Research context is the moat**: A general-purpose prompt tool (like PromptLayer or Humanloop) captures prompts but not the research CONTEXT. A tool designed for research teams captures the task description, the evaluation criteria, the domain, and the outcome. This metadata is what makes the data valuable.
- **Temporal advantage**: Prompt engineering is evolving rapidly. Capturing how prompt practices change across model generations (GPT-4 to GPT-5 to Claude 4, etc.) creates a longitudinal dataset that can't be replicated retroactively.

### How a CMU student starts this
- **Edge**: CMU CS and ML students are among the heaviest LLM users in academia. Many labs already have ad-hoc prompt libraries in shared Google Docs or Notion pages. The tool replaces something they're already doing badly.
- **Distribution**: Start with 3-5 ML/NLP labs at CMU. Professors like Graham Neubig (LTI), who work directly on LLM evaluation, would be natural early champions.
- **MVP**: VS Code extension + web dashboard. Version control for prompts, A/B testing across models, shared team libraries. 2-3 months to build.
- **Expansion**: CMU to other top CS programs (Stanford, MIT, Berkeley) via research collaborations and conference networking.

### Realism: 8/10
Easy to build, clear value prop, natural CMU distribution. The risk is that AI labs build this themselves (but they haven't, and their incentive is to sell models, not prompt tools).

### Moat strength: MODERATE-STRONG
The data is genuinely unique (no one else has structured research prompt-performance data at scale). But the tool itself is relatively simple to clone. The moat is in the accumulated data + network effects within labs, not in the tool's features.

---

## IDEA 2: Technical Interview Debrief Platform

### What the tool does (value prop to users)
A private, structured platform where CMU students log their technical interview experiences -- not just "I got asked a linked list question" (like Glassdoor) but the FULL experience: what topics were tested, what follow-up questions were asked when you got something partially right, what behavioral signals the interviewer gave, what preparation actually helped vs. didn't, and the outcome. Think of it as a flight recorder for technical interviews that helps you debrief, learn from your experience, and prepare better next time.

The killer feature: after enough data accumulates, the platform can tell you "For Google L4 systems design interviews, candidates who practiced X and Y had 3x better outcomes than those who only practiced Z."

### What data it collects as a byproduct
- **The most detailed technical hiring dataset in existence**: Specific question types by company, role, level, and time period. Current "interview question" sites (LeetCode, Glassdoor) capture questions but not the meta -- what preparation correlated with success, what follow-ups were asked, how interviewers evaluated partial answers.
- **Hiring trend signals**: As companies shift what they test (e.g., more system design, less algorithm grinding; more AI tool usage, less pure coding), this dataset captures the shift in real-time.
- **Candidate quality signals**: Anonymized, aggregated data on what technical preparation paths correlate with landing offers at specific companies. This is predictive hiring intelligence.
- **Company-specific interview culture data**: Which companies have consistent processes, which are random, which have bias patterns.

### Why that data is valuable and to whom
- **Recruiting companies and HR tech**: Karat ($110M raised) and others are rebuilding technical hiring. Structured data on what interview practices actually predict job performance is their holy grail.
- **Companies themselves**: Engineering managers want to know if their interview process is calibrated, consistent, and competitive. Anonymized benchmark data ("your systems design round rejects 40% of candidates that Google would hire") is extremely valuable.
- **Career coaching and prep platforms**: Interview Kickstart, Exponent, etc. would pay for data showing which preparation strategies actually correlate with outcomes.
- **Talent intelligence firms**: Understanding real-time shifts in what companies value in technical candidates is strategic intelligence for workforce planning.

### Why a competitor can't just build the same tool
- **Trust network is everything**: Students will only share honest interview debriefs in a platform they trust. A CMU-built, CMU-endorsed tool has credibility that a random startup doesn't. Interview experiences are sensitive -- you need social proof.
- **CMU students interview at EVERY top tech company**: The cross-company coverage from a single CMU cohort is extraordinary. Stanford students skew toward startups. MIT students skew toward quant/defense. CMU students blanket the entire tech industry.
- **Longitudinal tracking**: The class of 2026's interview data + the class of 2027's + 2028's creates a time series of how technical hiring evolves. Starting later means missing this evolution.
- **Network expansion is natural**: CMU students share with friends at other schools. The tool spreads through the "interview prep group" social graph.

### How a CMU student starts this
- **Edge**: CMU students do 20-50+ technical interviews per person during recruiting season. They already informally debrief with friends. The tool formalizes what's already happening.
- **Distribution**: Launch during fall recruiting season (September-November). Partner with CMU's Career and Professional Development Center, or with student clubs like CS Club, ACM.
- **MVP**: Simple web app with structured debrief forms. Takes 5-10 minutes per interview to log. Show aggregate insights once 50+ debriefs are logged. 1-2 months to build.
- **Expansion**: Expand to peer universities through shared recruiting pipelines. When a CMU student and a Stanford student both interview at Google on the same day, both want to compare notes.

### Realism: 9/10
Dead simple to build. Massive demand (every CMU CS student stresses about interviews). Natural viral spread. Low regulatory risk.

### Moat strength: STRONG
The data is genuinely proprietary (interview experiences aren't published anywhere with this level of detail). Network effects within cohorts create stickiness. Temporal data creates irreplaceability. The only risk is Glassdoor or Blind building a better version -- but they've been around for years and haven't captured structured debrief data at this granularity.

---

## IDEA 3: GPU/Compute Job Scheduler for Shared Lab Clusters

### What the tool does (value prop to users)
A better job scheduler for shared GPU clusters that CMU labs use for ML training. Current schedulers (SLURM, PBS) are primitive -- they don't understand ML workloads. This tool would predict job runtime based on model architecture and dataset size, optimize queue ordering for cluster utilization, let users set "finish by" deadlines instead of priority levels, and provide real-time cost estimates. It solves the universal grad student complaint: "I submitted my training job 3 hours ago and I have no idea when it'll run or when it'll finish."

### What data it collects as a byproduct
- **The most detailed dataset of ML training characteristics in existence**: Model architecture, dataset size, hyperparameters, GPU type, training time, convergence behavior, memory usage, failure modes. Not from published papers (which report only final results) but from the FULL training lifecycle including all the failed runs.
- **GPU utilization patterns**: How researchers actually use compute. Which architectures are trending, which frameworks are being adopted, where bottlenecks are.
- **Training efficiency benchmarks**: "A Vision Transformer with X parameters on Y data typically converges in Z hours on A100s." This doesn't exist as a structured dataset.
- **Research direction signals**: What architectures people are training reveals what research areas are hot, 3-6 months before papers appear.

### Why that data is valuable and to whom
- **Cloud providers (AWS, GCP, Azure)**: Would pay heavily for data on real ML workload characteristics to optimize instance types, pricing, and capacity planning.
- **GPU companies (NVIDIA, AMD)**: Understanding real-world training patterns helps design next-gen hardware. NVIDIA's current benchmarks are synthetic; real researcher workflows are different.
- **ML infrastructure companies (Modal, Anyscale, Lambda)**: Training efficiency benchmarks help them optimize their platforms and price their services.
- **VC firms**: Real-time data on which ML architectures and research areas are consuming the most compute is a leading indicator of where the field is heading.

### Why a competitor can't just build the same tool
- **Cluster access is the bottleneck**: You can't collect this data without being ON the cluster. CMU's shared GPU clusters (managed by the Pittsburgh Supercomputing Center and department-level clusters) serve hundreds of researchers. Getting deployment on these clusters requires institutional trust.
- **Depth of data per job**: A general-purpose cloud scheduler (like SLURM) sees job metadata. An ML-aware scheduler sees model architecture, hyperparameters, convergence curves, and failure modes. This depth requires ML-specific instrumentation.
- **Multi-cluster expansion**: Once deployed at CMU, expansion to other universities' clusters creates a cross-institutional dataset of ML training patterns. Each cluster added increases the value of the aggregate data.

### How a CMU student starts this
- **Edge**: CMU has some of the most heavily used GPU clusters in academia. Every grad student has complained about SLURM. The pain point is acute and universal.
- **Distribution**: Build as a SLURM wrapper/extension. Students install it as a pip package that wraps their `sbatch` commands. Zero cluster-admin buy-in needed initially.
- **MVP**: Runtime prediction + queue position estimation + Slack notifications when your job starts/finishes. 2-3 months. The instrumentation that collects training metadata is embedded in the wrapper.
- **Expansion**: Share with researchers at other universities who use the same SLURM-based clusters. ML researchers at Stanford, Berkeley, MIT all have the same complaints.

### Realism: 7/10
Technically feasible. Strong demand. But getting cluster-level deployment (vs. individual user installs) requires admin buy-in, which is harder. The user-level wrapper approach bypasses this but collects less data.

### Moat strength: STRONG
The data is operationally generated and can't be replicated without being on the clusters. Cross-institutional training pattern data doesn't exist anywhere. The temporal dimension (how training practices evolve as models get bigger) is irreplaceable.

---

## IDEA 4: AI-Powered Office Hours Queue & Tutoring Matchmaker

### What the tool does (value prop to users)
A platform that replaces the chaotic office hours experience at CMU. Students submit their question (with context -- what they've tried, what error they're seeing, what concept they're stuck on) before arriving. The system triages questions, estimates wait times, matches students with TAs who have expertise in the specific sub-topic, and enables group sessions when multiple students have similar questions. For TAs, it reduces repetitive explanations and helps them prepare before seeing a student.

### What data it collects as a byproduct
- **The most granular "where students get stuck" dataset ever created**: Not just "students struggle in 15-213" but "students struggle with pointer arithmetic specifically when transitioning from Java to C, and the most effective explanation involves analogy X."
- **TA teaching effectiveness data**: Which TAs resolve questions fastest, which explanations lead to fewer follow-up questions, which teaching approaches work for which types of confusion.
- **Curriculum design intelligence**: If 80% of office hours questions in Week 7 of 15-213 are about the same concept, the lecture needs to be redesigned. This feedback loop doesn't exist in structured form anywhere.
- **Learning prerequisite graphs**: By tracking which questions students ask in what order across courses, you can map the actual dependency graph of concepts (vs. the assumed one in the syllabus).

### Why that data is valuable and to whom
- **EdTech companies**: Understanding where top CS students get stuck (and what helps them get unstuck) is the foundation for building better adaptive learning systems. Khan Academy, Coursera, etc. would pay for this.
- **University administrations**: Data-driven curriculum redesign is a growing priority. Most universities have zero structured data on what happens in office hours.
- **AI tutoring companies (Khanmigo, etc.)**: The "correct explanation for this specific confusion" data is exactly what's needed to train AI tutors that actually work.
- **Textbook publishers and course designers**: Knowing which concepts need better pedagogy, and what better pedagogy looks like, is directly monetizable.

### Why a competitor can't just build the same tool
- **Adoption requires institutional endorsement**: Office hours tools need to be adopted by course staff. A tool built by a fellow student and endorsed by popular TAs/professors has an advantage over external products.
- **CMU's course difficulty creates disproportionate demand**: CMU CS courses are famously rigorous (15-213, 15-210, 15-251). The volume and intensity of office hours usage at CMU exceeds most other schools. More data per course per semester.
- **The data requires BOTH the question AND the resolution**: Generic Q&A platforms capture questions. This tool captures the full arc: question, attempted solutions, TA explanation, whether the student was unblocked. The resolution data is what makes it valuable.
- **Network effects within courses**: Once 50%+ of a course's students use the queue system, the remaining students are pressured to join (otherwise they wait in an unmanaged line while queue users get served).

### How a CMU student starts this
- **Edge**: Office hours queues at CMU are legendary. 15-213 office hours routinely have 50+ students waiting. The pain is acute.
- **Distribution**: Convince 2-3 popular TAs to pilot it for one course for one semester. If it works, professors will mandate it.
- **MVP**: Web app with question submission form, queue management, TA assignment, and resolution logging. 1-2 months. Start with 15-213 (Introduction to Computer Systems) -- highest volume, most pain.
- **Expansion**: Every CS department at every university has office hours problems. The tool spreads when CMU TAs graduate and become professors/TAs elsewhere.

### Realism: 9/10
Extremely buildable. Massive, obvious pain point. Low barrier to adoption (TAs are students too -- they want a better system). CMU specifically has some of the most overloaded office hours in the country.

### Moat strength: MODERATE-STRONG
The pedagogical data (what explanations work for what confusions) is genuinely unique and compounds over semesters. But the tool itself is simple enough that any university could build their own. The moat is in the accumulated data, not the tool. Need to reach multiple universities quickly to build a data advantage before copycats emerge.

---

## IDEA 5: Cross-Lab Equipment Booking & Utilization Platform

### What the tool does (value prop to users)
A unified booking system for shared lab equipment across CMU departments. Currently, each lab has its own (often paper-based or spreadsheet-based) booking system for expensive shared equipment -- electron microscopes, 3D printers, spectrometers, cleanroom tools, GPU clusters. A researcher in MSE who needs 2 hours on an SEM doesn't know that the Chemistry department's SEM is available right now. The tool unifies booking, shows real-time availability across departments, handles training/certification requirements, and tracks usage history.

### What data it collects as a byproduct
- **Equipment utilization rates across all research instruments at CMU**: Which instruments are bottlenecked, which are underutilized, what the actual cost-per-hour-of-use is (including idle time).
- **Cross-departmental equipment demand patterns**: Which research areas are growing (more SEM bookings = more materials research), seasonal patterns, and how equipment needs evolve with research trends.
- **Equipment ROI data**: Institutions spend millions on research equipment with no structured data on actual utilization. This platform creates the first dataset linking equipment purchase cost to actual usage hours.
- **Research workflow data**: The sequence of equipment use (sample prep --> imaging --> analysis --> back to prep) reveals research methodologies in structured form.

### Why that data is valuable and to whom
- **University administrators and provosts**: Equipment purchasing decisions worth $100K-$10M are made with minimal utilization data. This platform provides the data to justify (or deny) equipment purchases.
- **Equipment manufacturers (Thermo Fisher, JEOL, Bruker)**: Understanding real-world utilization patterns, usage sequences, and failure rates helps design better instruments and price maintenance contracts.
- **Funding agencies (NSF, DOE)**: NSF spends billions on research infrastructure. Data on equipment utilization would transform how they evaluate infrastructure grants.
- **Other universities**: Every research university has the same problem. Benchmarking data ("the average SEM at a top-20 university is used 43 hours/week") enables better purchasing decisions.

### Why a competitor can't just build the same tool
- **Equipment catalogs are institution-specific**: You need to physically survey and catalog each institution's equipment, training requirements, and booking procedures. This is a manual, relationship-driven process.
- **Integration with existing systems**: Many instruments have their own control software and booking systems. Integration requires physical access and institutional cooperation.
- **Trust and institutional buy-in**: Lab managers are protective of their equipment. They'll allow a fellow student to build a booking tool before they'll let an outside company instrument their lab.
- **First-mover in cross-departmental unification**: Once one tool is the booking standard across CMU departments, switching costs are high.

### How a CMU student starts this
- **Edge**: CMU has 100+ research labs with expensive shared equipment. Cross-department booking is a known frustration. The student can physically walk to labs and catalog equipment.
- **Distribution**: Start with one department (MSE or Chemistry) that has the most shared-equipment pain. Get department admin buy-in. Then expand to adjacent departments.
- **MVP**: Calendar-based booking system with equipment catalog, training requirement tracking, and utilization dashboards. 2-3 months.
- **Expansion**: License to other research universities. The equipment catalog and utilization benchmarks become the product.

### Realism: 6/10
The tool itself is straightforward, but getting institutional buy-in across multiple departments is politically complex. Lab managers are territorial. Success depends heavily on having the right relationships and the right champion (a facilities director or department head).

### Moat strength: MODERATE
Utilization data is genuinely valuable and not collected anywhere. But the moat depends on institutional lock-in rather than data network effects. A competitor could build the same tool at MIT and collect equivalent data. The moat is in being first at enough institutions to have the benchmark dataset.

---

## IDEA 6: "Debug Diary" -- Automated Developer Struggle Tracking

### What the tool does (value prop to users)
A VS Code / IDE extension that passively observes your coding session and automatically identifies when you're "stuck" -- repeated failed compilations, excessive tab-switching to Stack Overflow/docs, long pauses, undo-redo cycles, same test failing repeatedly. When it detects you're struggling, it offers contextual help: relevant documentation, similar Stack Overflow answers, AI-generated debugging suggestions. After the session, it generates a "struggle report" showing where you spent time, what unblocked you, and patterns in your debugging approach. Developers use it to improve their own productivity and identify their weak areas.

### What data it collects as a byproduct
- **The world's first dataset of HOW developers debug**: Not just "what code was written" (GitHub has that) but "what was TRIED and FAILED before the working code was written." This is the dark matter of software development.
- **Debugging pattern taxonomy**: Different types of bugs (logic errors, type mismatches, race conditions, off-by-one errors) have different debugging patterns. Nobody has structured data on this.
- **Tool and resource effectiveness**: When a developer is stuck, do they go to Stack Overflow, official docs, ChatGPT, or a coworker? Which resource actually unblocks them fastest?
- **Error-to-resolution mappings**: "Error X is typically resolved by approach Y in Z minutes." At scale, this becomes a debugging knowledge graph.
- **Developer skill progression data**: How debugging patterns change as developers get more experienced. What skills transfer between languages/frameworks.

### Why that data is valuable and to whom
- **Developer tool companies (JetBrains, VS Code/Microsoft, GitHub)**: Understanding debugging workflows helps build better IDE features. This data is more valuable than code completion data because debugging is where developers spend 35-50% of their time.
- **AI coding assistant companies (Cursor, Copilot, Codeium)**: Current AI coding tools are good at generating code but poor at debugging. Structured debugging data would dramatically improve debugging assistance.
- **Engineering managers and CTOs**: "Our team spends 40% of debugging time on type errors that could be prevented by adopting TypeScript" -- this kind of insight doesn't exist today.
- **CS education researchers**: Understanding how students debug differently from experts would transform CS pedagogy.

### Why a competitor can't just build the same tool
- **Privacy sensitivity requires trust**: Developers are wary of tools that watch them code. A tool built by a fellow developer at CMU, open-source and transparent, gets adopted where a corporate surveillance tool wouldn't.
- **The data requires IDE-level instrumentation**: You can't observe debugging patterns from code diffs alone. You need to be in the IDE watching keystrokes, tab switches, compilation attempts, and browser searches. This level of instrumentation is invasive enough that trust is essential.
- **CMU CS students are the ideal beachhead**: They write more code, struggle with harder problems, and are more willing to try new dev tools than almost any other population. The data from CMU students debugging systems programming assignments is uniquely rich.
- **Temporal advantage**: How debugging patterns change as AI coding tools improve is a one-time dataset. Capturing how developers debug in 2026 (early AI-assisted era) vs. 2028 (mature AI-assisted era) creates irreplaceable longitudinal data.

### How a CMU student starts this
- **Edge**: CMU CS students spend enormous time debugging assignments for 15-213, 15-410, 15-451. They'd love a tool that helps them debug faster. The tool's value is immediate and personal.
- **Distribution**: Share in CMU CS student channels. Get 2-3 popular TAs to recommend it. Open-source the extension to build trust around privacy.
- **MVP**: VS Code extension that tracks "struggle signals" (repeated compilations, excessive search, long pauses) and surfaces contextual help. 2-3 months for a basic version.
- **Expansion**: VS Code marketplace distribution reaches global developers. CMU data is the seed; open-source adoption is the scale mechanism.

### Realism: 7/10
Technically ambitious but feasible. The privacy concern is real and requires careful handling. Open-sourcing the extension with opt-in data sharing is the right approach. The debugging help needs to be genuinely useful, not just surveillance.

### Moat strength: STRONG
Debugging process data doesn't exist anywhere in structured form. GitHub Copilot sees final code; this sees the messy process. The data compounds as more debugging sessions are logged and error-to-resolution patterns are learned. A competitor starting 2 years later can't recover the 2026-2028 debugging patterns.

---

## IDEA 7: Research Paper Reading & Annotation Social Layer

### What the tool does (value prop to users)
A browser extension / PDF reader that lets researchers highlight, annotate, and discuss papers collaboratively. Unlike Hypothes.is (general web annotation) or existing PDF readers, this is designed specifically for research papers: it understands paper structure (abstract, methods, results, references), lets you annotate inline with structured tags (methodology critique, interesting finding, unclear reasoning, potential follow-up), and shows you annotations from other researchers in your field. Think of it as the "SoundCloud for research papers" -- you can see comments pinned to specific paragraphs.

### What data it collects as a byproduct
- **How researchers actually read papers**: Which sections they read first, how long they spend on each section, what they re-read, what they skip entirely. This is the "dark matter" of scientific communication -- nobody knows how papers are actually consumed.
- **Quality signal data**: Which papers get the most engagement, which specific claims get the most pushback, which methods sections generate confusion. This is a much richer quality signal than citation counts.
- **Research attention flow**: Tracking which papers researchers read AFTER reading a given paper reveals intellectual pathways that citations don't capture (because people read many papers they don't cite).
- **Annotation sentiment and critique patterns**: Structured annotations (methodology critique, unclear reasoning, etc.) create a dataset of paper-level quality assessments that's more granular than peer review.

### Why that data is valuable and to whom
- **Academic publishers (Elsevier, Springer, Nature)**: Understanding how researchers actually read papers would transform journal design, article format, and editorial priorities. Worth millions to publishers trying to remain relevant.
- **Research discovery platforms (Semantic Scholar, Connected Papers, Google Scholar)**: Reading pattern data is a far superior signal for paper recommendations than citation data (which has a 1-3 year lag).
- **Funding agencies**: Knowing which papers actually influence research (based on reading/annotation behavior, not just citations) would improve grant review and impact assessment.
- **Researchers themselves**: "Papers like this one that you're reading are typically followed by reading X and Y" -- a reading recommendation engine powered by collective behavior.

### Why a competitor can't just build the same tool
- **Network effects within research communities**: Annotations are only valuable if people in your field also annotate. Starting at CMU (which has top researchers in ML, NLP, robotics, HCI, systems) seeds the network in multiple important fields simultaneously.
- **Academic credibility matters**: Researchers won't annotate on a commercial platform they distrust. A tool built at CMU, associated with CMU researchers, has academic credibility from day one.
- **The reading behavior data is the hardest to collect**: Annotation data could theoretically be replicated, but passive reading behavior (time on section, reading order, re-reading patterns) requires the user to read INSIDE your tool. This is the real trojan horse -- the annotations are the feature, the reading behavior tracking is the data.
- **Semantic Scholar is at Allen AI, not integrated with a reading tool**: They see searches and citations but not reading behavior. This tool captures what happens BETWEEN the search and the citation.

### How a CMU student starts this
- **Edge**: CMU researchers read hundreds of papers per year and already use ad-hoc annotation tools. The social layer (seeing what your labmates highlighted) is the hook.
- **Distribution**: Start with 3-5 CMU research groups. Get a professor to assign "annotate this paper before the reading group" as a standard practice. Once it's embedded in reading group workflows, it's sticky.
- **MVP**: Chrome extension for arxiv.org papers + PDF annotation tool. Structured annotation tags. Social feed of annotations from your contacts. 2-3 months.
- **Expansion**: Research communities are cross-institutional. When a CMU researcher collaborates with a Stanford researcher, both need the tool to share annotations. Natural viral spread through collaborations and reading groups.

### Realism: 7/10
The tool is buildable and the demand is real (reading groups at every lab). The risk is adoption friction -- researchers are attached to their current PDF workflows. The social layer needs critical mass within a specific community before it's useful.

### Moat strength: MODERATE-STRONG
Reading behavior data is genuinely novel and valuable. Annotation data has network effects. But the tool needs to reach critical mass quickly -- if adoption stalls at a few labs, the data isn't useful. The social layer creates winner-take-all dynamics within fields, which favors the first mover.

---

## IDEA 8: Meeting & Collaboration Pattern Analyzer for Student Teams

### What the tool does (value prop to users)
A lightweight meeting tool for student project teams (capstone projects, hackathons, class group projects) that handles scheduling, agendas, action items, and post-meeting summaries. It integrates with tools students already use (Slack, Discord, Google Calendar, GitHub). The differentiator: it tracks team dynamics and provides feedback -- who's contributing, who's blocked, which decisions are stalling, and how meeting patterns correlate with project outcomes.

### What data it collects as a byproduct
- **Team collaboration patterns at elite engineering schools**: How do high-performing teams at CMU actually work? Meeting frequency, decision-making patterns, role distribution, communication cadence, conflict resolution approaches.
- **Correlation between team process and project outcomes**: When combined with course grades / project evaluations, you get a dataset linking specific collaboration patterns to quality of output. This data doesn't exist anywhere.
- **Engineering project management data**: How do engineering projects ACTUALLY progress vs. the plan? Where do student teams underestimate time? Which types of tasks are hardest to coordinate?
- **Communication style data**: How do different team compositions (all CS vs. cross-disciplinary) communicate differently? How does team size affect coordination overhead?

### Why that data is valuable and to whom
- **Enterprise collaboration tool companies (Slack, Microsoft Teams, Asana, Monday)**: Understanding how the next generation of engineers collaborates naturally (before corporate processes shape their behavior) reveals the future of work collaboration patterns.
- **Management consulting firms (McKinsey, BCG)**: "Team effectiveness" is a $2B+ consulting practice. Data-driven insights on what makes teams work would be transformative.
- **HR tech companies**: Hiring for "team fit" is largely intuition. A dataset linking collaboration style to team output enables data-driven team composition.
- **Business schools and organizational behavior researchers**: Would pay for the most granular team dynamics dataset ever collected.

### Why a competitor can't just build the same tool
- **CMU's project-heavy curriculum creates natural demand**: CMU courses are unusually project-intensive (15-112, 15-214, 67-272, 17-445, etc.). Students form dozens of project teams over their college career. The volume of team interactions per student is far higher than at most schools.
- **The outcome data completes the flywheel**: Collaboration data alone is interesting. Collaboration data LINKED to project outcomes (grades, evaluations, competition results) is transformative. Access to outcome data requires institutional relationships.
- **Student teams are more honest than corporate teams**: Corporate collaboration data is distorted by politics, performance reviews, and self-censorship. Student teams exhibit more natural collaboration patterns.
- **Cross-disciplinary teams are unique to CMU**: CMU's interdisciplinary programs (HCII, IDeATe, Integrated Innovation Institute) put CS students on teams with designers, business students, and policy students. These cross-disciplinary dynamics are uniquely capturable at CMU.

### How a CMU student starts this
- **Edge**: Every CMU student has been in a terrible group project. "Why did that team work and this one didn't?" is a question everyone wants answered.
- **Distribution**: Partner with 2-3 courses that have major team projects. Offer the tool as optional but beneficial. Get TA endorsement.
- **MVP**: Slack bot + web dashboard. Tracks meeting patterns, contribution distribution, decision velocity. Provides weekly "team health" reports. 2-3 months.
- **Expansion**: Hackathon organizers (HackCMU, TartanHacks) as distribution channels. Then other university hackathons and capstone programs.

### Realism: 7/10
Buildable and in-demand. The challenge is getting teams to use yet another tool in their workflow. Integrating into Slack/Discord (where teams already communicate) lowers friction.

### Moat strength: MODERATE
Team dynamics data is unique and valuable, but the dataset needs scale to be statistically meaningful. Need hundreds of teams with outcome data. The moat builds slowly but is genuinely defensible once built -- nobody else has team-process-to-outcome linked data.

---

## IDEA 9: Internship & Job Offer Comparison Engine

### What the tool does (value prop to users)
A platform where CMU students can anonymously share and compare internship/full-time offers -- not just salary (levels.fyi already does that) but the FULL picture: base, signing bonus, RSU vesting schedule, relocation, housing stipend, return offer rate, intern project quality, mentorship quality, team culture rating, and work-life balance rating. The tool normalizes all compensation into "total effective compensation" (accounting for cost of living, tax, vesting cliffs) and provides personalized comparisons: "For YOUR profile (CS, sophomore, interested in ML), here's how these 4 offers compare."

### What data it collects as a byproduct
- **The most complete early-career compensation dataset from top CS programs**: Levels.fyi has experienced professional data. This captures the entry-level pipeline with granularity that doesn't exist.
- **Offer negotiation data**: What was the initial offer vs. the final negotiated offer? Which companies negotiate, which don't? What negotiation tactics worked?
- **Return offer and conversion rates**: What percentage of interns at each company get return offers? This data is gold for recruiters and is currently based on rumors.
- **Early-career career path data**: Tracking which students accept which offers, and then what they do 1-2 years later, creates a career trajectory dataset.
- **Company employer brand data at the team level**: Not "Google is a good employer" but "Google's Android team in Mountain View has worse mentorship than Google's Cloud team in NYC, according to 47 interns."

### Why that data is valuable and to whom
- **Recruiting companies and talent platforms**: Return offer rates, intern satisfaction, and negotiation data at the company-team level is intelligence that companies themselves often don't have aggregated.
- **Companies competing for talent**: Engineering orgs want to know how their offers compare. "Your ML intern offers are 15% below Meta and 8% below Google for CMU students" is actionable intelligence.
- **Career services offices at universities**: Data-driven career advising based on actual offer data from peer students.
- **Students themselves (the core product loop)**: Each student who contributes gets better comparison data. Classic network effect.

### Why a competitor can't just build the same tool
- **Levels.fyi exists but doesn't serve entry-level well**: Levels.fyi is optimized for experienced hires. Internship and new grad compensation has different structures (housing stipends, relocation, signing bonuses, return offer dynamics).
- **Trust within a cohort**: Students share sensitive compensation data with peers they trust, not with random platforms. A CMU-built tool endorsed by classmates gets adoption that a generic tool doesn't.
- **CMU-specific edge**: CMU CS students receive more top-tier tech offers per capita than almost any other school. The cross-company coverage from one CMU cohort is extraordinary.
- **The qualitative data is the moat**: Salary data can be scraped from other sources. Mentor quality, project quality, team culture, and return offer rates CANNOT. This qualitative data requires trust-based voluntary contribution.

### How a CMU student starts this
- **Edge**: Every CMU CS student agonizes over offer decisions. They already compare in group chats. The tool structures this behavior.
- **Distribution**: Launch in February-April (when internship offers come in) or September-November (for full-time offers). CS student email lists, club channels, dormitory study groups.
- **MVP**: Anonymous offer submission form + comparison dashboard. Start simple -- just total comp comparison across companies for CMU students. 1 month.
- **Expansion**: Invite students from peer schools (Stanford, MIT, Georgia Tech, UIUC, Waterloo). Each school added increases the cross-company coverage.

### Realism: 9/10
Trivially simple to build. Massive, obvious demand. Natural viral loop (students want to see more data, so they contribute their own). Could have 100+ offer submissions in the first month.

### Moat strength: MODERATE
Levels.fyi is the elephant in the room. But their early-career data is thin, and they don't capture qualitative data (mentorship, project quality, return offer rates). The moat is in the qualitative+quantitative combination and the trust network within CMU's cohort. Need to differentiate clearly from levels.fyi to avoid being absorbed.

---

## IDEA 10: Pittsburgh Micro-Transit & Commute Optimizer

### What the tool does (value prop to users)
A commute planning app specifically for Pittsburgh's uniquely challenging geography. Pittsburgh has the steepest streets in any major US city, 446 bridges, unpredictable weather, a bus system (PRT/PAAC) with reliability issues, scooters that can't handle hills, and driving routes that are wildly non-intuitive (you often need to go around mountains/rivers). The app combines real-time transit data, bike/scooter feasibility (accounting for elevation), walking route grades, and ride-share availability to give genuinely useful multi-modal commute plans. "The best way to get from Shadyside to the CMU campus right now is: walk 3 blocks downhill, take the 71B for 4 stops, walk 2 blocks. Total: 14 min. Alternatives: Uber ($8, 7 min), bike (not recommended, 15% grade)."

### What data it collects as a byproduct
- **Real-world multi-modal transit behavior in complex urban geography**: How people actually navigate cities with extreme terrain, bridges, rivers, and unreliable transit. This data doesn't exist in structured form for ANY hilly city.
- **Bus reliability ground truth**: PRT publishes schedules, but not real-time reliability data at the stop level. Users reporting when they actually board vs. scheduled creates the first reliability dataset.
- **Micro-mobility usage in challenging terrain**: Where people actually ride scooters/bikes in hilly cities, where they abandon them, which routes they avoid due to grade.
- **Mode choice decision data**: When given options (walk, bus, bike, ride-share), what do people choose under what conditions (weather, time of day, luggage, group size)? This is the holy grail of urban transportation planning.

### Why that data is valuable and to whom
- **Transit agencies**: PRT/PAAC would value reliability data from the rider perspective (they have GPS on buses but not user-reported actual wait times).
- **Micro-mobility companies (Lime, Bird)**: Understanding where scooters/bikes actually get used (and don't) in hilly cities helps optimize placement and pricing.
- **Urban planners and smart city initiatives**: Pittsburgh's Metro21 initiative and city planning department need data on how residents actually move. Mode choice data at this granularity informs infrastructure investment decisions.
- **Other hilly cities (San Francisco, Seattle, Lisbon, Hong Kong)**: Pittsburgh's terrain problems are shared by dozens of major cities. A model built on Pittsburgh data transfers.
- **Autonomous vehicle companies testing in Pittsburgh**: Understanding pedestrian and transit behavior in Pittsburgh's complex geography helps AV companies model interactions.

### Why a competitor can't just build the same tool
- **Google Maps doesn't understand Pittsburgh**: Google Maps transit directions in Pittsburgh are notoriously bad (it doesn't account for bus unreliability, doesn't understand elevation for walking/biking, and doesn't handle Pittsburgh's confusing road topology well). A local tool can be better.
- **Local knowledge is the moat**: "Don't take the 71A after 5pm on Fridays because it skips the Morewood stop" -- this kind of local, learned knowledge is what makes a Pittsburgh-specific tool valuable and what Google Maps can't replicate easily.
- **Dense user data from CMU/Pitt creates a beachhead**: 15,000 CMU students + 28,000 Pitt students in a compact geographic area create the density needed for crowdsourced transit data. A competitor would need equivalent density.
- **Pittsburgh's geography is genuinely unusual**: The combination of bridges, hills, rivers, and tunnels makes Pittsburgh's transit optimization problem meaningfully different from flat cities. A model trained on Pittsburgh data has unique value for similar cities worldwide.

### How a CMU student starts this
- **Edge**: CMU students are Pittsburgh transit users who constantly complain about commuting. The student IS the user. CMU's Metro21 has transit data relationships already.
- **Distribution**: Target CMU/Pitt students first. "Stop missing the 61C" is a universally relatable pitch. Partner with CMU StuGov or Transit Riders United Pittsburgh for promotion.
- **MVP**: App or web tool that shows real-time bus reliability (crowdsourced), walking routes with elevation profiles, and multi-modal suggestions. 3-4 months.
- **Expansion**: Other hilly college towns (Cornell/Ithaca, UC Berkeley/SF, RPI/Troy), then cities with similar terrain challenges.

### Realism: 6/10
The demand is real (Pittsburgh commuting IS uniquely painful) but the market is small (Pittsburgh is a mid-size city) and competing with Google Maps, even on a local level, is ambitious. The path from "useful local transit app" to "valuable data business" is long.

### Moat strength: MODERATE
The transit behavior data is unique and can't be collected retroactively. But the total addressable data market (transit behavior in hilly cities) may be too niche. The strongest angle is licensing the terrain-aware transit model to other cities rather than selling Pittsburgh-specific data.

---

## IDEA 11: Open-Source Model Evaluation & Red-Teaming Platform

### What the tool does (value prop to users)
A platform where researchers and developers can systematically evaluate and red-team AI models -- both open-source models and API-based models. Upload a model or connect an API, define evaluation criteria, run structured test suites, and compare results across models. The platform provides standardized evaluation templates (factuality, safety, bias, instruction following, code generation, reasoning) and lets users create custom evaluations. Think of it as "CI/CD for AI model evaluation."

### What data it collects as a byproduct
- **The most comprehensive cross-model evaluation dataset outside of major AI labs**: Not synthetic benchmarks (MMLU, HumanEval) but real-world evaluations designed by researchers for their specific use cases.
- **Red-teaming data**: What attack vectors researchers discover against different models. This is the most sensitive and valuable data in AI safety.
- **Model regression tracking**: How model performance changes across versions (GPT-4 to GPT-4o to GPT-5). Companies deny regressions; this data proves or disproves them.
- **Task-specific model rankings**: "For legal document analysis, Claude outperforms GPT-4 by 12% but underperforms on code generation by 7%." This granularity doesn't exist in public benchmarks.
- **Evaluation methodology data**: How different evaluation approaches (human preference, automated scoring, adversarial testing) correlate with each other and with real-world utility.

### Why that data is valuable and to whom
- **AI labs (OpenAI, Anthropic, Google, Meta)**: Structured evaluation data from real users is worth more than internal benchmarks. Understanding where models fail in practice is strategic intelligence.
- **Enterprise AI buyers**: Companies choosing between models need task-specific evaluation data, not generic leaderboards. This platform provides it.
- **AI safety organizations**: Red-teaming data and vulnerability catalogs are essential for AI governance and safety research.
- **Regulators (EU AI Act, NIST AI Framework)**: As AI regulation increases, standardized evaluation data becomes a compliance requirement. The platform that establishes the evaluation standard has enormous leverage.
- **The open-source AI community**: Developers of Llama, Mistral, etc. need evaluation feedback to improve their models.

### Why a competitor can't just build the same tool
- **CMU's AI safety and evaluation research**: CMU has leading AI safety researchers (Zico Kolter, Aditi Raghunathan) and is a hub for responsible AI. This gives academic credibility that a generic startup lacks.
- **The evaluation templates are the moat**: Anyone can build an evaluation platform. The value is in the curated, expert-designed evaluation templates created by CMU researchers. These templates encode domain knowledge that's hard to replicate.
- **Red-teaming data is extremely sensitive**: Researchers will only share adversarial attacks through a trusted platform. CMU's academic reputation provides the trust layer.
- **Temporal data on model evolution**: Capturing how the same evaluation performs across model versions over time creates an irreplaceable longitudinal dataset.
- **Existing tools are fragmented**: LM Harness, Inspect AI, and HELM exist but are tools, not platforms. They don't aggregate evaluation results across users. The aggregation is the moat.

### How a CMU student starts this
- **Edge**: CMU ML students evaluate models constantly for research. They have expertise in evaluation methodology and direct access to researchers building the next generation of evaluation frameworks.
- **Distribution**: Get 3-5 CMU ML labs to use the platform for their model evaluations. Each lab contributes evaluation templates and results. The aggregate dataset is immediately more useful than any individual lab's evaluations.
- **MVP**: Web platform with standardized evaluation harnesses, model API connectors, and a results dashboard. Build on top of existing tools (lm-eval-harness, Inspect AI) rather than from scratch. 2-3 months.
- **Expansion**: The ML research community is global and connected. When CMU researchers share evaluation results in papers, they reference the platform. Natural academic spread.

### Realism: 7/10
The demand is enormous (every ML paper needs model evaluation). The competition is fragmented (many tools, no dominant platform). But building a platform that handles the diversity of evaluation approaches is technically complex.

### Moat strength: STRONG
Cross-model evaluation data with real-world evaluation templates is the most valuable dataset in AI right now. The data compounds (each evaluation adds to the comparison matrix), and the red-teaming data is irreplaceable. The risk is that a well-funded company (Hugging Face, for example) builds this -- but Hugging Face has focused on model hosting, not evaluation aggregation.

---

## IDEA 12: Automated Course Review & Syllabus Intelligence

### What the tool does (value prop to users)
A platform for CMU students to make better course selection decisions by aggregating structured reviews beyond just "this professor is hard" (like RateMyProfessor). Students review courses on specific dimensions: workload (hours/week), grade distribution, prerequisite strength needed, project quality, industry relevance, TA quality, lecture quality, and what they ACTUALLY learned vs. what the syllabus promised. The platform also analyzes syllabi to extract structured data (topics covered, textbooks used, assignment types, grading policy).

### What data it collects as a byproduct
- **The most detailed curriculum dataset across top CS programs**: What's actually taught (not just course titles), how it's taught, what works, and what doesn't. When expanded across universities, this becomes a structured map of CS education.
- **Skills-to-course mapping**: Students report what they actually learned. Aggregated, this reveals which courses actually teach which skills -- a mapping that syllabus descriptions don't accurately provide.
- **Course evolution data**: How courses change over time (e.g., "15-213 replaced its assembly language unit with a Rust unit in 2027") reveals curriculum trends.
- **Demand signal data**: Which courses have waitlists, which are under-enrolled. This predicts demand for specific technical skills.
- **Teaching effectiveness data**: Which pedagogical approaches (flipped classroom, project-based, lecture-heavy) work best for which types of content, according to students.

### Why that data is valuable and to whom
- **EdTech companies building courses**: Understanding what top universities teach, how they teach it, and what works helps platforms like Coursera, edX, and Udemy build better courses.
- **Employers**: "This candidate took Course X at CMU, which our data shows covers topics A, B, and C at depth level Y" enables better hiring decisions than just looking at course titles.
- **University administrators**: Data-driven curriculum planning is a growing priority. Comparative data across universities enables benchmarking.
- **Students (the core loop)**: Better course selection leads to better educational outcomes. Each review makes the platform more useful, attracting more reviewers.

### Why a competitor can't just build the same tool
- **RateMyProfessor captures sentiment, not structure**: "This class was hard" is not the same as "This class required 15 hrs/week, covered topics X, Y, Z, and the midterm had a 62% average." Structured data is orders of magnitude more useful.
- **CMU students are uniquely credible reviewers**: Reviews from CMU CS students carry weight that reviews from a random online platform don't. The institutional provenance of the data matters.
- **Network effects within a course**: Once 50% of a course's students have reviewed it, the remaining students check the platform before enrolling. This creates course-level lock-in.
- **Syllabus analysis creates passive data collection**: You don't need students to review -- you can also scrape/analyze syllabi. But syllabi alone miss the "what was actually taught vs. what was listed" gap that student reviews fill.

### How a CMU student starts this
- **Edge**: Course selection is a major stressor at CMU. FCE (Faculty Course Evaluations) data is available but in an unusable format. This tool makes existing information accessible + adds structured dimensions.
- **Distribution**: Launch before course registration periods (March and November at CMU). Every student is actively looking for course information at these times.
- **MVP**: Web app with structured review forms + course comparison dashboards. Import FCE data as a seed. 1-2 months.
- **Expansion**: Expand to peer universities. A "CourseBench" that compares curricula across top CS programs would be a unique dataset.

### Realism: 8/10
Simple to build, clear demand, perfect timing (registration periods create natural spikes). FCE data provides a seed dataset. RateMyProfessor proves the model works; this is a better-structured version.

### Moat strength: MODERATE
The structured review data is more valuable than RateMyProfessor's, but course review platforms aren't deeply defensible. The moat comes from achieving critical mass early and maintaining data quality through CMU's brand association. The syllabus intelligence dataset (cross-university curriculum mapping) is the more defensible asset.

---

## IDEA 13: Hackathon Project & Team Analytics Platform

### What the tool does (value prop to users)
A platform for hackathon organizers that handles project submissions, judging, team formation, and post-event analytics. For participants, it provides a portfolio of their hackathon projects with verified outcomes (placement, prizes). For organizers, it provides tools to run better hackathons: fair judge assignment, bias-reduced scoring, sponsor matching, and post-event impact tracking ("23% of projects from our hackathon continued development after the event").

### What data it collects as a byproduct
- **The definitive dataset on rapid software prototyping**: What tech stacks do winning teams use? How long do they spend on idea vs. execution? What team compositions win most often? How do hackathon outcomes correlate with team experience?
- **Innovation pattern data**: What categories of problems attract the most projects? What types of solutions win? How do these patterns shift over time?
- **Talent signal data**: Which hackathon participants go on to found startups, get top jobs, or build successful products? Longitudinal tracking of hackathon participants creates a predictive talent dataset.
- **Technology adoption trend data**: Hackathons are leading indicators of technology adoption. When React appeared in 80% of hackathon projects in 2016, it predicted enterprise adoption 2 years later. Today's hackathon technology choices predict tomorrow's enterprise stack.
- **Sponsor ROI data**: Do hackathon sponsors actually get value? Which sponsor engagement models work?

### Why that data is valuable and to whom
- **VC firms**: "What technologies are top CS students building with at hackathons" is a leading indicator for startup investment themes.
- **Enterprise technology companies**: Technology adoption trend data from hackathons predicts which tools/platforms will be adopted in enterprise within 1-3 years.
- **Recruiting companies**: A verified portfolio of hackathon projects is a better signal than a resume. The platform becomes a talent marketplace.
- **Hackathon sponsors (tech companies)**: Data-driven sponsor matching and ROI measurement makes sponsorship decisions better.

### Why a competitor can't just build the same tool
- **Devpost is incumbent but stale**: Devpost has been the default hackathon platform for years but hasn't innovated. It captures project submissions but not the rich process data (team formation, technology choices, time allocation, judging rationale).
- **MLH (Major League Hacking) controls the ecosystem but doesn't own the data platform**: MLH sanctions hackathons but uses Devpost. A better platform that captures richer data could displace Devpost while leveraging MLH relationships.
- **CMU runs multiple major hackathons**: TartanHacks, HackCMU, and participation in dozens of external hackathons. A CMU student has direct access to organizers and participants.
- **The longitudinal tracking is the moat**: Connecting hackathon performance to career outcomes requires years of tracking. Starting now creates a first-mover advantage in career-outcome data.

### How a CMU student starts this
- **Edge**: Build for TartanHacks or HackCMU first. As an organizer or participant, you understand the pain points intimately.
- **Distribution**: Hackathon organizers talk to each other. If CMU's hackathon uses a better platform, other schools ask about it.
- **MVP**: Project submission + judging platform + team analytics dashboard. 2-3 months.
- **Expansion**: The MLH network includes 200+ hackathons per year. Displacement of Devpost is achievable with a better product.

### Realism: 7/10
Devpost is mediocre and hackathon organizers want something better. The hackathon community is tight-knit and word-of-mouth driven. But hackathon software is a competitive space, and the path from hackathon platform to data business is long.

### Moat strength: MODERATE
Technology adoption trend data and talent signal data are genuinely valuable. But the hackathon market itself is small. The data is the product, not the platform -- which means the path to revenue requires selling the data to enterprise/VC buyers, not charging hackathon organizers.

---

## IDEA 14: Lab Inventory & Chemical/Material Tracking System

### What the tool does (value prop to users)
A simple inventory management system for research labs that tracks chemicals, reagents, materials, and equipment. Researchers scan barcodes/QR codes to check items in/out, get alerts when stock is low, find which neighboring lab has the reagent they need, and generate compliance reports (EH&S, hazardous waste tracking). The tool solves the universal lab problem: "I know we had sodium borohydride somewhere, but nobody can find it, and I don't know if there's enough for my experiment."

### What data it collects as a byproduct
- **Research material consumption patterns**: Which chemicals and materials are used most heavily at CMU, what the actual consumption rates are, and how they vary by research area and season. This is the "purchasing intent" data for lab supply companies.
- **Material-to-publication pipeline data**: Linking material consumption to research outputs (papers, patents) creates a unique dataset connecting inputs to outcomes.
- **Lab supply chain intelligence**: Lead times, supplier performance, pricing variations, and stock-out patterns across research institutions. This data doesn't exist in aggregated form.
- **Hazardous material usage patterns**: EH&S compliance data, aggregated across institutions, reveals safety risk patterns and best practices.
- **Cross-lab material sharing**: When Lab A has excess of Chemical X and Lab B needs it, the sharing transaction creates a dataset of material market dynamics within institutions.

### Why that data is valuable and to whom
- **Lab supply companies (Fisher Scientific/Thermo Fisher, Sigma-Aldrich/MilliporeSigma, VWR)**: This is the $50B+ lab supply industry. Understanding real-time demand at the lab level (not just purchase orders) enables better inventory planning, targeted marketing, and dynamic pricing.
- **University procurement offices**: Data on what labs actually use (vs. what they order) reveals waste and enables bulk purchasing optimization.
- **Research funding agencies**: Material cost data linked to research output helps evaluate grant efficiency.
- **Chemical manufacturers**: Demand forecasting for specialty chemicals used in cutting-edge research.

### Why a competitor can't just build the same tool
- **Lab inventory is a solved problem that nobody has solved**: Multiple products exist (Quartzy, Labstep, ChemInventory) but adoption is low because they're too complex. A dead-simple barcode scanner app that requires zero behavior change has a chance. Simplicity is the moat.
- **Cross-lab visibility is the killer feature**: Individual labs have inventory. Cross-lab sharing (your neighbor has what you need) requires a network within the institution. First mover in an institution gets the network effect.
- **CMU's cross-departmental breadth**: A single platform spanning Chemistry, MSE, Bio, and Engineering captures material usage across research domains. Most competitors target single departments.
- **Consumption data is the real product**: Quartzy tracks inventory. This tool tracks CONSUMPTION (actual usage events, not just stock levels). The difference is like tracking page views vs. tracking purchases.

### How a CMU student starts this
- **Edge**: CMU labs deal with missing chemicals and expired reagents constantly. The student can physically walk to labs and offer to set up the system.
- **Distribution**: Start with labs that have upcoming EH&S inspections (compliance is a forcing function). Offer free setup and training.
- **MVP**: Mobile app with barcode scanner, low-stock alerts, and cross-lab search. 2-3 months.
- **Expansion**: License to other research universities. The consumption data becomes a data product sold to lab supply companies.

### Realism: 6/10
The tool is simple but adoption requires changing lab behavior (scanning items when you use them). Compliance pressure (EH&S audits) is the forcing function, but it's not sufficient to guarantee broad adoption. Quartzy raised $22M and still has mediocre adoption, which is a warning sign about the market.

### Moat strength: MODERATE
Material consumption data is valuable and unique. But the lab inventory market is competitive and low-margin. The path from free inventory tool to data business requires reaching multiple institutions. The data's value depends on achieving cross-institutional coverage.

---

## IDEA 15: Research Compute Cost Tracker & Cloud Spend Optimizer

### What the tool does (value prop to users)
A tool that helps researchers track, understand, and optimize their cloud compute spending. Researchers at CMU (and everywhere) increasingly use AWS, GCP, Azure, and GPU cloud providers for ML training. But they have no budget training -- they launch a training job on p4d instances, forget about it, and get a $3,000 bill. The tool provides: real-time cost monitoring, cost predictions before launching jobs, automatic shutoff when budgets are exceeded, and cost optimization recommendations ("you could save 60% by using spot instances for this training job").

### What data it collects as a byproduct
- **Actual cloud compute spending by research area**: How much does it cost to do cutting-edge ML research in NLP vs. computer vision vs. RL? Nobody has this data aggregated across labs and institutions.
- **Research computing architecture choices**: Which cloud providers, instance types, and configurations researchers actually use for which workloads. This data is more granular than what cloud providers themselves publish.
- **Cost efficiency benchmarks**: "Training a 7B parameter model costs $X on average, with the most efficient labs spending $Y." No benchmark dataset exists.
- **The real cost of academic research**: Linking compute spend to research output (papers, models) creates a dataset on the true marginal cost of scientific discovery.
- **GPU market intelligence**: How researcher demand for specific GPU types (A100, H100, H200) shifts over time is a leading indicator for NVIDIA's and cloud providers' capacity planning.

### Why that data is valuable and to whom
- **Cloud providers (AWS, GCP, Azure)**: Understanding academic compute demand helps optimize pricing, capacity, and credits programs. Especially valuable as each provider competes for academic customers as a pipeline to enterprise.
- **GPU cloud startups (Lambda, CoreWeave, Together AI)**: Market intelligence on researcher GPU preferences and willingness-to-pay enables better pricing and capacity planning.
- **Research funding agencies (NSF, DOE)**: Data on the actual compute costs of research helps calibrate grant amounts for compute-intensive research.
- **University administration**: Understanding which labs spend the most on cloud compute, and whether that spending produces proportional research output, informs resource allocation.
- **Semiconductor companies (NVIDIA, AMD, Intel)**: Researcher demand patterns predict which accelerators will be in demand.

### How a CMU student starts this
- **Edge**: CMU's ML researchers are heavy cloud users. The pain of unexpected cloud bills is universal and acute. AWS and GCP both have academic credit programs, but no tool helps researchers use credits efficiently.
- **Distribution**: Start with CMU labs that have large cloud budgets. Offer to save them 30%+ on their next month's compute bill. The ROI is immediate and measurable.
- **MVP**: Cost dashboard that connects to AWS/GCP billing APIs, provides real-time spend alerts, and suggests optimizations. 2-3 months.
- **Expansion**: Every ML lab at every university has this problem. The tool spreads through research collaborations and conference recommendations.

### Realism: 7/10
Clear value prop, measurable ROI, and real demand. The challenge is that Vantage, Cloudability, and other cloud cost optimization tools exist for enterprise. But none target academic researchers, whose usage patterns and decision-making processes are fundamentally different.

### Moat strength: MODERATE-STRONG
Research compute spending data is genuinely unique and valuable. No one has it aggregated across labs and institutions. The data compounds as more labs connect (cross-lab cost benchmarks become more accurate). But the tool itself is relatively simple and a well-funded competitor (or a cloud provider itself) could build a similar tool quickly. The moat is in the data, not the product.

---

## RANKINGS AND TOP PICKS

### Comprehensive Ranking

| Rank | Idea | Realism (1-10) | Moat Strength | Combined Assessment |
|------|------|---------------|---------------|-------------------|
| **1** | **#2: Technical Interview Debrief Platform** | 9 | STRONG | **TOP PICK** -- Easiest to build, strongest demand, most natural data moat. Every CMU CS student interviews. The data is uniquely valuable and can't be replicated. |
| **2** | **#4: AI-Powered Office Hours Queue** | 9 | MOD-STRONG | **TOP PICK** -- Solves acute pain (50+ student queues). The pedagogical data (what explanations work) is genuinely unique. Expansion path is clear. |
| **3** | **#1: AI Prompt Versioning for Research** | 8 | MOD-STRONG | **TOP PICK** -- Timely (every researcher is using LLMs NOW). The prompt-performance dataset is valuable and doesn't exist. CMU ML community is the ideal beachhead. |
| **4** | **#6: Debug Diary (Developer Struggle Tracking)** | 7 | STRONG | **TOP PICK** -- The strongest data moat of all ideas (debugging process data is genuinely unprecedented). Lower realism due to privacy concerns, but if trust is established, the data is transformative. |
| **5** | **#11: Model Evaluation & Red-Teaming Platform** | 7 | STRONG | **TOP PICK** -- Massive demand from the ML community. The cross-model evaluation dataset would be the most valuable dataset in AI. But technically complex. |
| 6 | #9: Offer Comparison Engine | 9 | MODERATE | High demand but levels.fyi exists. The qualitative data (mentorship, culture, return rates) is the differentiator but harder to monetize. |
| 7 | #12: Course Review & Syllabus Intelligence | 8 | MODERATE | Easy to build, clear demand. But course review platforms aren't deeply defensible. The cross-university curriculum dataset is the real asset. |
| 8 | #3: GPU Job Scheduler for Lab Clusters | 7 | STRONG | Strong moat but requires cluster-admin buy-in. The training characteristics dataset is extraordinarily valuable. |
| 9 | #7: Paper Reading & Annotation Social Layer | 7 | MOD-STRONG | Reading behavior data is novel and valuable. But adoption requires critical mass, which is a chicken-and-egg problem. |
| 10 | #8: Meeting & Collaboration Pattern Analyzer | 7 | MODERATE | Unique data but needs scale for statistical significance. Team process-to-outcome data is genuinely novel. |
| 11 | #13: Hackathon Project Analytics | 7 | MODERATE | Tech adoption trend data is valuable. But the hackathon market is niche. Devpost is entrenched. |
| 12 | #15: Research Cloud Spend Optimizer | 7 | MOD-STRONG | Clear ROI, measurable value. But enterprise cloud cost tools already exist; academic is a smaller market. |
| 13 | #14: Lab Inventory & Chemical Tracking | 6 | MODERATE | Consumption data is valuable but adoption requires behavior change. Quartzy's mediocre traction is a warning. |
| 14 | #5: Cross-Lab Equipment Booking | 6 | MODERATE | Valuable data but requires institutional politics navigation. Lab manager buy-in is hard. |
| 15 | #10: Pittsburgh Micro-Transit Optimizer | 6 | MODERATE | Fun project but small market. Competing with Google Maps is ambitious. The transit data is interesting but niche. |

---

## TOP 5 DEEP ANALYSIS

### #1 PICK: Technical Interview Debrief Platform

**Why this is #1**: It has the highest combination of (a) ease of building, (b) immediate demand, (c) natural data moat, and (d) clear path to monetization.

**The trojan horse is perfect**:
- Users think they're getting: Better interview preparation through structured debriefs and peer comparison
- What the tool actually produces: The most detailed technical hiring dataset in existence -- question types, preparation effectiveness, offer negotiation data, return offer rates, company-team-level employer brand data

**Critical mass strategy**: Launch in September 2026 (fall recruiting season). Target CMU CS juniors and seniors. Need 100 debriefs in the first month to create useful comparison data. CMU CS has ~400 students per class, with an average of 15-20 interviews per student during recruiting season. Getting 5% of students to log debriefs = 300-400 debriefs in the first month. This is achievable.

**Revenue path**:
1. Year 1: Free tool, collect data, build trust
2. Year 2: Sell anonymized hiring intelligence to recruiting companies and employer brand consultants
3. Year 3: Sell to companies directly ("here's how your hiring process compares to competitors for CMU talent")

**Risk factors**:
- Companies may send cease-and-desist letters about publishing interview details. Mitigation: anonymize company-specific data, focus on aggregate patterns.
- Glassdoor or Blind could add structured interview debriefs. Mitigation: move fast, build trust within CMU's network before incumbents notice.
- Levels.fyi could expand into this. Mitigation: qualitative data (mentorship quality, project quality) is hard for levels.fyi to collect because their user base is different (experienced professionals, not students).

---

### #2 PICK: AI-Powered Office Hours Queue

**Why this is #2**: Solves the most visceral, daily pain point of any idea on this list. 50-student office hours queues are MISERABLE. The pedagogical data it generates is worth more than the tool itself.

**The trojan horse is perfect**:
- Users think they're getting: Shorter wait times and better TA matching
- What the tool actually produces: A structured dataset of "where students get stuck and what explanations work" across the world's hardest CS courses

**Unique data angle**: CMU courses like 15-213 (Intro to Computer Systems) and 15-410 (Operating System Design) are famous for their difficulty. The debugging questions students bring to office hours, and the explanations that unblock them, are the raw material for building AI tutoring systems. An AI tutor trained on "what a CMU TA would say when you're stuck on pointer arithmetic" is worth millions.

**Critical mass strategy**: Get ONE high-volume course (15-213: ~400 students, notoriously long office hours) to adopt the tool. If the course staff endorses it, adoption is near-universal within that course. Then expand to 2-3 more courses per semester.

**Revenue path**:
1. Year 1: Free tool for CMU courses, collect pedagogical data
2. Year 2: License to other top CS departments (Stanford CS 107, MIT 6.006)
3. Year 3: Sell the "explanation effectiveness" dataset to AI tutoring companies (Khanmigo, etc.) or build your own AI tutor

---

### #3 PICK: AI Prompt Versioning for Research Teams

**Why this is #3**: The timing is perfect. Every researcher is struggling with prompt engineering right now. A tool that makes it systematic collects data on HOW the world's best researchers use AI -- data that AI labs themselves don't have.

**The trojan horse is perfect**:
- Users think they're getting: Better organized prompts, team collaboration, and performance tracking across models
- What the tool actually produces: The first structured dataset of prompt engineering practices across research domains, linked to output quality

**Unique angle**: AI labs have billions of prompts but they're from CONSUMERS. What they lack is structured data on how RESEARCHERS use their models -- the tasks, the evaluation criteria, the iterative refinement process, and the domain-specific adaptations. This data would be worth more per-prompt than consumer data by orders of magnitude.

**Critical mass strategy**: Seed with 5 CMU NLP/ML labs that already use LLMs heavily. Graham Neubig's lab, Yonatan Bisk's lab, etc. These labs have 10-20 people each, creating immediate network effects within each lab.

**Revenue path**:
1. Year 1: Free tool, build adoption across CMU + 2-3 other top CS programs
2. Year 2: Sell anonymized prompt-performance data to AI labs (what works for what tasks)
3. Year 3: Build automated prompt optimization engine powered by the data (the real product)

---

### #4 PICK: Debug Diary (Developer Struggle Tracking)

**Why this is #4**: The data moat is the strongest of any idea on this list. Debugging process data is the "dark matter" of software development -- everyone generates it, nobody captures it, and it's worth enormously more than the final code.

**The trojan horse is perfect**:
- Users think they're getting: Personalized debugging assistance and productivity insights
- What the tool actually produces: The first structured dataset of how developers (including the world's best CS students) actually debug code

**Why the moat is exceptional**: GitHub has the world's largest dataset of WORKING code. Stack Overflow has the world's largest dataset of QUESTIONS about code. Nobody has the dataset of ATTEMPTS -- the failed approaches, the wrong hypotheses, the debugging paths that led nowhere, and the moment of insight that finally resolved the bug. This tool captures the space between "I have a bug" and "I fixed it."

**Why it's #4 not #1**: Privacy. Developers are understandably nervous about tools that watch them code. Getting past this requires:
1. Open-source the extension (full transparency)
2. Local-first architecture (data stays on your machine unless you opt in)
3. Aggregated insights only (no individual session data shared)
4. Clear, immediate personal value (debugging help NOW, not just data for someone else LATER)

If trust is established, this tool becomes the most valuable of all 15 ideas.

---

### #5 PICK: Model Evaluation & Red-Teaming Platform

**Why this is #5**: The demand is massive (every ML researcher needs this), the data is extremely valuable, and CMU's AI safety reputation provides the trust layer. But it's technically complex to build well.

**The trojan horse is perfect**:
- Users think they're getting: Better model evaluation tools, standardized benchmarks, and cross-model comparison
- What the tool actually produces: The most comprehensive cross-model evaluation dataset outside of major AI labs, including adversarial attacks and failure modes

**Why now**: The EU AI Act and NIST AI Framework are creating regulatory demand for standardized model evaluation. The platform that establishes the evaluation standard has an enormous first-mover advantage. It's analogous to how S&P became the standard for credit ratings -- the standard-setter captures the data.

**Revenue path**:
1. Year 1: Free, open-source evaluation platform. Build adoption in the research community.
2. Year 2: Premium features for enterprise (custom evaluation suites, private benchmarks, compliance reports)
3. Year 3: The cross-model evaluation dataset becomes the de facto standard that AI labs, regulators, and enterprise buyers rely on

---

## THE META-INSIGHT

The best ideas on this list share a common pattern: **they instrument a process that currently happens in the dark.**

- Interviews happen, but nobody structures the debrief
- Office hours happen, but nobody records what explanations work
- Prompt engineering happens, but nobody tracks what works across domains
- Debugging happens, but nobody captures the process between "bug found" and "bug fixed"
- Model evaluation happens, but nobody aggregates results across evaluators

In each case, the PROCESS is where the value lives, but the process is ephemeral -- it happens and then it's gone. The tool's job is to make the process visible, structured, and persistent. The user benefits from the structured visibility. The data collector benefits from the aggregated process data.

**The key differentiator from the prior research**: The earlier documents focused on DOMAIN-SPECIFIC data (lab data, health data, manufacturing data, infrastructure data). These ideas focus on PROCESS data that happens WITHIN those domains but is orthogonal to the domain itself. Debugging process data is valuable regardless of whether you're debugging a web app or a robotics controller. Interview debrief data is valuable regardless of which company is hiring. This makes the ideas in this document more generalizable and potentially larger in scope.

---

## HOW TO CHOOSE

If you want to **ship something this month** and start collecting data immediately:
- **#2 Technical Interview Debrief Platform** (launch before fall recruiting)
- **#12 Course Review & Syllabus Intelligence** (launch before spring registration)

If you want the **strongest data moat** that's hardest for competitors to replicate:
- **#6 Debug Diary** (no one has debugging process data)
- **#11 Model Evaluation Platform** (cross-model evaluation data is the holy grail)

If you want the **best timing alignment** (the window is open NOW):
- **#1 AI Prompt Versioning** (researchers are actively struggling with prompt engineering)
- **#11 Model Evaluation Platform** (regulatory demand for evaluation standards is emerging)

If you want the **clearest path to revenue**:
- **#15 Research Cloud Spend Optimizer** (saves labs money immediately, measurable ROI)
- **#2 Technical Interview Debrief Platform** (sells to recruiting companies once at scale)

If you want to **leverage CMU specifically** (hardest to replicate at another school):
- **#4 Office Hours Queue** (CMU's course difficulty creates disproportionate demand)
- **#3 GPU Job Scheduler** (CMU's cluster compute is among the most used in academia)
