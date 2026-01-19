# Landing Page Optimization Skill

When the user invokes `/landing` or `/lp` or asks about landing page optimization, headline testing, or conversion optimization, follow this framework.

---

## Required Context Files

**Must read before execution:**
- `/business_os/config/context.md` - Steve's domains, tech preferences
- `/business_os/execution/current_project/project_brief.md` - Product positioning, target user
- `/business_os/execution/current_project/deployment_info.md` - Where LP is deployed
- `/business_os/metrics/daily/[latest].md` - Current conversion metrics

**Should read if relevant:**
- `/business_os/learning/user_feedback.md` - User language, pain points
- `/business_os/learning/competitor_intel.md` - Competitor positioning
- `/business_os/strategy/hypotheses_tracker.md` - What messaging to test
- `/business_os/execution/experiments/[current].md` - Active A/B tests

**Should write to:**
- `/business_os/execution/experiments/[new].md` - Document LP tests
- `/business_os/learning/what_worked.md` - Winning headlines/CTAs
- `/business_os/learning/what_failed.md` - Failed messaging approaches
- `/business_os/metrics/daily/[today].md` - Record LP metrics

**Example:**
When `landing-page-optimization.md` skill runs, it should:
1. Read project_brief.md to understand positioning and target user
2. Read deployment_info.md to know where LP is hosted
3. Read latest metrics to identify conversion bottlenecks
4. Use user_feedback.md for copy inspiration
5. Document test in experiments folder
6. Update what_worked.md or what_failed.md with results

---

## 1. Landing Page Anatomy

### The Perfect Structure

```
┌─────────────────────────────────────────┐
│              HERO SECTION               │
│  • Headline (What you do)               │
│  • Subheadline (For whom, benefit)      │
│  • CTA Button                           │
│  • Hero Image/Video                     │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│           SOCIAL PROOF BAR              │
│  • Logos / "Used by X companies"        │
│  • User count / Testimonial snippet     │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│          PROBLEM/SOLUTION               │
│  • Pain point acknowledgment            │
│  • How you solve it differently         │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│         FEATURES/BENEFITS               │
│  • 3-4 key benefits (not features)      │
│  • Each with icon + short description   │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│            HOW IT WORKS                 │
│  • 3 simple steps                       │
│  • Makes it feel easy                   │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│           TESTIMONIALS                  │
│  • 2-3 customer quotes                  │
│  • With names, photos, titles           │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│             PRICING                     │
│  • Clear tiers                          │
│  • Highlight recommended                │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│              FAQ                        │
│  • Address objections                   │
│  • Reduce friction                      │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│            FINAL CTA                    │
│  • Repeat the main CTA                  │
│  • Urgency/scarcity if applicable       │
└─────────────────────────────────────────┘
```

---

## 2. Headline Testing Framework

### Headline Formulas

| Formula | Example | Best For |
|---------|---------|----------|
| **[Do X] without [pain]** | "Create content without writer's block" | Pain-focused |
| **[Result] in [time]** | "Launch your store in 10 minutes" | Speed/ease |
| **The [category] for [audience]** | "The CRM for freelancers" | Positioning |
| **[Number] [outcome]** | "10x your content output" | Results |
| **[Question]?** | "Tired of [problem]?" | Problem-aware |
| **[Verb] your [noun]** | "Supercharge your workflow" | Action-oriented |

### Headline Testing Process

**Step 1: Generate 5-10 Variations**
```
For [Product], write headlines using different angles:

Pain angle: "Stop wasting hours on [problem]"
Benefit angle: "[Outcome] made simple"
Curiosity angle: "The secret to [outcome]"
Social proof: "Join [X] [audience] who [benefit]"
Urgency angle: "Don't let [problem] cost you another [day/dollar]"
```

**Step 2: Test with Real Traffic**

Option A: A/B Test (if you have traffic)
```
- Split traffic 50/50
- Run for 1-2 weeks minimum
- Need 100+ conversions per variant
- Use GA4 or dedicated tool
```

