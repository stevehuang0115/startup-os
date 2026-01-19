# Retention Playbook Skill

When the user invokes `/retention` or asks about onboarding, email campaigns, or user retention, follow this playbook.

---

## Required Context Files

**Must read before execution:**
- `/business_os/config/goals.md` - Retention targets
- `/business_os/execution/current_project/project_brief.md` - Product value prop, aha moment
- `/business_os/metrics/weekly/[latest].md` - Retention metrics
- `/business_os/learning/user_feedback.md` - Why users churn/stay

**Should read if relevant:**
- `/business_os/learning/what_worked.md` - Past retention wins
- `/business_os/learning/what_failed.md` - Retention failures
- `/business_os/strategy/hypotheses_tracker.md` - Retention hypotheses
- `/business_os/execution/current_project/tech_stack.md` - Email provider setup

**Should write to:**
- `/business_os/execution/current_project/project_brief.md` - Document aha moment
- `/business_os/execution/experiments/[new].md` - Document retention experiments
- `/business_os/learning/what_worked.md` - Successful retention tactics
- `/business_os/learning/what_failed.md` - Failed retention attempts
- `/business_os/metrics/daily/[today].md` - Track retention metrics

**Example:**
When `retention-playbook.md` skill runs, it should:
1. Read goals.md to know retention targets
2. Read project_brief.md to understand the product's aha moment
3. Read user_feedback.md to understand churn reasons
4. Read latest metrics to identify retention gaps
5. Design onboarding flow that drives to aha moment
6. Document email sequences and track in experiments

---

## Core Philosophy

```
Retention is the foundation of growth.

Without retention:
- Acquisition is a leaky bucket
- CAC never pays back
- Product dies slowly

Retention equation:
Value delivered > Effort required
(repeatedly, over time)
```

---

## 1. Onboarding Flow Design (入职流程设计)

### Onboarding Goals

```
Goal 1: Get user to "Aha moment" as fast as possible
Goal 2: Establish habit/return trigger
Goal 3: Build investment (data, customization)
Goal 4: Reduce time-to-value to minimum
```

### The "Aha Moment" Framework

**Step 1: Define Your Aha Moment**
```
What's the ONE action that, once completed, makes users
much more likely to retain?

Examples:
- Slack: Send 2000 team messages
- Dropbox: Put file in folder
- Facebook: Add 7 friends in 10 days
- Twitter: Follow 30 people
- [Your product]: [Your aha moment]
```

**Step 2: Analyze Retained vs Churned Users**
```
Pull two cohorts:
1. Users who retained > 4 weeks
2. Users who churned < 1 week

Compare:
- What did retained users do in first session?
- What did churned users NOT do?
- What's the common action among retained users?
```

**Step 3: Optimize Path to Aha Moment**
```
Current path: [X steps to aha moment]
Target path: [Y steps, where Y < X]

Remove/simplify every step between signup and aha moment
```

### Onboarding Patterns

| Pattern | Best For | Example |
|---------|----------|---------|
| **Product tour** | Complex products | Intercom-style tooltips |
| **Checklist** | Multi-step setup | Progress bar with tasks |
| **Empty state** | Content products | "Create your first X" |
| **Template gallery** | Creative tools | "Start from template" |
| **Setup wizard** | Config-heavy products | Step-by-step form |
| **Interactive demo** | Learning curve | Sandbox with sample data |

### Onboarding Checklist Design

```markdown
## Onboarding Checklist: [Product]

### Critical Path (Must complete)
- [ ] [Step 1: Essential setup] - Why: [Gets to value]
- [ ] [Step 2: Core action] - Why: [Aha moment]
- [ ] [Step 3: Return trigger] - Why: [Habit setup]

### Nice to Have (Can skip)
- [ ] [Optional step] - Skip: Yes
- [ ] [Enhancement] - Skip: Yes

### Defer to Later
- [ ] [Advanced feature] - Show after Day 7
- [ ] [Settings] - Accessible but not required
```

### Onboarding Flow Template

```
┌─────────────────────────────────────────┐
│           WELCOME SCREEN                │
│  • Personalized greeting                │
│  • What to expect                       │
│  • Estimated time: "Takes 2 minutes"    │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│        ESSENTIAL SETUP (1-2 steps)      │
│  • Only what's absolutely needed        │
│  • Pre-fill when possible               │
│  • Progress indicator                   │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│          FIRST VALUE (Aha moment)       │
│  • Guided first action                  │
│  • Show value immediately               │
│  • Celebrate completion                 │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│          NEXT STEPS PREVIEW             │
│  • Show what's possible                 │
│  • Suggest next action                  │
│  • Set expectation for return           │
└─────────────────────────────────────────┘
```

### Onboarding Metrics to Track

```javascript
// Track onboarding events
gtag('event', 'onboarding_start');
gtag('event', 'onboarding_step', { step: 1, step_name: 'profile_setup' });
gtag('event', 'onboarding_step', { step: 2, step_name: 'first_action' });
gtag('event', 'onboarding_complete');
gtag('event', 'onboarding_skip', { step: 2 });
```

