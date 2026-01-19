# Google Analytics Setup Skill

When the user invokes `/ga` or asks about Google Analytics configuration, event tracking, or GA4 setup, follow this workflow.

**Note:** All sites use Google Analytics (GA4) and Google Search Console for analytics and SEO monitoring.

---

## Required Context Files

**Must read before execution:**
- `/business_os/config/context.md` - Analytics preferences (GA4, PostHog)
- `/business_os/execution/current_project/project_brief.md` - What events matter
- `/business_os/execution/current_project/tech_stack.md` - Frontend framework
- `/business_os/execution/current_project/deployment_info.md` - Production URL

**Should read if relevant:**
- `/business_os/config/goals.md` - Key metrics to track
- `/business_os/strategy/hypotheses_tracker.md` - What to measure

**Should write to:**
- `/business_os/execution/current_project/tech_stack.md` - Add analytics tools
- `/business_os/execution/current_project/deployment_info.md` - Add GA property ID
- `/business_os/meta/system_log.md` - Log analytics setup

**Example:**
When `google-analytics-setup.md` skill runs, it should:
1. Read project_brief.md to understand key user actions
2. Read goals.md to know what conversions to track
3. Set up GA4 with proper events for signup, activation, purchase
4. Update tech_stack.md with GA4 configuration
5. Update deployment_info.md with GA4 property info
6. Document custom events in project docs

---

## Google Search Console Integration (`/ga search-console`)

### Link GA4 to Search Console

1. Open GA4 property
2. Admin → Product Links → Search Console Links
3. Click "Link"
4. Select Search Console property
5. Choose Web Stream
6. Submit

### Access Search Console Data in GA4

Reports → Acquisition → Acquisition overview → View Google organic search queries

### Search Console Key Reports

| Report | Purpose |
|--------|---------|
| Performance | Clicks, impressions, CTR, position |
| Coverage | Indexing status, errors |
| Sitemaps | Sitemap submission status |
| Core Web Vitals | Page experience metrics |

### Browser Automation for Search Console

```
1. Navigate to https://search.google.com/search-console
2. Login with Google account
3. Select property (flopost.io, closie.app, etc.)
4. View Performance, Coverage, or other reports
```

---

## 1. GA4 Initial Setup (`/ga setup`)

### Step 1: Create GA4 Property

