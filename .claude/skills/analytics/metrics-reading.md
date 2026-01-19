# Metrics Reading Skill

When the user invokes `/metrics` or asks about reading analytics data, understanding metrics, or identifying anomalies, follow this guide.

---

## Required Context Files

**Must read before execution:**
- `/business_os/config/goals.md` - Target metrics
- `/business_os/metrics/daily/[recent].md` - Recent daily metrics
- `/business_os/metrics/weekly/[latest].md` - Weekly summaries
- `/business_os/execution/current_project/deployment_info.md` - GA property info

**Should read if relevant:**
- `/business_os/strategy/hypotheses_tracker.md` - What to validate
- `/business_os/execution/experiments/[current].md` - Active experiments

**Should write to:**
- `/business_os/metrics/daily/[today].md` - Record today's metrics
- `/business_os/metrics/weekly/[current].md` - Update weekly summary
- `/business_os/meta/system_log.md` - Flag anomalies for review

**Example:**
When `metrics-reading.md` skill runs, it should:
1. Read goals.md to know target metrics
2. Access GA4 to pull current data
3. Compare against targets and historical data
4. Write metrics to daily/ file
5. Flag any anomalies (drops >20%, spikes) in system_log.md
6. Update weekly summary if end of week

---

## 1. Key Metrics Overview (`/metrics overview`)

### Traffic Metrics

| Metric | What It Measures | Healthy Range |
|--------|------------------|---------------|
| **Users** | Unique visitors | Depends on stage |
| **Sessions** | Total visits | ~1.2-1.5× users |
| **Pageviews** | Total page loads | 2-4× sessions |
| **Pages/Session** | Engagement depth | 2-5 pages |
| **Avg. Session Duration** | Time on site | 2-5 minutes |
| **Bounce Rate** | Single-page visits | 30-60% |

### Acquisition Metrics

| Metric | What It Measures | Target |
|--------|------------------|--------|
| **Traffic by Source** | Where users come from | Diversified |
| **New vs Returning** | User loyalty | 20-40% returning |
| **Referral Traffic** | Links from other sites | Growing |
| **Organic Search** | SEO effectiveness | Growing |
| **Direct Traffic** | Brand awareness | Growing |

### Engagement Metrics

| Metric | What It Measures | Target |
|--------|------------------|--------|
| **Engaged Sessions** | Sessions > 10s, 2+ pages, or conversion | > 50% |
| **Engagement Rate** | Engaged sessions / Total | > 50% |
| **Event Count** | Actions taken | Growing |
| **Conversions** | Goal completions | Improving |

---

## 2. Reading GA4 Reports (`/metrics ga`)

### Real-Time Report
**What to check:**
- Are users on the site right now?
- Is a new feature/page getting traffic?
- Are events firing correctly?

**Warning signs:**
- Zero users after launch
- Events not appearing
- Unusual geographic distribution

### Acquisition Report
**Path:** Reports → Acquisition → Traffic Acquisition

**Key questions:**
1. Which channels bring the most users?
2. Which channels have best engagement rate?
3. Is paid traffic converting?

**Reading the data:**
```
Channel         Users    Engaged Sessions    Conversions
Organic Search  1,234    68%                 45
Direct          890      72%                 38
Social          456      42%                 12
Paid Search     234      55%                 28
```

**Analysis:**
- Direct has highest engagement → brand loyalty
- Social has low engagement → wrong audience or content mismatch
- Paid has good conversions → ROI positive (check cost)

### Engagement Report
**Path:** Reports → Engagement → Pages and screens

**Key questions:**
1. Which pages get most views?
2. Which pages have highest engagement?
3. Where do users drop off?

**Reading the data:**
```
Page              Views    Avg. Time    Engagement Rate
/                 5,000    0:45         52%
/pricing          1,200    2:30         78%
/features         800      1:45         65%
/signup           600      0:30         85%
```

**Analysis:**
- Homepage has short time → users quickly navigate elsewhere (good if they go to pricing)
- Pricing page high engagement → users are evaluating (good)
- Signup low time + high engagement → efficient conversion (good)

### Retention Report
**Path:** Reports → Retention

**Key questions:**
1. Do users come back?
2. When do they come back?
3. What's the retention curve?

**Healthy retention (by app type):**
- SaaS: Week 1: 40%+, Month 1: 20%+
- E-commerce: Week 1: 15-25%
- Content: Week 1: 20-35%

---

## 3. Identifying Anomalies (`/metrics anomalies`)

### Traffic Anomalies

**Sudden Drop:**
```
Checklist:
- [ ] Tracking code still installed?
- [ ] Any site errors/downtime?
- [ ] Google algorithm update?
- [ ] Seasonal pattern?
- [ ] Lost a major referrer?
```

**Sudden Spike:**
```
Checklist:
- [ ] Viral content/PR mention?
- [ ] Bot traffic? (check engagement rate)
- [ ] Successful campaign launch?
- [ ] Referral spam?
```

**Bot Detection Signs:**
- Bounce rate near 100% or 0%
- Session duration near 0 seconds
- All from single location
- No scroll depth or events
- Unusual traffic times

