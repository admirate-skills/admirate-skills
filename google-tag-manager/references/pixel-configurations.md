# Pixel Configurations via GTM

Detailed setup guides for common advertising and tracking pixels managed through Google Tag Manager.

## Contents
- Meta (Facebook) Pixel
- Google Ads Conversion Tracking
- Google Ads Remarketing
- LinkedIn Insight Tag
- Twitter/X Pixel
- TikTok Pixel
- Pinterest Tag
- Microsoft/Bing UET Tag

---

## Meta (Facebook) Pixel

### Base Pixel (PageView)

**Tag Type:** Custom HTML

```html
<script>
  !function(f,b,e,v,n,t,s)
  {if(f.fbq)return;n=f.fbq=function(){n.callMethod?
  n.callMethod.apply(n,arguments):n.queue.push(arguments)};
  if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
  n.queue=[];t=b.createElement(e);t.async=!0;
  t.src=v;s=b.getElementsByTagName(e)[0];
  s.parentNode.insertBefore(t,s)}(window, document,'script',
  'https://connect.facebook.net/en_US/fbevents.js');
  fbq('init', 'YOUR_PIXEL_ID');
  fbq('track', 'PageView');
</script>
```

**Trigger:** All Pages
**Consent:** Requires `ad_storage` consent

### Meta Standard Events

| Event | When to Fire | Tag Code |
|-------|-------------|----------|
| Lead | Form submission | `fbq('track', 'Lead', {content_name: '{{DL - form_name}}'});` |
| CompleteRegistration | Signup | `fbq('track', 'CompleteRegistration', {value: 0, currency: 'USD'});` |
| Purchase | Transaction | `fbq('track', 'Purchase', {value: {{DL - value}}, currency: 'USD'});` |
| ViewContent | Product page | `fbq('track', 'ViewContent', {content_name: '{{DL - page_title}}'});` |
| AddToCart | Add to cart | `fbq('track', 'AddToCart', {value: {{DL - item_price}}, currency: 'USD'});` |
| InitiateCheckout | Checkout start | `fbq('track', 'InitiateCheckout', {value: {{DL - cart_value}}});` |

Each event should be a separate Custom HTML tag with a Custom Event trigger matching the data layer event.

### Meta Conversions API (Server-Side)

For enhanced matching, implement the Conversions API alongside the pixel:
- Send events server-side via Meta's API
- Include `event_id` for deduplication
- Pass hashed user data (email, phone) for matching

---

## Google Ads Conversion Tracking

### Conversion Tag

**Tag Type:** Google Ads Conversion Tracking

| Setting | Value |
|---------|-------|
| Conversion ID | `AW-XXXXXXXXX` (from Google Ads) |
| Conversion Label | `XXXXXXXXXXX` (from Google Ads) |
| Conversion Value | `{{DL - value}}` or static |
| Currency Code | `USD` |
| Transaction ID | `{{DL - transaction_id}}` |

**Trigger:** Custom Event matching conversion action (e.g., `purchase`, `form_submitted`)

### Enhanced Conversions

Enable in tag settings to pass hashed first-party data:
- Email: `{{DL - user_email}}`
- Phone: `{{DL - user_phone}}`
- Name: `{{DL - user_first_name}}`, `{{DL - user_last_name}}`

---

## Google Ads Remarketing

**Tag Type:** Google Ads Remarketing

| Setting | Value |
|---------|-------|
| Conversion ID | `AW-XXXXXXXXX` |
| Custom Parameters | Product ID, category, value (for dynamic remarketing) |

**Trigger:** All Pages

### Dynamic Remarketing Parameters

```javascript
dataLayer.push({
  'event': 'view_item',
  'google_tag_params': {
    'ecomm_prodid': 'SKU123',
    'ecomm_pagetype': 'product',
    'ecomm_totalvalue': 99.99
  }
});
```

---

## LinkedIn Insight Tag

**Tag Type:** Custom HTML

```html
<script type="text/javascript">
_linkedin_partner_id = "YOUR_PARTNER_ID";
window._linkedin_data_partner_ids = window._linkedin_data_partner_ids || [];
window._linkedin_data_partner_ids.push(_linkedin_partner_id);
</script>
<script type="text/javascript">
(function(l) {
if (!l){window.lintrk = function(a,b){window.lintrk.q.push([a,b])};
window.lintrk.q=[]}
var s = document.getElementsByTagName("script")[0];
var b = document.createElement("script");
b.type = "text/javascript";b.async = true;
b.src = "https://snap.licdn.com/li.lms-analytics/insight.min.js";
s.parentNode.insertBefore(b, s);})(window.lintrk);
</script>
```

**Trigger:** All Pages

### LinkedIn Conversion Events

Create separate Custom HTML tags for conversion events:

