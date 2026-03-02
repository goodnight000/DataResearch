# Design: CMU Data Moat Startup Ideas Brainstorm
**Date:** 2026-02-21
**Status:** Draft — Awaiting Approval

---

## Objective

Produce 10-15 data-moat startup ideas for a CMU undergraduate student based on a16z's "Fruits of the Walled Garden" thesis. Each idea must include: data moat strategy, a16z category mapping, CMU-specific data collection plan, and AI product vision at scale.

## Research Foundation

This brainstorm synthesizes 7+ research documents containing 40+ candidate ideas across three revision cycles:

| Document | Ideas | Focus |
|----------|-------|-------|
| `data_moat_startup_ideas.md` (v3) | 12 | Process data, trojan horse tools |
| `FINAL_a16z_data_moat_opportunities_2026.md` | 15 | All 40 a16z items scored |
| `trojan_horse_tool_ideas.md` | 7 | Tool-as-data-collector patterns |
| `data_flywheel_opportunities.md` | 8 | Flywheel-specific mechanisms |
| `no_institution_data_moat_ideas.md` | 14 | No-CMU-required alternatives |
| `CMU_Data_Advantages_Research.md` | — | CMU datasets + infrastructure |
| 4 additional supporting files | — | Market competition, legal, a16z deep dives |

## Approach

**Curated Synthesis (Approach A):** Take the best ideas from all existing research, eliminate overlap, fill gaps, and produce a single authoritative document. This builds on three revision cycles rather than starting from scratch.

## Deliverable

`CMU_Data_Moat_Ideas_FINAL.md` — 13 ideas organized into three tiers:

- **Tier 1 (5 ideas):** Highest conviction — Technical Interview Intelligence, Agent Failure Observatory, AI-Native Tutoring, Developer Debug Diary, Self-Understanding AI
- **Tier 2 (5 ideas):** Strong alternatives — API Census, AI Prediction Markets, GPU/Compute Intelligence, Prompt Versioning, Model Eval Platform
- **Tier 3 (3 ideas):** Ambitious & differentiated — Research Paper Intelligence, Voice Workflow Agents, Cybersecurity Training

Each idea includes: data moat strategy, a16z category, week-by-week CMU collection plan, AI product vision, comparable market data, and feasibility score.

## Key Design Decisions

1. **Process data > domain data.** The most valuable data isn't in any particular domain — it's in the PROCESS people go through within domains (debugging, interviewing, learning, prompting, evaluating).

2. **Trojan horse pattern required.** Every idea follows: build useful tool → data collection is a byproduct → layer AI on accumulated data → compound.

3. **CMU advantage must be specific.** Not "CMU has smart students" but "CMU has 296 H100 GPUs, invented intelligent tutoring, and has students doing 6,000-8,000 technical interviews per cohort."

4. **Recommended meta-strategy: build two in parallel.** Interview Intelligence (fast to build, seasonal demand) + Agent Failure Observatory (deep moat, slow compound).

## Next Steps

1. User reviews and approves the 13 ideas
2. User selects 1-3 ideas to develop into full implementation plans
3. Invoke writing-plans skill for selected ideas
