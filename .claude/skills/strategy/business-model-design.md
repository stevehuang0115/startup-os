# Business Model Design Skill

When the user invokes `/model` or asks about pricing, monetization, or business model design, follow this workflow.

> **Tip:** Add `--deep` flag for competitor pricing research using Claude.ai's Research feature

---

## Required Context Files

**Must read before decision:**
- `/business_os/config/constraints.md` - Hard boundaries (LTV >$50 required)
- `/business_os/config/goals.md` - Success criteria ($1K MRR in 90 days)
- `/business_os/config/context.md` - Steve's resources and budget
- `/business_os/strategy/current_focus.md` - Current direction
- `/business_os/execution/current_project/project_brief.md` - What we're building
- `/business_os/metrics/weekly/[latest].md` - Recent performance

**Should read:**
- `/business_os/learning/what_worked.md` - Past pricing wins
- `/business_os/learning/what_failed.md` - Pricing failures to avoid
- `/business_os/learning/user_feedback.md` - What users say about pricing
- `/business_os/strategy/decisions_log.md` - Past pricing decisions

**Should write to:**
- `/business_os/execution/current_project/project_brief.md` - Update pricing section
- `/business_os/strategy/decisions_log.md` - Log pricing decisions
- `/business_os/strategy/hypotheses_tracker.md` - Add pricing hypotheses to test

**Example:**
When `business-model-design.md` skill runs, it should:
1. Read constraints.md to ensure LTV >$50 requirement is met
2. Read context.md to understand Steve's budget for tools
3. Read project_brief.md to understand target users
4. Check user_feedback.md for willingness-to-pay signals
5. Design pricing that can reach $1K MRR with available audience
6. Log the pricing decision in decisions_log.md

---

## 1. User Segmentation Analysis (用户分层)

### Step 1: Identify Your User Type

| Segment | Characteristics | Pricing Sensitivity | Sales Motion |
|---------|----------------|---------------------|--------------|
| **Consumer (B2C)** | Individual users, personal use | High | Self-serve |
| **Prosumer** | Power users, freelancers | Medium | Self-serve + Support |
| **SMB** | Small teams, <50 employees | Medium | Self-serve + Sales |
| **Mid-Market** | 50-500 employees | Low-Medium | Sales-led |
| **Enterprise** | 500+ employees | Low | Sales + Custom |

### Step 2: Willingness to Pay Signals

| Signal | Indicates | Example |
|--------|-----------|---------|
| Current spending | Budget exists | "I pay $X for [competitor]" |
| Time spent on problem | High pain = high WTP | "I spend 2 hours daily on..." |
| Workaround complexity | Painful = pay for solution | "I use 3 tools to do this" |
| Business impact | ROI-based pricing possible | "This costs me $X in lost..." |

### Segmentation Decision Tree

```
Is buyer paying with personal money or company money?
├── Personal → B2C pricing ($0-50/mo)
└── Company →
    ├── Buyer = User?
    │   ├── Yes → Self-serve, transparent pricing
    │   └── No → Sales-led, custom quotes
    └── Team size?
        ├── 1-10 → SMB self-serve
        ├── 10-100 → SMB/Mid-market hybrid
        └── 100+ → Enterprise sales
```

---

## 2. Pricing Model Selection (定价模型选择)

### Model Comparison Matrix

| Model | Best When | Pros | Cons | Examples |
|-------|-----------|------|------|----------|
| **Freemium** | High volume possible, viral potential | Low friction, fast growth | Low conversion (~2-5%), need scale | Slack, Notion, Figma |
| **Free Trial** | Product needs experience | Qualified leads | Time pressure, higher churn | Netflix, most SaaS |
| **Subscription** | Recurring value, sticky product | Predictable revenue, LTV | Churn risk, requires retention | Spotify, Adobe CC |
| **Usage-based** | Variable consumption, scales with success | Fair pricing, aligns with value | Unpredictable revenue, hard to budget | AWS, Twilio, OpenAI |
| **One-time** | Discrete deliverable, no ongoing value | Simple, immediate revenue | No recurring revenue, no relationship | Apps, courses |
| **Tiered** | Different user needs, natural upgrade path | Captures different WTP | Complexity, tier selection paralysis | Most SaaS |
| **Marketplace** | Two-sided platform, transaction facilitation | Network effects, scalable | Chicken-egg problem, take rate pressure | Uber, Airbnb |

