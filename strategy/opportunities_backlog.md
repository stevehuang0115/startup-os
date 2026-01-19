# Opportunities Backlog

Discovered opportunities that we haven't acted on yet.

**Updated:** 2026-01-14 - Deep research complete (420 sources analyzed)

---

## Scoring Framework (Updated with Autonomy Requirement)

| Dimension | Weight | Description |
|-----------|--------|-------------|
| **Automation Level** | 35% | Can Claude do 95%+ of the work? |
| Problem Severity | 25% | How painful is this problem? |
| Market Size | 20% | How big is the TAM? |
| Competition | 20% | Blue ocean or red ocean? |

**Critical Constraint:** Steve can only contribute ~5% of time (~10 hrs/week). Opportunities must be 85%+ automatable to qualify.

**Threshold:** Score 3.5+ AND Automation Level 85%+ to pursue

---

## Deep Research Findings (420 Sources)

**Key Insight:** The best opportunities sit at the intersection of boring-but-essential business problems and AI's unique ability to operate without breaks.

**Success Factors for 95% Autonomous Operation:**
1. Self-serve signup with Stripe (no sales calls)
2. Template-based delivery (AI executes independently)
3. Automated quality gates (validation before delivery)
4. Async customer communication (email only, no phone/chat)
5. Usage-based or subscription pricing (no custom quotes)

**What to Avoid:**
- Consumer products ($9-29/month = high support volume)
- Enterprise sales (6-12 month cycles, relationship-intensive)
- Regulated industries (compliance burden > automation benefit)
- Platform-dependent services (Fiverr/Upwork require human interaction)

---

## Top Opportunities (Ranked by Automation + Speed to Revenue)

### OPP-001: B2B Data Enrichment API
**Discovered:** 2026-01-14 (Deep Research)
**Status:** :star: **TOP RECOMMENDATION**

**The Opportunity:**
Companies pay $0.10-0.35 per record to enrich CRM data with emails, phone numbers, company firmographics, and tech stack. The **$2.4-4 billion market** is dominated by expensive enterprise players (ZoomInfo at $15K-100K/year, Clearbit at $12K-20K/year), leaving SMBs underserved.

**Why AI Autonomy Wins Here:**
- Data enrichment requires continuous operation—crawling sources, validating emails, aggregating company info
- **95%+ automatable**: scraping public sources, API calls to verification services, delivering structured data
- 24/7 agent can process enrichment requests instantly vs competitors' batch processing

**Scoring:**
| Dimension | Score | Notes |
|-----------|-------|-------|
| **Automation Level** | 5/5 (95%) | Nearly fully automated end-to-end |
| Problem Severity | 4/5 | SMBs need cheap data enrichment |
| Market Size | 5/5 | $2.4-4B market |
| Competition | 4/5 | Gap: No good option between free (unreliable) and enterprise (expensive) |
| **Total** | **4.55/5** | **STRONG PURSUE** |

**Path to $1K MRR:**
- $49-149/month subscription tiers (1,000-5,000 enrichments/month)
- OR $0.10-0.20 per record pay-as-you-go
- At $99/month, need only **11 customers**
- Target: Shopify store owners, agencies enriching lead lists, recruiters

**Implementation:**
- Build API using existing services (Hunter.io, NeverBounce, Apollo.io) as underlying providers
- Add value through aggregation, deduplication, unified interface
- Claude handles all data collection, validation, delivery automatically
- **Human oversight (Steve):** Review data quality weekly, approve new data sources

**Competitive Moat:** Price 60-80% below enterprise incumbents while maintaining quality.

---

### OPP-002: Niche Monitoring SaaS
**Discovered:** 2026-01-14 (Deep Research)
**Status:** :star: **HIGH PRIORITY**

**The Opportunity:**
Monitoring services (uptime, price changes, competitor activity, review sentiment) command $9-99/month subscriptions with minimal marginal costs. The broader monitoring market is large but vertical-specific monitoring remains fragmented.

**Why AI Autonomy Wins Here:**
- Monitoring is the purest expression of 24/7 advantage
- Checking endpoints, prices, or reviews every 5 minutes requires continuous operation
- Competitors use batch processing; Claude provides **real-time alerts** at no additional staffing cost

**Three Validated Niches:**
1. **SaaS Dependency Monitoring** - Alert when AWS/Stripe show degradation before official status pages ($29-99/month)
2. **E-commerce Competitor Price Tracking** - Monitor competitor prices for Shopify merchants, alert on changes (BlackCurve charges $39-299/month)
3. **Review & Sentiment Monitoring** - Track brand mentions across Google, Yelp, Trustpilot ($19-49/month)

**Scoring:**
| Dimension | Score | Notes |
|-----------|-------|-------|
| **Automation Level** | 5/5 (90%) | Perfect 24/7 use case |
| Problem Severity | 4/5 | Real pain for merchants/SaaS users |
| Market Size | 4/5 | Large monitoring market, fragmented verticals |
| Competition | 4/5 | No dominant player in SMB verticals |
| **Total** | **4.3/5** | **STRONG PURSUE** |

**Path to $1K MRR:**
- At $29/month, need **35 customers**
- At $49/month, need **21 customers**
- E-commerce price monitoring has fastest path via **Shopify App Store** (built-in distribution)

**Implementation:**
- Browser automation crawls target sites on schedule
- Store data in PostgreSQL, send alerts via email/Slack webhooks
- Stripe handles billing
- Total infrastructure cost: $50-100/month on Digital Ocean
- **Human oversight (Steve):** Initial setup of monitoring rules, respond to feature requests

