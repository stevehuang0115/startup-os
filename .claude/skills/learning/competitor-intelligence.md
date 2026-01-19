# Competitor Intelligence Skill

When the user invokes `/competitive` or `/intel` or asks about competitor monitoring, feature comparison, or market tracking, follow this framework.

---

## Research Method Selection

**PREFER Claude.ai Deep Research for:**
- Comprehensive competitive landscape analysis
- New market entry analysis
- Multi-competitor feature comparison
- Industry trend analysis
- Strategic positioning research
- When you need synthesis from many sources

**Use WebSearch for:**
- Quick competitor pricing checks
- Recent news or announcements
- Specific data point verification
- Real-time social media sentiment

**Use Browser Automation for:**
- Monitoring specific competitor pages
- Scraping pricing tables
- Tracking changelog updates
- Screenshot comparisons

**How to use Claude.ai Research:**
1. Navigate to https://claude.ai/new
2. Click "+" button → Select "Research"
3. Submit comprehensive query about competitors
4. Wait ~5-15 minutes for thorough analysis
5. Extract findings into competitor_intel.md

---

## Required Context Files

**Must read before analysis:**
- `/business_os/execution/current_project/project_brief.md` - Our positioning
- `/business_os/learning/competitor_intel.md` - Previous competitive data
- `/business_os/strategy/current_focus.md` - What we're building

**Should read:**
- `/business_os/learning/market_insights.md` - Market context
- `/business_os/strategy/hypotheses_tracker.md` - What to validate
- `/business_os/config/context.md` - Our unique advantages

**Should write to:**
- `/business_os/learning/competitor_intel.md` - New competitive findings
- `/business_os/learning/market_insights.md` - Market trends observed
- `/business_os/strategy/opportunities_backlog.md` - Gaps to exploit
- `/business_os/strategy/decisions_log.md` - Positioning decisions

**Example:**
When `competitor-intelligence.md` skill runs, it should:
1. Read project_brief.md to understand our positioning
2. Read previous competitor_intel.md to see what changed
3. Scrape competitor websites for pricing/feature changes
4. Update competitor_intel.md with findings
5. Identify opportunities from competitor weaknesses
6. Add actionable opportunities to opportunities_backlog.md

---

## 1. Automated Competitor Monitoring

### Weekly Scraping Workflow

**Using Browser Automation:**

```
Step 1: Initialize browser session
→ mcp__claude-in-chrome__tabs_context_mcp
→ mcp__claude-in-chrome__tabs_create_mcp

Step 2: For each competitor, scrape:
→ Homepage (headline, positioning changes)
→ Pricing page (pricing changes)
→ Changelog/Blog (new features)
→ Twitter/social (announcements)

Step 3: Compare to last week's data
→ Identify changes

Step 4: Generate report
```

### Competitor List Template

```markdown
## Competitor Watchlist

### Direct Competitors
| Name | URL | Priority | Monitor |
|------|-----|----------|---------|
| [Competitor A] | [url] | High | Weekly |
| [Competitor B] | [url] | High | Weekly |
| [Competitor C] | [url] | Medium | Bi-weekly |

### Indirect Competitors
| Name | URL | Why Watch |
|------|-----|-----------|
| [Adjacent A] | [url] | [Could expand into our space] |
| [Adjacent B] | [url] | [Solving same problem differently] |

### New Entrants to Watch
| Name | URL | Threat Level | First Seen |
|------|-----|--------------|------------|
| [Startup X] | [url] | [H/M/L] | [Date] |
```

### Pages to Monitor

For each competitor:

```
1. Homepage
   - URL: [homepage]
   - Watch for: Headline changes, positioning shifts

2. Pricing Page
   - URL: [pricing]
   - Watch for: Price changes, tier changes, feature changes

3. Features Page
   - URL: [features]
   - Watch for: New features, removed features

4. Blog/Changelog
   - URL: [blog]
   - Watch for: Product updates, strategy hints

5. Careers Page
   - URL: [careers]
   - Watch for: Hiring = investment areas, layoffs = struggles

6. Twitter/Social
   - URL: [twitter]
   - Watch for: Announcements, customer complaints
```

### Scraping Script Workflow

```
For each competitor:

1. Navigate to pricing page
   → Extract: Price points, tier names, features per tier
   → Compare to last scrape
   → Flag changes

2. Navigate to homepage
   → Extract: Headline, subheadline, CTA text
   → Compare to last scrape
   → Flag changes

3. Navigate to changelog/blog
   → Extract: Recent posts (last 7 days)
   → Summarize new features
   → Flag significant updates

4. Check Twitter (if applicable)
   → Search: "[competitor name]" recent tweets
   → Extract: Announcements, product tweets
```

