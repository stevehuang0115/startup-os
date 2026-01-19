# A/B Testing Setup Skill

When the user invokes `/ab` or asks about A/B testing, split testing, or experiment setup, follow this guide.

---

## Required Context Files

**Must read before execution:**
- `/business_os/config/constraints.md` - Budget for testing tools
- `/business_os/execution/current_project/tech_stack.md` - Frontend framework
- `/business_os/strategy/hypotheses_tracker.md` - What to test
- `/business_os/execution/experiments/[current].md` - Existing experiments

**Should read if relevant:**
- `/business_os/metrics/weekly/[latest].md` - Current conversion rates (baseline)
- `/business_os/learning/what_worked.md` - Past test wins

**Should write to:**
- `/business_os/execution/experiments/[new].md` - Document new experiment
- `/business_os/execution/current_project/tech_stack.md` - Add testing tools
- `/business_os/strategy/hypotheses_tracker.md` - Add test hypothesis

**Example:**
When `ab-testing-setup.md` skill runs, it should:
1. Read hypotheses_tracker to understand what needs testing
2. Read constraints.md to stay within budget (prefer free tools)
3. Read tech_stack.md for framework compatibility
4. Set up simple A/B test (code-based or PostHog)
5. Document experiment in experiments/ folder
6. Add hypothesis to hypotheses_tracker.md

---

## Tool Selection Guide

| Tool | Best For | Free Tier | Complexity |
|------|----------|-----------|------------|
| **Vercel Flags** | Next.js on Vercel | Included | Low |
| **PostHog** | Full-stack, self-host option | 1M events/mo | Medium |
| **GrowthBook** | Open source, feature flags | Self-host free | Medium |
| **LaunchDarkly** | Enterprise, complex rules | Limited | High |
| **Google Optimize** | Discontinued | - | - |
| **Statsig** | Free tier generous | 10M events/mo | Medium |

---

## 1. Simple A/B Test (No External Tools) (`/ab simple`)

### Client-Side Split (React)

```typescript
// lib/ab-test.ts
import { useMemo } from 'react'

type Variant = 'control' | 'treatment'

export function useABTest(testName: string, userId?: string): Variant {
  return useMemo(() => {
    // Use userId for consistent experience, or random for anonymous
    const seed = userId || Math.random().toString()
    const hash = hashString(`${testName}-${seed}`)
    return hash % 2 === 0 ? 'control' : 'treatment'
  }, [testName, userId])
}

function hashString(str: string): number {
  let hash = 0
  for (let i = 0; i < str.length; i++) {
    const char = str.charCodeAt(i)
    hash = ((hash << 5) - hash) + char
    hash = hash & hash // Convert to 32bit integer
  }
  return Math.abs(hash)
}
```

### Usage in Component
```tsx
// components/Hero.tsx
import { useABTest } from '@/lib/ab-test'
import { useEffect } from 'react'

export function Hero() {
  const variant = useABTest('hero-cta', userId)

  // Track exposure
  useEffect(() => {
    gtag('event', 'experiment_viewed', {
      experiment_name: 'hero-cta',
      variant: variant
    })
  }, [variant])

  return (
    <div>
      <h1>Welcome to Our Product</h1>
      {variant === 'control' ? (
        <button onClick={() => trackClick('control')}>
          Get Started
        </button>
      ) : (
        <button onClick={() => trackClick('treatment')}>
          Start Free Trial
        </button>
      )}
    </div>
  )
}

function trackClick(variant: string) {
  gtag('event', 'cta_clicked', {
    experiment_name: 'hero-cta',
    variant: variant
  })
}
```

### Server-Side Split (Next.js)
```typescript
// middleware.ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function middleware(request: NextRequest) {
  const response = NextResponse.next()

  // Check if user already has variant assigned
  let variant = request.cookies.get('ab-hero')?.value

  if (!variant) {
    // Assign variant (50/50 split)
    variant = Math.random() < 0.5 ? 'control' : 'treatment'
    response.cookies.set('ab-hero', variant, {
      maxAge: 60 * 60 * 24 * 30 // 30 days
    })
  }

  return response
}
```

---

## 2. PostHog A/B Testing (`/ab posthog`)

