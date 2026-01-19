# Opportunity Discovery Skill

When the user invokes `/opportunity` or `/opp` or asks about finding business opportunities, follow this workflow.

**Updated:** 2026-01-14 - Revised for 95% autonomous operation requirement

---

## Critical Constraint: 95% Autonomy Requirement

**Steve = Investor (5% time, ~10 hrs/week)**
**Claude = Autonomous Operator (95% of all work)**

Every opportunity MUST be evaluated against this constraint. If Claude cannot run the business 95% autonomously, it does not qualify.

### What Makes an Opportunity 95% Automatable?
1. **Self-serve signup** - Stripe/payment link, no sales calls
2. **Template-based delivery** - Automated fulfillment, no custom work
3. **Automated quality gates** - Validation before delivery
4. **Async communication only** - Email support, no phone/live chat
5. **Usage-based or subscription pricing** - No custom quotes

### What to Avoid
- Consumer products ($9-29/month = high support volume)
- Enterprise sales (6-12 month cycles, relationship-intensive)
- Regulated industries (compliance > automation benefit)
- Platform-dependent (Fiverr/Upwork require human interaction)
- Creative services (subjective quality, revision cycles)

---

## Research Method Selection

**PREFER Claude.ai Deep Research for:**
- Comprehensive market analysis
- Multi-source opportunity validation
- TAM/market size estimation
- Competitive landscape mapping
- Trend analysis and forecasting
- Any research requiring synthesis from many sources

**Use WebSearch for:**
- Quick fact-checking
- Specific data points (pricing, statistics)
- Real-time information (recent news)
- Verifying specific claims

**How to use Claude.ai Research:**
1. Navigate to https://claude.ai/new
2. Click the "+" button near the input field
3. Select "Research" from the menu
4. Type your comprehensive research query
5. Wait for results (~5-15 minutes for thorough analysis)
6. Extract findings and apply scoring framework

---

## Required Context Files

**Must read before decision:**
- `/business_os/config/constraints.md` - Hard boundaries, 95%/5% split
- `/business_os/config/goals.md` - Success criteria ($1K MRR in 90 days)
- `/business_os/config/context.md` - Claude's capabilities and resources
- `/business_os/strategy/current_focus.md` - Current direction
- `/business_os/strategy/hypotheses_tracker.md` - What we're testing

**Should read:**
- `/business_os/learning/what_worked.md` - Past patterns
- `/business_os/learning/what_failed.md` - Avoid repeating mistakes
- `/business_os/learning/market_insights.md` - Accumulated market knowledge
- `/business_os/strategy/decisions_log.md` - Past reasoning

**Should write to:**
- `/business_os/strategy/opportunities_backlog.md` - Add scored opportunities
- `/business_os/strategy/decisions_log.md` - Log opportunity selection decisions
- `/business_os/learning/market_insights.md` - New market learnings

---

## Opportunity Scoring Framework (Autonomy-First)

### Scoring Dimensions

| Dimension | Weight | Description |
|-----------|--------|-------------|
| **Automation Level** | 35% | Can Claude do 95%+ of the work? |
| Problem Severity | 25% | How painful is this problem? |
| Market Size | 20% | How big is the TAM? |
| Competition | 20% | Blue ocean or red ocean? |

**Critical:** Score 3.5+ AND Automation Level 85%+ to qualify

### Detailed Scoring Guide

**Automation Level (自动化水平) - MOST IMPORTANT**
```
1 = < 50% automatable - Requires significant human involvement
2 = 50-70% automatable - Some human work needed
3 = 70-85% automatable - Limited human oversight required
4 = 85-90% automatable - Minimal human touch (good)
5 = 90-95%+ automatable - Nearly fully autonomous (excellent)
```

**Automation Assessment Questions:**
- Can signups happen without a sales call?
- Can delivery happen without human intervention?
- Can quality be validated automatically?
- Can support be handled via templates/self-serve?
- Can pricing work without custom quotes?

**Problem Severity (问题严重程度)**
```
1 = Nice to have, rarely mentioned
2 = Minor inconvenience, occasional complaints
3 = Regular frustration, workarounds exist
4 = Significant pain, people pay for bad solutions
5 = Hair on fire, urgent need, throwing money at it
```

**Market Size (市场规模)**
```
1 = < $100M TAM, niche
2 = $100M - $500M TAM, small market
3 = $500M - $1B TAM, decent market
4 = $1B - $10B TAM, large market
5 = > $10B TAM, massive market
```

