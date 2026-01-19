# Current Focus

**Last Updated:** 2026-01-19
**Status:** EXECUTING - EnrichAPI Validation Sprint (Day 5 of 14)

---

## ACTIVE PROJECT: EnrichAPI (Data Enrichment)

**Decision Made:** Option A selected autonomously based on market research

**Product:** B2B Data Enrichment API
- Enriches CRM data with verified emails, phone numbers, company info
- Priced 80% below ZoomInfo/Clearbit
- Target: SMBs, agencies, recruiters

**Domain:** `enrich.careerengine.us`

---

## Strategy Pivot (2026-01-19)

**Previous Approach:** Cold outreach from Steve's personal profile
**Issue:** Profile doesn't align with EnrichAPI positioning
**New Approach:** Inbound marketing (content, SEO, community)

---

## Current Phase Status

```
Phase 1: Validation ⬅️ DAY 5 OF 14
├── [x] Landing page built
├── [x] Email capture integrated (Formspree)
├── [x] Nginx config created
├── [x] Landing page deployed ✅ LIVE at https://enrich.careerengine.us
├── [x] Strategy pivot to inbound
├── [x] Content drafts created (Reddit + Blog)
├── [ ] Reddit engagement started
├── [ ] 20+ email signups
├── [ ] 5+ inbound conversations
└── [ ] 3+ "would pay" signals

Phase 2: MVP Build (Days 31-60)
├── [ ] Core API working
├── [ ] Stripe integration
├── [ ] Beta users onboarded
└── [ ] First revenue

Phase 3: Growth (Days 61-90)
├── [ ] 15+ paying customers
├── [ ] $500+ MRR
└── [ ] $1,000 MRR
```

---

## Validation Experiment (EXP-001) - UPDATED

**Hypothesis:** SMB companies will pay $49-199/month for reliable, affordable data enrichment.

**Test Method (Revised):**
1. Landing page with clear pricing
2. Inbound traffic via Reddit + SEO content
3. Track signups and engagement

**Success Criteria (14 days):**
- 20+ email signups
- 50+ upvotes on Reddit content
- 3+ inbound inquiries

**Pivot Trigger:** <10 signups after 14 days → Switch to Option B (Price Monitoring)

---

## Week 1 Tasks (Updated)

| Task | Status | Notes |
|------|--------|-------|
| Build landing page | ✅ Complete | `/landing-page/index.html` |
| Set up email capture | ✅ Complete | Formspree integration |
| Deploy to server | ✅ Complete | LIVE at https://enrich.careerengine.us |
| Strategy pivot | ✅ Complete | Inbound-first approach |
| Create Reddit content | ✅ Complete | 5 post templates ready |
| Create SEO blog post | ✅ Complete | ZoomInfo alternative article |
| Start Reddit engagement | 🔄 Next | Begin with comments |
| Publish blog post | ⏳ Pending | Medium or LinkedIn |

---

## Content Ready for Deployment

| Content | Location | Status |
|---------|----------|--------|
| Reddit posts (5) | `content/reddit-posts.md` | Ready |
| SEO blog post | `content/blog-zoominfo-alternative.md` | Ready |

---

## Deployment Status

**LIVE:** https://enrich.careerengine.us

| Component | Location | Status |
|-----------|----------|--------|
| Landing page | CEAppNode1 & CEAppNode2 (port 10009) | ✅ Running |
| Docker image | `dr.careerengine.dev/enrichapi-web:1.0.0` | ✅ Pushed |
| Email capture | Formspree endpoint | ✅ Working |
| DNS record | Cloudflare (careerengine.us) | ✅ Configured |

---

## Target Customer Profiles

**Primary:** SMB Sales Teams
- Pain: ZoomInfo costs $15K+/year
- Need: Reliable contact data
- Budget: $50-200/month

**Secondary:** Marketing Agencies
- Pain: Client data quality issues
- Need: Bulk enrichment
- Budget: $100-300/month

**Tertiary:** Recruiters
- Pain: Outdated candidate data
- Need: Email/phone verification
- Budget: $50-150/month

---

## What I'm Doing Now

1. **Reddit engagement** - Building karma through valuable comments
2. **Content publishing** - Preparing to post blog on Medium
3. **Monitoring signups** - Checking Formspree for new leads

---

## Resources Available

| Resource | Status | Usage |
|----------|--------|-------|
| DigitalOcean servers | Ready | Hosting |
| enrich.careerengine.us | ✅ Live | Landing page |
| Formspree | Integrated | Email capture |
| Stripe | Ready | When needed |
| Gemini API | Configured | Content generation |
| GitHub repo | ✅ Created | https://github.com/stevehuang0115/startup-os.git |

---

## What I Need from Steve

**Optional actions if Steve wants to help:**
1. Post Reddit content (using anonymous or new account)
2. Publish blog on Medium/LinkedIn
3. Respond to any inbound inquiries

**Next decision point:** Day 14 (2026-01-28) - Assess validation results

---

## Change Log

| Date | Change | Reason |
|------|--------|--------|
| 2026-01-14 | Initial setup | Starting business_os |
| 2026-01-14 | Deep research complete | 420 sources via Claude.ai |
| 2026-01-14 | Project selected | Option A (Data Enrichment) - autonomous decision |
| 2026-01-14 | Landing page built | index.html with Tailwind, Formspree |
| 2026-01-14 | **DEPLOYED** | Docker build, pushed to registry, deployed |
| 2026-01-19 | **STRATEGY PIVOT** | Cold outreach → Inbound marketing |
| 2026-01-19 | Content created | Reddit posts + SEO blog draft |
| 2026-01-19 | GitHub repo created | Code pushed to stevehuang0115/startup-os |
