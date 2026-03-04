# Looker Studio Calculated Fields Library

Comprehensive library of calculated field formulas for marketing reporting in Google Looker Studio.

## Contents
- Traffic & Engagement Metrics
- Conversion Metrics
- Advertising Metrics
- SEO Metrics
- Channel Classification
- Date & Time Functions
- Conditional Formatting Helpers

---

## Traffic & Engagement Metrics

### Bounce Rate (GA4)

GA4 doesn't provide bounce rate directly. Calculate from engaged sessions:

```
1 - (Engaged sessions / Sessions)
```

### Pages Per Session

```
SUM(Screen page views) / SUM(Sessions)
```

### Average Session Duration (Minutes)

```
SUM(Average session duration) / 60
```

### New User Rate

```
SUM(New users) / SUM(Total users)
```

### Engagement Rate

```
SUM(Engaged sessions) / SUM(Sessions)
```

### Sessions Per User

```
SUM(Sessions) / SUM(Total users)
```

---

## Conversion Metrics

### Conversion Rate

```
SUM(Conversions) / SUM(Sessions)
```

### User Conversion Rate

```
SUM(Conversions) / SUM(Total users)
```

### Revenue Per Session

```
SUM(Total revenue) / SUM(Sessions)
```

### Revenue Per User

```
SUM(Total revenue) / SUM(Total users)
```

### Average Order Value

```
SUM(Purchase revenue) / SUM(Ecommerce purchases)
```

### Cart Abandonment Rate

```
1 - (SUM(Ecommerce purchases) / SUM(Add to carts))
```

---

## Advertising Metrics

### Cost Per Click (CPC)

```
SUM(Cost) / SUM(Clicks)
```

### Cost Per Conversion (CPA)

```
SUM(Cost) / SUM(Conversions)
```

### Return on Ad Spend (ROAS)

```
SUM(Conversion value) / SUM(Cost)
```

### ROAS Percentage

```
(SUM(Conversion value) / SUM(Cost)) * 100
```

### Click-Through Rate (CTR)

```
SUM(Clicks) / SUM(Impressions)
```

### Cost Per Mille (CPM)

```
(SUM(Cost) / SUM(Impressions)) * 1000
```

### Impression Share Lost (Budget)

```
SUM(Search lost IS (budget)) / (SUM(Search impr. share) + SUM(Search lost IS (budget)) + SUM(Search lost IS (rank)))
```

### Profit (Revenue - Cost)

```
SUM(Conversion value) - SUM(Cost)
```

### Profit Margin

```
(SUM(Conversion value) - SUM(Cost)) / SUM(Conversion value)
```

---

## SEO Metrics (Search Console)

### Click-Through Rate

```
SUM(Url clicks) / SUM(Impressions)
```

### Clicks Per Impression

```
SUM(Url clicks) / SUM(Url impressions)
```

### Position Bucket

```
CASE
  WHEN Average position <= 3 THEN "Top 3"
  WHEN Average position <= 10 THEN "Page 1 (4-10)"
  WHEN Average position <= 20 THEN "Page 2"
  WHEN Average position <= 30 THEN "Page 3"
  ELSE "Page 4+"
END
```

### Branded vs. Non-Branded

```
CASE
  WHEN REGEXP_MATCH(Query, "(?i)(yourbrand|your brand|brand variant)") THEN "Branded"
  ELSE "Non-Branded"
END
```

---

## Channel Classification

### Custom Channel Grouping

```
CASE
  WHEN REGEXP_MATCH(Session source / medium, "(?i)google.*cpc") THEN "Google Ads"
  WHEN REGEXP_MATCH(Session source / medium, "(?i)(facebook|instagram|meta).*paid") THEN "Meta Ads"
  WHEN REGEXP_MATCH(Session source / medium, "(?i)linkedin.*cpc") THEN "LinkedIn Ads"
  WHEN REGEXP_MATCH(Session source / medium, "(?i)twitter.*cpc") THEN "Twitter Ads"
  WHEN Session medium = "organic" THEN "Organic Search"
  WHEN Session medium = "referral" THEN "Referral"
  WHEN Session medium = "email" THEN "Email"
  WHEN REGEXP_MATCH(Session medium, "(?i)(social|social-media)") THEN "Organic Social"
  WHEN Session medium = "(none)" THEN "Direct"
  ELSE "Other"
END
```