Option B: Sequential Testing (low traffic)
```
- Run headline A for 1 week
- Run headline B for 1 week
- Compare conversion rates
- Account for external factors
```

Option C: User Testing (no traffic)
```
- Show 5-10 people both headlines
- Ask: "Which makes you want to learn more?"
- Ask: "What do you think this product does?"
- Use UsabilityHub or similar
```

**Step 3: Measure and Decide**

| Metric | What It Tells You |
|--------|-------------------|
| Bounce rate | Is headline relevant to traffic? |
| Time on page | Does headline set right expectations? |
| CTA click rate | Is headline compelling enough? |
| Signup conversion | Does headline attract right users? |

### Headline Testing Tracker

```markdown
## Headline Test: [Test Name]

### Variants
| Variant | Headline | Hypothesis |
|---------|----------|------------|
| A (Control) | "[Current headline]" | Baseline |
| B | "[New headline]" | [Why it might work better] |

### Results
| Metric | Variant A | Variant B | Lift | Significant? |
|--------|-----------|-----------|------|--------------|
| Visitors | | | | |
| Bounces | | | | |
| CTA Clicks | | | | |
| Signups | | | | |

### Winner: [A/B]
### Learning: [What we learned]
### Next Test: [What to test next]
```

---

## 3. CTA Optimization (CTA 优化)

### CTA Button Best Practices

**Text:**
```
❌ Weak: "Submit", "Click here", "Learn more"
✅ Strong: "Start free trial", "Get started free", "Create my first [X]"

Formula: [Action verb] + [Value] + [Qualifier]
Example: "Start" + "creating content" + "for free"
```

**Placement:**
```
Hero section: Above the fold (mandatory)
Sticky header: Visible on scroll
After each section: Capture intent at different stages
Footer: Final chance before leaving
```

**Design:**
```
Color: Contrasting with page background
Size: Large enough to stand out, not overwhelming
White space: Breathing room around button
Arrow/icon: Can increase clicks (test it)
```

### CTA Placement Heatmap Analysis

Use GA4 or Hotjar to see where users click:

```
High clicks but low conversions → CTA promise unclear
Low clicks in hero → CTA not compelling
Clicks only on bottom CTA → Hero section not working
No clicks anywhere → Major page issues
```

### CTA A/B Test Ideas

| Element | Variant A | Variant B |
|---------|-----------|-----------|
| Text | "Sign up" | "Start free trial" |
| Color | Blue | Orange |
| Size | Normal | 20% larger |
| Position | Right aligned | Centered |
| With icon | No arrow | With arrow → |
| Urgency | None | "Limited time" |

### Secondary CTAs

```
Primary CTA: Main action (e.g., "Start free trial")
Secondary CTA: Lower commitment (e.g., "Watch demo", "See pricing")

Placement:
- Primary: Prominent, high contrast
- Secondary: Near primary, lower visual weight
```

---

## 4. Using GA Data to Decide What to Change

### Key Metrics to Monitor

```
GA4 Path: Reports → Engagement → Pages and screens
Filter to landing page URL
```

| Metric | Good | Needs Work | Priority |
|--------|------|------------|----------|
| Bounce rate | < 40% | > 60% | High |
| Avg. engagement time | > 1 min | < 30 sec | High |
| Scroll depth (50%+) | > 60% | < 40% | Medium |
| CTA click rate | > 5% | < 2% | High |
| Conversion rate | > 3% | < 1% | Critical |

### Diagnostic Framework

**High bounce rate + Low time on page:**
```
Problem: Wrong traffic OR headline doesn't resonate
Fix:
- Check traffic source quality
- Test different headlines
- Improve above-the-fold content
```

**Low bounce + Low scroll depth:**
```
Problem: Users leave before seeing full page
Fix:
- Make sections more scannable
- Add visual interest
- Reduce content density
```

**High scroll + Low CTA clicks:**
```
Problem: Users engaged but not converting
Fix:
- Test CTA copy/design
- Add more CTAs throughout page
- Reduce friction (price, signup form)
```

