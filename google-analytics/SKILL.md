---
name: google-analytics
description: Full lifecycle Google Analytics 4 (GA4) management — creating properties, configuring data streams, custom events, conversions, audiences, custom dimensions, and reporting. Use when the user mentions "GA4," "Google Analytics," "GA4 property," "create GA4," "configure analytics," "GA4 conversions," "GA4 audiences," "GA4 custom dimensions," "GA4 reporting," "analytics property setup," "GA4 debug," or "measurement ID." Uses browser automation tools to configure GA4 directly in the Google Analytics UI.
---

# Google Analytics 4

Expert guide for managing GA4 properties end-to-end — from property creation through reporting and optimization. Leverages browser automation tools (Playwright, Chrome) to configure GA4 directly in the Google Analytics admin UI, alongside code-level gtag.js implementation.

## Browser Tools

Use available browser automation tools to interact with the GA4 interface at `https://analytics.google.com`. Key operations:

- Create properties and data streams
- Configure enhanced measurement
- Mark events as conversions
- Create custom dimensions and metrics
- Build audiences
- Set up explorations and reports
- Link to Google Ads, Search Console, BigQuery

Always confirm the correct GA4 account and property before making changes. Take screenshots after key configuration steps.

---

## Initial Assessment

Before configuring GA4, understand:

1. **What decisions will this data inform?** — Track for decisions, not vanity metrics
2. **Current state** — Existing GA4 property? Universal Analytics migration?
3. **Key conversions** — What user actions represent value?
4. **Tech stack** — GTM or gtag.js? SPA or traditional? Consent requirements?
5. **Data retention** — 2 months (default) or 14 months?

---

## Property Setup (Browser Automation)

### Create a New GA4 Property

1. Navigate to `https://analytics.google.com` > Admin
2. Click "Create Property"
3. Enter property name, timezone, currency
4. Add a Web data stream with the site URL
5. Copy the Measurement ID (`G-XXXXXXXX`)

### Essential Configuration

After property creation, configure via Admin:

| Setting | Location | Recommended |
|---------|----------|-------------|
| Data retention | Data Settings > Data Retention | 14 months |
| Google Signals | Data Settings > Data Collection | Enable (if consent-compliant) |
| Internal traffic filter | Data Streams > Configure tag > Internal traffic | Define IP ranges |
| Cross-domain tracking | Data Streams > Configure tag > Domains | Add all domains |
| Referral exclusions | Data Streams > Configure tag > Unwanted referrals | Payment providers, auth redirects |
| Enhanced measurement | Data Streams > Enhanced measurement | Enable all relevant |

### Enhanced Measurement Events

| Event | Tracks | Toggle |
|-------|--------|--------|
| page_view | Page loads | Always on |
| scroll | 90% scroll depth | On |
| outbound_click | External link clicks | On |
| site_search | Search queries | On (configure parameter) |
| video_engagement | YouTube plays | On |
| file_download | PDF, doc downloads | On |
| form_interaction | Form starts/submits | On |

---

## Implementation

### gtag.js (Direct)

Install in `<head>`:

```html
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXX');
</script>
```

### Custom Events

```javascript
gtag('event', 'signup_completed', {
  method: 'email',
  plan: 'free',
  lead_source: 'warm_referral'
});
```

### User Properties

```javascript
gtag('set', 'user_properties', {
  user_type: 'premium',
  plan_name: 'pro',
  account_age_days: 365
});
```

### User ID (Logged-in Users)

```javascript
gtag('config', 'G-XXXXXXXX', { user_id: 'USER_ID' });
```

### Next.js / React Integration

For SPA frameworks, see [references/spa-implementation.md](references/spa-implementation.md).

---

## Conversions

### Setting Up Conversions (Browser Automation)

1. Navigate to Admin > Events
2. Find the event to mark as conversion
3. Toggle the "Mark as conversion" switch
4. Configure counting method:
   - **Once per session** — Leads, signups (prevents duplicate counting)
   - **Every event** — Purchases, transactions

### Key Conversions to Configure

| Conversion | Event | Counting | Value |
|------------|-------|----------|-------|
| Signup | `signup_completed` | Once per session | - |
| Purchase | `purchase` | Every event | Dynamic (`value` param) |
| Demo request | `demo_requested` | Once per session | - |
| Form submission | `form_submitted` | Once per session | - |

### Import to Google Ads

Admin > Product links > Google Ads links > Link account. Then import conversions in Google Ads for bidding optimization.

---

## Custom Dimensions and Metrics

### Creating Custom Dimensions (Browser Automation)

Navigate to Admin > Data display > Custom definitions.

