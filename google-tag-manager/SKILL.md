---
name: google-tag-manager
description: Full lifecycle Google Tag Manager management — creating containers, configuring tags/triggers/variables, data layer implementation, debugging, and publishing. Use when the user mentions "GTM," "Google Tag Manager," "tag manager container," "create a GTM tag," "add a trigger," "data layer," "GTM preview mode," "publish GTM," "GTM audit," "tag management," or "container setup." Uses browser automation tools to configure GTM directly in the Google UI.
---

# Google Tag Manager

Expert guide for managing Google Tag Manager containers end-to-end — from initial setup through ongoing maintenance. Leverages browser automation tools (Playwright, Chrome) to configure GTM directly in the Google UI, alongside code-level data layer implementation.

## Browser Tools

Use available browser automation tools to interact with the GTM interface at `https://tagmanager.google.com`. Key operations:

- Navigate to GTM workspace
- Create and configure tags, triggers, and variables
- Use Preview mode to debug
- Publish container versions
- Manage workspaces

Always confirm the correct GTM account and container before making changes. Take screenshots after key configuration steps for verification.

---

## Initial Assessment

Before configuring GTM, understand:

1. **What needs tracking?** — List all events, conversions, and pixels required
2. **Current state** — Does a container exist? What's already configured?
3. **Tech stack** — SPA vs. MPA? React/Next.js? Consent requirements?
4. **Who manages it?** — Marketing team, dev team, or both?

---

## Container Architecture

### Naming Conventions

Use consistent prefixes for all container elements:

| Element | Format | Example |
|---------|--------|---------|
| Tags | `[Platform] - [Type] - [Detail]` | `GA4 - Event - Signup Completed` |
| Triggers | `[Type] - [Description]` | `Click - CTA Hero Button` |
| Variables | `[Type] - [Name]` | `DL - user_id`, `JS - Timestamp` |
| Folders | `[Platform/Purpose]` | `GA4`, `Meta`, `Consent` |

### Folder Organization

Organize tags into folders by platform or purpose:
- **GA4** — All Google Analytics tags
- **Meta** — Facebook/Instagram pixel tags
- **Google Ads** — Conversion and remarketing tags
- **Consent** — Consent management tags
- **Utilities** — Helper tags (data layer pushes, debugging)

---

## Data Layer Implementation

### Initialization

Place before the GTM container snippet in `<head>`:

```javascript
window.dataLayer = window.dataLayer || [];
```

### Event Push Pattern

```javascript
dataLayer.push({
  'event': 'event_name',
  'parameter_1': 'value_1',
  'parameter_2': 'value_2'
});
```

### E-commerce Data Layer

Always clear ecommerce object before pushing:

```javascript
dataLayer.push({ ecommerce: null });
dataLayer.push({
  'event': 'purchase',
  'ecommerce': {
    'transaction_id': 'T12345',
    'value': 99.99,
    'currency': 'USD',
    'items': [{ 'item_id': 'SKU123', 'item_name': 'Product', 'price': 99.99, 'quantity': 1 }]
  }
});
```

### SPA / Next.js Considerations

For single-page applications, fire virtual pageviews on route changes:

```javascript
// Next.js App Router
'use client';
import { usePathname } from 'next/navigation';
import { useEffect } from 'react';

export function GTMPageView() {
  const pathname = usePathname();
  useEffect(() => {
    dataLayer.push({
      'event': 'virtual_pageview',
      'page_path': pathname
    });
  }, [pathname]);
  return null;
}
```

---

## Core Tag Configurations

### GA4 Configuration Tag

| Setting | Value |
|---------|-------|
| Tag Type | Google Analytics: GA4 Configuration |
| Measurement ID | `G-XXXXXXXX` |
| Send page view | Yes |
| Trigger | All Pages (or Consent Granted trigger) |

### GA4 Event Tag

| Setting | Value |
|---------|-------|
| Tag Type | Google Analytics: GA4 Event |
| Configuration Tag | Select GA4 config tag |
| Event Name | Match data layer event name |
| Event Parameters | Map from data layer variables |
| Trigger | Custom Event matching `event` value |

### Conversion Pixels (Meta, Google Ads, LinkedIn)

For detailed pixel configurations, see [references/pixel-configurations.md](references/pixel-configurations.md).

---

## Triggers

### Common Trigger Types

