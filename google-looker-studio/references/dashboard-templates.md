# Looker Studio Dashboard Templates

Detailed page layouts and chart configurations for common marketing dashboard types.

## Contents
- Marketing Overview Dashboard
- SEO Dashboard
- Paid Ads Dashboard
- Content Performance Dashboard
- Email Marketing Dashboard
- Executive Summary Dashboard

---

## Marketing Overview Dashboard

### Page 1: Executive Summary

**Layout:**

```
┌─────────────────────────────────────────────────────────────┐
│  [Date Range Control]  [Channel Filter]  [Country Filter]   │
├──────────┬──────────┬──────────┬──────────┬─────────────────┤
│ Sessions │  Users   │Conv Rate │ Revenue  │   Conversions   │
│ ▲ 12%    │ ▲ 8%     │ ▲ 0.3%  │ ▲ 15%    │   ▲ 18%         │
├──────────┴──────────┴──────────┴──────────┴─────────────────┤
│                                                             │
│  [Time Series: Sessions + Conversions over time]            │
│                                                             │
├─────────────────────────────┬───────────────────────────────┤
│                             │                               │
│  [Bar: Sessions by Channel] │  [Donut: Traffic Sources]     │
│                             │                               │
├─────────────────────────────┴───────────────────────────────┤
│                                                             │
│  [Table: Source/Medium | Sessions | Users | Conv | Revenue] │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Scorecards:**
- Sessions (compare to previous period)
- Total Users (compare to previous period)
- Conversion Rate (compare to previous period)
- Total Revenue (compare to previous period)
- Total Conversions (compare to previous period)

**Charts:**
- Time series: Sessions (bars) + Conversions (line), daily
- Bar chart: Sessions by Default channel group, horizontal
- Donut: Traffic distribution by source (max 5 segments + Other)
- Table: Top 15 source/medium combinations with all key metrics

### Page 2: Acquisition Detail

**Layout:**

```
┌─────────────────────────────────────────────────────────────┐
│  [Date Range]  [Channel Filter]                             │
├─────────────────────────────┬───────────────────────────────┤
│                             │                               │
│  [Stacked Bar: Sessions     │  [Table: Campaign Performance]│
│   by Channel, weekly]       │  Campaign | Sessions | Conv   │
│                             │  | CPA | Revenue              │
│                             │                               │
├─────────────────────────────┴───────────────────────────────┤
│                                                             │
│  [Table: Landing Pages | Sessions | Bounce | Conv | Revenue]│
│                                                             │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [Geo Map: Sessions by Country]                             │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Page 3: Conversions

**Layout:**

```
┌─────────────────────────────────────────────────────────────┐
│  [Date Range]                                               │
├──────────┬──────────┬──────────┬────────────────────────────┤
│ Signups  │ Demos    │ Purchases│ Total Conv Value            │
├──────────┴──────────┴──────────┴────────────────────────────┤
│                                                             │
│  [Time Series: Conversions by type, daily]                  │
│                                                             │
├─────────────────────────────┬───────────────────────────────┤
│                             │                               │
│  [Bar: Conversions by       │  [Table: Conversion by        │
│   Source/Medium]            │   Landing Page]               │
│                             │                               │
└─────────────────────────────┴───────────────────────────────┘
```

---

## SEO Dashboard

### Data Sources
- Google Search Console (primary)
- GA4 (organic traffic segment)

### Page 1: Overview

**Scorecards:**
- Total Organic Clicks (vs. previous period)
- Total Impressions (vs. previous period)
- Average CTR (vs. previous period)
- Average Position (vs. previous period)

**Charts:**
- Time series: Clicks + Impressions (dual axis), daily
- Time series: Average Position (inverted scale), weekly

### Page 2: Keywords

**Layout:**

```
┌─────────────────────────────────────────────────────────────┐
│  [Date Range]  [Branded/Non-Branded Filter]  [Country]      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [Table: Queries | Clicks | Impressions | CTR | Position]   │
│  Top 50 queries, sortable                                   │
│                                                             │
├─────────────────────────────┬───────────────────────────────┤
│                             │                               │
│  [Bar: Top 10 Queries       │  [Scatter: Position vs CTR]   │
│   by Clicks]                │                               │
│                             │                               │
└─────────────────────────────┴───────────────────────────────┘
```

### Page 3: Pages

**Layout:**

```
┌─────────────────────────────────────────────────────────────┐
│  [Date Range]  [URL Filter]                                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [Table: URL | Clicks | Impressions | CTR | Avg Position]   │
│  Top 50 pages, sortable                                     │
│                                                             │
├─────────────────────────────┬───────────────────────────────┤
│                             │                               │
│  [Treemap: Pages by Clicks] │  [Bar: Position Distribution] │
│                             │  (1-3, 4-10, 11-20, 20+)     │
│                             │                               │
└─────────────────────────────┴───────────────────────────────┘
```

---

## Paid Ads Dashboard

### Data Sources
- Google Ads (primary)
- GA4 (for on-site behavior)
- Optional: Meta Ads via Sheets/BigQuery

### Page 1: Overview

