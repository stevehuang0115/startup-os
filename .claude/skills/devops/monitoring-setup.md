# Monitoring Setup Skill

When the user invokes `/monitor` or asks about error tracking, uptime monitoring, or observability, follow the appropriate workflow.

---

## Required Context Files

**Must read before execution:**
- `/business_os/config/context.md` - Tech stack preferences
- `/business_os/config/constraints.md` - Budget limits (prefer free tiers)
- `/business_os/execution/current_project/tech_stack.md` - Current tech stack
- `/business_os/execution/current_project/deployment_info.md` - Where app is deployed

**Should read if relevant:**
- `/business_os/execution/current_project/bugs.md` - Known issues to monitor

**Should write to:**
- `/business_os/execution/current_project/tech_stack.md` - Add monitoring tools
- `/business_os/execution/current_project/deployment_info.md` - Add monitoring URLs
- `/business_os/meta/system_log.md` - Log monitoring setup

**Example:**
When `monitoring-setup.md` skill runs, it should:
1. Read constraints.md to prefer free tiers (Sentry, BetterStack)
2. Read tech_stack.md to know what framework (Next.js, Node, etc.)
3. Read deployment_info.md for production URL
4. Set up error tracking (Sentry) and uptime monitoring
5. Update tech_stack.md with monitoring tools
6. Log setup to system_log.md

---

## Monitoring Stack Recommendations

| Tool | Purpose | Free Tier | Best For |
|------|---------|-----------|----------|
| **Sentry** | Error tracking | 5K errors/mo | All apps |
| **LogSnag** | Event tracking | 1K events/mo | Startups |
| **BetterStack** | Uptime + Logs | 10 monitors | All-in-one |
| **Axiom** | Logs + Traces | 500GB ingest/mo | High volume |
| **Highlight.io** | Session replay + Errors | 500 sessions/mo | Frontend |
| **Checkly** | Synthetic monitoring | 5 checks | API monitoring |

---

## 1. Error Tracking with Sentry (`/monitor sentry`)

### Initial Setup