### Warm vs. Cold Traffic

```
CASE
  WHEN REGEXP_MATCH(Session medium, "(?i)(referral|community)") THEN "Warm"
  WHEN REGEXP_MATCH(Session source, "(?i)(partner|referral|community|slack|discord|reddit)") THEN "Warm"
  WHEN Session medium = "email" THEN "Warm"
  WHEN REGEXP_MATCH(Session medium, "(?i)(cpc|paid|ppc|display|retargeting)") THEN "Cold (Paid)"
  WHEN REGEXP_MATCH(Session medium, "(?i)(outbound|sdr)") THEN "Cold (Outbound)"
  WHEN Session medium = "organic" THEN "Organic"
  ELSE "Other"
END
```

### Paid vs. Organic

```
CASE
  WHEN REGEXP_MATCH(Session medium, "(?i)(cpc|ppc|paid|display|retargeting|remarketing)") THEN "Paid"
  ELSE "Organic / Other"
END
```

---

## Date & Time Functions

### Day of Week Name

```
CASE
  WHEN WEEKDAY(Date) = 0 THEN "Sunday"
  WHEN WEEKDAY(Date) = 1 THEN "Monday"
  WHEN WEEKDAY(Date) = 2 THEN "Tuesday"
  WHEN WEEKDAY(Date) = 3 THEN "Wednesday"
  WHEN WEEKDAY(Date) = 4 THEN "Thursday"
  WHEN WEEKDAY(Date) = 5 THEN "Friday"
  WHEN WEEKDAY(Date) = 6 THEN "Saturday"
END
```

### Week Number

```
WEEK(Date)
```

### Month Name

```
CASE
  WHEN MONTH(Date) = 1 THEN "January"
  WHEN MONTH(Date) = 2 THEN "February"
  WHEN MONTH(Date) = 3 THEN "March"
  WHEN MONTH(Date) = 4 THEN "April"
  WHEN MONTH(Date) = 5 THEN "May"
  WHEN MONTH(Date) = 6 THEN "June"
  WHEN MONTH(Date) = 7 THEN "July"
  WHEN MONTH(Date) = 8 THEN "August"
  WHEN MONTH(Date) = 9 THEN "September"
  WHEN MONTH(Date) = 10 THEN "October"
  WHEN MONTH(Date) = 11 THEN "November"
  WHEN MONTH(Date) = 12 THEN "December"
END
```

### Year-Month (for sorting)

```
TOTEXT(YEAR(Date)) + "-" + LPAD(TOTEXT(MONTH(Date)), 2, "0")
```

### Quarter

```
CONCAT("Q", TOTEXT(QUARTER(Date)), " ", TOTEXT(YEAR(Date)))
```

---

## Conditional Formatting Helpers

### Performance Status

```
CASE
  WHEN SUM(Conversions) / SUM(Sessions) >= 0.05 THEN "Excellent"
  WHEN SUM(Conversions) / SUM(Sessions) >= 0.02 THEN "Good"
  WHEN SUM(Conversions) / SUM(Sessions) >= 0.01 THEN "Average"
  ELSE "Needs Improvement"
END
```

### ROAS Status

```
CASE
  WHEN SUM(Conversion value) / SUM(Cost) >= 5 THEN "Excellent"
  WHEN SUM(Conversion value) / SUM(Cost) >= 3 THEN "Good"
  WHEN SUM(Conversion value) / SUM(Cost) >= 1 THEN "Break Even"
  ELSE "Losing Money"
END
```

### Traffic Trend Indicator

Use with comparison date ranges:

```
CASE
  WHEN SUM(Sessions) > 0 THEN "Active"
  ELSE "No Traffic"
END
```

---

## Tips

1. **Test formulas** — Preview calculated fields before adding to charts
2. **Handle division by zero** — Wrap division in `CASE WHEN denominator > 0`
3. **Use REGEXP_MATCH** — More flexible than exact matching for source/medium
4. **Case insensitive** — Add `(?i)` flag in regex patterns
5. **Naming convention** — Prefix calculated fields: `calc_` or `cf_` for easy identification
