# GA4 Exploration Recipes

Pre-built exploration templates for common marketing analysis in GA4.

## Contents
- Acquisition Analysis
- Conversion Funnel
- Content Performance
- User Journey Analysis
- Cohort Retention
- Lead Source Analysis

---

## Acquisition Analysis

### Traffic Source Breakdown

**Type:** Free-form exploration

| Setting | Value |
|---------|-------|
| Rows | Session source / medium |
| Columns | - |
| Values | Sessions, Users, Conversions, Engagement rate |
| Filter | Date range: Last 30 days |
| Sort | Sessions (descending) |

### New vs. Returning by Channel

**Type:** Free-form exploration

| Setting | Value |
|---------|-------|
| Rows | Session default channel group |
| Columns | New / returning |
| Values | Users, Conversions |
| Filter | Date range: Last 30 days |

### Campaign Performance

**Type:** Free-form exploration

| Setting | Value |
|---------|-------|
| Rows | Session campaign |
| Columns | - |
| Values | Sessions, Users, Conversions, Revenue |
| Filter | Session medium = cpc (or specific medium) |
| Sort | Revenue (descending) |

---

## Conversion Funnel

### Signup Funnel

**Type:** Funnel exploration

| Step | Event |
|------|-------|
| 1 | `page_view` (filter: page_path contains `/pricing`) |
| 2 | `cta_clicked` (or signup button click) |
| 3 | `signup_started` |
| 4 | `signup_completed` |

**Settings:**
- Make funnel open (users can enter at any step)
- Show elapsed time between steps
- Break down by: Device category, Session source

### Purchase Funnel (E-commerce)

**Type:** Funnel exploration

| Step | Event |
|------|-------|
| 1 | `view_item` |
| 2 | `add_to_cart` |
| 3 | `begin_checkout` |
| 4 | `add_payment_info` |
| 5 | `purchase` |

---

## Content Performance

### Top Pages by Engagement

**Type:** Free-form exploration

| Setting | Value |
|---------|-------|
| Rows | Page path and screen class |
| Columns | - |
| Values | Views, Users, Average engagement time, Conversions |
| Filter | Date range: Last 30 days |
| Sort | Views (descending) |

### Blog Performance

**Type:** Free-form exploration

| Setting | Value |
|---------|-------|
| Rows | Page path and screen class |
| Columns | - |
| Values | Views, Users, Average engagement time, Scroll events |
| Filter | Page path starts with `/blog` |
| Sort | Views (descending) |

### Landing Page Effectiveness

**Type:** Free-form exploration

| Setting | Value |
|---------|-------|
| Rows | Landing page |
| Columns | - |
| Values | Sessions, Users, Engagement rate, Conversions, Conversion rate |
| Filter | Date range: Last 30 days |
| Sort | Sessions (descending) |

---

## User Journey Analysis

### Path to Conversion

**Type:** Path exploration

| Setting | Value |
|---------|-------|
| Starting point | Event: `session_start` |
| Ending point | Event: `signup_completed` (or conversion event) |
| Node type | Page title and screen name |
| Steps | 5-7 |

### Post-Signup Behavior

**Type:** Path exploration

| Setting | Value |
|---------|-------|
| Starting point | Event: `signup_completed` |
| Node type | Event name |
| Steps | 5 |

### Feature Discovery Path

**Type:** Path exploration

| Setting | Value |
|---------|-------|
| Starting point | Event: `first_visit` |
| Ending point | Event: `feature_used` (filter: feature_name = target feature) |
| Node type | Event name |

---

## Cohort Retention

### Weekly User Retention

**Type:** Cohort exploration

| Setting | Value |
|---------|-------|
| Cohort inclusion | First visit (first_visit event) |
| Return criteria | Any event |
| Cohort granularity | Weekly |
| Date range | Last 12 weeks |

### Feature Retention

**Type:** Cohort exploration

| Setting | Value |
|---------|-------|
| Cohort inclusion | Event: `signup_completed` |
| Return criteria | Event: `feature_used` |
| Cohort granularity | Weekly |
| Date range | Last 8 weeks |

### Revenue Cohort

**Type:** Cohort exploration

| Setting | Value |
|---------|-------|
| Cohort inclusion | Event: `first_purchase` |
| Return criteria | Event: `purchase` |
| Cohort granularity | Monthly |
| Calculation | Sum of revenue |

---

## Lead Source Analysis

### Warm vs. Cold Lead Performance

**Type:** Free-form exploration

| Setting | Value |
|---------|-------|
| Rows | lead_warmth (custom dimension) |
| Columns | - |
| Values | Event count (for lead events), Conversions, Revenue |
| Filter | Event name = `form_submitted` or `signup_completed` |

### Lead Source by Conversion Rate

**Type:** Free-form exploration

| Setting | Value |
|---------|-------|
| Rows | lead_source (custom dimension) |
| Columns | - |
| Values | Event count, Conversions, Conversion rate |
| Filter | Date range: Last 90 days |
| Sort | Conversion rate (descending) |

### Referral Partner Performance

**Type:** Free-form exploration

| Setting | Value |
|---------|-------|
| Rows | referral_partner (custom dimension) |
| Columns | - |
| Values | Users, Conversions, Revenue |
| Filter | lead_source = `warm_referral` |
| Sort | Revenue (descending) |

---

## Segment Overlap

### High-Value User Segments

**Type:** Segment overlap

| Segment | Definition |
|---------|-----------|
| Purchasers | Users with `purchase` event |
| Engaged | Users with 3+ sessions |
| Feature power users | Users with 10+ `feature_used` events |

Shows overlap between segments to identify your most valuable user profiles.

---

## Tips for Explorations

1. **Save and share** — Save useful explorations for team access
2. **Date comparisons** — Use comparison date ranges to spot trends
3. **Segments** — Create segments within explorations for deeper analysis
4. **Export** — Export exploration data to Sheets or BigQuery for further analysis
5. **Sampling** — Watch for sampling indicators on large datasets; narrow date ranges to reduce sampling
