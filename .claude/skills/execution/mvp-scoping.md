# MVP Scoping Skill

When the user invokes `/mvp` or asks about scoping an MVP, cutting features, or preparing for launch, follow this framework.

**Updated:** 2026-01-14 - Revised for 95% autonomous operation

---

## Critical Constraint: 95% Autonomy Requirement

**Every feature must be evaluable against:**
- Can Claude build this independently?
- Can Claude operate this without human intervention?
- Does this add support burden requiring Steve?

**Prioritize features that:**
- Run automatically 24/7
- Self-serve for customers
- Have automated quality validation
- Require minimal ongoing maintenance

---

## Required Context Files

**Must read before execution:**
- `/business_os/config/context.md` - Claude's capabilities and resources
- `/business_os/config/constraints.md` - 95%/5% split, budget limits
- `/business_os/config/goals.md` - $1K MRR target, timeline
- `/business_os/execution/current_project/project_brief.md` - What we're building
- `/business_os/strategy/hypotheses_tracker.md` - What needs validation

**Should read if relevant:**
- `/business_os/execution/current_project/tech_stack.md` - Current tech decisions
- `/business_os/execution/current_project/todo.md` - Current priorities
- `/business_os/learning/what_failed.md` - Avoid past over-scoping mistakes

**Should write to:**
- `/business_os/execution/current_project/project_brief.md` - Update MVP scope
- `/business_os/execution/current_project/tech_stack.md` - Update tech decisions
- `/business_os/execution/current_project/todo.md` - Add MVP tasks
- `/business_os/strategy/decisions_log.md` - Log scoping decisions

**Example:**
When `mvp-scoping.md` skill runs, it should:
1. Read context.md to know Claude's capabilities and available infrastructure
2. Read constraints.md to understand 95%/5% autonomy split
3. Read goals.md to focus on features that drive revenue
4. Cut features that require human intervention or create support burden
5. Update project_brief.md with final MVP scope
6. Log scoping decisions in decisions_log.md

---

## Core Philosophy

```
MVP = Minimum VIABLE Product
     = Solve ONE pain point WELL
     ≠ Incomplete product
     ≠ Buggy product
     ≠ All features but half-baked
```

---

## 1. How to Cut Features (如何砍需求)

### The "One Pain Point" Rule

```
Ask: What is the ONE thing this product MUST do?

If user can't do [X], the product is worthless.
Everything else is nice-to-have.
```

### Feature Prioritization Matrix

| | High User Value | Low User Value |
|---|----------------|----------------|
| **Low Effort** | ✅ DO FIRST | 🤔 Maybe later |
| **High Effort** | ⚠️ Validate first | ❌ Cut |

### MoSCoW Method

```
MUST have (Launch blockers)
- Without this, product doesn't work
- User can't get core value
- Example: Content generation for FloPost

SHOULD have (Week 1-2 post-launch)
- Significantly improves experience
- Users will ask for it
- Example: Content calendar view

COULD have (Month 1-3)
- Nice to have
- Competitive feature
- Example: Advanced analytics

WON'T have (Not now)
- Future roadmap
- Scope creep
- Example: Team collaboration
```

### Feature Cutting Questions

For each feature, ask:

```
1. Can users get core value WITHOUT this feature?
   → Yes = Cut for MVP

2. Are users actively asking for this?
   → No = Cut for MVP

3. Does this feature require other features to work?
   → Yes = Consider cutting both

4. Can we add this in 1 week post-launch?
   → Yes = Cut for MVP

5. Is this for "all users" or "some users"?
   → Some = Cut for MVP
```

### The "Fake It" Spectrum

| Approach | When to Use | Example |
|----------|-------------|---------|
| **Manual** | Validate demand | Concierge onboarding |
| **Wizard of Oz** | Test UX before building | Human behind "AI" |
| **Coming Soon** | Gauge interest | Button that collects emails |
| **Hardcoded** | Speed over flexibility | Fixed pricing tiers |
| **Integration later** | Focus on core | Manual export vs API |

