# Conversion Optimization Skill

When the user invokes `/conversion` or `/cro` or asks about funnel analysis, drop-off optimization, or A/B testing, follow this framework.

---

## Required Context Files

**Must read before execution:**
- `/business_os/config/goals.md` - Target conversion rates
- `/business_os/execution/current_project/project_brief.md` - User journey defined
- `/business_os/metrics/daily/[last 7 days].md` - Funnel metrics
- `/business_os/metrics/weekly/[latest].md` - Conversion trends

**Should read if relevant:**
- `/business_os/learning/user_feedback.md` - Why users drop off
- `/business_os/learning/what_worked.md` - Past CRO wins
- `/business_os/execution/experiments/[current].md` - Active A/B tests
- `/business_os/strategy/hypotheses_tracker.md` - Conversion hypotheses

**Should write to:**
- `/business_os/execution/experiments/[new].md` - Document A/B tests
- `/business_os/strategy/hypotheses_tracker.md` - Add/update conversion hypotheses
- `/business_os/learning/what_worked.md` - Winning optimizations
- `/business_os/learning/what_failed.md` - Failed tests and why
- `/business_os/metrics/daily/[today].md` - Track funnel changes

**Example:**
When `conversion-optimization.md` skill runs, it should:
1. Read goals.md to know target conversion rates
2. Read last 7 days of daily metrics to identify trends
3. Read user_feedback.md to understand drop-off reasons
4. Generate hypotheses and prioritize with ICE scores
5. Document tests in experiments folder
6. Update hypotheses_tracker.md with test results

---

## 1. Funnel Analysis Method (用 GA 数据)

### Standard SaaS Funnel

```
Stage 1: Visit
    ↓ [X% → Stage 2]
Stage 2: Signup Start
    ↓ [X% → Stage 3]
Stage 3: Signup Complete
    ↓ [X% → Stage 4]
Stage 4: Activation (First Value)
    ↓ [X% → Stage 5]
Stage 5: Retention (Return User)
    ↓ [X% → Stage 6]
Stage 6: Revenue (Paid)
```

### Setting Up Funnel in GA4

**Step 1: Define Events**
```javascript
// Visit - automatic in GA4

// Signup start
gtag('event', 'signup_start', {
  method: 'email' // or 'google', 'github'
});

// Signup complete
gtag('event', 'sign_up', {
  method: 'email'
});

// Activation (define your activation event)
gtag('event', 'activation', {
  action: 'first_content_created' // your key action
});

// Return visit - can use session data

// Payment
gtag('event', 'purchase', {
  transaction_id: 'T_12345',
  value: 49.00,
  currency: 'USD'
});
```

**Step 2: Create Funnel in GA4**
```
1. Go to Explore → Create new exploration
2. Choose "Funnel exploration" template
3. Add steps:
   - Step 1: page_view (landing page)
   - Step 2: signup_start
   - Step 3: sign_up
   - Step 4: activation
   - Step 5: purchase
4. Set time window (e.g., 30 days)
5. Analyze drop-offs
```

### Funnel Benchmarks

| Transition | Good | Average | Poor |
|------------|------|---------|------|
| Visit → Signup | > 5% | 2-5% | < 2% |
| Signup Start → Complete | > 70% | 50-70% | < 50% |
| Signup → Activation | > 40% | 20-40% | < 20% |
| Activation → Retained (W1) | > 30% | 15-30% | < 15% |
| Trial → Paid | > 20% | 10-20% | < 10% |

### Funnel Analysis Template

```markdown
## Funnel Analysis: [Product] - [Date Range]

### Overview
| Stage | Users | % of Previous | % of Total |
|-------|-------|---------------|------------|
| Visit | [X] | 100% | 100% |
| Signup Start | [X] | [X]% | [X]% |
| Signup Complete | [X] | [X]% | [X]% |
| Activation | [X] | [X]% | [X]% |
| Retained (W1) | [X] | [X]% | [X]% |
| Paid | [X] | [X]% | [X]% |

### Biggest Drop-off
Stage: [X] → [Y]
Drop rate: [X]%
Expected: [X]%
Gap: [X]%

### Segment Analysis
| Segment | Visit→Signup | Signup→Active | Active→Paid |
|---------|--------------|---------------|-------------|
| Organic | | | |
| Paid | | | |
| Referral | | | |
| Mobile | | | |
| Desktop | | | |
```

---

## 2. Identifying Drop-off Points (识别流失点)

### Drop-off Diagnostic Framework