---

### OPP-003: B2B Lead List Building Service
**Discovered:** 2026-01-14 (Deep Research)
**Status:** :mag: Consider

**The Opportunity:**
Companies pay $35-761 per qualified lead, or $2,000-10,000/month for ongoing retainers. Cleverly charges $397/month for basic LinkedIn outreach; enterprise services charge $15,000-30,000/month.

**Automation Assessment:**
- **85% automatable:** List building from public sources, initial data enrichment, qualification scoring, CRM formatting, first-touch email sequences
- **15% requires human:** Strategic campaign planning, complex qualification calls, handling edge cases, client relationship management

**Scoring:**
| Dimension | Score | Notes |
|-----------|-------|-------|
| **Automation Level** | 4/5 (85%) | Some human touch needed |
| Problem Severity | 4.5/5 | High pain point |
| Market Size | 4.5/5 | Massive lead gen market |
| Competition | 3.5/5 | Crowded but fragmented |
| **Total** | **4.1/5** | **CONSIDER** |

**Path to $1K MRR:**
- 5 clients at $200/month for monthly prospect lists (50-100 leads each)
- OR 3 clients at $350/month for lists + initial outreach setup

**Concern:** 85% automation is at the lower threshold. May need more Steve involvement than ideal.

---

### OPP-004: AI Content Production
**Discovered:** 2026-01-14 (Deep Research)
**Status:** :mag: Consider

**The Opportunity:**
AI content creation market: $2.15B in 2024, growing 19.4% annually. Traditional agencies charge $2,000-20,000/month for retainers. AI-powered production enables 70-90% gross margins.

**Scoring:**
| Dimension | Score | Notes |
|-----------|-------|-------|
| **Automation Level** | 4/5 (80%) | Needs quality review for brand voice |
| Problem Severity | 4/5 | Burnout is real, consistency is hard |
| Market Size | 4.5/5 | $2.15B → $10.59B by 2033 |
| Competition | 3/5 | Crowded (Jasper, Copy.ai, etc.) |
| **Total** | **3.9/5** | **CONSIDER - Lower priority** |

**Risk:** Focus on B2B content where tone is professional/factual. Avoid creative niches requiring deep human review.

---

### OPP-005: Programmatic SEO Directory
**Discovered:** 2026-01-14 (Deep Research)
**Status:** :clock: Longer-term

**The Opportunity:**
Generate pages at scale from structured data, capture long-tail search traffic. Monetize through ads ($15-30 RPM) and affiliate commissions (20-40% recurring for SaaS). BuiltWith runs this model to **$14M ARR with one employee**.

**Scoring:**
| Dimension | Score | Notes |
|-----------|-------|-------|
| **Automation Level** | 5/5 (95%) | Fully automated page generation |
| Problem Severity | 3/5 | Information need, not urgent pain |
| Market Size | 4/5 | Many niches available |
| Competition | 3/5 | Varies by niche |
| **Total** | **3.75/5** | **LONGER-TERM OPTION** |

**Timeline:** 6-10 months to $1K MRR (slower than #1 and #2)

**Path to $1K MRR:**
- 200-500 pages targeting long-tail keywords
- 10,000-30,000 monthly visitors (6-12 months to achieve)
- $30 RPM × 35,000 pageviews = $1,050/month from display ads alone

---

## Comparison Matrix (Updated)

| Opportunity | Score | Automation | Time to $1K MRR | Steve's Role |
|-------------|-------|------------|-----------------|--------------|
| B2B Data Enrichment | 4.55/5 | 95% | 2-4 months | Quality review weekly |
| Niche Monitoring SaaS | 4.3/5 | 90% | 3-5 months | Initial setup, features |
| Lead List Building | 4.1/5 | 85% | 3-5 months | Campaign strategy |
| AI Content Production | 3.9/5 | 80% | 2-4 months | Brand voice calibration |
| Programmatic SEO | 3.75/5 | 95% | 6-10 months | Template design, SEO |

---

## Final Recommendation

**Primary:** OPP-001 (B2B Data Enrichment API) OR OPP-002 (Niche Monitoring SaaS)

Both offer:
- **Highest automation (90-95%)** - Claude does nearly everything
- **Fastest path to $1K MRR** - 2-5 months
- **Recurring revenue** - Subscription model
- **Minimal support burden** - Self-serve, async communication
- **Proven demand** - Existing competitors validate market

**Implementation Timeline:**
- **Week 1-2:** Build MVP with existing APIs/infrastructure
- **Week 3-4:** Launch to 10 beta users from targeted outreach
- **Month 2-3:** Iterate based on feedback, optimize automation
- **Month 3-4:** Scale to 15-25 paying customers at $50-100/month

**Steve's Weekly Commitment (~2-3 hours):**
- Review new customers (approve/flag)
- Check quality metrics dashboard
- Handle any escalated edge cases
- Strategic decisions as needed

---

## Notes

**2026-01-14:** Deep research completed with 420 sources. Key changes from earlier analysis:
- Added "Automation Level" as primary scoring dimension (35% weight)
- Shifted recommendation from "AI Automation Agency" to "B2B Data Enrichment" or "Niche Monitoring"
- Reason: Data enrichment and monitoring are **more automatable** (95% vs 85%) and require less client interaction
- Both can run almost entirely autonomously, matching Steve's 5% time constraint