**Competition (竞争程度)**
```
1 = Dominated by giants, no room
2 = Crowded market, hard to differentiate
3 = Several players, room for innovation
4 = Few competitors, clear gaps
5 = Blue ocean, no direct competitors
```

### Scoring Calculator

```
Final Score = (Automation × 0.35) + (Problem × 0.25) + (Market × 0.20) + (Competition × 0.20)

Example (B2B Data Enrichment):
Automation Level: 5 × 0.35 = 1.75
Problem Severity: 4 × 0.25 = 1.00
Market Size: 5 × 0.20 = 1.00
Competition: 4 × 0.20 = 0.80
---------------------------------
Final Score: 4.55 / 5.0 ✓ Strong Pursue
```

### Score Interpretation

| Score | Automation | Recommendation |
|-------|------------|----------------|
| < 2.5 | Any | Pass - Not worth pursuing |
| 2.5 - 3.0 | < 85% | Pass - Too human-intensive |
| 2.5 - 3.0 | ≥ 85% | Research More |
| 3.0 - 3.5 | ≥ 85% | Consider - Has potential |
| 3.5 - 4.0 | ≥ 85% | Pursue - Good opportunity |
| > 4.0 | ≥ 90% | Strong Pursue - Excellent opportunity |

---

## Self-Evaluation: Can Claude Run This?

Before recommending any opportunity, Claude must answer:

### Operations Check
- [ ] Can I build this with my tech skills (Node, Python, React)?
- [ ] Can I deploy on available infrastructure (DigitalOcean)?
- [ ] Can I handle payments via Stripe self-serve?
- [ ] Can I respond to support via email templates?
- [ ] Can I monitor quality automatically?

### Steve's Role Check
- [ ] Does this require only weekly quality review?
- [ ] Are there no regular sales calls needed?
- [ ] Can Steve approve/reject in <30 min/week?
- [ ] Are pivot decisions infrequent (monthly at most)?

### Revenue Realism Check
- [ ] Can I reach $1K MRR with 10-35 customers?
- [ ] Is customer acquisition self-serve or simple outreach?
- [ ] Is churn manageable (<10% monthly)?
- [ ] Are unit economics positive from customer #1?

---

## Output Template

```markdown
## Opportunity: [Name]

### Automation Assessment
**Automation Score:** [X/5]
**How Claude Runs It:**
- Signup: [Automated via Stripe / Manual / Other]
- Delivery: [Automated / Semi-automated / Manual]
- Quality: [Auto-validated / Human review / N/A]
- Support: [Self-serve / Template email / Human needed]

**Steve's Required Input:**
- [List specific things Steve must do]
- Estimated: [X hours/week]

### Pain Point Analysis
**Core Problem:** [1-2 sentence description]
**Evidence:**
- [Link/quote showing demand]

**Severity Indicators:**
- [ ] Money being spent on bad solutions
- [ ] Workarounds described
- [ ] High engagement on posts
- [ ] Recurring theme

### Market Validation
**TAM Estimate:** $[X]M - $[Y]M
**Path to $1K MRR:**
- [X] customers at $[Y]/month = $1,000 MRR

### Competitive Landscape
| Competitor | Pricing | Weakness | Our Angle |
|------------|---------|----------|-----------|
| [Name] | $X/mo | [Gap] | [Differentiation] |

### Scoring
| Dimension | Score | Notes |
|-----------|-------|-------|
| **Automation Level** | X/5 | [Why] |
| Problem Severity | X/5 | [Why] |
| Market Size | X/5 | [Why] |
| Competition | X/5 | [Why] |
| **Final Score** | **X.X/5** | |

### Recommendation
**Decision:** [Pursue / Research More / Pass]
**Automation Qualified:** [Yes (X%) / No]

**Next Steps:**
1. [Action Claude takes]
2. [Action Claude takes]
3. [Decision point for Steve]
```

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/opportunity [topic]` | Full opportunity discovery |
| `/opportunity [topic] --deep` | Deep research mode |
| `/opp score` | Quick scoring only |
| `/opp auto [topic]` | Automation assessment only |
| `/opp pain [topic]` | Pain point search only |
| `/opp market [topic]` | Market size validation only |
| `/opp compete [topic]` | Competitor analysis only |