---

## 2. Feature Diff Analysis

### Feature Comparison Matrix

```markdown
## Feature Comparison: [Date]

### Core Features
| Feature | Us | Comp A | Comp B | Comp C |
|---------|-----|--------|--------|--------|
| [Feature 1] | ✓ | ✓ | ✓ | ✗ |
| [Feature 2] | ✓ | ✗ | ✓ | ✓ |
| [Feature 3] | ✗ | ✓ | ✓ | ✗ |
| [Feature 4] | ✓ | ✓ | ✗ | ✗ |

### Legend
✓ = Has feature
✗ = Missing
⚡ = Better than us
🆕 = Newly added
⚠️ = Announced/Coming soon
```

### Feature Gap Analysis

```markdown
## Feature Gap Analysis

### Features Only We Have (Competitive Advantage)
| Feature | Description | How to Leverage |
|---------|-------------|-----------------|
| [Feature] | [What it does] | [Marketing angle] |

### Features Only Competitors Have (Gaps)
| Feature | Who Has It | Priority | Build/Skip? |
|---------|------------|----------|-------------|
| [Feature] | [Comp A, B] | [H/M/L] | [Decision] |

### Parity Features (Table stakes)
| Feature | Everyone Has | Our Status |
|---------|--------------|------------|
| [Feature] | ✓ | ✓ |

### Differentiation Opportunities
Based on gaps and our strengths:
1. [Opportunity 1] - [Why we can win here]
2. [Opportunity 2] - [Why we can win here]
```

### New Feature Alert Template

```markdown
## New Feature Alert: [Date]

### [Competitor Name] launched [Feature Name]

**What it does:**
[Description of the feature]

**How they positioned it:**
"[Quote from their announcement]"

**Threat assessment:**
- Does this compete with us? [Y/N]
- Do our users want this? [Y/N]
- Can we build something better? [Y/N]
- Timeline to respond: [Immediate / Can wait / Ignore]

**Recommended response:**
- [ ] Build competing feature
- [ ] Differentiate (explain why our approach is better)
- [ ] Ignore (not core to our value prop)
- [ ] Monitor (see if users adopt it)

**If building, rough scope:**
[Estimate of what it would take]
```

---

## 3. Pricing & Positioning Change Tracking

### Pricing Monitor Template

```markdown
## Pricing Comparison: [Date]

### [Competitor A]
| Tier | Previous | Current | Change |
|------|----------|---------|--------|
| Free | [Features] | [Features] | [What changed] |
| Pro | $X/mo | $X/mo | [+/-$X] |
| Enterprise | Custom | Custom | — |

Last checked: [Date]
Change detected: [Y/N]

### [Competitor B]
[Same format]

### Pricing Trends
- Market moving toward: [Higher/Lower/Usage-based/etc.]
- Our position: [Premium/Mid-market/Budget]
- Adjustment needed: [Y/N]
```

### Positioning Shift Tracker

```markdown
## Positioning Tracker: [Date]

### [Competitor A]
**Previous positioning:**
Headline: "[Old headline]"
Tagline: "[Old tagline]"
Primary audience: [Who]

**Current positioning:**
Headline: "[New headline]"
Tagline: "[New tagline]"
Primary audience: [Who]

**Analysis:**
- Shift type: [Upmarket / Downmarket / New segment / New category]
- Implication for us: [What this means]
- Response: [Adjust our positioning? / Stay course?]

### [Competitor B]
[Same format]

### Market Positioning Map

            Premium
               ↑
   [Comp C]    |    [Comp A]
               |
    ←──────────┼──────────→
   Simple      |      Complex
               |
   [Us]        |    [Comp B]
               ↓
            Budget
```

### Positioning Change Alert

```markdown
## Positioning Alert: [Competitor] made significant change

**Previous:**
"[Old headline/positioning]"

**New:**
"[New headline/positioning]"

**What this signals:**
[Interpretation - what are they trying to do?]

**Impact on us:**
- Overlap with our positioning: [More / Less / Same]
- Competitive threat: [Higher / Lower / Same]
- Opportunity created: [Any white space opened?]

**Recommended response:**
[What to do about it]
```

---

## 4. Competitor Intelligence Report

### Weekly Intelligence Brief

