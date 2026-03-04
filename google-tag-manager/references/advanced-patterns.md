# Advanced GTM Patterns

Advanced configuration patterns for Google Tag Manager.

## Contents
- Tag Sequencing
- Exception Handling
- Regex Tables and Lookup Tables
- Cross-Domain Tracking
- Server-Side GTM
- Custom Templates
- GTM API Automation

---

## Tag Sequencing

### Setup Tags and Cleanup Tags

Configure in Tag > Advanced Settings > Tag Sequencing.

**Setup tags** fire before the main tag:
- GA4 config tag before GA4 event tags
- Pixel init before pixel events
- Data enrichment before tracking

**Cleanup tags** fire after the main tag:
- Reset data layer values
- Clear ecommerce objects
- Log to console for debugging

### Firing Priority

When multiple tags fire on the same trigger, control order with Tag Firing Priority (0 = lowest):

| Priority | Tag Type | Example |
|----------|----------|---------|
| 100 | Consent initialization | Consent Mode default |
| 90 | Analytics config | GA4 Configuration |
| 80 | Pixel initialization | Meta Pixel base |
| 50 | Event tracking | GA4 events, pixel events |
| 10 | Utilities | Debugging, data layer cleanup |

---

## Exception Handling

### Trigger Exceptions

Prevent tags from firing in specific conditions:

**Exclude internal traffic:**
- Create trigger: Page View where `{{IP Address}}` matches internal IPs
- Add as exception to all tracking tags

**Exclude staging/dev environments:**
- Create trigger: Page View where `{{Page Hostname}}` does not contain production domain
- Add as exception to all tags

**Exclude specific pages:**
- Create trigger: Page View where `{{Page Path}}` matches `/admin/*` or `/preview/*`
- Add as exception to public-facing tags

### Error Handling in Custom HTML

```html
<script>
(function() {
  try {
    // Your tracking code here
    fbq('track', 'Purchase', {value: {{DL - value}}});
  } catch(e) {
    console.warn('GTM: Meta pixel error', e.message);
  }
})();
</script>
```

---

## Regex Tables and Lookup Tables

### Regex Table Variable

Map URL patterns to content groups:

| Pattern | Output |
|---------|--------|
| `/blog/.*` | Blog |
| `/products/.*` | Products |
| `/pricing` | Pricing |
| `/about\|/team\|/contact` | Company |
| `.*` | Other |

### Lookup Table Variable

Map exact values:

| Input | Output |
|-------|--------|
| `google` | Google |
| `bing` | Bing |
| `facebook` | Meta |
| `linkedin` | LinkedIn |

### Use Cases

- **Content grouping** — Map URLs to content categories
- **Channel mapping** — Normalize traffic source names
- **Event categorization** — Map raw events to categories
- **Dynamic tag configuration** — Select pixel IDs by domain

---

## Cross-Domain Tracking

### GA4 Cross-Domain Setup via GTM

1. GA4 Configuration Tag > Fields to Set
2. Add: `linker` > `{"domains": ["domain1.com", "domain2.com"]}`

Or configure in GA4 Admin > Data Streams > Configure tag settings > Configure your domains.

### Data Layer Persistence Across Domains

Pass critical data via URL parameters or cookies:

```javascript
// On source domain
function() {
  var data = {
    lead_source: {{DL - lead_source}},
    campaign: {{DL - campaign}}
  };
  return encodeURIComponent(JSON.stringify(data));
}
```

---

## Server-Side GTM

### When to Use

- Privacy-sensitive environments requiring server-side processing
- First-party data collection (bypass ad blockers)
- Advanced data transformation before sending to vendors
- Reducing client-side JavaScript for performance

### Architecture

```
Browser → Client-side GTM → Server-side GTM container → Vendor endpoints
                                    ↓
                              Data transformation
                              PII stripping
                              Enrichment
```

### Setup

1. Create a Server container in GTM
2. Deploy to Google Cloud (App Engine or Cloud Run)
3. Configure client-side container to send to server endpoint
4. Set up server-side tags to forward to vendors

### Key Server-Side Tags

- GA4 (server-side) — Forward to Google Analytics
- Facebook Conversions API — Server-side Meta events
- HTTP Request — Forward to any endpoint

---

## Custom Templates

### When to Build Custom Templates

- Standardize tag configurations across team members
- Enforce naming conventions and required fields
- Simplify complex pixel implementations
- Create reusable components

### Template Structure

```javascript
// Template fields (user-facing config)
const sendPixelId = data.pixelId;
const eventName = data.eventName;

// Tag code
const injectScript = require('injectScript');
const callInWindow = require('callInWindow');

injectScript('https://pixel.example.com/track.js', function() {
  callInWindow('trackEvent', eventName, {pixelId: sendPixelId});
  data.gtmOnSuccess();
}, data.gtmOnFailure);
```

### Community Template Gallery

Check the GTM Template Gallery for pre-built templates before creating custom ones. Available for most major platforms.

---

## GTM API Automation

### Use Cases

- Bulk create/update tags across multiple containers
- Audit containers programmatically
- Sync tag configurations between environments
- Automated testing of container configurations

### API Endpoints

| Endpoint | Purpose |
|----------|---------|
| `tagmanager.accounts.containers.list` | List containers |
| `tagmanager.accounts.containers.workspaces.tags.list` | List tags |
| `tagmanager.accounts.containers.workspaces.triggers.list` | List triggers |
| `tagmanager.accounts.containers.workspaces.variables.list` | List variables |
| `tagmanager.accounts.containers.versions.publish` | Publish version |

### Authentication

Use OAuth 2.0 with the Tag Manager API scope:
`https://www.googleapis.com/auth/tagmanager.edit.containers`

---

## Performance Optimization

### Reduce Container Size

- Remove unused tags, triggers, and variables
- Consolidate similar tags where possible
- Use built-in tag types instead of Custom HTML
- Minimize custom JavaScript variable complexity

### Loading Strategy

- Load GTM asynchronously (default)
- Consider `defer` for non-critical containers
- Use trigger firing options (Once per event/page/element)
- Implement tag loading priorities

### Monitoring

- GTM Container Size: Keep under 200KB
- Tag firing time: Monitor in Preview mode
- Page performance: Check Core Web Vitals impact
- Error tracking: Monitor console errors from tags