| Metric | Good | Needs Work |
|--------|------|------------|
| Start → Complete | > 60% | < 40% |
| Time to complete | < 3 min | > 5 min |
| Aha moment reach | > 50% | < 30% |
| Day 1 return | > 30% | < 15% |

---

## 2. Email Drip Campaign

### Email Campaign Strategy

```
Purpose of retention emails:
1. Drive users to aha moment
2. Re-engage inactive users
3. Educate on features
4. Build relationship
5. Trigger return visits
```

### Welcome Sequence (Days 0-14)

```
Day 0: Welcome + Quick win
Day 1: How to get started (if not activated)
Day 3: Success story / social proof
Day 5: Feature highlight #1
Day 7: Check-in + offer help
Day 10: Feature highlight #2
Day 14: Feedback request
```

### Email Templates

**Day 0: Welcome Email**
```
Subject: Welcome to [Product] - here's your first step

Hi [Name],

You're in! Here's how to get the most out of [Product]:

👉 First step: [Single clear action]
   [Button: Do it now]

This takes about 2 minutes and gets you [specific benefit].

If you have questions, just reply to this email.

[Your name]
Founder, [Product]

P.S. Here's a quick video showing [the first step]: [link]
```

**Day 1: Activation Nudge (if not activated)**
```
Subject: Quick question about [Product]

Hi [Name],

I noticed you signed up but haven't [key action] yet.

Is something unclear? Common questions I get:

• "How do I [common question 1]?" → [Quick answer]
• "Can I [common question 2]?" → [Quick answer]

Here's the quickest way to get started:
[Button: Start now]

If you're stuck, just reply and tell me what's confusing.

[Your name]
```

**Day 3: Social Proof**
```
Subject: How [Customer] uses [Product] to [benefit]

Hi [Name],

Want to see what's possible with [Product]?

[Customer name] used [Product] to [specific achievement]:

"[Testimonial quote]"

Here's what they did:
1. [Step 1]
2. [Step 2]
3. [Step 3]

You can do the same:
[Button: Try it yourself]

[Your name]
```

**Day 7: Check-in**
```
Subject: How's it going with [Product]?

Hi [Name],

You've been using [Product] for a week now. How's it going?

I'd love to know:
• What's working well?
• What's confusing?
• What's missing?

Just reply to this email - I read every response.

[Your name]

P.S. If you haven't tried [key feature] yet, here's a quick guide: [link]
```

**Day 14: Feedback Request**
```
Subject: Quick favor? (takes 30 seconds)

Hi [Name],

You've been using [Product] for two weeks now.

Would you mind answering one quick question?

On a scale of 1-10, how likely are you to recommend
[Product] to a friend or colleague?

[1] [2] [3] [4] [5] [6] [7] [8] [9] [10]

Your feedback helps me make [Product] better for everyone.

Thanks!
[Your name]
```

### Re-engagement Sequence (After 7+ days inactive)

```
Day 7 inactive: "We miss you" + what's new
Day 14 inactive: Feature highlight + offer help
Day 21 inactive: Special offer (if applicable)
Day 30 inactive: Final "should we close your account?"
```

**Re-engagement Email Template**
```
Subject: [Name], your [Product] account is waiting

Hi [Name],

It's been a while since you visited [Product].

Here's what you might have missed:
• [New feature or update]
• [Content or resource]

Your [data type] is still there, ready when you are:
[Button: Come back]

If you've moved on, no worries - but I'd love to know why.
Just reply with a quick note.

[Your name]
```

### Email Metrics to Track

| Metric | Good | Needs Work |
|--------|------|------------|
| Open rate | > 30% | < 20% |
| Click rate | > 5% | < 2% |
| Unsubscribe rate | < 0.5% | > 1% |
| Reply rate | > 1% | < 0.5% |

---

## 3. Feature Usage Tracking

### What to Track

```
Core Actions:
- [Primary action] - e.g., "create_content"
- [Secondary action] - e.g., "publish_content"
- [Engagement action] - e.g., "view_analytics"

Feature Usage:
- [Feature A] used - counts, frequency
- [Feature B] used - counts, frequency
- [Feature C] used - counts, frequency

Engagement Signals:
- Session frequency
- Session duration
- Feature breadth (how many features used)
- Feature depth (how often each used)
```

### Event Tracking Implementation

```javascript
// Core actions
gtag('event', 'content_created', {
  content_type: 'blog_post',
  word_count: 500,
  time_to_create: 120 // seconds
});

// Feature usage
gtag('event', 'feature_used', {
  feature_name: 'ai_suggestions',
  feature_category: 'writing',
  usage_count: 5 // session count
});

// Engagement signals
gtag('event', 'session_end', {
  session_duration: 300, // seconds
  actions_completed: 3,
  features_used: ['editor', 'templates', 'export']
});
```

### Feature Adoption Tracking