### Conversion Anomalies

**Conversion Rate Drop:**
```
Checklist:
- [ ] Checkout/signup flow broken?
- [ ] Payment processor issues?
- [ ] Price change recently?
- [ ] New competitor/market change?
- [ ] Traffic quality changed?
```

**Conversion Rate Spike:**
```
Checklist:
- [ ] Did we change something that worked?
- [ ] Is it a tracking error (false positives)?
- [ ] Better traffic quality?
- [ ] Seasonal buying pattern?
```

### How to Investigate

**Step 1: Isolate the timeframe**
```
Compare:
- This period vs previous period
- This period vs same period last year
- Day-by-day breakdown
```

**Step 2: Segment the data**
```
Check if anomaly affects:
- All traffic or specific source?
- All users or specific segment?
- All pages or specific page?
- All devices or specific device?
```

**Step 3: Correlate with events**
```
What changed:
- Code deployments
- Marketing campaigns
- Competitor actions
- External events (holidays, news)
```

---

## 4. Metric Benchmarks (`/metrics benchmarks`)

### By Industry (Approximate)

**SaaS:**
| Metric | Good | Great |
|--------|------|-------|
| Bounce Rate | < 50% | < 35% |
| Pages/Session | > 3 | > 5 |
| Session Duration | > 3 min | > 5 min |
| Signup Rate | > 2% | > 5% |
| Trial-to-Paid | > 15% | > 25% |

**E-commerce:**
| Metric | Good | Great |
|--------|------|-------|
| Bounce Rate | < 45% | < 35% |
| Cart Abandonment | < 70% | < 60% |
| Conversion Rate | > 2% | > 3.5% |
| AOV | Industry specific |

**Content/Blog:**
| Metric | Good | Great |
|--------|------|-------|
| Bounce Rate | < 70% | < 55% |
| Pages/Session | > 1.5 | > 2.5 |
| Time on Page | > 2 min | > 4 min |
| Return Visitors | > 15% | > 30% |

### Compare to Yourself
Most important: **Are you improving?**

Track week-over-week and month-over-month trends:
```
Week 1: 100 signups (baseline)
Week 2: 95 signups (-5%)  → Investigate
Week 3: 110 signups (+15%) → What worked?
Week 4: 125 signups (+13%) → Trend positive
```

---

## 5. Building a Dashboard (`/metrics dashboard`)

### Essential Widgets

**Overview Section:**
- Users (with trend)
- Sessions (with trend)
- Engagement rate
- Conversions

**Acquisition Section:**
- Users by channel (pie chart)
- Top referrers
- Campaign performance

**Engagement Section:**
- Top pages
- Events triggered
- User flow

**Conversion Section:**
- Conversion rate over time
- Funnel visualization
- Revenue (if applicable)

### GA4 Custom Reports

1. Explore → Create new exploration
2. Choose template or blank
3. Add dimensions and metrics
4. Apply segments
5. Save and share

### Weekly Review Template

```markdown
## Weekly Analytics Review - [Date]

### Summary
- Users: [X] ([+/-Y%] vs last week)
- Sessions: [X]
- Conversions: [X] ([+/-Y%])
- Revenue: $[X]

### Wins
- [What went well]

### Concerns
- [Anomalies or drops to investigate]

### Actions for Next Week
- [ ] [Action item]
- [ ] [Action item]
```

---

## 6. Alert Setup (`/metrics alerts`)

### GA4 Custom Alerts

1. Admin → Custom alerts
2. Create alert
3. Define conditions

**Recommended Alerts:**

| Alert | Condition | Action |
|-------|-----------|--------|
| Traffic Drop | Users < 50% of average | Investigate immediately |
| Conversion Drop | Conversion rate < 50% of average | Check checkout flow |
| Error Spike | Error event > 100/day | Check error logs |
| Bot Traffic | Bounce rate > 95% | Review traffic sources |

### External Monitoring

Combine GA alerts with:
- Uptime monitoring (BetterStack)
- Error tracking (Sentry)
- Revenue monitoring (Stripe alerts)

---

## 7. Quick Reference Card

### Daily Check (2 minutes)
- [ ] Real-time: Anyone on site?
- [ ] Yesterday's users vs average
- [ ] Any conversion issues?

### Weekly Review (15 minutes)
- [ ] Traffic trend (up/down/flat)
- [ ] Top acquisition sources
- [ ] Conversion rate changes
- [ ] Top/bottom performing pages

### Monthly Deep Dive (1 hour)
- [ ] Full funnel analysis
- [ ] Cohort retention
- [ ] Channel effectiveness
- [ ] Goal review and adjustment

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/metrics overview` | Explain key metrics |
| `/metrics ga` | Guide to reading GA4 reports |
| `/metrics anomalies` | How to identify and investigate anomalies |
| `/metrics benchmarks` | Industry benchmarks comparison |
| `/metrics dashboard` | Build a custom dashboard |
| `/metrics alerts` | Set up metric alerts |
