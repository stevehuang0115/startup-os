# User Interview & Feedback Skill

When the user invokes `/interview` or asks about user research, surveys, or collecting feedback, follow this framework.

**Key Principle:** Focus on methods that can be executed autonomously without requiring user to manually send surveys or schedule calls.

---

## Required Context Files

**Must read before analysis:**
- `/business_os/strategy/hypotheses_tracker.md` - What to validate
- `/business_os/execution/current_project/project_brief.md` - Target user, value prop
- `/business_os/execution/experiments/[current].md` - Active fake door tests

**Should read:**
- `/business_os/learning/user_feedback.md` - Previous feedback
- `/business_os/learning/market_insights.md` - Market context
- `/business_os/metrics/daily/[recent].md` - Behavior patterns

**Should write to:**
- `/business_os/learning/user_feedback.md` - New feedback collected
- `/business_os/learning/market_insights.md` - User behavior insights
- `/business_os/strategy/hypotheses_tracker.md` - Update validation status
- `/business_os/learning/what_worked.md` - If pattern found
- `/business_os/learning/what_failed.md` - If failure understood

**Example:**
When `user-interview.md` skill runs, it should:
1. Read hypotheses_tracker to know what needs validation
2. Read project_brief.md to target right users
3. Set up fake door test to validate demand autonomously
4. Mine comments from Reddit/Twitter for pain points
5. Write findings to user_feedback.md
6. Update hypotheses_tracker with validation status

---

## Feedback Collection Methods (By Autonomy Level)

### Fully Autonomous (No User Action Required)

| Method | How It Works | Best For |
|--------|--------------|----------|
| **Fake Door Test** | Add "Coming Soon" button, track clicks | Validating demand |
| **In-app Micro-surveys** | 1-question polls in product | Quick pulse checks |
| **Comment Mining** | Scrape Reddit/Twitter/reviews | Understanding pain points |
| **Behavior Analysis** | GA/analytics patterns | Implicit feedback |
| **Exit Intent Survey** | Auto-trigger on leave | Understanding churn |

### Semi-Autonomous (Minimal User Action)

| Method | How It Works | Best For |
|--------|--------------|----------|
| **Email Survey** | Embed in drip campaign | Structured feedback |
| **DM Outreach** | Auto-draft messages | Direct conversations |
| **Review Request** | Trigger after value delivery | Social proof + feedback |

### Manual (User Required)

| Method | How It Works | Best For |
|--------|--------------|----------|
| **User Interviews** | 1:1 video calls | Deep insights |
| **Focus Groups** | Group discussions | Concept testing |

---

## 1. Fake Door Testing (Clickbait Strategy)

### What Is It?

```
Add a button/feature that doesn't exist yet.
Track how many users click it.
Learn demand BEFORE building.
```

### Implementation Patterns

**Pattern 1: Coming Soon Feature**
```javascript
// In your UI
<button onClick={() => trackFakeDoorClick('advanced_analytics')}>
  Advanced Analytics ✨
  <span className="badge">Coming Soon</span>
</button>

// When clicked, show modal
function trackFakeDoorClick(feature) {
  gtag('event', 'fake_door_click', { feature });
  showModal({
    title: "Coming Soon!",
    body: "We're building Advanced Analytics. Want early access?",
    cta: "Notify Me",
    onSubmit: (email) => collectInterest(feature, email)
  });
}
```

**Pattern 2: Pricing Tier Test**
```javascript
// Add a "Pro" tier that doesn't exist
<PricingCard
  name="Pro"
  price="$49/mo"
  features={['Feature A', 'Feature B', 'Feature C']}
  ctaText="Upgrade to Pro"
  onClick={() => {
    gtag('event', 'fake_door_click', { feature: 'pro_tier' });
    showModal({
      title: "Pro is coming soon!",
      body: "Join the waitlist for early access + 20% discount.",
      cta: "Join Waitlist"
    });
  }}
/>
```

**Pattern 3: Buy Button Test**
```javascript
// Test if users would pay BEFORE building
<button onClick={() => {
  gtag('event', 'fake_door_click', {
    feature: 'premium_feature',
    price_shown: 29
  });
  // Option A: Show "coming soon" modal
  // Option B: Actually take them to payment, then refund
  // Option C: Collect email for "notify when ready"
}}>
  Unlock Premium - $29
</button>
```

### Fake Door Metrics

```markdown
## Fake Door Test: [Feature Name]

### Setup
- Feature: [Description]
- Placement: [Where in app]
- Traffic exposed: [X users/day]
- Test duration: [X days]

### Results
| Metric | Count | Rate |
|--------|-------|------|
| Users who saw button | X | 100% |
| Users who clicked | X | X% |
| Users who joined waitlist | X | X% |

### Interpretation
- Click rate > 5% = Strong signal, worth building
- Click rate 2-5% = Moderate interest, validate more
- Click rate < 2% = Weak signal, reconsider

### Decision
[Build / Validate More / Kill]
```

