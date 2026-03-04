# Admirate Skills

Claude Code skills for Google marketing tools. Each skill provides full-lifecycle management with browser automation support.

## Skills

### Google Tag Manager
Container management, tags/triggers/variables configuration, data layer implementation, debugging via Preview mode, and publishing workflows.

**Install:** `claude install-skill /path/to/google-tag-manager.skill`

### Google Analytics
GA4 property setup, custom events, conversions, audiences, custom dimensions, explorations, and reporting. Includes SPA/Next.js integration patterns.

**Install:** `claude install-skill /path/to/google-analytics.skill`

### Google Looker Studio
Marketing dashboard creation, data source connections (GA4, Google Ads, Search Console, Sheets), charts, calculated fields, data blending, and sharing.

**Install:** `claude install-skill /path/to/google-looker-studio.skill`

## Features

- Browser automation workflows for configuring tools directly in Google UIs
- Code-level implementation patterns (gtag.js, dataLayer, Next.js)
- Detailed reference files for advanced patterns, templates, and recipes
- Audit workflows for reviewing existing setups
- Consent Mode v2 integration

## Structure

```
skill-name/
├── SKILL.md              # Main skill instructions
└── references/            # Detailed reference docs (loaded on demand)
```

Each skill also has a `.skill` package file for distribution.

## Related Skills

These skills complement the existing `analytics-tracking` skill, which covers measurement strategy and tracking plans. Use `analytics-tracking` for planning what to track, and these skills for hands-on implementation.