### Setup

**Install:**
```bash
npm install posthog-js
```

**Initialize:**
```typescript
// lib/posthog.ts
import posthog from 'posthog-js'

export const initPostHog = () => {
  if (typeof window !== 'undefined') {
    posthog.init(process.env.NEXT_PUBLIC_POSTHOG_KEY!, {
      api_host: process.env.NEXT_PUBLIC_POSTHOG_HOST || 'https://app.posthog.com',
      loaded: (posthog) => {
        if (process.env.NODE_ENV === 'development') posthog.debug()
      }
    })
  }
}
```

**Create Experiment in PostHog:**
1. Go to Experiments → New experiment
2. Name: `hero-cta-test`
3. Feature flag key: `hero-cta`
4. Variants: control (50%), treatment (50%)
5. Goal metric: Select conversion event
6. Launch experiment

### Use in Component
```tsx
import { useFeatureFlagVariantKey } from 'posthog-js/react'

export function Hero() {
  const variant = useFeatureFlagVariantKey('hero-cta')

  if (variant === 'treatment') {
    return <TreatmentHero />
  }

  return <ControlHero />
}
```

### Track Conversion
```typescript
import posthog from 'posthog-js'

// Track when user converts
posthog.capture('signup_completed')
```

---

## 3. Vercel Feature Flags (`/ab vercel`)

### Setup

**Install:**
```bash
npm install @vercel/flags
```

**Define Flag:**
```typescript
// flags.ts
import { unstable_flag as flag } from '@vercel/flags/next'

export const showNewPricing = flag({
  key: 'new-pricing',
  decide: () => Math.random() > 0.5,
})
```

**Use in Component:**
```tsx
import { showNewPricing } from './flags'

export default async function PricingPage() {
  const showNew = await showNewPricing()

  if (showNew) {
    return <NewPricing />
  }

  return <OldPricing />
}
```

### With Analytics
```typescript
// flags.ts
import { unstable_flag as flag } from '@vercel/flags/next'
import { track } from '@vercel/analytics'

export const showNewPricing = flag({
  key: 'new-pricing',
  decide: async () => {
    const variant = Math.random() > 0.5

    // Track exposure
    track('experiment_viewed', {
      experiment: 'new-pricing',
      variant: variant ? 'treatment' : 'control'
    })

    return variant
  },
})
```

---

## 4. GrowthBook (Open Source) (`/ab growthbook`)

### Setup

**Install:**
```bash
npm install @growthbook/growthbook-react
```

**Initialize:**
```tsx
// app/providers.tsx
import { GrowthBook, GrowthBookProvider } from '@growthbook/growthbook-react'

const gb = new GrowthBook({
  apiHost: 'https://cdn.growthbook.io',
  clientKey: process.env.NEXT_PUBLIC_GROWTHBOOK_KEY,
  enableDevMode: process.env.NODE_ENV === 'development',
  trackingCallback: (experiment, result) => {
    // Track in your analytics
    gtag('event', 'experiment_viewed', {
      experiment_id: experiment.key,
      variant_id: result.key,
    })
  },
})

export function Providers({ children }) {
  useEffect(() => {
    gb.loadFeatures()
  }, [])

  return (
    <GrowthBookProvider growthbook={gb}>
      {children}
    </GrowthBookProvider>
  )
}
```

### Use Feature Flag
```tsx
import { useFeatureIsOn, useFeatureValue } from '@growthbook/growthbook-react'

export function Hero() {
  // Boolean flag
  const showNewHero = useFeatureIsOn('new-hero')

  // Value flag (for multiple variants)
  const ctaText = useFeatureValue('cta-text', 'Get Started')

  return (
    <div>
      {showNewHero ? <NewHero /> : <OldHero />}
      <button>{ctaText}</button>
    </div>
  )
}
```

---

## 5. Statistical Significance (`/ab stats`)

### Key Concepts