---

## 2. In-App Micro-Surveys

### Implementation

**Single Question Survey (After Key Action)**
```javascript
// Trigger after user completes core action
function showMicroSurvey() {
  gtag('event', 'survey_shown', { survey_id: 'post_creation' });

  showSurvey({
    question: "How easy was it to create your first content?",
    type: "scale", // 1-5 or emoji
    options: ["😫", "😕", "😐", "🙂", "😍"],
    onSubmit: (response) => {
      gtag('event', 'survey_response', {
        survey_id: 'post_creation',
        response
      });
      if (response <= 2) {
        showFollowUp("What made it difficult?");
      }
    }
  });
}
```

**Exit Intent Survey**
```javascript
// Trigger when user is about to leave
document.addEventListener('mouseleave', (e) => {
  if (e.clientY < 0 && !hasShownExitSurvey) {
    showSurvey({
      question: "Before you go - what's one thing we could improve?",
      type: "open",
      placeholder: "Your feedback helps us improve...",
      onSubmit: (response) => {
        gtag('event', 'exit_survey_response', { response });
      }
    });
    hasShownExitSurvey = true;
  }
});
```

### Micro-Survey Templates

**NPS (Net Promoter Score)**
```
Question: "How likely are you to recommend [Product] to a friend?"
Scale: 0-10
Follow-up for detractors (0-6): "What could we do better?"
Follow-up for promoters (9-10): "What do you love most?"
```

**Product-Market Fit (Sean Ellis Test)**
```
Question: "How would you feel if you could no longer use [Product]?"
Options:
- Very disappointed
- Somewhat disappointed
- Not disappointed

Target: > 40% "Very disappointed" = PMF achieved
```

**Feature Value**
```
Question: "How valuable is [Feature] to you?"
Options: Essential / Nice to have / Don't use / Didn't know about it
```

---

## 3. Comment & DM Mining (Autonomous)

### Reddit Comment Extraction

**Using Browser Automation:**
```
1. Navigate to relevant subreddit
2. Search for product/category mentions
3. Extract comments with complaints/requests
4. Analyze patterns
```

**Search Queries to Run:**
```
site:reddit.com "[product name]" OR "[competitor]"
site:reddit.com "[category] is frustrating"
site:reddit.com "looking for [category]"
site:reddit.com "alternative to [competitor]"
```

### Twitter Mention Analysis

**Search Patterns:**
```
"[product name]" -filter:retweets
"@[handle]" filter:replies
"[competitor] sucks" OR "[competitor] broken"
"wish [category] had"
```

### DM Outreach Templates (Auto-Draft)

**To Users Who Mentioned Your Product:**
```
Hey [Name]! 👋

Saw your tweet about [product]. Thanks for the mention!

Quick question: What's the ONE thing you wish [product] did better?

Would really help us prioritize what to build next.

Thanks!
[Your name]
```

**To Users Complaining About Competitor:**
```
Hey [Name],

Saw you're frustrated with [competitor]. Been there!

I'm building [product] that takes a different approach -
[one sentence differentiator].

Would love to know: what's the #1 thing [competitor]
gets wrong for you?

No pitch, just curious about the pain point.
```

**To Power Users:**
```
Hey [Name]!

You're one of our most active users - thank you! 🙏

Quick favor: What's the one thing we could add that
would make [product] 10x more valuable for you?

Your input goes straight to our roadmap.
```

---

## 4. Survey Design (Based on Hypothesis)

### Survey Design Framework

```
Step 1: State your hypothesis
"We believe [user segment] struggles with [problem]
and would pay for [solution]"

Step 2: What do you need to validate?
- Is the problem real?
- How painful is it?
- What solutions exist?
- Would they pay?

Step 3: Design questions to validate each
```

### Question Types

| Type | When to Use | Example |
|------|-------------|---------|
| **Scale (1-5)** | Measure intensity | "How painful is [problem]?" |
| **Multiple choice** | Segment users | "How do you currently solve [problem]?" |
| **Open-ended** | Discover unknowns | "What's your biggest challenge with [area]?" |
| **Yes/No** | Qualify respondents | "Do you currently use [solution]?" |

### Survey Templates

