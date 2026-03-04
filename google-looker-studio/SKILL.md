---
name: google-looker-studio
description: Full lifecycle Google Looker Studio dashboard management — creating reports, connecting data sources (GA4, Google Ads, Search Console, Sheets), building charts, calculated fields, filters, and sharing. Use when the user mentions "Looker Studio," "Google Data Studio," "marketing dashboard," "analytics dashboard," "GA4 dashboard," "create a report," "Looker report," "data visualization," "marketing reporting," "dashboard template," "calculated field," or "data blending." Uses browser automation tools to build dashboards directly in the Looker Studio UI.
---

# Google Looker Studio

Expert guide for building marketing reporting dashboards in Google Looker Studio. Leverages browser automation tools (Playwright, Chrome) to create and configure reports directly in the Looker Studio UI at `https://lookerstudio.google.com`.

## Browser Tools

Use available browser automation tools to interact with Looker Studio. Key operations:

- Create new reports
- Add and configure data sources
- Build charts, tables, and scorecards
- Configure filters, date ranges, and controls
- Set up calculated fields and data blending
- Share and schedule reports

Always confirm the correct Google account before creating or editing reports. Take screenshots after adding key components.

---

## Initial Assessment

Before building a dashboard, understand:

1. **Who reads this report?** — Executives need KPIs; marketers need channel detail; devs need technical metrics
2. **What decisions does it inform?** — Budget allocation? Channel optimization? Campaign analysis?
3. **Data sources available** — GA4, Google Ads, Search Console, Sheets, BigQuery?
4. **Update frequency** — Real-time? Daily? Weekly?
5. **Existing reports** — Anything to replace or improve?

---

## Report Creation (Browser Automation)

### New Report

1. Navigate to `https://lookerstudio.google.com`
2. Click "Create" > "Report"
3. Add primary data source (usually GA4)
4. Name the report descriptively: `[Client/Product] - [Report Type] - [Period]`

### Page Structure

Organize multi-page reports logically:

| Page | Content |
|------|---------|
| Overview | KPI scorecards, trend lines, period comparison |
| Acquisition | Traffic sources, channel performance, campaign breakdown |
| Engagement | Page performance, events, user behavior |
| Conversions | Goal completions, funnel analysis, conversion rates |
| SEO | Search Console data, organic keywords, landing pages |
| Paid | Google Ads performance, ROAS, campaign comparison |

---

## Data Sources

### Connecting Data Sources (Browser Automation)

Navigate to Resource > Manage added data sources > Add a data source.

### Common Data Sources

| Source | Best For | Key Metrics |
|--------|----------|-------------|
| GA4 | Website analytics | Sessions, users, events, conversions |
| Google Ads | Paid advertising | Impressions, clicks, cost, conversions, ROAS |
| Search Console | Organic search | Impressions, clicks, CTR, position |
| Google Sheets | Custom data, CRM exports | Any manual/exported data |
| BigQuery | Large datasets, combined data | Custom queries |

### Data Freshness

| Source | Update Frequency |
|--------|-----------------|
| GA4 | ~24 hours (standard), near-real-time (with caveats) |
| Google Ads | Every few hours |
| Search Console | 2-3 day delay |
| Sheets | On report load |
| BigQuery | On report load |

---

## Chart Types and When to Use Them

| Chart | Use Case | Example |
|-------|----------|---------|
| Scorecard | Single KPI with comparison | Total sessions vs. previous period |
| Time series | Trends over time | Daily sessions, weekly conversions |
| Bar chart | Category comparison | Sessions by channel, conversions by campaign |
| Pie/Donut | Composition (max 5 slices) | Traffic distribution by source |
| Table | Detailed data with multiple dimensions | Landing pages with sessions, bounce rate, conversions |
| Geo map | Geographic distribution | Users by country/city |
| Treemap | Hierarchical data | Content categories > pages |
| Bullet chart | Progress against target | Monthly goal progress |
| Combo chart | Two metrics on different scales | Sessions (bars) + conversion rate (line) |

---

## Calculated Fields

### Creating Calculated Fields

Resource > Manage added data sources > Edit data source > Add a field.

### Essential Calculated Fields

```
// Conversion Rate
SUM(Conversions) / SUM(Sessions)

// Cost Per Conversion (Google Ads)
SUM(Cost) / SUM(Conversions)

// ROAS (Return on Ad Spend)
SUM(Conversion Value) / SUM(Cost)

// Bounce Rate (GA4 doesn't provide directly)
1 - (Engaged sessions / Sessions)

// Pages Per Session
SUM(Screen page views) / SUM(Sessions)

// New vs Returning Label
CASE
  WHEN New / returning = "new" THEN "New Visitors"
  ELSE "Returning Visitors"
END

// Channel Grouping (Custom)
CASE
  WHEN REGEXP_MATCH(Session source / medium, "google.*cpc") THEN "Google Ads"
  WHEN REGEXP_MATCH(Session source / medium, "facebook|instagram|meta") THEN "Meta Ads"
  WHEN Session medium = "organic" THEN "Organic Search"
  WHEN Session medium = "referral" THEN "Referral"
  WHEN Session medium = "email" THEN "Email"
  WHEN Session medium = "(none)" THEN "Direct"
  ELSE "Other"
END
```