### MVP Feature Template

```markdown
## MVP Scope: [Product Name]

### Core Value
[One sentence: What must this product do?]

### MUST Have (Launch Blockers)
1. [Feature] - Because [why essential]
2. [Feature] - Because [why essential]
3. [Feature] - Because [why essential]

### Cut for MVP (Add Post-Launch)
| Feature | Why Cut | When to Add |
|---------|---------|-------------|
| [Feature] | [Reason] | Week 1-2 |
| [Feature] | [Reason] | Month 1 |
| [Feature] | [Reason] | Maybe never |

### "Fake It" Decisions
| Feature | Full Version | MVP Version |
|---------|--------------|-------------|
| [Feature] | [Ideal] | [Simpler approach] |
```

---

## 2. Technical Trade-offs (速度 vs 质量)

### The Speed-Quality Matrix

```
                    HIGH QUALITY
                         │
    Perfect Product      │      Launch-Ready
    (Never ships)        │      (Target this)
                         │
    ─────────────────────┼─────────────────────
                         │
    Waste of Time        │      MVP Zone
    (Bad + Slow)         │      (Ship fast, iterate)
                         │
                    LOW QUALITY
           SLOW ─────────┼───────── FAST
```

### When to Cut Corners (Acceptable Technical Debt)

| Area | Cut Corner | Don't Cut |
|------|-----------|-----------|
| **Architecture** | Monolith > Microservices | Basic structure |
| **Database** | SQLite/JSON > Postgres | Data integrity |
| **Auth** | Magic link > Full auth | Basic security |
| **UI** | Template > Custom | Core UX flows |
| **Testing** | Manual > Automated | Critical paths |
| **Performance** | "Good enough" | Core experience |
| **Mobile** | Responsive web > Native | Readability |

### Technical Debt Decisions

```markdown
## Technical Debt Tracker

### Acceptable for MVP
| Shortcut | Risk | Plan to Fix |
|----------|------|-------------|
| No automated tests | Manual testing | Add in week 2 |
| Hardcoded config | Inflexible | Env vars in week 1 |
| No caching | Slow at scale | Add at 1000 users |

### NOT Acceptable (Even for MVP)
- [ ] Security vulnerabilities
- [ ] Data loss scenarios
- [ ] Core UX broken
- [ ] No error handling on critical paths
```

### Tech Stack Decision Framework

| Criteria | Choose Familiar | Choose "Right" |
|----------|-----------------|----------------|
| Timeline | < 2 weeks to launch | > 1 month runway |
| Team | Solo or small | Specialized roles |
| Scale | < 10K users expected | > 100K users |
| Pivot risk | High (still validating) | Low (clear PMF) |

**Rule:** For MVP, almost always choose familiar.

### Speed Hacks

```
Use templates/boilerplates:
- Next.js/Vercel for web apps
- Supabase for backend + auth
- Tailwind UI for components
- Stripe for payments

Skip building:
- Auth → Use Supabase/Auth0/Clerk
- Email → Use Resend/Postmark
- Analytics → Use GA4/PostHog
- Payments → Use Stripe/LemonSqueezy
- File storage → Use DO Spaces/S3
```

---

## 3. Launch Checklist

### Pre-Launch Checklist (T-3 days)

```markdown
## Pre-Launch Checklist

### Core Product
- [ ] Core user flow works end-to-end
- [ ] Happy path tested (signup → value → output)
- [ ] Error states handled gracefully
- [ ] Mobile responsive (at minimum readable)
- [ ] Loading states present

### Infrastructure
- [ ] Production environment deployed
- [ ] Domain pointed and SSL working
- [ ] Environment variables set
- [ ] Database backups configured
- [ ] Basic monitoring in place (uptime)

### Legal/Compliance
- [ ] Privacy policy page exists
- [ ] Terms of service page exists
- [ ] Cookie consent (if required)
- [ ] GDPR considerations (if EU users)

### Analytics
- [ ] GA4 installed and tracking
- [ ] Key events defined and firing
- [ ] Conversion goals set up

### Communication
- [ ] Error messages are user-friendly
- [ ] Contact/feedback mechanism exists
- [ ] Email templates ready (welcome, etc.)
```

