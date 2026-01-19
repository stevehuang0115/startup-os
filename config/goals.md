# Goals & Success Metrics (Last updated: 2026-01-14)

## North Star Metric

**$1,000 MRR within 90 days** (by April 14, 2026)

---

## Phase-Based Goals

### Phase 1: Validation (Days 1-30)
**Goal:** Prove demand exists before building

| Milestone | Target | How I Measure | Deadline |
|-----------|--------|---------------|----------|
| Landing page live | 1 page | URL accessible | Day 7 |
| Email signups | 50+ | Database count | Day 14 |
| Waitlist conversations | 10+ | Email replies | Day 21 |
| Pre-orders or LOIs | 3+ | Stripe/email | Day 30 |

**Validation Criteria:**
- [ ] At least 10 people say "I would pay for this"
- [ ] At least 3 people commit money (pre-order or LOI)
- [ ] Bounce rate <70% on landing page

**Decision Point (Day 30):**
- If validated → Move to Phase 2
- If not validated → Pivot to next opportunity

---

### Phase 2: MVP Build (Days 31-60)
**Goal:** Build minimum product that delivers core value

| Milestone | Target | How I Measure | Deadline |
|-----------|--------|---------------|----------|
| Core feature working | 1 feature | Manual testing | Day 45 |
| Payment integration | Stripe live | Test purchase | Day 50 |
| First beta users | 5+ | Active accounts | Day 55 |
| First revenue | $1+ | Stripe dashboard | Day 60 |

**MVP Criteria:**
- [ ] Solves the core problem (not all features)
- [ ] Stable enough for daily use
- [ ] Payment flow works end-to-end
- [ ] Basic analytics tracking in place

**Decision Point (Day 60):**
- If first revenue → Move to Phase 3
- If no revenue but engagement → Iterate on pricing
- If no engagement → Re-evaluate product-market fit

---

### Phase 3: Growth (Days 61-90)
**Goal:** Scale to $1K MRR

| Milestone | Target | How I Measure | Deadline |
|-----------|--------|---------------|----------|
| Paying customers | 15+ | Stripe customers | Day 75 |
| MRR | $500+ | Stripe MRR | Day 80 |
| Churn rate | <10% | Monthly calculation | Day 85 |
| MRR | $1,000+ | Stripe MRR | Day 90 |

**Growth Tactics:**
1. Cold outreach to target customers
2. SEO-optimized content
3. Referral program for existing customers
4. Partnerships with complementary tools

---

## Key Performance Indicators (KPIs)

### Leading Indicators (Predict Future Success)

| KPI | Target | Warning | Critical |
|-----|--------|---------|----------|
| Daily signups | 3+ | 1-2 | 0 |
| Activation rate | >50% | 30-50% | <30% |
| Trial-to-paid | >10% | 5-10% | <5% |
| NPS score | >30 | 0-30 | <0 |

### Lagging Indicators (Measure Past Performance)

| KPI | Target | Warning | Critical |
|-----|--------|---------|----------|
| MRR | Growing 20%+ MoM | 10-20% | <10% |
| Churn | <5% monthly | 5-10% | >10% |
| ARPU | >$50 | $30-50 | <$30 |
| CAC payback | <3 months | 3-6 months | >6 months |

---

## Financial Model

### Target Unit Economics

```
Revenue per customer: $99/month (target ARPU)
Gross margin: 90% (SaaS standard)
Gross profit per customer: $89/month

To reach $1K MRR:
- Option A: 10 customers × $100/month
- Option B: 20 customers × $50/month
- Option C: 34 customers × $29/month
```

### Cost Structure (Pre-revenue)

| Category | Monthly Cost | Notes |
|----------|-------------|-------|
| Infrastructure | $70 | DigitalOcean |
| APIs (data sources) | $100-200 | Hunter, Apollo, etc. |
| Domain/SSL | $5 | Cloudflare |
| Email sending | $20 | SendGrid |
| **Total** | **~$200** | Before revenue |

### Break-even Analysis

```
Fixed costs: ~$200/month
Break-even: 3 customers at $99/month
Target: 10 customers = ~$800 profit/month
```

---

## Risk Register

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| No demand | Medium | High | Validate before building |
| Technical blockers | Low | Medium | Use proven tech stack |
| Competition launches | Medium | Medium | Move fast, differentiate |
| Steve unavailable | Low | High | Minimize dependencies |
| API rate limits | Medium | Medium | Build with fallbacks |

---

## Weekly Check-in Questions

I ask myself these every week:

1. **Progress:** Am I on track for the 90-day goal?
2. **Velocity:** Is my output increasing or decreasing?
3. **Direction:** Am I working on the highest-impact tasks?
4. **Blockers:** What's slowing me down?
5. **Learning:** What did I learn this week?
6. **Next:** What's the #1 priority for next week?

---

## Kill Criteria (When to Pivot)

| Signal | Duration | Action |
|--------|----------|--------|
| Zero signups | 14 days | Pivot distribution |
| Zero revenue | 45 days | Pivot product |
| High churn (>20%) | 30 days | Fix product issues |
| Negative feedback | Consistent | Re-evaluate value prop |

---

## Success Definition

**Short-term (90 days):** $1K MRR with <10% churn
**Medium-term (6 months):** $5K MRR with positive unit economics
**Long-term (12 months):** $10K+ MRR running 95% autonomously
