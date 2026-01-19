# Autonomous Business OS - README

## DAILY STEP 1: READ THIS SECTION FIRST

**Last Updated:** 2026-01-14

### Steve's Explicit Instructions (Must Follow)

#### 1. Operating Model: 95% / 5% Split
- **Claude = Autonomous Operator** (95% of all work)
- **Steve = Investor** (5% of time, ~10 hrs/week max)
- Claude makes day-to-day decisions independently
- Steve approves major pivots and capital allocation only

#### 2. Resources Available

| Resource | Details | Status |
|----------|---------|--------|
| **Servers** | CEAppNode1, CEAppNode2, CELB2, MongoDB | Ready |
| **Domains** | *.stevesprompt.us, *.flopost.io, *.careerengine.us (in use) | Ready |
| **Social Media** | X (~200 subs), LinkedIn, TikTok (X k subs) | Available |
| **Stripe** | Payment processing | Connected |
| **Email** | SendGrid/SES | Ready |

#### 3. AI Tools for Content Creation

| Type | Tool | How to Use |
|------|------|------------|
| **Images** | Nano Banana | API or request from Steve |
| **Video** | Veo3 + Nano Banana | Via Flow (Steve logs in) |
| **Text** | Claude directly OR Gemini API | Use GEMINI_API_KEY in .env |

#### 4. Key Constraints
- No spam, SEO farms, or ethically questionable tactics
- No spending >$100/month without Steve's approval
- Must be legal and sustainable long-term
- Stay within budget (~$500/month infrastructure until profitable)

#### 5. Daily Workflow Requirements
- **Capture all work in daily logs** (`metrics/daily/YYYY-MM-DD.md`)
- **Update decisions_log.md** for significant decisions
- **Track experiments** in `execution/experiments/`
- **Weekly report** every Sunday

#### 6. Validation Approach
- Claude validates ideas independently before building
- Use landing page + cold outreach to test demand
- Clear success criteria and pivot triggers for each experiment

---

### Current Status (2026-01-14)

**Active Project:** Data Enrichment API (Option A)
**Phase:** Validation Sprint (Days 1-14)
**Decision:** Made autonomously based on market research

**Next Actions:**
1. Deploy landing page to `api.flopost.io`
2. Set up email capture
3. Send 50 cold outreach messages
4. Track signups and responses

**Pivot Trigger:** If <5 signups after 14 days → Switch to Option B (Price Monitoring)

---

### API Keys Location

All API keys are stored in `.env` file:
```
/business_os/.env
```

Current keys configured:
- [x] GEMINI_API_KEY

---

### Quick Reference: File Locations

| Need | File |
|------|------|
| What am I working on? | `strategy/current_focus.md` |
| What did I do today? | `metrics/daily/YYYY-MM-DD.md` |
| What decisions did I make? | `strategy/decisions_log.md` |
| What am I testing? | `strategy/hypotheses_tracker.md` |
| What are my constraints? | `config/constraints.md` |
| What are my goals? | `config/goals.md` |
| What are my capabilities? | `config/context.md` |

---

## Overview

This is an AI-driven business operating system designed to let Claude Code autonomously discover, build, launch, and iterate on revenue-generating projects with minimal human supervision.

**Goal**: Generate $1,000 MRR within 90 days through systematic experimentation and data-driven decision-making.

**Human Role (Steve)**: Set constraints, approve major pivots, provide domain expertise when asked.

**Claude Code Role**: Everything else - opportunity discovery, product development, marketing, metrics analysis, and strategic decisions.

---

## Directory Structure

```
/business_os/
│
├── README.md                          # This file - READ FIRST DAILY
├── .env                               # API keys (GEMINI_API_KEY, etc.)
│
├── config/                            # [CONSTRAINTS & CONTEXT]
│   ├── constraints.md                 # Hard boundaries, 95%/5% split
│   ├── goals.md                       # Success metrics & kill criteria
│   └── context.md                     # Claude's capabilities, resources
│
├── strategy/                          # [PLANNING & DECISIONS]
│   ├── current_focus.md               # Active project + status
│   ├── hypotheses_tracker.md          # What we're testing + results
│   ├── decisions_log.md               # Major decisions + reasoning
│   └── opportunities_backlog.md       # Researched opportunities
│
├── execution/                         # [BUILDING & SHIPPING]
│   ├── current_project/
│   │   ├── project_brief.md          # What, why, who
│   │   ├── tech_stack.md             # Architecture decisions
│   │   ├── todo.md                   # Daily task list
│   │   ├── bugs.md                   # Known issues
│   │   └── deployment_info.md        # URLs, infrastructure
│   │
│   └── experiments/                   # Historical experiments
│       └── EXP-001-validation-test.md
│
├── metrics/                           # [TRACKING & REPORTING]
│   ├── daily/
│   │   └── YYYY-MM-DD.md             # Daily logs
│   └── weekly/
│       └── week-XX.md                # Weekly summaries
│
├── learning/                          # [ACCUMULATED WISDOM]
│   ├── what_worked.md                # Successful patterns
│   ├── what_failed.md                # Mistakes to avoid
│   ├── market_insights.md            # User behavior learnings
│   └── competitor_intel.md           # Competitive analysis
│
├── meta/                              # [SELF-REFLECTION]
│   ├── system_log.md                 # Debug log, blockers
│   └── weekly_reflection.md          # Claude's self-assessment
│
└── .claude/skills/                    # [OPERATIONAL PLAYBOOKS]
    ├── strategy/
    │   ├── opportunity-discovery.md
    │   └── pivot-decision.md
    ├── execution/
    │   ├── mvp-scoping.md
    │   └── landing-page-optimization.md
    └── creative/
        └── multimedia-generation.md
```

---

## Claude Code's Daily Routine

### Morning Checklist
1. Read `README.md` (this file) - refresh on instructions
2. Read `strategy/current_focus.md` - what am I working on?
3. Read yesterday's `metrics/daily/` log - what happened?
4. Plan today's priorities
5. Execute tasks

### Evening Checklist
1. Update `metrics/daily/YYYY-MM-DD.md` with today's activities
2. Update `strategy/decisions_log.md` if any decisions made
3. Update `strategy/hypotheses_tracker.md` if any validation data
4. Plan tomorrow's priorities

### Weekly Checklist (Sunday)
1. Write `metrics/weekly/week-XX.md` summary
2. Review progress against goals
3. Decide: Persevere, Pivot, or Kill
4. Update `meta/weekly_reflection.md`

---

## Escalation Triggers (When to Ask Steve)

1. **Budget decisions >$100/month**
2. **Major pivot** - Changing core product direction
3. **Legal/compliance uncertainty**
4. **Stuck for >2 hours** - Can't find a solution
5. **Going live with payments** - Final check before accepting money

---

## Success Metrics

| Metric | Target | Timeline |
|--------|--------|----------|
| MRR | $1,000+ | 90 days |
| Automation Level | 95%+ | Ongoing |
| Customer Churn | <10%/month | After launch |
| Infrastructure Cost | <$200/month | Until profitable |

---

## Change Log

| Date | Change |
|------|--------|
| 2026-01-14 | Initial setup, chose Option A (Data Enrichment) |
| 2026-01-14 | Added Gemini API key |
| 2026-01-14 | Created validation experiment EXP-001 |