| Dimension | Scope | Parameter | Use Case |
|-----------|-------|-----------|----------|
| User Type | User | `user_type` | Segment by plan tier |
| Lead Source | Event | `lead_source` | Attribution analysis |
| Lead Warmth | Event | `lead_warmth` | Warm vs. cold analysis |
| Content Author | Event | `author` | Blog performance |
| Feature Name | Event | `feature_name` | Product usage |

**Important:** Custom dimension parameter names must exactly match the event parameter names sent via gtag/dataLayer.

### Limits

- Event-scoped: 50 custom dimensions, 50 custom metrics
- User-scoped: 25 custom dimensions

---

## Audiences

### Creating Audiences (Browser Automation)

Navigate to Admin > Data display > Audiences.

### Useful Audience Definitions

| Audience | Conditions | Use Case |
|----------|-----------|----------|
| High-intent visitors | Viewed pricing page in last 7 days, no conversion | Remarketing |
| Engaged users | 3+ sessions or 5+ min engagement | Lookalike targeting |
| Trial users | `user_type` = trial, signed up in last 14 days | Nurture campaigns |
| Churned users | `subscription_cancelled` event in last 30 days | Win-back campaigns |
| Power users | 10+ feature_used events in last 7 days | Upsell campaigns |

### Export to Google Ads

Audiences auto-sync when Google Ads is linked. Use for remarketing and similar audience targeting.

---

## Debugging

### DebugView (Browser Automation)

1. Enable debug mode: add `?debug_mode=true` to URL, or use GA Debugger Chrome extension
2. Navigate to Reports > Configure > DebugView in GA4 UI
3. Inspect events in real-time: event names, parameters, user properties

### Real-Time Reports

Check Reports > Real-time for events within the last 30 minutes. Useful for verifying implementation without debug mode.

### Common Issues

| Problem | Check |
|---------|-------|
| Events not appearing | DebugView first; verify gtag/GTM firing; check filters |
| Parameter values missing | Custom dimension not created; parameter name mismatch |
| Conversions not counting | Event not marked as conversion; counting method wrong |
| Data processing delay | Standard reports take 24-48 hours |
| Inflated sessions | Check referral exclusions; cross-domain config |

---

## Reporting and Explorations

### Standard Reports

Navigate through the left sidebar. Key reports:

- **Acquisition** — Where users come from (source/medium)
- **Engagement** — Events, pages, conversions
- **Monetization** — Revenue, purchases, e-commerce
- **Retention** — Returning users, cohort analysis

### Explorations (Advanced Analysis)

Navigate to Explore > Create new exploration:

- **Free-form** — Custom tables and charts
- **Funnel exploration** — Conversion funnel analysis
- **Path exploration** — User journey mapping
- **Segment overlap** — Compare audience segments
- **Cohort exploration** — Retention by cohort

For detailed exploration recipes, see [references/exploration-recipes.md](references/exploration-recipes.md).

---

## Auditing an Existing GA4 Property

When asked to audit a GA4 property:

1. **Open the property** via browser automation
2. **Check configuration:**
   - Data retention set to 14 months
   - Enhanced measurement enabled
   - Internal traffic filtered
   - Cross-domain tracking (if applicable)
3. **Review events** — Custom events firing correctly, no duplicates
4. **Review conversions** — Key actions marked, counting methods correct
5. **Check custom dimensions** — All needed dimensions created, parameter names match
6. **Review audiences** — Relevant audiences defined, syncing to Ads
7. **Check integrations** — Google Ads linked, Search Console connected

---

## Privacy and Consent

### Google Consent Mode v2

Required for EU/EEA compliance:

```javascript
gtag('consent', 'default', {
  'analytics_storage': 'denied',
  'ad_storage': 'denied',
  'ad_user_data': 'denied',
  'ad_personalization': 'denied'
});
```

GA4 uses behavioral modeling to fill gaps when consent is denied.

### Data Deletion Requests

Admin > Data Settings > Data Deletion Requests. Handles GDPR right-to-erasure.

---

## Additional Resources

### Reference Files

- **[references/spa-implementation.md](references/spa-implementation.md)** — Next.js, React, and SPA-specific GA4 implementation patterns
- **[references/exploration-recipes.md](references/exploration-recipes.md)** — Pre-built exploration templates for common marketing analysis
- **[references/ecommerce-tracking.md](references/ecommerce-tracking.md)** — Complete GA4 e-commerce implementation (view_item through purchase)

### Related Skills

- **analytics-tracking** — Measurement strategy, tracking plans, event naming
- **google-tag-manager** — GTM container setup for GA4
- **google-looker-studio** — Build dashboards from GA4 data
- **integration-testing** — Verify GA4 fires on live pages