**Sample Size Calculator:**
```typescript
// Minimum sample size per variant
function calculateSampleSize(
  baselineConversion: number, // e.g., 0.05 for 5%
  minimumDetectableEffect: number, // e.g., 0.2 for 20% relative lift
  power: number = 0.8,
  significance: number = 0.05
): number {
  const p1 = baselineConversion
  const p2 = baselineConversion * (1 + minimumDetectableEffect)
  const pooledP = (p1 + p2) / 2

  const zAlpha = 1.96 // for 95% confidence
  const zBeta = 0.84 // for 80% power

  const n = (2 * pooledP * (1 - pooledP) * Math.pow(zAlpha + zBeta, 2)) /
            Math.pow(p1 - p2, 2)

  return Math.ceil(n)
}

// Example: 5% baseline, want to detect 20% lift
// calculateSampleSize(0.05, 0.2) ≈ 3,900 per variant
```

**When to Call a Test:**

| Scenario | Action |
|----------|--------|
| 95%+ confidence, enough samples | Call winner |
| 95%+ confidence, treatment worse | Stop, keep control |
| < 80% confidence after 2+ weeks | Likely no real difference |
| High variance | Need more samples |

### Quick Reference

| Baseline CR | MDE 10% | MDE 20% | MDE 30% |
|-------------|---------|---------|---------|
| 1% | 156,000 | 39,000 | 17,000 |
| 3% | 50,000 | 12,500 | 5,600 |
| 5% | 29,000 | 7,300 | 3,200 |
| 10% | 13,000 | 3,300 | 1,500 |

*Sample size per variant needed for 80% power, 95% significance*

---

## 6. A/B Testing Best Practices

### Do's

- **Test one thing at a time**: Isolate variables
- **Define success metric upfront**: Know what you're measuring
- **Calculate sample size first**: Know how long to run
- **Run for full weeks**: Avoid day-of-week bias
- **Document everything**: Track what you tested and learned

### Don'ts

- **Don't peek and stop early**: Wait for significance
- **Don't change mid-test**: Invalidates results
- **Don't test too many variants**: Increases required sample size
- **Don't ignore segments**: Results may vary by user type
- **Don't forget implementation**: Actually ship the winner

### Test Ideas by Area

**Homepage:**
- Headline/value proposition
- CTA button text and color
- Social proof placement
- Hero image vs video

**Pricing Page:**
- Price points
- Plan names
- Feature highlighting
- Annual vs monthly default

**Signup Flow:**
- Number of fields
- Social login options
- Progress indicators
- Microcopy

---

## 7. Quick A/B Test Checklist

```markdown
## A/B Test Planning

### Before Launch
- [ ] Hypothesis defined: "Changing X will improve Y because Z"
- [ ] Primary metric selected
- [ ] Secondary metrics identified
- [ ] Sample size calculated
- [ ] Test duration estimated
- [ ] QA completed on both variants

### During Test
- [ ] Verify both variants serving
- [ ] Check for technical errors
- [ ] Monitor for anomalies
- [ ] Don't peek at results (or use sequential testing)

### After Test
- [ ] Statistical significance reached?
- [ ] Check segment breakdowns
- [ ] Document learnings
- [ ] Ship winner to 100%
- [ ] Plan next test based on learnings
```

---

## 8. Test Results Template

```markdown
## A/B Test Results: [Test Name]

### Summary
- **Duration:** [X days]
- **Total Users:** [X] (Control: Y, Treatment: Z)
- **Winner:** [Control/Treatment/Inconclusive]
- **Confidence:** [X%]

### Hypothesis
[What we believed would happen and why]

### Results
| Metric | Control | Treatment | Lift | Confidence |
|--------|---------|-----------|------|------------|
| Conversion Rate | X% | Y% | +Z% | 95% |
| Revenue/User | $X | $Y | +Z% | 87% |

### Segment Analysis
- Mobile: [Result]
- Desktop: [Result]
- New Users: [Result]
- Returning: [Result]

### Decision
[Ship treatment / Keep control / Run follow-up test]

### Learnings
[What we learned for future tests]
```

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/ab simple` | Implement basic A/B test without tools |
| `/ab posthog` | Setup PostHog experiments |
| `/ab vercel` | Setup Vercel feature flags |
| `/ab growthbook` | Setup GrowthBook |
| `/ab stats` | Calculate sample size and significance |
| `/ab template` | Get test planning template |