**Problem Validation Survey**
```markdown
1. How often do you [activity related to problem]?
   [ ] Daily
   [ ] Weekly
   [ ] Monthly
   [ ] Rarely

2. What's your biggest challenge with [activity]?
   [Open text]

3. How painful is this challenge on a scale of 1-5?
   (1 = Minor inconvenience, 5 = Major problem)
   [ 1 ] [ 2 ] [ 3 ] [ 4 ] [ 5 ]

4. How do you currently solve this?
   [ ] Tool A
   [ ] Tool B
   [ ] Manual process
   [ ] I don't / I live with it

5. How satisfied are you with your current solution?
   (1 = Very unsatisfied, 5 = Very satisfied)
   [ 1 ] [ 2 ] [ 3 ] [ 4 ] [ 5 ]

6. How much do you currently spend on this per month?
   [ ] $0
   [ ] $1-20
   [ ] $21-50
   [ ] $51-100
   [ ] $100+
```

**Willingness to Pay Survey**
```markdown
1. [Description of your solution in 1-2 sentences]

   Would this be useful to you?
   [ ] Yes, I'd use this
   [ ] Maybe
   [ ] No

2. If this existed, how likely would you be to pay for it?
   [ ] Would definitely pay
   [ ] Would probably pay
   [ ] Would try free version only
   [ ] Would not use

3. What's the maximum you'd pay per month for this?
   [ ] $0 (free only)
   [ ] $1-10
   [ ] $11-30
   [ ] $31-50
   [ ] $50+

4. What feature would make you most likely to pay?
   [Open text]
```

---

## 5. Open-Ended Response Analysis

### Pattern Extraction Process

**Step 1: Collect Responses**
```
Export all open-ended responses to a document
Clean up formatting
Remove duplicates
```

**Step 2: First Pass - Themes**
```
Read through all responses
Highlight key phrases
Note recurring words/concepts
Don't categorize yet
```

**Step 3: Create Categories**
```
Based on themes observed, create 5-7 categories:
- Pain point: [Category A]
- Pain point: [Category B]
- Feature request: [Category C]
- Use case: [Category D]
- Objection: [Category E]
```

**Step 4: Tag Responses**
```
Go through each response
Assign to one or more categories
Count frequency
```

**Step 5: Extract Insights**
```
Top pain points (by frequency):
1. [Pain] - mentioned X times - sample quote: "[quote]"
2. [Pain] - mentioned X times - sample quote: "[quote]"

Top feature requests:
1. [Feature] - mentioned X times

Surprising findings:
- [Something unexpected]
```

### Analysis Template

```markdown
## Open-Ended Response Analysis

### Data
- Total responses: [X]
- Survey/Source: [Where from]
- Date range: [When]

### Question Analyzed
"[The question]"

### Theme Frequency
| Theme | Count | % | Sample Quote |
|-------|-------|---|--------------|
| [Theme A] | X | X% | "[quote]" |
| [Theme B] | X | X% | "[quote]" |
| [Theme C] | X | X% | "[quote]" |

### Key Insights
1. [Insight 1] - Supported by X responses
2. [Insight 2] - Supported by X responses
3. [Insight 3] - Supported by X responses

### Surprising Findings
- [Something we didn't expect]

### Action Items
- [ ] [Action based on insight 1]
- [ ] [Action based on insight 2]
```

---

## 6. Autonomous Feedback Loop

### Continuous Feedback System

```
┌─────────────────────────────────────────┐
│           IN-APP TRIGGERS               │
│  • After key action: Micro-survey       │
│  • Exit intent: One question            │
│  • Day 7: NPS survey                    │
│  • Usage milestone: Feedback request    │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│         AUTOMATED ANALYSIS              │
│  • Aggregate survey responses           │
│  • Extract themes from open-ended       │
│  • Track sentiment over time            │
│  • Alert on negative spikes             │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│           INSIGHTS REPORT               │
│  • Weekly summary of feedback           │
│  • Top pain points this week            │
│  • Feature requests ranking             │
│  • Sentiment trend                      │
└─────────────────────────────────────────┘
```

### Weekly Feedback Report Template

```markdown
## Weekly User Feedback Report - [Date]

### Survey Responses This Week
- Total responses: [X]
- Avg satisfaction: [X/5]
- NPS score: [X]

### Top Pain Points
1. [Pain point] - [X mentions]
2. [Pain point] - [X mentions]

### Top Feature Requests
1. [Feature] - [X mentions]
2. [Feature] - [X mentions]

### Fake Door Test Results
| Feature Tested | Click Rate | Waitlist Signups |
|----------------|------------|------------------|
| [Feature A] | X% | X |
| [Feature B] | X% | X |

### Quotes to Remember
> "[Impactful quote from user]"

> "[Another important quote]"

### This Week's Insight
[One key learning from all feedback]

### Action Item
[ ] [What to do based on feedback]
```

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/interview hypothesis [statement]` | Design survey for hypothesis |
| `/interview fakedoor [feature]` | Set up fake door test |
| `/interview survey` | Survey design templates |
| `/interview analyze [responses]` | Analyze open-ended responses |
| `/interview mine` | Extract feedback from comments/DMs |
| `/interview report` | Weekly feedback report |
