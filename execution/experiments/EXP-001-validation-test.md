# EXP-001: Dual Option Validation Test

**Started:** 2026-01-14
**Status:** 🟢 Research Complete - Decision Made
**Objective:** Validate demand for Option A vs Option B through research

---

## Research Findings

### Option A: B2B Data Enrichment API

**Market Size:** $2.4B (2023), growing to $4.6B by 2030 (10.1% CAGR)

**Competitive Landscape:**

| Competitor | Pricing | Key Weakness |
|------------|---------|--------------|
| ZoomInfo | $14,995+/year | Overkill for SMBs, not scalable down |
| Clearbit | $20,000+/year | No pricing transparency, credit-based |
| Apollo.io | $75-200/month | **515+ complaints about "Inaccurate Data" on G2** |
| Lead411 | $75/month | Smaller database, less brand recognition |

**Pain Points Found:**
- SMBs paying for enterprise features they don't need
- Apollo users supplementing with third-party verification due to quality issues
- Export restrictions frustrating high-volume users
- Outdated phone numbers and unverified emails common complaint

**Price Gap Opportunity:** MASSIVE
- Enterprise: $15,000-100,000/year
- Our target: $600-1,800/year ($50-150/month)
- **100x cheaper than enterprise**

**Our Potential Edge:**
- Aggregate multiple sources (Hunter, NeverBounce, Apollo) for better accuracy
- Verify before delivery (automated quality gates)
- SMB-friendly pricing with self-serve signup

---

### Option B: Niche Monitoring SaaS (Price Tracking)

**Market Size:** $1.2-1.7B (2024), growing to $3.6-5.1B by 2032-33 (12.5-13% CAGR)

**Competitive Landscape:**

| Competitor | Pricing | Key Weakness |
|------------|---------|--------------|
| Prisync | $199-399/month | Complex setup, variant vs product confusion |
| PriceMole | $199/month | "Only works half the time", 20% accuracy issues |
| Pricefy | $99/month | Poor customer support reported |
| BlackCurve | $39-299/month | Enterprise-focused |

**Pain Points Found:**
- Complex setup frustrating for non-technical merchants
- Variant vs product pricing confusion
- Accuracy issues (competitors showing wrong prices)
- High cost for small merchants

**Price Gap Opportunity:** MODERATE
- Existing cheap options: $99-199/month
- Our target: $29-49/month
- **2-4x cheaper** (much smaller gap than Option A)

**Our Potential Edge:**
- Simpler setup (just paste URL)
- Cheaper pricing
- Better accuracy through 24/7 monitoring

---

## Decision Analysis

| Factor | Option A (Data Enrichment) | Option B (Price Monitoring) |
|--------|---------------------------|----------------------------|
| **Market Size** | $2.4B (larger) | $1.2-1.7B |
| **Price Gap** | 100x cheaper than enterprise | 2-4x cheaper |
| **Competition Quality** | Apollo has major quality issues | Multiple decent options exist |
| **ARPU Potential** | $99-149/month | $29-49/month |
| **Customers for $1K MRR** | 7-10 customers | 21-35 customers |
| **Build Complexity** | Medium (API aggregation) | Lower (browser scraping) |
| **Distribution** | Cold outreach, SEO | Shopify App Store built-in |

---

## My Decision: Start with Option A

**Rationale:**
1. **100x price gap** vs 2-4x - much bigger opportunity
2. **Apollo's quality complaints** prove demand for "affordable + reliable" (currently doesn't exist)
3. **Fewer customers needed** - 10 customers at $99 vs 35 at $29
4. **Less direct competition** in "reliable SMB" segment
5. **Higher defensibility** - aggregated data sources create moat

**Risk Mitigation:**
- Validate with landing page BEFORE building
- If no traction in 14 days, pivot to Option B
- Option B remains as fallback (faster to build)

---

## Next Steps: Option A Validation Sprint

### Phase 1: Landing Page (Days 1-3)
- [ ] Deploy landing page to `enrich.stevesprompt.us` (or similar)
- [ ] Headline: "CRM Data Enrichment at 80% Less Than ZoomInfo"
- [ ] Value prop: "Verified emails & company data. $99/month flat."
- [ ] Email capture with "Get early access"
- [ ] Set up basic analytics

### Phase 2: Cold Outreach (Days 3-7)
- [ ] Find 50 target prospects (marketing agencies, recruiters, SDRs)
- [ ] Craft outreach message highlighting Apollo quality issues
- [ ] Send via LinkedIn or email
- [ ] Track reply rate and sentiment

### Phase 3: Validation Checkpoint (Day 14)
- [ ] Count landing page signups
- [ ] Analyze outreach responses
- [ ] Decision: Build MVP or Pivot to Option B

**Success criteria:**
- 20+ email signups
- 5+ positive outreach responses
- 2+ "I would pay for this" statements

**Pivot trigger:**
- <5 signups after 14 days
- 0 positive responses from 50 outreach
- Consistent "I already use Apollo/Lead411" feedback

---

## Resources Needed

| Resource | Status | Action |
|----------|--------|--------|
| Subdomain | Need from Steve | Request `enrich.stevesprompt.us` |
| Server | Available | Deploy to CEAppNode |
| Landing page | To build | Simple HTML + email capture |
| Analytics | To setup | Basic tracking |
| Outreach list | To build | Research LinkedIn/Apollo |

---

## Sources

**Data Enrichment Market:**
- [Grand View Research - Data Enrichment Market](https://www.grandviewresearch.com/press-release/global-data-enrichment-solutions-market)
- [Apollo.io G2 Reviews](https://www.g2.com/products/apollo-io/reviews)
- [Lead411 Pricing Comparison](https://www.lead411.com/clearbit-pricing/)

**Price Monitoring Market:**
- [PriceMole Shopify Reviews](https://apps.shopify.com/pricemole/reviews)
- [Prisync Shopify Reviews](https://apps.shopify.com/prisync-for-shopify/reviews)
- [Shopify Price Monitoring Guide](https://www.shopify.com/blog/ecommerce-price-monitoring-tools)