**Scorecards:**
- Total Spend (vs. previous period)
- Conversions (vs. previous period)
- CPA / Cost Per Conversion (vs. previous period)
- ROAS (vs. previous period)

**Charts:**
- Time series: Spend (bars) + Conversions (line), daily
- Combo chart: CPA (bars) + ROAS (line), weekly

### Page 2: Campaign Performance

**Layout:**

```
┌─────────────────────────────────────────────────────────────┐
│  [Date Range]  [Campaign Type Filter]  [Network Filter]     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [Table: Campaign | Spend | Impressions | Clicks | CTR |    │
│   Conversions | CPA | ROAS | Conv Value]                    │
│                                                             │
├─────────────────────────────┬───────────────────────────────┤
│                             │                               │
│  [Scatter: Spend vs ROAS    │  [Bar: Conversions by         │
│   by Campaign]              │   Campaign, horizontal]       │
│                             │                               │
└─────────────────────────────┴───────────────────────────────┘
```

### Page 3: Device & Geography

**Layout:**

```
┌─────────────────────────────────────────────────────────────┐
│  [Date Range]                                               │
├─────────────────────────────┬───────────────────────────────┤
│                             │                               │
│  [Donut: Spend by Device]   │  [Table: Device | Spend |     │
│                             │   Conv | CPA | ROAS]          │
│                             │                               │
├─────────────────────────────┴───────────────────────────────┤
│                                                             │
│  [Geo Map: Conversions by Country/Region]                   │
│                                                             │
│  [Table: Location | Spend | Conv | CPA | ROAS]              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Content Performance Dashboard

### Data Sources
- GA4

### Page 1: Overview

**Scorecards:**
- Total Page Views
- Unique Users
- Avg Engagement Time
- Scroll Completions (90%+ scroll)

**Charts:**
- Time series: Page Views, daily
- Bar chart: Top 10 pages by views

### Page 2: Blog / Content Detail

**Layout:**

```
┌─────────────────────────────────────────────────────────────┐
│  [Date Range]  [Content Category Filter]                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  [Table: Page | Views | Users | Avg Time | Scrolls | Conv]  │
│  Filter: page_path starts with /blog                        │
│                                                             │
├─────────────────────────────┬───────────────────────────────┤
│                             │                               │
│  [Treemap: Content by       │  [Bar: Top Converting         │
│   Category]                 │   Content]                    │
│                             │                               │
└─────────────────────────────┴───────────────────────────────┘
```

---

## Email Marketing Dashboard

### Data Sources
- Google Sheets (email platform export or API sync)
- GA4 (email traffic segment)

### Page 1: Campaign Performance

**Scorecards:**
- Emails Sent
- Open Rate
- Click Rate
- Unsubscribe Rate

**Charts:**
- Time series: Sends, opens, clicks over time
- Table: Campaign | Sent | Opens | Open Rate | Clicks | Click Rate | Unsubs

### Page 2: Email Traffic Impact (GA4)

Filter GA4 data to medium = "email":
- Sessions from email
- Conversions from email
- Revenue from email
- Top email campaigns by conversion

---

## Executive Summary Dashboard

### Single-Page Layout

For C-level reporting — one page, key numbers only:

```
┌─────────────────────────────────────────────────────────────┐
│  [Date Range: This Month]    [Compare: Previous Month]      │
├──────────┬──────────┬──────────┬────────────────────────────┤
│ Revenue  │ New Users│ Signups  │ MRR Growth                  │
│ $XX,XXX  │ X,XXX    │ XXX      │ +X.X%                       │
│ ▲ 12%    │ ▲ 8%     │ ▲ 15%   │                             │
├──────────┴──────────┴──────────┴────────────────────────────┤
│                                                             │
│  [Combo: Revenue (bars) + New Users (line), monthly, YTD]   │
│                                                             │
├─────────────────────────────┬───────────────────────────────┤
│                             │                               │
│  [Table: Channel | Users |  │  [Bullet: Goal Progress       │
│   Conv | Revenue | ROAS]    │   - Revenue vs Target          │
│   Top 5 channels only       │   - Signups vs Target          │
│                             │   - Traffic vs Target]         │
│                             │                               │
└─────────────────────────────┴───────────────────────────────┘
```

**Principles for executive dashboards:**
- Maximum 6 scorecards
- Maximum 4 charts
- No tables with more than 10 rows
- Clear period comparisons on every metric
- Goal/target indicators where possible

---

## Color Scheme Recommendations

### Default Professional

| Usage | Color | Hex |
|-------|-------|-----|
| Primary metric | Blue | `#4285F4` |
| Secondary metric | Gray | `#9AA0A6` |
| Positive trend | Green | `#34A853` |
| Negative trend | Red | `#EA4335` |
| Accent | Yellow | `#FBBC04` |

### By Channel

| Channel | Color | Hex |
|---------|-------|-----|
| Organic Search | Green | `#34A853` |
| Paid Search | Blue | `#4285F4` |
| Social | Purple | `#A142F4` |
| Email | Orange | `#FA7B17` |
| Direct | Gray | `#9AA0A6` |
| Referral | Teal | `#24C1E0` |

Use consistent colors across all pages of a report for the same dimensions.