```markdown
## Weekly Competitive Intelligence - Week of [Date]

### TL;DR
[One paragraph summary of most important competitive developments]

### Product Updates
| Competitor | Update | Threat Level | Our Response |
|------------|--------|--------------|--------------|
| [Comp A] | [What they did] | [H/M/L] | [Action] |
| [Comp B] | [What they did] | [H/M/L] | [Action] |

### Pricing Changes
| Competitor | Change | Impact on Us |
|------------|--------|--------------|
| [None this week / Details] |

### Positioning Changes
| Competitor | Change | Analysis |
|------------|--------|----------|
| [None this week / Details] |

### Social Signals
| Competitor | Notable Activity | Interpretation |
|------------|------------------|----------------|
| [Comp A] | [Tweet/Post] | [What it means] |

### New Entrants
| Company | What They Do | Threat Level |
|---------|--------------|--------------|
| [None this week / Details] |

### Funding/News
| Company | News | Implication |
|---------|------|-------------|
| [Comp A] | [Raised $Xm] | [What it means for us] |

### Key Insight This Week
[The one most important thing we learned about the competitive landscape]

### Action Items
- [ ] [Specific action based on intel]
- [ ] [Specific action based on intel]
```

### Monthly Competitive Deep Dive

```markdown
## Monthly Competitive Analysis - [Month]

### Market Overview
- Total competitors tracked: [X]
- New entrants this month: [X]
- Exits/pivots this month: [X]
- Market trend: [Growing/Stable/Consolidating]

### Feature Velocity Comparison
| Competitor | Features Shipped | Notable Releases |
|------------|------------------|------------------|
| Us | [X] | [List] |
| [Comp A] | [X] | [List] |
| [Comp B] | [X] | [List] |

### Positioning Evolution
[How has the competitive positioning landscape shifted?]

### Pricing Evolution
[Any pricing trends in the market?]

### Threat Assessment
| Competitor | Threat Level | Trend | Why |
|------------|--------------|-------|-----|
| [Comp A] | [1-5] | ↑/↓/→ | [Reason] |
| [Comp B] | [1-5] | ↑/↓/→ | [Reason] |

### Opportunities Identified
Based on competitive gaps:
1. [Opportunity 1]
2. [Opportunity 2]

### Strategic Recommendations
1. [Recommendation based on competitive intel]
2. [Recommendation based on competitive intel]
```

---

## 5. Competitive Response Framework

### When to Respond to Competitor Moves

```
RESPOND IMMEDIATELY:
- They copied our core differentiator
- They're directly attacking our positioning
- Customers are asking about their feature

RESPOND EVENTUALLY:
- They launched a feature we planned anyway
- They made a pricing move affecting our segment
- They're gaining traction in our market

DON'T RESPOND:
- They launched something outside our core
- It's a distraction from our roadmap
- Our differentiation remains strong
```

### Response Decision Matrix

| Their Move | Our Position | Response |
|------------|--------------|----------|
| New feature we don't have | Core to our value | Build better version |
| New feature we don't have | Not core to us | Ignore, focus on differentiation |
| Price decrease | Higher value positioning | Emphasize quality/features |
| Price decrease | Similar positioning | Match or differentiate |
| Marketing campaign | Strong brand | Counter-message |
| Marketing campaign | Weak brand | Improve own marketing |

---

## 6. Automated Monitoring Setup

### Browser Automation Checklist

```markdown
## Weekly Competitor Check

### Competitor: [Name]

Homepage Check:
- [ ] Navigate to [URL]
- [ ] Screenshot current state
- [ ] Extract headline, subheadline, CTA
- [ ] Compare to previous

Pricing Check:
- [ ] Navigate to [pricing URL]
- [ ] Extract all tier names, prices, features
- [ ] Compare to previous
- [ ] Flag any changes

Blog/Changelog Check:
- [ ] Navigate to [blog URL]
- [ ] Extract posts from last 7 days
- [ ] Summarize any product updates

Social Check:
- [ ] Search Twitter for "[competitor name]"
- [ ] Extract recent announcements
- [ ] Note customer sentiment

### Repeat for each competitor
```

### Change Detection Alert

```markdown
## Change Detected: [Competitor] - [Date]

**Page:** [Which page changed]
**Type:** [Pricing / Feature / Positioning / Other]

**Previous:**
[What it said before]

**Current:**
[What it says now]

**Significance:** [High / Medium / Low]

**Analysis:**
[What this change might mean]

**Action required:** [Y/N]
**Recommended action:** [What to do]
```

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/intel [competitor]` | Full competitor analysis |
| `/intel scrape` | Run weekly competitor scrape |
| `/intel features` | Feature comparison matrix |
| `/intel pricing` | Pricing comparison |
| `/intel weekly` | Weekly intelligence brief |
| `/intel alert [competitor] [change]` | Log competitor change |