**High CTA clicks + Low conversions:**
```
Problem: Signup flow has issues
Fix:
- Simplify signup form
- Test signup page
- Check for technical issues
```

### GA4 Events to Track

```javascript
// Track scroll depth
gtag('event', 'scroll_depth', {
  percent_scrolled: 25 // or 50, 75, 100
});

// Track CTA clicks
gtag('event', 'cta_click', {
  cta_location: 'hero', // or 'sticky', 'bottom'
  cta_text: 'Start free trial'
});

// Track video plays
gtag('event', 'video_play', {
  video_title: 'Product demo'
});

// Track pricing view
gtag('event', 'view_pricing');

// Track FAQ interactions
gtag('event', 'faq_expand', {
  question: 'What is your pricing?'
});
```

### Weekly LP Review Template

```markdown
## Landing Page Review - Week of [Date]

### Traffic Overview
| Source | Visitors | Bounce | Conv Rate |
|--------|----------|--------|-----------|
| Organic | | | |
| Direct | | | |
| Social | | | |
| Paid | | | |

### Key Metrics
| Metric | This Week | Last Week | Change |
|--------|-----------|-----------|--------|
| Total visitors | | | |
| Bounce rate | | | |
| Avg. time on page | | | |
| CTA clicks | | | |
| Conversions | | | |

### Funnel Analysis
Visitors → CTA Click → Signup Start → Signup Complete
[100%] → [X%] → [X%] → [X%]

### Drop-off Analysis
Biggest drop: [Stage]
Hypothesis: [Why]
Test idea: [What to try]

### Action Items
1. [Change to make]
2. [Test to run]
3. [Content to add]
```

---

## 5. Landing Page Audit Checklist

### Above the Fold

```markdown
## Hero Section Audit

### Headline
- [ ] Clearly states what product does
- [ ] Speaks to target audience
- [ ] Includes key benefit
- [ ] < 10 words

### Subheadline
- [ ] Expands on headline
- [ ] Addresses "for whom"
- [ ] States key differentiator
- [ ] < 20 words

### CTA
- [ ] Stands out visually
- [ ] Action-oriented text
- [ ] Clear next step
- [ ] Above the fold

### Visual
- [ ] Shows product in action
- [ ] Professional quality
- [ ] Loads quickly
- [ ] Mobile responsive
```

### Full Page

```markdown
## Full Page Audit

### Trust Elements
- [ ] Social proof present (logos, testimonials)
- [ ] Numbers/stats if available
- [ ] Security badges if applicable
- [ ] Press mentions if any

### Content
- [ ] Benefits over features
- [ ] Scannable (headers, bullets)
- [ ] Addresses objections
- [ ] Clear pricing info

### Technical
- [ ] Loads in < 3 seconds
- [ ] Mobile responsive
- [ ] No broken images
- [ ] All links work
- [ ] Analytics tracking

### UX
- [ ] Clear visual hierarchy
- [ ] Easy to navigate
- [ ] Not too long/short
- [ ] White space appropriate
```

---

## 6. Quick Wins Checklist

Improvements that typically boost conversion:

```markdown
## Quick Win Checklist

### Immediate (< 1 hour)
- [ ] Add social proof to hero section
- [ ] Make CTA button more prominent
- [ ] Add trust badges near CTA
- [ ] Simplify headline

### This Week
- [ ] Add testimonials with photos/names
- [ ] Create "How it works" section (3 steps)
- [ ] Add FAQ addressing top objections
- [ ] Test new headline variant

### This Month
- [ ] Add video demo
- [ ] Implement exit intent popup
- [ ] Add live chat
- [ ] Full A/B test on hero section
```

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/landing [url]` | Full landing page audit |
| `/lp headline` | Headline generation and testing |
| `/lp cta` | CTA optimization suggestions |
| `/lp analyze` | GA data analysis for LP |
| `/lp audit` | Full audit checklist |
| `/lp quickwins` | Quick improvements list |