**High Visit, Low Signup:**
```
Symptoms:
- Bounce rate > 60%
- Low time on page
- Low scroll depth

Possible Causes:
- Wrong traffic (audience mismatch)
- Weak headline/value prop
- Unclear CTA
- Trust issues (no social proof)
- Technical issues (slow load)

Diagnostic Questions:
1. Where is traffic coming from? (GA4 → Traffic acquisition)
2. What's the bounce rate by source?
3. What's the scroll depth? (GA4 → Events → scroll)
4. How long do people stay?
```

**High Signup Start, Low Complete:**
```
Symptoms:
- Users start form but don't finish
- Form abandonment > 30%

Possible Causes:
- Too many fields
- Unclear value exchange
- Technical errors
- Email verification issues
- Friction (password requirements)

Diagnostic Questions:
1. At which field do users drop? (Form analytics)
2. Are there validation errors?
3. Is email/social signup available?
4. Mobile vs desktop completion rate?
```

**High Signup, Low Activation:**
```
Symptoms:
- Users sign up but don't complete key action
- Activation rate < 30%

Possible Causes:
- Unclear next steps
- Onboarding too long
- First action too hard
- Value not immediate
- User confusion

Diagnostic Questions:
1. What % complete onboarding?
2. Where in onboarding do they drop?
3. How long to first key action?
4. What do activated users do differently?
```

**High Activation, Low Retention:**
```
Symptoms:
- Users activate but don't return
- Week 1 retention < 20%

Possible Causes:
- Problem not recurring
- Core loop not engaging
- Better alternatives exist
- No habit formation
- Email/notification issues

Diagnostic Questions:
1. What's the return trigger?
2. Are reminder emails working?
3. What brings retained users back?
4. What's the usage frequency expectation?
```

**High Usage, Low Payment:**
```
Symptoms:
- Active users don't convert to paid
- Trial → Paid < 10%

Possible Causes:
- Price too high
- Free tier too generous
- Payment friction
- Value not clear enough
- Wrong target customer

Diagnostic Questions:
1. What's the pricing objection?
2. Are users hitting limits?
3. What do paid users do differently?
4. Is payment flow broken?
```

### Drop-off Investigation Checklist

```markdown
## Drop-off Investigation: [Stage X → Stage Y]

### Quantitative Analysis
- [ ] Pull conversion rate by segment (source, device, geo)
- [ ] Compare to benchmark
- [ ] Check for recent changes (did it get worse?)
- [ ] Identify patterns in drop-off users

### Qualitative Analysis
- [ ] Watch session recordings (Hotjar/FullStory)
- [ ] Review user feedback/support tickets
- [ ] Talk to 5 users who dropped
- [ ] Try the flow yourself (fresh eyes)

### Technical Check
- [ ] Check for errors in console
- [ ] Test on different devices/browsers
- [ ] Verify tracking is correct
- [ ] Check page load times

### Hypothesis Generation
Based on analysis, top 3 hypotheses:
1. [Hypothesis] - Evidence: [What points to this]
2. [Hypothesis] - Evidence: [What points to this]
3. [Hypothesis] - Evidence: [What points to this]
```

---

## 3. Hypothesis-Driven A/B Testing

### The Testing Process

```
1. IDENTIFY: Find the drop-off point
2. HYPOTHESIZE: Why are users dropping?
3. PRIORITIZE: Which hypothesis to test first?
4. DESIGN: Create test variant
5. IMPLEMENT: Set up the test
6. MEASURE: Run until significant
7. ANALYZE: What did we learn?
8. ITERATE: Next test or implement winner
```

### Hypothesis Framework

**Template:**
```
We believe that [change]
Will cause [expected outcome]
Because [reason/evidence]
We will know this is true when [metric] changes by [amount]
```

**Example:**
```
We believe that reducing signup form from 5 fields to 3
Will cause signup completion rate to increase
Because our form analytics show 40% drop-off at field 4
We will know this is true when completion rate increases by 15%
```

### Prioritization Framework (ICE Score)

| Factor | Score 1-10 | Question |
|--------|------------|----------|
| **Impact** | | How much will this move the metric? |
| **Confidence** | | How sure are we this will work? |
| **Ease** | | How easy is this to implement? |

**ICE Score = (Impact + Confidence + Ease) / 3**

**Prioritization Template:**
```markdown
## Test Prioritization

| Test Idea | Impact | Confidence | Ease | ICE Score |
|-----------|--------|------------|------|-----------|
| [Test 1] | X | X | X | X.X |
| [Test 2] | X | X | X | X.X |
| [Test 3] | X | X | X | X.X |

Priority order: [Test X] → [Test Y] → [Test Z]
```

### Sample Size Calculation

