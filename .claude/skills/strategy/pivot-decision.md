# Pivot Decision Framework Skill

When the user invokes `/pivot` or asks about pivoting, killing a project, or evaluating progress, follow this framework.

---

## Required Context Files

**Must read before decision:**
- `/business_os/config/constraints.md` - Hard boundaries
- `/business_os/config/goals.md` - Kill criteria ($0 revenue after 30 days, <5 users after 21 days)
- `/business_os/strategy/current_focus.md` - Current direction and milestones
- `/business_os/strategy/hypotheses_tracker.md` - What's validated/invalidated
- `/business_os/metrics/weekly/[latest].md` - Recent performance
- `/business_os/metrics/daily/[last 7 days].md` - Trend data

**Should read:**
- `/business_os/learning/what_worked.md` - Patterns worth keeping
- `/business_os/learning/what_failed.md` - Patterns to abandon
- `/business_os/learning/user_feedback.md` - User signals
- `/business_os/strategy/decisions_log.md` - Past pivot decisions
- `/business_os/execution/experiments/[current].md` - Active experiment results

**Should write to:**
- `/business_os/strategy/decisions_log.md` - Log pivot/kill decision with full reasoning
- `/business_os/strategy/current_focus.md` - Update direction if pivoting
- `/business_os/strategy/hypotheses_tracker.md` - Update invalidated hypotheses
- `/business_os/learning/what_failed.md` - Document what didn't work

**Example:**
When `pivot-decision.md` skill runs, it should:
1. Read goals.md for kill criteria ($0 revenue after 30 days?)
2. Read latest weekly summary to assess performance vs targets
3. Review hypotheses_tracker to see what's validated/invalidated
4. Check user_feedback for qualitative signals
5. Make pivot/persevere/kill recommendation
6. Log decision in decisions_log.md with full reasoning
7. If pivoting, update current_focus.md with new direction

---

## 1. Define Failure Criteria BEFORE Launch (发射前定义失败标准)

### Why Pre-define Failure?

```
Without pre-defined criteria:
→ You rationalize bad results
→ You move goalposts
→ You waste time on dead ends
→ Sunk cost fallacy kicks in

With pre-defined criteria:
→ Objective decision making
→ Faster pivots when needed
→ Clear milestones to hit
→ Emotional distance from results
```

### Failure Criteria Template

```markdown
## Project: [Name]
## Launch Date: [Date]
## Review Date: [Launch + 2 weeks]

### Failure Threshold (If ANY of these are true, trigger review)

**Users:**
- [ ] < [X] signups after [Y] days
- [ ] < [X] active users after [Y] days
- [ ] < [X]% of signups return within 7 days

**Engagement:**
- [ ] Average session < [X] minutes
- [ ] < [X] key actions per user
- [ ] < [X]% complete onboarding

**Revenue (if applicable):**
- [ ] < [X] paying customers by [date]
- [ ] Conversion rate < [X]%
- [ ] ARPU < $[X]

**Qualitative:**
- [ ] No enthusiastic users (no one says "I love this")
- [ ] Primary use case different than expected
- [ ] Consistent feedback about fundamental flaw
```

### Setting the Right Thresholds

| Metric | Conservative | Moderate | Aggressive |
|--------|--------------|----------|------------|
| Signups (2 weeks) | 50 | 100 | 200 |
| Active users | 10 | 25 | 50 |
| Return rate | 10% | 20% | 30% |
| Paying customers | 3 | 10 | 25 |

**Choose based on:**
- Distribution channel strength
- Market size
- How much you're promoting

---

## 2. Pivot Triggers (什么数据说明需要调整方向)

### Signal Interpretation Matrix

| Signal | What It Means | Pivot Type |
|--------|--------------|------------|
| Users love it but won't pay | Value perception issue | **Positioning/Pricing pivot** |
| Users sign up but don't return | Activation/retention problem | **Product pivot** |
| Users request different features | Solving wrong problem | **Problem pivot** |
| Different segment loves it | Wrong target market | **Audience pivot** |
| Usage pattern unexpected | Hidden use case | **Use case pivot** |
| Works but doesn't scale | Business model flaw | **Model pivot** |
| Tech works but takes too long | Execution problem | **Tech pivot** |