### Launch Day Checklist (T-0)

```markdown
## Launch Day Checklist

### Final Checks (Morning)
- [ ] Site is live and accessible
- [ ] Signup flow works
- [ ] Core feature works
- [ ] Payment flow works (if applicable)
- [ ] Analytics receiving data

### Launch Actions
- [ ] Announce on primary channel
- [ ] Post on secondary channels
- [ ] Email existing waitlist
- [ ] Personal outreach to key people
- [ ] Monitor for issues

### Monitoring (All Day)
- [ ] Check error tracking (Sentry)
- [ ] Monitor uptime
- [ ] Watch for user feedback
- [ ] Check analytics real-time
- [ ] Be ready to hotfix
```

### Post-Launch Checklist (T+1 to T+7)

```markdown
## Post-Launch Checklist

### Day 1
- [ ] Review all user signups
- [ ] Check for error spikes
- [ ] Respond to all feedback
- [ ] Identify critical bugs
- [ ] Ship hotfixes if needed

### Day 2-3
- [ ] Analyze funnel drop-offs
- [ ] Identify UX friction points
- [ ] Prioritize quick wins
- [ ] Follow up with early users

### Week 1
- [ ] Review key metrics vs targets
- [ ] User interviews (5-10 users)
- [ ] Prioritize feature backlog
- [ ] Plan next iteration
- [ ] Decide: Iterate or Pivot?
```

---

## 4. MVP Scoping Workshop

### Step 1: Define the Core

```
What is the ONE problem we're solving?
→ [Answer]

What is the ONE user action that delivers value?
→ [Answer]

If the product could only do ONE thing, what would it be?
→ [Answer]
```

### Step 2: List All Features

```
Brain dump all features you've considered:
1. [Feature]
2. [Feature]
3. [Feature]
...
```

### Step 3: Apply the Cutting Framework

For each feature:

```
Feature: [Name]

Core value test: Can users get value without this? [Y/N]
→ If Yes, consider cutting

Effort estimate: How long to build? [Hours/Days]
→ If > 2 days, consider cutting or simplifying

User demand: Are users asking for this? [Y/N]
→ If No, cut for MVP

Fake-it option: Can we fake/simplify this? [Y/N]
→ If Yes, do that instead

Decision: [MUST / CUT / FAKE]
```

### Step 4: Define MVP Scope

```markdown
## Final MVP Scope

### In Scope
| Feature | Why Essential | Effort |
|---------|---------------|--------|
| [Feature] | [Reason] | [Days] |

### Out of Scope
| Feature | Why Cut | Add When |
|---------|---------|----------|
| [Feature] | [Reason] | [Timeline] |

### Simplified/Faked
| Feature | Full Version | MVP Version | Why |
|---------|--------------|-------------|-----|
| [Feature] | [Ideal] | [Simpler] | [Speed] |

### Timeline
- Build: [X days]
- Test: [X days]
- Launch: [Date]

### Success Criteria
- [Metric 1]: [Target]
- [Metric 2]: [Target]
```

---

## 5. Common MVP Mistakes

### Over-scoping
```
❌ "We need user profiles, social features, and integrations"
✅ "Users need to [core action]. Everything else comes later."
```

### Under-scoping
```
❌ "It's just a form that emails me"
✅ "The core experience must feel complete, even if limited"
```

### Wrong fidelity
```
❌ Pixel-perfect design before validating concept
✅ Functional UI that gets the job done
```

### Building before validating
```
❌ 3 months building, then "let's see if people want it"
✅ Landing page → Waitlist → Build for confirmed demand
```

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/mvp [product]` | Full MVP scoping workshop |
| `/mvp cut` | Feature cutting exercise |
| `/mvp tech` | Technical trade-off decisions |
| `/mvp checklist` | Launch checklist |
| `/mvp timeline` | Timeline planning |