| Trigger | Use Case |
|---------|----------|
| All Pages | Base tags (GA4 config, pixels) |
| DOM Ready | Tags that need DOM elements |
| Window Loaded | Tags that should wait for full load |
| Custom Event | Data layer events |
| Click - All Elements | Button/element click tracking |
| Click - Just Links | Outbound link tracking |
| Form Submission | Native form submit tracking |
| Scroll Depth | Engagement measurement |

### Trigger Groups

Combine multiple triggers when a tag should fire on multiple conditions. Prefer trigger groups over duplicating tags.

---

## Variables

### Essential Built-in Variables to Enable

- Click Text, Click URL, Click ID, Click Classes
- Page Path, Page URL, Page Hostname
- Referrer
- Form Element, Form ID, Form Text

### Data Layer Variables

Create a `DL - [name]` variable for each data layer property:
- Variable Type: Data Layer Variable
- Data Layer Variable Name: exact property name (e.g., `user_id`)
- Data Layer Version: Version 2

### Custom JavaScript Variables

Use for computed values:

```javascript
// Get UTM parameter
function() {
  var params = new URLSearchParams(window.location.search);
  return params.get('utm_source') || '(direct)';
}
```

---

## Debugging Workflow

### Using GTM Preview Mode (Browser Automation)

1. Navigate to the GTM workspace in the browser
2. Click "Preview" to launch Tag Assistant
3. Enter the target site URL
4. Inspect: tags fired, triggers matched, variables resolved, data layer state

### Verification Checklist

- [ ] Tags fire on correct triggers
- [ ] Event parameters populate with correct values
- [ ] No duplicate tag firings
- [ ] Consent mode respected (tags wait for consent)
- [ ] Data layer pushes occur before relevant triggers
- [ ] Cross-browser testing (Chrome, Safari, Firefox)

### Common Issues

| Problem | Solution |
|---------|----------|
| Tag not firing | Check trigger conditions and data layer timing |
| Wrong variable value | Verify data layer path — nested objects need dot notation |
| Duplicate events | Check for multiple containers or overlapping triggers |
| SPA pageviews missing | Implement virtual pageview on route change |

---

## Publishing Workflow

1. Test all changes in Preview mode
2. Review workspace changes (diff view)
3. Name the version descriptively: `v15: Added purchase conversion tracking`
4. Add version notes listing all changes
5. Publish

### Version Notes Template

```
v[N]: [Brief summary]
- Added: [Tag] - [Description]
- Modified: [Trigger] - [What changed]
- Variables: [New variables added]
- Tested: [Browsers/devices tested]
```

---

## Consent Mode

### Google Consent Mode v2

Configure default consent state before GTM loads:

```javascript
window.dataLayer = window.dataLayer || [];
function gtag(){dataLayer.push(arguments);}
gtag('consent', 'default', {
  'analytics_storage': 'denied',
  'ad_storage': 'denied',
  'ad_user_data': 'denied',
  'ad_personalization': 'denied'
});
```

Update on user consent:

```javascript
gtag('consent', 'update', {
  'analytics_storage': 'granted',
  'ad_storage': 'granted',
  'ad_user_data': 'granted',
  'ad_personalization': 'granted'
});
```

### GTM Consent Overview

Enable in Admin > Container Settings. Configure each tag with required consent types. Tags automatically respect consent state.

---

## Auditing an Existing Container

When asked to audit a GTM container:

1. **Open the container** via browser automation
2. **Inventory all tags** — list name, type, trigger, last modified
3. **Check for issues:**
   - Unused or orphaned tags
   - Tags without proper consent configuration
   - Duplicate tags
   - Missing naming conventions
   - Tags firing on All Pages that should be more targeted
4. **Review triggers** — overly broad triggers, missing exceptions
5. **Review variables** — unused variables, missing data layer variables
6. **Check version history** — recent changes, who published

---

## Additional Resources

### Reference Files

- **[references/pixel-configurations.md](references/pixel-configurations.md)** — Detailed setup for Meta Pixel, Google Ads, LinkedIn Insight Tag, and other conversion pixels via GTM
- **[references/advanced-patterns.md](references/advanced-patterns.md)** — Tag sequencing, exception handling, regex tables, cross-domain tracking, server-side GTM

### Related Skills

- **analytics-tracking** — Measurement strategy and tracking plans
- **google-analytics** — GA4 property setup and configuration
- **integration-testing** — Verify tags actually fire on live pages