### Pivot Decision Matrix

```
High engagement + Low revenue
→ Pivot: Pricing/monetization
→ Action: Test higher prices, different triggers

High signups + Low activation
→ Pivot: Onboarding/product
→ Action: Simplify first experience, remove friction

High activation + Low retention
→ Pivot: Core value/habit
→ Action: Find the hook, build habit loop

Low signups + High conversion
→ Pivot: Positioning/channel
→ Action: Different messaging, different audience

Wrong users + Right engagement
→ Pivot: Audience
→ Action: Reposition for actual users
```

### Positive Signals to Follow

| Signal | What to Do |
|--------|------------|
| Users doing unexpected things | Interview them, explore the use case |
| Organic word-of-mouth | Double down on what they're sharing |
| One segment way more engaged | Consider niching down |
| Feature request patterns | Build what's most requested |
| Users paying for workarounds | That's your product |

### Questions to Identify Pivot Direction

```
1. If we could only serve ONE type of user, who would it be?
   → Answer reveals audience pivot

2. What's the ONE thing users love most?
   → Answer reveals core value to keep

3. What would users pay 10x for?
   → Answer reveals pricing pivot

4. Where do users spend the most time?
   → Answer reveals product focus

5. What's the most common "aha moment"?
   → Answer reveals onboarding pivot
```

---

## 3. Kill Criteria (什么时候放弃)

### Hard Kill Criteria (If ANY are true → Kill)

```
□ Fundamental assumption proven false
  Example: "Creators want daily content" → Actually, they want less frequent, higher quality

□ No signal of value after sufficient effort
  Timeline: 4-8 weeks of active iteration with real users

□ Market timing catastrophically wrong
  Example: Launching travel app in pandemic

□ Competitive moat impossible to build
  Example: Competitor has insurmountable data advantage

□ Problem not painful enough
  Evidence: Users say "nice to have" but won't pay or change behavior

□ Founder motivation depleted
  Honest check: Do you still believe in this? Would you use it?
```

### Soft Kill Criteria (Multiple needed → Consider Kill)

```
□ Growth requires constant manual effort
  Sustainable growth should have some organic component

□ Unit economics don't work at scale
  If CAC > LTV even with optimistic assumptions

□ Every pivot fails
  After 3+ pivots without traction

□ Team conflict about direction
  If founders fundamentally disagree on vision

□ Opportunity cost too high
  Better opportunities available
```

### Kill vs Pivot Decision

```
Should you PIVOT if:
✓ Core insight is valid
✓ Some users show genuine love
✓ Clear direction for change
✓ Team aligned on new direction
✓ Resources remain

Should you KILL if:
✗ Core insight was wrong
✗ No genuine user love anywhere
✗ No clear pivot direction
✗ Team burned out or misaligned
✗ Better opportunity exists
```

---

## 4. Weekly & Monthly Reviews

### Weekly Check-in (15 minutes)

```markdown
## Week [N] Check-in - [Date]

### Key Metrics
| Metric | This Week | Last Week | Target | Status |
|--------|-----------|-----------|--------|--------|
| Signups | | | | 🟢🟡🔴 |
| Active Users | | | | 🟢🟡🔴 |
| Key Action | | | | 🟢🟡🔴 |
| [Custom] | | | | 🟢🟡🔴 |

### Weekly Questions
1. Are users doing something we didn't expect?
   → [Answer]

2. What's the #1 reason people don't convert?
   → [Answer]

3. If we had to 10x one metric, which would unlock growth?
   → [Answer]

4. On a gut level, does this still feel right?
   → [Answer]

### Learnings
- [Learning 1]
- [Learning 2]

### Next Week Focus
- [Priority 1]
- [Priority 2]
```

### Monthly Deep Dive (1 hour)

