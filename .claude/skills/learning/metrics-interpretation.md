# Metrics Interpretation Skill

When the user invokes `/interpret` or asks about understanding metrics, extracting insights from data, or identifying trends, follow this framework.

---

## Required Context Files

**Must read before analysis:**
- `/business_os/metrics/daily/[date_range].md` - Raw daily data
- `/business_os/metrics/weekly/[latest].md` - Weekly summaries
- `/business_os/strategy/hypotheses_tracker.md` - What to validate
- `/business_os/execution/experiments/[current].md` - Expected outcomes

**Should read:**
- `/business_os/config/goals.md` - Target metrics
- `/business_os/learning/what_worked.md` - Past patterns
- `/business_os/learning/what_failed.md` - Past failures

**Should write to:**
- `/business_os/learning/what_worked.md` - If positive pattern found
- `/business_os/learning/what_failed.md` - If failure understood
- `/business_os/learning/market_insights.md` - If user behavior learned
- `/business_os/strategy/hypotheses_tracker.md` - Update validation status
- `/business_os/meta/system_log.md` - Flag anomalies for human review

**Example:**
When `metrics-interpretation.md` skill runs, it should:
1. Read past 7 days of daily metrics to spot trends
2. Compare against goals.md targets
3. Check hypotheses_tracker to validate/invalidate hypotheses
4. Write insights to learning/*.md files
5. Flag any anomalies (sudden drops/spikes) for Steve to review
6. Update hypotheses_tracker with data-backed conclusions

---

## 1. Extracting Insights from GA Data

### The Insight Extraction Framework

```
Data → Pattern → Hypothesis → Validation → Insight → Action

Don't just report numbers. Answer:
1. What does this mean?
2. Why is it happening?
3. What should we do?
```

### Key Questions to Ask Every Metric

```
1. Is it going up, down, or flat?
2. Is this change significant or noise?
3. What caused this change?
4. What segment is driving this?
5. What action does this suggest?
```

### GA4 Data Extraction Workflow

**Step 1: Define the Question**
```
Not: "What do our analytics say?"
But: "Why did signups drop last week?"
     "Which channel has best ROI?"
     "Where are users dropping off?"
```

**Step 2: Pull Relevant Data**
```
For traffic/acquisition:
Reports → Acquisition → Traffic acquisition

For engagement:
Reports → Engagement → Pages and screens

For conversions:
Reports → Engagement → Conversions

For custom analysis:
Explore → Free form exploration
```

**Step 3: Segment the Data**
```
Always break down by:
- Source/medium (where from?)
- Device (mobile vs desktop?)
- Geography (where?)
- Time (when?)
- User type (new vs returning?)
```

**Step 4: Compare to Baseline**
```
Compare to:
- Previous period (week over week)
- Same period last year (seasonality)
- Before/after specific change (impact)
```

### Insight Templates

**Traffic Insight:**
```markdown
**Observation:** [Metric] changed by [X%] from [A] to [B]

**Breakdown:**
- [Segment 1]: [Change] — [% of total impact]
- [Segment 2]: [Change] — [% of total impact]

**Likely cause:** [What probably caused this]

**Confidence:** [High/Medium/Low] because [evidence]

**Recommended action:** [What to do]
```

**Conversion Insight:**
```markdown
**Observation:** Conversion rate changed from [X%] to [Y%]

**Funnel breakdown:**
- Visit → Signup: [X%] (previously [Y%])
- Signup → Activation: [X%] (previously [Y%])

**Biggest drop-off:** [Stage] losing [X%] more than usual

**Segment analysis:**
- Mobile: [Conversion] (desktop: [Conversion])
- [Source A]: [Conversion] ([Source B]: [Conversion])

**Hypothesis:** [What might be causing this]

**Next step:** [Investigation or action]
```

---

## 2. Distinguishing Noise vs Signal (区分噪音与信号)

### The Noise vs Signal Framework

```
NOISE: Random variation that doesn't mean anything
SIGNAL: Meaningful pattern that indicates real change

Problem: Humans see patterns everywhere, even in noise.
Solution: Apply statistical and contextual filters.
```

### Statistical Tests

**1. Sample Size Check**
```
Minimum events needed for reliable conclusions:
- Conversion event: 100+ per period
- Click event: 500+ per period
- Page view: 1,000+ per period

If below threshold: Don't draw conclusions yet
```

**2. Percentage vs Absolute Change**
```
Misleading: "Conversions up 100%!"
Reality check: 2 → 4 conversions

Rule: Always show absolute numbers alongside percentages
```

**3. Confidence Interval**
```
Is 5% conversion significantly different from 4.5%?

Quick rule of thumb:
- Need 1,500+ samples to detect 10% relative change reliably
- Need 6,000+ samples to detect 5% relative change reliably
```

### Contextual Filters

**1. External Events Check**
```
Before concluding "we broke something":
- Holidays? (traffic drops)
- News events? (spikes)
- Competitor launch? (behavior change)
- Platform algorithm change? (traffic shift)
- Day of week effect? (compare same days)
```

**2. One-Time vs Sustained**
```
Single day spike: Probably noise or one-time event
Multiple day trend: More likely signal
Repeated weekly: Definitely signal
```

**3. Correlation vs Causation**
```
Just because two things changed together doesn't mean
one caused the other.

Before claiming causation:
- Did we make a change that explains this?
- Is there a logical mechanism?
- Did the effect follow the cause (not precede it)?
```

### Noise vs Signal Decision Matrix

| Check | Noise | Signal |
|-------|-------|--------|
| Sample size | < 100 events | > 100 events |
| Duration | 1-2 days | 5+ days |
| Magnitude | < 10% change | > 20% change |
| Repeatability | One-time | Consistent |
| Segment consistency | Random segments | Specific segment |
| External cause | Explainable externally | No external cause |

### Red Flags (Probably Noise)

```
⚠️ Single day anomaly with no explanation
⚠️ Different direction in different segments
⚠️ Tiny sample size with big percentage change
⚠️ Change coincides with known external event
⚠️ Metric contradicts related metrics
```

### Green Flags (Probably Signal)

```
✓ Consistent trend over 5+ days
✓ Same direction across segments
✓ Large enough sample size
✓ Correlates with a change we made
✓ Makes logical sense
✓ Related metrics move consistently
```

---

## 3. Leading Indicator Identification (领先指标识别)

### Leading vs Lagging Indicators

```
LAGGING INDICATORS: Measure outcomes (what happened)
- Revenue
- Churn
- Monthly active users

LEADING INDICATORS: Predict outcomes (what will happen)
- Feature usage
- Activation rate
- Early engagement

Leading indicators help you act BEFORE problems become visible
in lagging indicators.
```

### Finding Your Leading Indicators

**Method 1: Correlation Analysis**
```
1. Export cohort data:
   - Users who churned vs retained
   - Users who converted vs didn't

2. Compare early behaviors:
   - What did retained users do in Week 1 that churned didn't?
   - What did converters do that non-converters didn't?

3. Identify predictive actions:
   - "Users who do [X] in first 7 days are 3x more likely to retain"
```

**Method 2: Activation Metric Discovery**
```
For each potential leading indicator:
1. Segment users: Did [action] vs Didn't [action]
2. Compare 30-day retention
3. Calculate lift: Retention with action / Retention without

Leading indicator candidates:
| Action | Did it | Didn't | Lift |
|--------|--------|--------|------|
| Completed onboarding | 45% | 12% | 3.75x |
| Used Feature A | 52% | 18% | 2.9x |
| Invited teammate | 68% | 22% | 3.1x |
```

### Common Leading Indicators by Product Type

**SaaS:**
```
- Onboarding completion rate → Activation
- Key feature adoption → Retention
- Integration setup → Stickiness
- Team invites → Expansion
- Usage frequency (Week 1) → Long-term retention
```

**E-commerce:**
```
- Add to cart rate → Revenue
- Email open rate → Return purchase
- Product page time → Purchase intent
- Review engagement → Purchase confidence
- Wishlist adds → Future revenue
```

**Content/Creator:**
```
- Content created (Week 1) → Activation
- Publishing frequency → Retention
- Engagement received → Motivation to continue
- Feature breadth → Power user conversion
```

### Leading Indicator Dashboard

```markdown
## Leading Indicator Report - [Date]

### Activation Metrics (Predict: Retention)
| Indicator | This Week | Last Week | Target | Status |
|-----------|-----------|-----------|--------|--------|
| Onboarding complete | X% | X% | 60% | 🟢/🟡/🔴 |
| First [action] done | X% | X% | 50% | 🟢/🟡/🔴 |
| Day 1 return | X% | X% | 30% | 🟢/🟡/🔴 |

### Engagement Metrics (Predict: Revenue)
| Indicator | This Week | Last Week | Target | Status |
|-----------|-----------|-----------|--------|--------|
| Weekly active rate | X% | X% | 40% | 🟢/🟡/🔴 |
| Feature adoption | X% | X% | 30% | 🟢/🟡/🔴 |
| Usage frequency | X/week | X/week | 3x | 🟢/🟡/🔴 |

### Health Signals (Predict: Churn)
| Indicator | This Week | Last Week | Threshold | Status |
|-----------|-----------|-----------|-----------|--------|
| Users inactive 7d | X% | X% | < 20% | 🟢/🟡/🔴 |
| Support tickets | X | X | < 50 | 🟢/🟡/🔴 |
| Error rate | X% | X% | < 1% | 🟢/🟡/🔴 |

### Early Warning
[Any leading indicator trending in wrong direction]
→ Recommended action: [What to do]
```

---

## 4. Metrics Interpretation Workflows

### Weekly Metrics Review

```markdown
## Weekly Metrics Review - [Date]

### High-Level Numbers
| Metric | This Week | Last Week | MoM | Trend |
|--------|-----------|-----------|-----|-------|
| Visitors | | | | ↑/↓/→ |
| Signups | | | | ↑/↓/→ |
| Activation | | | | ↑/↓/→ |
| Revenue | | | | ↑/↓/→ |

### Signal or Noise?
For any significant change (>15%):
- Sample size check: [Sufficient? Y/N]
- Duration: [X days]
- External events: [Any known causes?]
- Verdict: [SIGNAL / NOISE / INVESTIGATE]

### Segment Deep-Dive
For the biggest mover, break down by:
- Source: [Which source drove change?]
- Device: [Mobile vs Desktop difference?]
- User type: [New vs Returning?]

### Leading Indicator Health
| Leading Indicator | Status | Predicts |
|-------------------|--------|----------|
| [Indicator 1] | 🟢/🟡/🔴 | [Outcome] |
| [Indicator 2] | 🟢/🟡/🔴 | [Outcome] |

### Key Insight
[One sentence: The most important thing we learned this week]

### Action Item
[ ] [One thing to do based on this analysis]
```

### Anomaly Investigation Workflow

```markdown
## Anomaly Investigation: [Metric] changed by [X%]

### Step 1: Verify the Data
- [ ] Is tracking working correctly?
- [ ] Any code changes that affected tracking?
- [ ] Consistent across platforms?

### Step 2: Check External Factors
- [ ] Holidays or events?
- [ ] Competitor activity?
- [ ] Press/viral moment?
- [ ] Platform algorithm change?

### Step 3: Segment Analysis
| Segment | Before | After | Change | Contribution |
|---------|--------|-------|--------|--------------|
| [Seg 1] | | | | X% of change |
| [Seg 2] | | | | X% of change |

### Step 4: Timeline Analysis
What changed on/around the date of change?
- Product changes: [List]
- Marketing changes: [List]
- External events: [List]

### Step 5: Conclusion
**Root cause:** [What we believe caused this]
**Confidence:** [High/Medium/Low]
**Evidence:** [What supports this conclusion]

### Step 6: Action
**If good change:** [How to amplify]
**If bad change:** [How to fix]
**If unclear:** [What to investigate next]
```

---

## 5. Common Metrics Traps

### Trap 1: Vanity Metrics
```
❌ Total users ever (includes churned)
✅ Monthly active users

❌ Page views (can be one user refreshing)
✅ Unique visitors

❌ Total revenue ever
✅ Monthly recurring revenue
```

### Trap 2: Averages Hide Reality
```
Average session duration: 3 minutes

But reality:
- 50% bounce in 10 seconds
- 30% leave after 1 minute
- 20% stay 15 minutes

Always look at distribution, not just average
```

### Trap 3: Percentage Without Context
```
"Conversion up 50%!"
1% → 1.5% (meh)
10% → 15% (great!)

Always show absolute numbers
```

### Trap 4: Survivorship Bias
```
"Our power users love feature X!"

But: Power users are 5% of all users
What do the 95% who churned think?

Always analyze churned users too
```

### Trap 5: Correlation as Causation
```
"Users who use Feature X retain better!"

But: Maybe engaged users use everything more
Feature X might not be the cause

Test with: A/B test pushing users to Feature X
```

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/interpret [metric]` | Full analysis of specific metric |
| `/interpret noise` | Noise vs signal evaluation |
| `/interpret leading` | Leading indicator analysis |
| `/interpret weekly` | Weekly metrics review template |
| `/interpret anomaly [change]` | Investigate anomaly |
| `/interpret traps` | Common metrics interpretation traps |