```markdown
## Feature Adoption Report - [Date]

### Adoption by Feature
| Feature | Users Tried | Weekly Active | % of Users |
|---------|-------------|---------------|------------|
| [Feature A] | | | |
| [Feature B] | | | |
| [Feature C] | | | |

### Power User Definition
Power user = Uses [X] features + [Y] frequency

| User Segment | Count | % of Total | Retention |
|--------------|-------|------------|-----------|
| Power users | | | |
| Regular users | | | |
| Light users | | | |
| Dormant | | | |

### Feature Correlation with Retention
| Feature | Users Who Use | 30-day Retention |
|---------|---------------|------------------|
| [Feature A] | X% | Y% |
| [Feature B] | X% | Y% |
| [Feature C] | X% | Y% |

### Insights
- Users who use [Feature X] are [Y]x more likely to retain
- [Feature Z] has low adoption but high retention correlation
- Consider pushing [Feature X] in onboarding
```

### Usage-Based Triggers

```
Trigger: User hasn't logged in for 3 days
Action: Send "We miss you" email

Trigger: User hit 80% of usage limit
Action: Show upgrade prompt

Trigger: User completed 10 [actions]
Action: Celebrate milestone + suggest next level

Trigger: User tried feature for first time
Action: Send feature tip email next day

Trigger: User active 5 days in a row
Action: Recognize streak, encourage continuation
```

---

## 4. Retention Metrics Dashboard

### Key Retention Metrics

| Metric | Formula | Good | Great |
|--------|---------|------|-------|
| Day 1 Retention | Users active Day 1 / Signups | 30% | 50% |
| Day 7 Retention | Users active Day 7 / Signups | 20% | 35% |
| Day 30 Retention | Users active Day 30 / Signups | 10% | 20% |
| Weekly Active / Monthly Active | WAU / MAU | 25% | 40% |
| Resurrection Rate | Churned users who return | 5% | 15% |

### Cohort Analysis Template

```markdown
## Cohort Analysis - [Month]

### Retention by Signup Week
| Cohort | Week 0 | Week 1 | Week 2 | Week 3 | Week 4 |
|--------|--------|--------|--------|--------|--------|
| Jan W1 | 100% | X% | X% | X% | X% |
| Jan W2 | 100% | X% | X% | X% | |
| Jan W3 | 100% | X% | X% | | |
| Jan W4 | 100% | X% | | | |

### Retention by Activation
| Segment | Week 1 | Week 2 | Week 4 |
|---------|--------|--------|--------|
| Activated (completed [action]) | X% | X% | X% |
| Not activated | X% | X% | X% |

### Insights
- Activated users retain [X]x better
- Week 1 drop-off is biggest issue
- [Action] is strongest retention predictor
```

---

## 5. Retention Improvement Checklist

### Quick Wins

```markdown
## Quick Win Checklist

### Onboarding (This Week)
- [ ] Reduce steps to first value
- [ ] Add progress indicator
- [ ] Send Day 0 welcome email
- [ ] Add empty state with clear CTA

### Re-engagement (This Week)
- [ ] Set up Day 3 inactive email
- [ ] Add "what's new" when returning
- [ ] Implement browser notifications (if applicable)

### Habit Building (This Month)
- [ ] Identify and optimize for aha moment
- [ ] Create weekly digest email
- [ ] Add streaks or milestones
- [ ] Build social features (if applicable)

### Data & Insights (Ongoing)
- [ ] Track activation rate
- [ ] Build cohort analysis
- [ ] Identify feature-retention correlation
- [ ] Interview churned users
```

### Retention Audit Template

```markdown
## Retention Audit: [Product]

### Current State
- Day 1 Retention: X%
- Day 7 Retention: X%
- Day 30 Retention: X%
- Activation Rate: X%

### Onboarding Audit
- [ ] Time to first value: [X minutes]
- [ ] Steps to first value: [X steps]
- [ ] Onboarding completion rate: X%
- [ ] Clear aha moment defined? [Y/N]

### Email Audit
- [ ] Welcome email exists? [Y/N]
- [ ] Drip sequence set up? [Y/N]
- [ ] Re-engagement emails? [Y/N]
- [ ] Email performance: Open X%, Click X%

### Feature Usage Audit
- [ ] Key actions tracked? [Y/N]
- [ ] Feature adoption known? [Y/N]
- [ ] Power user definition exists? [Y/N]
- [ ] Usage triggers set up? [Y/N]

### Top 3 Retention Issues
1. [Issue 1] - Impact: [High/Med/Low]
2. [Issue 2] - Impact: [High/Med/Low]
3. [Issue 3] - Impact: [High/Med/Low]

### Action Plan
| Priority | Action | Owner | Deadline |
|----------|--------|-------|----------|
| 1 | [Action] | | |
| 2 | [Action] | | |
| 3 | [Action] | | |
```

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/retention [product]` | Full retention audit |
| `/retention onboarding` | Onboarding flow design |
| `/retention email` | Email drip campaign setup |
| `/retention track` | Feature usage tracking |
| `/retention metrics` | Retention metrics dashboard |
| `/retention audit` | Retention improvement checklist |