```
Minimum sample needed per variant:
- Baseline conversion: 5%
- Minimum detectable effect: 20% relative (5% → 6%)
- Statistical power: 80%
- Significance level: 95%

≈ 3,900 visitors per variant

Rule of thumb:
- Low conversion (1-5%): Need more traffic
- High conversion (10%+): Need less traffic
- Small lift (<10%): Need more traffic
- Big lift (>30%): Need less traffic
```

### A/B Test Documentation Template

```markdown
## A/B Test: [Test Name]

### Hypothesis
We believe that [change]
Will cause [outcome]
Because [evidence]

### Setup
- **Control**: [Description of current state]
- **Variant**: [Description of change]
- **Metric**: [Primary metric]
- **Secondary metrics**: [List]
- **Sample size needed**: [X per variant]
- **Expected duration**: [X weeks]

### Results
| Metric | Control | Variant | Lift | Confidence |
|--------|---------|---------|------|------------|
| [Primary] | X% | X% | +X% | X% |
| [Secondary 1] | X% | X% | +X% | X% |
| [Secondary 2] | X% | X% | +X% | X% |

### Decision
**Winner**: [Control / Variant / Inconclusive]

### Learnings
- [Learning 1]
- [Learning 2]

### Next Steps
- [ ] [Ship winner / Run follow-up test]
```

---

## 4. Quick Win Tests by Funnel Stage

### Landing Page Tests

| Element | Test Ideas | Impact Potential |
|---------|------------|------------------|
| Headline | Different value props, pain vs gain | High |
| CTA text | Action verbs, specificity | Medium |
| CTA color | Contrast, psychology | Low |
| Social proof | Logos, numbers, testimonials | High |
| Hero image | Product shot, illustration, video | Medium |
| Form fields | Reduce fields, different order | High |

### Signup Flow Tests

| Element | Test Ideas | Impact Potential |
|---------|------------|------------------|
| # of fields | Fewer fields, progressive profiling | High |
| Social login | Add/remove options | Medium |
| Copy | Benefits vs instructions | Medium |
| Progress | Show progress bar or not | Low |
| Validation | Inline vs submit errors | Medium |

### Onboarding Tests

| Element | Test Ideas | Impact Potential |
|---------|------------|------------------|
| Length | Fewer vs more steps | High |
| First action | Change what counts as setup | High |
| Guidance | More vs less hand-holding | Medium |
| Templates | Pre-made vs blank start | High |
| Skip option | Allow skip or force completion | Medium |

### Pricing Page Tests

| Element | Test Ideas | Impact Potential |
|---------|------------|------------------|
| Default plan | Which plan is highlighted | High |
| Price anchoring | Order of plans | Medium |
| Annual toggle | Default monthly vs annual | High |
| Free tier | More vs less generous | High |
| Trial length | 7 vs 14 vs 30 days | Medium |

---

## 5. CRO Toolkit

### Tools for Analysis

| Purpose | Tool | Cost |
|---------|------|------|
| Analytics | GA4 | Free |
| Session replay | Hotjar, FullStory | Free tier |
| Form analytics | Hotjar, Typeform | Free tier |
| A/B testing | PostHog, VWO | Free tier |
| Surveys | Hotjar, Typeform | Free tier |
| Heatmaps | Hotjar, Microsoft Clarity | Free |

### GA4 Reports for CRO

```
Funnel Analysis:
Explore → Funnel exploration → Build your funnel

Drop-off by Segment:
Explore → Free form → Add dimension (source/device)

User Path:
Explore → Path exploration → Set start/end points

Retention:
Reports → Retention → Cohort analysis
```

---

## 6. Weekly CRO Review Template

```markdown
## CRO Weekly Review - [Date]

### Funnel Metrics
| Stage | Last Week | This Week | Change | Target |
|-------|-----------|-----------|--------|--------|
| Visit → Signup | X% | X% | | X% |
| Signup → Active | X% | X% | | X% |
| Active → Paid | X% | X% | | X% |

### Active Tests
| Test | Stage | Start Date | Traffic | Status |
|------|-------|------------|---------|--------|
| [Test 1] | | | X% done | Running |
| [Test 2] | | | 100% | [Winner] |

### Completed Tests
| Test | Winner | Lift | Shipped? |
|------|--------|------|----------|
| [Test] | Variant | +X% | Yes |

### Drop-off Focus
Biggest gap: [Stage X → Y]
Current: X%
Target: X%
Hypothesis being tested: [Description]

### Next Week
- [ ] [Test to launch]
- [ ] [Analysis to complete]
- [ ] [Change to ship]
```

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/conversion [funnel]` | Full funnel analysis |
| `/cro analyze` | Identify drop-off points |
| `/cro hypothesis` | Generate test hypotheses |
| `/cro test` | A/B test documentation |
| `/cro prioritize` | ICE score prioritization |
| `/cro review` | Weekly CRO review template |