**Step 1: Create Project**
1. Go to [sentry.io](https://sentry.io)
2. Create new project
3. Select platform (Next.js, Node.js, React, etc.)
4. Copy DSN

**Step 2: Install SDK**

**Next.js:**
```bash
npx @sentry/wizard@latest -i nextjs
```

**React:**
```bash
npm install @sentry/react
```

**Node.js:**
```bash
npm install @sentry/node
```

### Configuration

**Next.js (sentry.client.config.ts):**
```typescript
import * as Sentry from '@sentry/nextjs'

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment: process.env.NODE_ENV,

  // Performance Monitoring
  tracesSampleRate: 1.0, // Capture 100% of transactions (reduce in production)

  // Session Replay
  replaysSessionSampleRate: 0.1, // 10% of sessions
  replaysOnErrorSampleRate: 1.0, // 100% on error

  integrations: [
    Sentry.replayIntegration(),
  ],
})
```

**Node.js/Express:**
```typescript
import * as Sentry from '@sentry/node'
import express from 'express'

const app = express()

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 1.0,
})

// RequestHandler creates a separate execution context
app.use(Sentry.Handlers.requestHandler())

// Your routes here
app.get('/', (req, res) => {
  res.send('Hello')
})

// ErrorHandler must be before any other error middleware
app.use(Sentry.Handlers.errorHandler())
```

### Environment Variables
```env
SENTRY_DSN=https://xxx@xxx.ingest.sentry.io/xxx
NEXT_PUBLIC_SENTRY_DSN=https://xxx@xxx.ingest.sentry.io/xxx
SENTRY_AUTH_TOKEN=sntrys_xxx  # For source maps
```

### Manual Error Capture
```typescript
import * as Sentry from '@sentry/nextjs'

// Capture exception
try {
  riskyOperation()
} catch (error) {
  Sentry.captureException(error, {
    tags: { feature: 'checkout' },
    extra: { userId: user.id }
  })
}

// Capture message
Sentry.captureMessage('User completed onboarding', 'info')

// Set user context
Sentry.setUser({
  id: user.id,
  email: user.email,
  username: user.username
})

// Add breadcrumb
Sentry.addBreadcrumb({
  category: 'auth',
  message: 'User logged in',
  level: 'info'
})
```

### Source Maps (for readable stack traces)
```bash
# Add to build script
sentry-cli releases new $VERSION
sentry-cli releases files $VERSION upload-sourcemaps ./dist
sentry-cli releases finalize $VERSION
```

---

## 2. Uptime Monitoring (`/monitor uptime`)

### Option A: BetterStack (Recommended)

**Step 1: Create Monitor**
1. Go to [betterstack.com](https://betterstack.com)
2. Create new monitor
3. Add your URL
4. Configure check interval (1-5 minutes)

**Step 2: Configure Alerts**
```
Alerting → Create Escalation Policy
  → Add email notification
  → Add Slack/Discord webhook (optional)
  → Add SMS for critical (optional)
```

**Step 3: Status Page (Optional)**
```
Status Pages → Create
  → Add monitors to display
  → Customize subdomain: status.yourdomain.com
  → Add custom domain (CNAME)
```

### Option B: Checkly (API Monitoring)

**Step 1: Create Check**
```javascript
// checkly.config.js
const { defineConfig } = require('checkly')

module.exports = defineConfig({
  projectName: 'My App',
  checks: {
    frequency: 5, // minutes
    locations: ['us-east-1', 'eu-west-1'],
  },
})
```

**Step 2: API Check**
```javascript
// __checks__/api.check.js
const { ApiCheck, AssertionBuilder } = require('checkly/constructs')

new ApiCheck('api-health', {
  name: 'API Health Check',
  request: {
    url: 'https://api.yourdomain.com/health',
    method: 'GET',
    assertions: [
      AssertionBuilder.statusCode().equals(200),
      AssertionBuilder.jsonBody('$.status').equals('ok'),
    ],
  },
})
```

**Step 3: Browser Check**
```javascript
// __checks__/homepage.check.js
const { BrowserCheck } = require('checkly/constructs')
const { test, expect } = require('@playwright/test')

new BrowserCheck('homepage', {
  name: 'Homepage loads',
  code: {
    content: `
      test('homepage', async ({ page }) => {
        await page.goto('https://yourdomain.com')
        await expect(page.locator('h1')).toBeVisible()
      })
    `,
  },
})
```

### Option C: Simple Health Endpoint

**Create Health Check Endpoint:**
```typescript
// pages/api/health.ts (Next.js)
import type { NextApiRequest, NextApiResponse } from 'next'
import { prisma } from '@/lib/prisma'

export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse
) {
  try {
    // Check database connection
    await prisma.$queryRaw`SELECT 1`

    res.status(200).json({
      status: 'ok',
      timestamp: new Date().toISOString(),
      checks: {
        database: 'ok',
      }
    })
  } catch (error) {
    res.status(503).json({
      status: 'error',
      timestamp: new Date().toISOString(),
      checks: {
        database: 'failed',
      }
    })
  }
}
```

---

## 3. Event Tracking (`/monitor events`)

### LogSnag (Simple Event Tracking)

**Install:**
```bash
npm install logsnag
```

**Configure:**
```typescript
import { LogSnag } from 'logsnag'

const logsnag = new LogSnag({
  token: process.env.LOGSNAG_TOKEN!,
  project: 'my-app',
})

// Track event
await logsnag.track({
  channel: 'sales',
  event: 'New Subscription',
  user_id: user.id,
  icon: '💰',
  notify: true,
  tags: {
    plan: 'pro',
    mrr: 49,
  },
})

// Track insight (metrics)
await logsnag.insight.track({
  title: 'MRR',
  value: 4900,
  icon: '💵',
})
```

### Key Events to Track
```typescript
// User lifecycle
logsnag.track({ channel: 'users', event: 'User Signed Up' })
logsnag.track({ channel: 'users', event: 'User Activated' })
logsnag.track({ channel: 'users', event: 'User Churned' })

// Revenue
logsnag.track({ channel: 'revenue', event: 'New Subscription', tags: { plan, mrr } })
logsnag.track({ channel: 'revenue', event: 'Upgrade', tags: { from, to } })
logsnag.track({ channel: 'revenue', event: 'Cancellation' })

// Product
logsnag.track({ channel: 'product', event: 'Feature Used', tags: { feature } })
logsnag.track({ channel: 'errors', event: 'Critical Error', notify: true })
```

---

## 4. Logging (`/monitor logs`)

### Axiom (Recommended for Vercel/Next.js)

**Install:**
```bash
npm install @axiomhq/winston  # or @axiomhq/pino
```

**Configure with Winston:**
```typescript
import winston from 'winston'
import { WinstonTransport as AxiomTransport } from '@axiomhq/winston'

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [
    new AxiomTransport({
      dataset: process.env.AXIOM_DATASET,
      token: process.env.AXIOM_TOKEN,
    }),
    new winston.transports.Console(),
  ],
})

// Usage
logger.info('User action', { userId: '123', action: 'login' })
logger.error('Payment failed', { error: err.message, userId: '123' })
```

### Structured Logging Best Practices
```typescript
// Good: Structured with context
logger.info('Order completed', {
  orderId: order.id,
  userId: user.id,
  amount: order.total,
  items: order.items.length,
  duration_ms: Date.now() - startTime
})

// Bad: Unstructured
logger.info(`Order ${orderId} completed for user ${userId} with ${items} items`)
```

---

## 5. Quick Setup Checklist

```markdown
## Monitoring Checklist

### Error Tracking
- [ ] Sentry project created
- [ ] SDK installed and configured
- [ ] Source maps uploaded
- [ ] Alert rules configured
- [ ] User context being set

### Uptime Monitoring
- [ ] Health endpoint created
- [ ] Monitor configured (BetterStack/Checkly)
- [ ] Alert escalation policy set
- [ ] Status page created (optional)

### Event Tracking
- [ ] Key business events identified
- [ ] LogSnag/Posthog configured
- [ ] Notifications for critical events

### Logging
- [ ] Structured logging implemented
- [ ] Log aggregation service connected
- [ ] Log retention policy defined
```

---

## 6. Alert Configuration Best Practices

### Alert Levels
| Level | Response Time | Examples |
|-------|---------------|----------|
| Critical | Immediate (page) | Site down, payment failures |
| High | < 1 hour | Error rate spike, slow response |
| Medium | < 4 hours | Elevated errors, degraded performance |
| Low | Next business day | Minor issues, warnings |

### Alert Fatigue Prevention
- Only alert on actionable issues
- Set appropriate thresholds (not first error, but error rate)
- Use anomaly detection vs static thresholds
- Route alerts to correct team/channel

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/monitor sentry` | Setup Sentry error tracking |
| `/monitor uptime` | Setup uptime monitoring |
| `/monitor events` | Setup event tracking |
| `/monitor logs` | Setup log aggregation |
| `/monitor health` | Create health check endpoint |
| `/monitor status` | Create public status page |
