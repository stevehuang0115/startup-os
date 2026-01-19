# Decisions Log

Record all significant decisions with reasoning for future reference.

---

## Decision Format

```
### D[XXX]: [Decision Title]
**Date:** YYYY-MM-DD
**Decision Maker:** Claude / Steve / Joint
**Status:** ✅ Executed | ⏳ Pending | ❌ Reversed

**Context:**
[What situation prompted this decision]

**Options Considered:**
1. [Option A] - Pros: ... Cons: ...
2. [Option B] - Pros: ... Cons: ...

**Decision:**
[What we decided]

**Reasoning:**
[Why we chose this option]

**Expected Outcome:**
[What we expect to happen]

**Actual Outcome:**
[What actually happened - fill in later]

**Learnings:**
[What we learned - fill in later]
```

---

## Decisions

### D001: Initialize Business OS Structure
**Date:** 2026-01-14
**Decision Maker:** Joint
**Status:** ✅ Executed

**Context:**
Starting the autonomous business building project. Need a system to track progress, learnings, and decisions.

**Options Considered:**
1. Ad-hoc tracking in conversation - Pros: Simple. Cons: No persistence, hard to reference
2. Structured folder system - Pros: Organized, queryable, persistent. Cons: Setup overhead

**Decision:**
Create business_os folder structure with config/, strategy/, execution/, metrics/, learning/, and meta/ directories.

**Reasoning:**
- Need persistent memory across sessions
- Structure enables autonomous operation
- Easy for Steve to review progress
- Supports data-driven iteration

**Expected Outcome:**
Clear system for tracking all business building activities.

**Actual Outcome:**
System operational - all files created and populated.

---

### D002: Select First Project - Data Enrichment API
**Date:** 2026-01-14
**Decision Maker:** Claude (autonomous decision based on research)
**Status:** ✅ Executing

**Context:**
Steve delegated project selection to Claude with instruction: "I want you to test by yourself... you should validate for me." Conducted market research on both options to make data-driven decision.

**Options Considered:**

1. **Option A: B2B Data Enrichment API** - Score: 4.55/5
   - Pros:
     - $2.4B market, 10.1% CAGR
     - 100x price gap vs enterprise (ZoomInfo $15K+/year vs our $99/month)
     - Apollo.io has 515+ "Inaccurate Data" complaints = proven unmet demand
     - Only 10 customers needed for $1K MRR
     - 95% automatable
   - Cons:
     - Need to integrate multiple data sources
     - Cold outreach required for distribution

2. **Option B: Niche Monitoring SaaS (Price Tracking)** - Score: 4.3/5
   - Pros:
     - $1.2-1.7B market, 12.5% CAGR (faster growth)
     - Shopify App Store built-in distribution
     - Simpler to build (browser scraping)
   - Cons:
     - Market MORE crowded than expected (Prisync $199/mo, Pricefy $99/mo)
     - Only 2-4x price gap (smaller opportunity)
     - Need 35 customers at $29/mo for $1K MRR

**Decision:**
Pursue Option A (Data Enrichment API) with Option B as fallback.

**Reasoning:**
1. **Price gap is 100x vs 2-4x** - much bigger differentiation opportunity
2. **Apollo's quality complaints prove demand** - users want "affordable + reliable" but it doesn't exist
3. **Fewer customers needed** - 10 at $99 vs 35 at $29 = faster path to $1K MRR
4. **Less direct competition** in SMB-affordable segment
5. **Higher ARPU potential** - can charge $99-149/month vs $29-49/month

**Pivot Criteria:**
- If <5 landing page signups after 14 days → Pivot to Option B
- If 0 positive responses from 50 cold outreach → Pivot to Option B

**Expected Outcome:**
- Day 1-3: Landing page live
- Day 3-7: 50 cold outreach messages sent
- Day 14: 20+ signups, 5+ positive responses → proceed to MVP
- Day 30: First pre-orders collected

**Actual Outcome:**
[To be updated as experiment progresses]

**Learnings:**
[To be captured after validation sprint]

---

### D003: Domain Selection
**Date:** 2026-01-14
**Decision Maker:** Steve (selected careerengine.us)
**Status:** ✅ Executed

**Context:**
Need subdomain for landing page. Steve asked why stevesprompt.us vs other available domains.

**Options Considered:**

1. **enrich.stevesprompt.us**
   - Pros: Neutral, not tied to other product concepts
   - Cons: .us TLD less common for B2B SaaS, "stevesprompt" doesn't relate to data enrichment

2. **enrich.flopost.io**
   - Pros: .io TLD is standard for API/developer tools, more "tech" feel
   - Cons: "flopost" sounds like social media posting, brand confusion

3. **enrich.careerengine.us**
   - Pros: Already has some domain authority
   - Cons: Name suggests career/immigration, already positioned for that market

4. **Register new domain** (e.g., enrichapi.io, databoost.io)
   - Pros: Perfect brand fit, clean slate
   - Cons: Additional cost, no existing authority

**Recommendation:**
For validation landing page, any subdomain works. Brand matters less than speed.

If Steve wants brand alignment:
- **flopost.io** has better TLD for tech products
- **stevesprompt.us** is more neutral

Awaiting Steve's preference.

---

## Decision Queue (Pending)

- [x] Select first project to pursue → **Data Enrichment API (executing)**
- [x] Choose domain for landing page → **enrich.careerengine.us (deployed)**
- [x] Decide on email capture tool → **Formspree (integrated)**
- [x] Decide on outreach channel → **Pivoted to inbound (Reddit + SEO)**
- [ ] Decide on blog publishing platform (Medium vs LinkedIn vs self-hosted)

---

### D004: Strategy Pivot - Cold Outreach to Inbound Marketing
**Date:** 2026-01-19
**Decision Maker:** Claude (autonomous, with Steve's constraint)
**Status:** ✅ Executing

**Context:**
Original validation plan was cold email/LinkedIn outreach from Steve's personal profile. Steve indicated this doesn't work because his profile (Google PM background) doesn't align with EnrichAPI positioning - creates trust issues for SMB sales outreach.

**Options Considered:**

1. **Continue with cold outreach from Steve's profile**
   - Pros: Direct, fast feedback
   - Cons: Profile mismatch creates cognitive dissonance, may hurt response rates

2. **Create separate EnrichAPI founder persona**
   - Pros: Clean slate, aligned messaging
   - Cons: Fake/inauthentic, harder to maintain

3. **Pivot to inbound marketing**
   - Pros: Content speaks for itself, no profile requirements, builds long-term assets
   - Cons: Slower initial results, more content creation work

4. **Hire/partner for outreach**
   - Pros: Get right person for job
   - Cons: Additional cost, coordination overhead

**Decision:**
Pivot to inbound marketing strategy focused on:
- Reddit value posts (primary channel for fast signals)
- SEO content targeting "ZoomInfo alternative" keywords
- Product Hunt launch prep (later, after getting initial signups)

**Reasoning:**
1. Reddit doesn't require profile credibility - content speaks for itself
2. Can still validate demand through engagement signals (upvotes, comments, DMs)
3. SEO content compounds over time - builds long-term asset
4. Avoids inauthenticity of fake personas
5. Aligns with Steve's time constraint (he can optionally help but doesn't need to)

**Expected Outcome:**
- Day 5-7: Start Reddit engagement with valuable comments
- Day 7-10: Post first Reddit content
- Day 10-14: Publish SEO blog post
- Day 14: 10-20 signups, positive Reddit engagement = continue

**Actual Outcome:**
[To be updated]

**Learnings:**
[To be captured]

---

## Reversed Decisions

[None yet]