### Model Selection Framework

**Choose Freemium when:**
- Marginal cost of free user ≈ $0
- Free users provide value (data, network effects)
- Clear upgrade triggers exist
- Market is large enough for 2-5% conversion

**Choose Subscription when:**
- Users get ongoing value
- Retention is high (>90% monthly)
- Predictability matters for business

**Choose Usage-based when:**
- Value scales with usage
- Users have variable needs
- Cost scales with usage (API, compute)

**Choose One-time when:**
- Deliverable is discrete (course, template)
- No ongoing relationship needed
- Market prefers ownership over rental

---

## 3. Pricing Tiers Design (定价层级设计)

### The Standard 3-Tier Model

```
┌─────────────────┬─────────────────┬─────────────────┐
│      FREE       │      PRO        │   ENTERPRISE    │
│    $0/month     │   $X/month      │   Custom        │
├─────────────────┼─────────────────┼─────────────────┤
│ • Basic feature │ • All Free +    │ • All Pro +     │
│ • Limited usage │ • Key feature   │ • SSO/SAML      │
│ • Community     │ • Higher limits │ • Custom limits │
│                 │ • Priority      │ • Dedicated     │
│                 │   support       │   support       │
│                 │                 │ • SLA           │
└─────────────────┴─────────────────┴─────────────────┘
```

### Tier Differentiation Strategies

| Strategy | How It Works | Example |
|----------|--------------|---------|
| **Usage Limits** | Free has caps, paid removes | 100 vs 10,000 exports |
| **Feature Gating** | Key features only in paid | Advanced analytics |
| **Seat-based** | Per user pricing | $10/user/month |
| **Capability** | Same features, different power | 1 vs 10 projects |
| **Support Level** | Community vs priority vs dedicated | Response time SLA |
| **Branding** | Remove watermark in paid | "Made with X" badge |

### Pricing Anchor Psychology

```
Wrong:
$9 → $29 → $99  (10x jumps feel arbitrary)

Better:
$0 → $19 → $49 → Custom  (clear value progression)
```

**Pro tip:** Put your target tier in the middle, make it "Most Popular"

---

## 4. CAC/LTV Estimation (获客成本/用户价值估算)

### CAC Calculation Methods

**Method 1: Paid Acquisition**
```
CAC = Total Marketing Spend ÷ New Customers Acquired

Example:
- Google Ads: $5,000/month
- Customers acquired: 100
- CAC = $50
```

**Method 2: Blended (Paid + Organic)**
```
CAC = (Marketing + Sales Costs) ÷ Total New Customers

Example:
- Marketing: $10,000
- Sales salaries: $15,000
- Customers: 500
- Blended CAC = $50
```

**Method 3: Channel-specific**
```
Google Ads CAC: $80
Facebook CAC: $45
Organic CAC: $15
Content Marketing CAC: $25
```

### LTV Calculation Methods

**For Subscription:**
```
LTV = ARPU × Gross Margin × (1 ÷ Churn Rate)

Example:
- ARPU: $50/month
- Gross Margin: 80%
- Monthly Churn: 5%
- LTV = $50 × 0.8 × (1 ÷ 0.05) = $800
```

**For E-commerce/One-time:**
```
LTV = AOV × Purchase Frequency × Customer Lifespan × Margin

Example:
- AOV: $100
- Purchases/year: 3
- Lifespan: 2 years
- Margin: 40%
- LTV = $100 × 3 × 2 × 0.4 = $240
```

### LTV:CAC Ratio Benchmarks