```html
<script>
window.lintrk('track', { conversion_id: YOUR_CONVERSION_ID });
</script>
```

**Trigger:** Custom Event matching the conversion action

---

## Twitter/X Pixel

**Tag Type:** Custom HTML

```html
<script>
!function(e,t,n,s,u,a){e.twq||(s=e.twq=function(){s.exe?s.exe.apply(s,arguments):s.queue.push(arguments);
},s.version='1.1',s.queue=[],u=t.createElement(n),u.async=!0,u.src='https://static.ads-twitter.com/uwt.js',
a=t.getElementsByTagName(n)[0],a.parentNode.insertBefore(u,a))}(window,document,'script');
twq('config','YOUR_PIXEL_ID');
</script>
```

**Trigger:** All Pages

### Twitter Conversion Events

```html
<script>
twq('event', 'tw-XXXXX-XXXXX', {
  value: {{DL - value}},
  currency: 'USD',
  conversion_id: '{{DL - transaction_id}}'
});
</script>
```

---

## TikTok Pixel

**Tag Type:** Custom HTML

```html
<script>
!function (w, d, t) {
  w.TiktokAnalyticsObject=t;var ttq=w[t]=w[t]||[];ttq.methods=["page","track","identify","instances","debug","on","off","once","ready","alias","group","enableCookie","disableCookie"],ttq.setAndDefer=function(t,e){t[e]=function(){t.push([e].concat(Array.prototype.slice.call(arguments,0)))}};for(var i=0;i<ttq.methods.length;i++)ttq.setAndDefer(ttq,ttq.methods[i]);ttq.instance=function(t){for(var e=ttq._i[t]||[],n=0;n<ttq.methods.length;n++)ttq.setAndDefer(e,ttq.methods[n]);return e},ttq.load=function(e,n){var i="https://analytics.tiktok.com/i18n/pixel/events.js";ttq._i=ttq._i||{},ttq._i[e]=[],ttq._i[e]._u=i,ttq._t=ttq._t||{},ttq._t[e]=+new Date,ttq._o=ttq._o||{},ttq._o[e]=n||{};var o=document.createElement("script");o.type="text/javascript",o.async=!0,o.src=i+"?sdkid="+e+"&lib="+t;var a=document.getElementsByTagName("script")[0];a.parentNode.insertBefore(o,a)};
  ttq.load('YOUR_PIXEL_ID');
  ttq.page();
}(window, document, 'ttq');
</script>
```

**Trigger:** All Pages

### TikTok Events

```html
<script>
ttq.track('CompleteRegistration', {
  content_id: '{{DL - plan_id}}',
  value: {{DL - value}},
  currency: 'USD'
});
</script>
```

---

## Pinterest Tag

**Tag Type:** Custom HTML

```html
<script>
!function(e){if(!window.pintrk){window.pintrk = function () {
window.pintrk.queue.push(Array.prototype.slice.call(arguments))};var
  n=window.pintrk;n.queue=[],n.version="3.0";var
  t=document.createElement("script");t.async=!0,t.src=e;var
  r=document.getElementsByTagName("script")[0];
  r.parentNode.insertBefore(t,r)}}("https://s.pinimg.com/ct/core.js");
pintrk('load', 'YOUR_TAG_ID');
pintrk('page');
</script>
```

**Trigger:** All Pages

---

## Microsoft/Bing UET Tag

**Tag Type:** Custom HTML

```html
<script>
(function(w,d,t,r,u){var f,n,i;w[u]=w[u]||[],f=function(){var o={ti:"YOUR_TAG_ID"};
o.q=w[u],w[u]=new UET(o),w[u].push("pageLoad")},n=d.createElement(t),n.src=r,
n.async=1,n.onload=n.onreadystatechange=function(){var s=this.readyState;
s&&s!=="loaded"&&s!=="complete"||(f(),n.onload=n.onreadystatechange=null)},
i=d.getElementsByTagName(t)[0],i.parentNode.insertBefore(n,i)})
(window,document,"script","//bat.bing.com/bat.js","uetq");
</script>
```

**Trigger:** All Pages

### Bing Conversion Events

```javascript
window.uetq = window.uetq || [];
window.uetq.push('event', 'purchase', {
  'revenue_value': {{DL - value}},
  'currency': 'USD'
});
```

---

## Best Practices for All Pixels

1. **Always use consent mode** — Don't fire ad pixels before user consent
2. **Use tag sequencing** — Base pixel must load before event tags
3. **Set firing priority** — GA4 config > pixel bases > event tags
4. **Test in Preview mode** — Verify each pixel fires with correct data
5. **Deduplicate conversions** — Pass transaction IDs to prevent double-counting
6. **Use folders** — Organize tags by platform for easy maintenance