```markdown
## Month [N] Review - [Date]

### Metrics Summary
| Metric | Month Start | Month End | Change | Target | Gap |
|--------|-------------|-----------|--------|--------|-----|
| Users | | | | | |
| Revenue | | | | | |
| Retention | | | | | |

### Actual vs Predicted
Original assumptions:
- [Assumption 1]: Predicted [X], Actual [Y] → [Analysis]
- [Assumption 2]: Predicted [X], Actual [Y] → [Analysis]

### Root Cause Analysis
What's working:
- [Thing 1] because [reason]

What's not working:
- [Thing 1] because [reason]

### Pivot/Persevere/Kill Assessment

**Failure criteria check:**
- [ ] Met? → [Y/N]
- Which ones? → [List]

**Pivot signals present:**
- [ ] Yes → [Which type]
- [ ] No

**Kill criteria check:**
- [ ] Any hard kills? → [Y/N]
- [ ] Multiple soft kills? → [Y/N]

### Decision: [PERSEVERE / PIVOT / KILL]

**Reasoning:**
[Why this decision]

**If Pivoting:**
- From: [Current state]
- To: [New direction]
- Hypothesis: [Why this will work]

**Next Month Milestones:**
1. [Milestone 1] by [Date]
2. [Milestone 2] by [Date]
```

---

## 5. Output Template

```markdown
## Pivot Analysis: [Product/Feature]

### Current State
- **Launch Date:** [Date]
- **Weeks Since Launch:** [N]
- **Current Users:** [X]
- **Key Metric:** [X] vs Target [Y]
- **Revenue:** $[X]

### Metrics Review
| Metric | Current | Target | Gap | Trend |
|--------|---------|--------|-----|-------|
| Signups | | | | ↑↓→ |
| Active Users | | | | ↑↓→ |
| Retention | | | | ↑↓→ |
| Revenue | | | | ↑↓→ |

### Signal Analysis

**Positive Signals:**
- [What's working]
- [User behaviors to follow]

**Negative Signals:**
- [What's not working]
- [Patterns of concern]

**Unexpected Signals:**
- [Surprises]
- [Potential pivots these suggest]

### Criteria Assessment

**Failure Criteria:**
| Criterion | Threshold | Actual | Met? |
|-----------|-----------|--------|------|
| [Criterion 1] | [X] | [Y] | [Y/N] |
| [Criterion 2] | [X] | [Y] | [Y/N] |

**Pivot Triggers Present:**
- [ ] Users love but won't pay → [Y/N]
- [ ] Sign up but don't return → [Y/N]
- [ ] Request different features → [Y/N]
- [ ] Different segment engaged → [Y/N]
- [ ] Unexpected usage pattern → [Y/N]

**Kill Criteria:**
- [ ] Fundamental assumption false → [Y/N]
- [ ] No value signal after effort → [Y/N]
- [ ] Market timing wrong → [Y/N]
- [ ] No moat possible → [Y/N]
- [ ] Motivation depleted → [Y/N]

### Recommendation

**Decision:** [PERSEVERE / PIVOT / KILL]

**Reasoning:**
[Detailed explanation of why]

**If Persevere:**
- Focus on: [What to double down on]
- Stop doing: [What to cut]
- Next milestone: [What to achieve by when]

**If Pivot:**
- Pivot type: [Audience/Problem/Product/Model/etc.]
- From: [Current state]
- To: [New direction]
- Hypothesis: [Why this will work]
- Success criteria: [How we'll know it worked]

**If Kill:**
- Learnings: [What we learned]
- Assets to save: [Code/Users/Insights worth keeping]
- Next opportunity: [What to work on instead]

### Next Review Date: [Date]
```

---

## 6. Pivot Types Quick Reference

| Pivot Type | What Changes | What Stays | Example |
|------------|--------------|------------|---------|
| **Audience** | Who you serve | Product | B2C → B2B |
| **Problem** | Problem you solve | Audience | Scheduling → Collaboration |
| **Product** | How you solve | Problem | App → API |
| **Channel** | How you reach users | Product | Direct → Partnership |
| **Model** | How you charge | Product | Subscription → Marketplace |
| **Tech** | How it's built | Value prop | Custom → White-label |
| **Feature → Product** | Scope | Core insight | One feature becomes the product |

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/pivot [product]` | Full pivot analysis |
| `/pivot criteria` | Set failure/success criteria |
| `/pivot weekly` | Weekly check-in template |
| `/pivot monthly` | Monthly deep dive template |
| `/pivot signals` | Analyze current signals |
| `/pivot kill` | Kill criteria assessment |