For more calculated field recipes, see [references/calculated-fields.md](references/calculated-fields.md).

---

## Filters and Controls

### Interactive Controls

Add user-facing controls for dynamic filtering:

| Control | Use Case |
|---------|----------|
| Date range control | Let viewers pick date ranges |
| Drop-down list | Filter by dimension (campaign, channel, country) |
| Input box | Search/filter by text |
| Checkbox | Toggle filters on/off |
| Slider | Filter by numeric range |

### Report-Level Filters

Apply filters that affect all charts on a page or the entire report:

- **Exclude internal traffic** — Filter out company IP ranges
- **Exclude spam/bot traffic** — Filter out known spam sources
- **Segment by audience** — Show only specific user segments

### Chart-Level Filters

Apply filters to individual charts when different charts need different data subsets.

---

## Data Blending

### When to Use

Combine data from multiple sources in a single chart. Common blends:

| Blend | Sources | Join Key | Use Case |
|-------|---------|----------|----------|
| Organic + Paid | Search Console + Google Ads | Date | Compare organic vs. paid performance |
| Traffic + Revenue | GA4 + Sheets (CRM) | Date | Attribute revenue to traffic sources |
| Multi-channel | GA4 + Ads + SC | Date | Unified marketing overview |

### Configuration

1. Select chart > Data > Blend data
2. Add data sources
3. Define join keys (usually Date)
4. Select metrics from each source

### Limitations

- Maximum 5 data sources per blend
- Only left outer join supported
- Blended data can be slower to load
- Some calculated fields don't work in blends

---

## Dashboard Design Principles

### Layout

- **Top row**: Date range control + key filters + KPI scorecards
- **Middle**: Primary charts (trends, comparisons)
- **Bottom**: Detail tables

### Visual Hierarchy

- Use consistent colors: one primary color for main metrics, gray for secondary
- Limit to 3-4 colors maximum
- Make scorecards large and prominent for key KPIs
- Use comparison arrows (vs. previous period) on scorecards

### Performance

- Limit charts per page to 10-15 for load speed
- Use date range restrictions on heavy data sources
- Avoid table charts with 1000+ rows — add pagination or filters
- Cache data source connections when possible

---

## Dashboard Templates by Use Case

### Marketing Overview Dashboard

**Page 1 — KPIs**: Sessions, users, conversion rate, revenue (scorecards with period comparison)
**Page 2 — Acquisition**: Channel breakdown, source/medium table, campaign performance
**Page 3 — Conversions**: Funnel visualization, conversion by source, goal completions

### SEO Dashboard

**Scorecards**: Organic clicks, impressions, average CTR, average position
**Charts**: Organic traffic trend, top queries table, top pages table, CTR by position range

### Paid Ads Dashboard

**Scorecards**: Spend, conversions, CPA, ROAS
**Charts**: Campaign performance table, daily spend vs. conversions trend, device breakdown, geographic performance

For complete template specifications, see [references/dashboard-templates.md](references/dashboard-templates.md).

---

## Sharing and Scheduling

### Sharing (Browser Automation)

1. Click "Share" in report header
2. Options:
   - **Invite people** — Email with viewer/editor access
   - **Get link** — Anyone with link can view
   - **Embed** — Embed in website or intranet
   - **Download PDF** — Export static version

### Scheduled Email Delivery

File > Schedule email delivery:
- Set recipients, subject, message
- Choose frequency: daily, weekly, monthly
- Select pages to include
- PDF format with current date range

---

## Auditing an Existing Dashboard

When asked to audit or improve a Looker Studio report:

1. **Open the report** via browser automation
2. **Check data sources** — Connected? Fresh? Correct property/account?
3. **Review metrics** — Are the right KPIs shown? Any vanity metrics to remove?
4. **Check filters** — Internal traffic excluded? Proper date ranges?
5. **Assess usability** — Can the reader find what they need? Clear labels?
6. **Performance** — Pages loading quickly? Too many charts?
7. **Accuracy** — Cross-check key numbers against GA4/Ads directly

---

## Additional Resources

### Reference Files

- **[references/calculated-fields.md](references/calculated-fields.md)** — Comprehensive library of calculated field formulas for marketing metrics
- **[references/dashboard-templates.md](references/dashboard-templates.md)** — Detailed page layouts and chart configurations for common dashboard types

### Related Skills

- **google-analytics** — GA4 property setup (data source for Looker Studio)
- **google-tag-manager** — Ensure events are tracked before reporting on them
- **analytics-tracking** — Measurement strategy that informs what to report
- **marketing-measurement** — Framework for measuring marketing effectiveness