| Ratio | Interpretation | Action |
|-------|---------------|--------|
| < 1:1 | Losing money | Fix immediately |
| 1:1 - 2:1 | Break-even/marginal | Optimize CAC or increase LTV |
| **3:1** | **Healthy (target)** | **Scale carefully** |
| 4:1 - 5:1 | Very healthy | Can invest more in growth |
| > 5:1 | Under-investing | Spend more on acquisition |

### CAC Payback Period

```
Payback Period = CAC ÷ (Monthly Revenue × Gross Margin)

Example:
- CAC: $300
- Monthly revenue: $50
- Gross margin: 80%
- Payback = $300 ÷ ($50 × 0.8) = 7.5 months
```

**Target:** < 12 months for most SaaS

---

## 5. Monetization Timeline (变现时间线)

### Day 1 Launch Options

| Strategy | When to Use | Example |
|----------|-------------|---------|
| **Free beta** | Need feedback, building credibility | "Free during beta" |
| **Waitlist** | Building anticipation, gauging demand | "Join 5,000 others" |
| **Paid from day 1** | Clear value, validated problem | Launch with pricing |
| **Lifetime deal** | Need cash, building user base | AppSumo launch |

### Monetization Milestones

```
Week 1-2: Soft launch
├── Free tier or trial only
├── Collect feedback aggressively
└── Validate core value proposition

Month 1-3: Initial monetization
├── Introduce paid tier
├── Target: First 10 paying customers
├── Learn: What triggers upgrade?
└── Adjust: Price up or down based on feedback

Month 3-6: Optimize
├── A/B test pricing
├── Target: 100 paying customers
├── Achieve positive unit economics
└── Identify best acquisition channels

Month 6-12: Scale
├── Add pricing tiers if needed
├── Introduce annual plans (cash flow)
├── Target: Break-even or profitability
└── Build predictable growth engine
```

### Revenue Targets by Stage

| Stage | MRR Target | Focus |
|-------|------------|-------|
| Pre-launch | $0 | Validation |
| Soft launch | $0 - $1K | First customers |
| Early traction | $1K - $10K | Product-market fit |
| Growth | $10K - $100K | Scalable acquisition |
| Scale | $100K+ | Efficiency & expansion |

---

## 6. Output Template

```markdown
## Business Model: [Product Name]

### Target Segment
**Primary:** [Segment name]
**Characteristics:**
- [Characteristic 1]
- [Characteristic 2]

**Willingness to Pay Signals:**
- [Signal 1]
- [Signal 2]

### Pricing Model
**Recommended:** [Model type]
**Reasoning:** [Why this model fits]

### Pricing Structure
| Tier | Price | Features | Target User |
|------|-------|----------|-------------|
| Free | $0 | ... | ... |
| Pro | $X/mo | ... | ... |
| Enterprise | Custom | ... | ... |

### Unit Economics
| Metric | Estimate | Assumptions |
|--------|----------|-------------|
| CAC | $X | [How calculated] |
| LTV | $X | [How calculated] |
| LTV:CAC | X:1 | |
| Payback | X months | |

### Monetization Timeline
- **Week 1-2:** [Strategy]
- **Month 1-3:** [Goals]
- **Month 3-6:** [Milestones]
- **Month 6-12:** [Scale plan]

### Key Risks
1. [Risk 1 and mitigation]
2. [Risk 2 and mitigation]

### Validation Experiments
1. [Experiment to validate pricing]
2. [Experiment to validate model]
```

---

## 7. Deep Research Mode

### Competitor Pricing Research Query

```
Provide a comprehensive analysis of pricing models in [SPACE]. Include:
- Top 10 competitors and their pricing tiers
- Average price points by tier
- Common features at each tier
- Pricing strategies (usage-based, seat-based, etc.)
- Recent pricing changes or trends
- Customer feedback on pricing
```

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/model [product]` | Full business model design |
| `/model [product] --deep` | Deep competitor pricing research |
| `/model pricing [product]` | Pricing tiers design only |
| `/model cac` | CAC calculation |
| `/model ltv` | LTV calculation |
| `/model timeline` | Monetization timeline planning |