1. Go to [analytics.google.com](https://analytics.google.com)
2. Admin → Create Property
3. Enter property name
4. Select reporting time zone and currency
5. Choose business objectives
6. Create Web data stream
7. Copy Measurement ID (G-XXXXXXXXXX)

### Step 2: Install on Website

**Option A: Next.js with @next/third-parties (Recommended)**
```bash
npm install @next/third-parties
```

```tsx
// app/layout.tsx
import { GoogleAnalytics } from '@next/third-parties/google'

export default function RootLayout({ children }) {
  return (
    <html>
      <body>{children}</body>
      <GoogleAnalytics gaId="G-XXXXXXXXXX" />
    </html>
  )
}
```

**Option B: React with react-ga4**
```bash
npm install react-ga4
```

```tsx
// lib/analytics.ts
import ReactGA from 'react-ga4'

export const initGA = () => {
  ReactGA.initialize(process.env.NEXT_PUBLIC_GA_ID!)
}

export const logPageView = (path: string) => {
  ReactGA.send({ hitType: 'pageview', page: path })
}

export const logEvent = (category: string, action: string, label?: string) => {
  ReactGA.event({ category, action, label })
}
```

```tsx
// app/layout.tsx or _app.tsx
import { useEffect } from 'react'
import { usePathname } from 'next/navigation'
import { initGA, logPageView } from '@/lib/analytics'

export default function RootLayout({ children }) {
  const pathname = usePathname()

  useEffect(() => {
    initGA()
  }, [])

  useEffect(() => {
    logPageView(pathname)
  }, [pathname])

  return <>{children}</>
}
```

**Option C: Direct gtag.js (Any framework)**
```html
<!-- Add to <head> -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### Environment Variables
```env
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX
```

---

## 2. Event Tracking (`/ga events`)

### GA4 Event Model
GA4 uses an event-based model. Every interaction is an event with parameters.

### Automatically Collected Events
These are tracked by default:
- `page_view` - Page loads
- `scroll` - 90% scroll depth
- `click` - Outbound clicks
- `view_search_results` - Site search
- `file_download` - File downloads
- `video_start`, `video_progress`, `video_complete` - Embedded videos

### Recommended Events (E-commerce)
```typescript
// View item
gtag('event', 'view_item', {
  currency: 'USD',
  value: 29.99,
  items: [{
    item_id: 'SKU_123',
    item_name: 'Product Name',
    price: 29.99,
    quantity: 1
  }]
})

// Add to cart
gtag('event', 'add_to_cart', {
  currency: 'USD',
  value: 29.99,
  items: [{ item_id: 'SKU_123', item_name: 'Product Name', price: 29.99, quantity: 1 }]
})

// Begin checkout
gtag('event', 'begin_checkout', {
  currency: 'USD',
  value: 59.98,
  items: [...]
})

// Purchase
gtag('event', 'purchase', {
  transaction_id: 'T_12345',
  value: 59.98,
  currency: 'USD',
  tax: 4.90,
  shipping: 5.99,
  items: [...]
})
```

### Recommended Events (SaaS/Engagement)
```typescript
// Sign up
gtag('event', 'sign_up', {
  method: 'email' // or 'google', 'github'
})

// Login
gtag('event', 'login', {
  method: 'email'
})

// Share
gtag('event', 'share', {
  method: 'twitter',
  content_type: 'article',
  item_id: 'article_123'
})

// Generate lead
gtag('event', 'generate_lead', {
  currency: 'USD',
  value: 100 // estimated lead value
})
```

### Custom Events
```typescript
// Define custom event
gtag('event', 'feature_used', {
  feature_name: 'export_csv',
  user_plan: 'pro',
  usage_count: 5
})

// CTA clicked
gtag('event', 'cta_clicked', {
  cta_location: 'hero',
  cta_text: 'Start Free Trial',
  page_path: window.location.pathname
})

// Error occurred
gtag('event', 'error', {
  error_type: 'api_error',
  error_message: 'Payment failed',
  page_path: window.location.pathname
})
```

### Event Tracking Helper
```typescript
// lib/analytics.ts
type EventParams = Record<string, string | number | boolean>

export const trackEvent = (eventName: string, params?: EventParams) => {
  if (typeof window !== 'undefined' && window.gtag) {
    window.gtag('event', eventName, params)
  }
}

// Usage
trackEvent('button_click', { button_name: 'subscribe', location: 'footer' })
trackEvent('form_submit', { form_name: 'contact', success: true })
trackEvent('feature_used', { feature: 'dark_mode', enabled: true })
```

---

## 3. Conversion Tracking (`/ga conversions`)

### Mark Events as Conversions

1. Admin → Events → Existing events
2. Toggle "Mark as conversion" for important events

### Key Conversions to Track

| Conversion | Event Name | When to Track |
|------------|------------|---------------|
| Sign up | `sign_up` | Account created |
| Trial start | `begin_checkout` or custom | Trial activated |
| Purchase | `purchase` | Payment successful |
| Lead | `generate_lead` | Contact form submitted |
| Activation | Custom `user_activated` | Key action completed |

### Set Up Conversion Values
```typescript
// Track conversion with value
gtag('event', 'purchase', {
  transaction_id: order.id,
  value: order.total,
  currency: 'USD'
})

// Custom conversion with value
gtag('event', 'trial_started', {
  value: 49, // Expected LTV
  currency: 'USD'
})
```

---

## 4. User Properties (`/ga users`)

### Set User Properties
```typescript
// Set user ID (for cross-device tracking)
gtag('config', 'G-XXXXXXXXXX', {
  user_id: user.id
})

// Set user properties
gtag('set', 'user_properties', {
  user_plan: 'pro',
  signup_date: '2024-01-15',
  company_size: '10-50',
  industry: 'technology'
})
```

### User Properties for SaaS
```typescript
// When user logs in or updates
gtag('set', 'user_properties', {
  user_plan: subscription.plan,        // free, pro, enterprise
  user_role: user.role,                // admin, member
  account_age_days: calculateDays(user.createdAt),
  feature_flags: user.enabledFeatures.join(','),
  mrr_tier: getMRRTier(subscription.mrr) // 0, 1-50, 50-200, 200+
})
```

---

## 5. Debug Mode (`/ga debug`)

### Enable Debug Mode

**Chrome Extension:**
Install [Google Analytics Debugger](https://chrome.google.com/webstore/detail/google-analytics-debugger/jnkmfdileelhofjcijamephohjechhna)

**URL Parameter:**
Add `?debug_mode=true` to URL

**Code:**
```typescript
gtag('config', 'G-XXXXXXXXXX', {
  debug_mode: true
})
```

### DebugView in GA4
1. Admin → DebugView
2. Shows real-time events from debug sessions
3. Use to verify events are firing correctly

### Common Issues

| Issue | Solution |
|-------|----------|
| Events not showing | Check ad blocker, verify GA ID |
| Duplicate events | Ensure gtag only loads once |
| Wrong page paths | Check SPA navigation tracking |
| Missing parameters | Verify parameter names match schema |

---

## 6. Privacy & Consent (`/ga consent`)

### Consent Mode (GDPR Compliance)
```typescript
// Default: deny analytics until consent
gtag('consent', 'default', {
  analytics_storage: 'denied',
  ad_storage: 'denied'
})

// When user accepts cookies
const acceptCookies = () => {
  gtag('consent', 'update', {
    analytics_storage: 'granted',
    ad_storage: 'granted'
  })
}

// When user declines
const declineCookies = () => {
  gtag('consent', 'update', {
    analytics_storage: 'denied',
    ad_storage: 'denied'
  })
}
```

### Anonymize IP (Built into GA4)
GA4 does not log IP addresses by default. No additional configuration needed.

---

## 7. Quick Setup Checklist

```markdown
## GA4 Setup Checklist

### Initial Setup
- [ ] GA4 property created
- [ ] Measurement ID obtained
- [ ] Tracking code installed
- [ ] Test event firing (DebugView)
- [ ] Page views tracking verified

### Events
- [ ] Key events identified
- [ ] Custom events implemented
- [ ] Conversions marked
- [ ] Values assigned to conversions

### Users
- [ ] User ID tracking enabled (if applicable)
- [ ] User properties defined
- [ ] Audience segments created

### Privacy
- [ ] Cookie consent implemented
- [ ] Consent mode configured
- [ ] Privacy policy updated

### Verification
- [ ] Real-time report showing data
- [ ] DebugView showing events
- [ ] No console errors
```

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/ga setup` | Initial GA4 setup walkthrough |
| `/ga events` | Implement event tracking |
| `/ga conversions` | Set up conversion tracking |
| `/ga users` | Configure user properties |
| `/ga debug` | Debug event tracking |
| `/ga consent` | Implement consent mode |
| `/ga search-console` | Google Search Console integration |
