# SPA Implementation for GA4

Implementation patterns for Google Analytics 4 in single-page applications (Next.js, React, Vue).

## Contents
- Next.js App Router
- Next.js Pages Router
- React (Vite/CRA)
- Consent Integration
- Common Pitfalls

---

## Next.js App Router

### Basic Setup

Create a GTM/GA4 component in the root layout:

```typescript
// components/analytics/google-analytics.tsx
'use client';

import Script from 'next/script';

const GA_MEASUREMENT_ID = process.env.NEXT_PUBLIC_GA_MEASUREMENT_ID;

export function GoogleAnalytics() {
  if (!GA_MEASUREMENT_ID) return null;

  return (
    <>
      <Script
        src={`https://www.googletagmanager.com/gtag/js?id=${GA_MEASUREMENT_ID}`}
        strategy="afterInteractive"
      />
      <Script id="google-analytics" strategy="afterInteractive">
        {`
          window.dataLayer = window.dataLayer || [];
          function gtag(){dataLayer.push(arguments);}
          gtag('js', new Date());
          gtag('config', '${GA_MEASUREMENT_ID}');
        `}
      </Script>
    </>
  );
}
```

### Route Change Tracking

GA4 with enhanced measurement handles SPA page views automatically via History API changes. However, for more control:

```typescript
// components/analytics/route-tracker.tsx
'use client';

import { usePathname, useSearchParams } from 'next/navigation';
import { useEffect, Suspense } from 'react';

function RouteTrackerInner() {
  const pathname = usePathname();
  const searchParams = useSearchParams();

  useEffect(() => {
    if (typeof window.gtag === 'function') {
      const url = pathname + (searchParams?.toString() ? `?${searchParams.toString()}` : '');
      window.gtag('event', 'page_view', {
        page_path: url,
        page_title: document.title,
      });
    }
  }, [pathname, searchParams]);

  return null;
}

export function RouteTracker() {
  return (
    <Suspense fallback={null}>
      <RouteTrackerInner />
    </Suspense>
  );
}
```

### Add to Root Layout

```typescript
// app/layout.tsx
import { GoogleAnalytics } from '@/components/analytics/google-analytics';
import { RouteTracker } from '@/components/analytics/route-tracker';

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html>
      <body>
        <GoogleAnalytics />
        <RouteTracker />
        {children}
      </body>
    </html>
  );
}
```

### Event Tracking Helper

```typescript
// lib/analytics.ts
type GtagEvent = {
  action: string;
  category?: string;
  label?: string;
  value?: number;
  [key: string]: string | number | undefined;
};

export function trackEvent({ action, ...params }: GtagEvent) {
  if (typeof window.gtag === 'function') {
    window.gtag('event', action, params);
  }
}

// Usage
trackEvent({
  action: 'signup_completed',
  method: 'email',
  plan: 'free',
  lead_source: 'warm_referral',
});
```

### TypeScript Declarations

```typescript
// types/gtag.d.ts
declare global {
  interface Window {
    gtag: (...args: any[]) => void;
    dataLayer: Record<string, any>[];
  }
}

export {};
```

---

## Next.js Pages Router

### Setup with _app.tsx

```typescript
// pages/_app.tsx
import { useRouter } from 'next/router';
import { useEffect } from 'react';
import Script from 'next/script';

const GA_MEASUREMENT_ID = process.env.NEXT_PUBLIC_GA_MEASUREMENT_ID;

export default function App({ Component, pageProps }) {
  const router = useRouter();

  useEffect(() => {
    const handleRouteChange = (url: string) => {
      window.gtag('config', GA_MEASUREMENT_ID, { page_path: url });
    };
    router.events.on('routeChangeComplete', handleRouteChange);
    return () => router.events.off('routeChangeComplete', handleRouteChange);
  }, [router.events]);

  return (
    <>
      <Script
        src={`https://www.googletagmanager.com/gtag/js?id=${GA_MEASUREMENT_ID}`}
        strategy="afterInteractive"
      />
      <Script id="google-analytics" strategy="afterInteractive">
        {`
          window.dataLayer = window.dataLayer || [];
          function gtag(){dataLayer.push(arguments);}
          gtag('js', new Date());
          gtag('config', '${GA_MEASUREMENT_ID}');
        `}
      </Script>
      <Component {...pageProps} />
    </>
  );
}
```

---

## React (Vite/CRA)

### Setup with React Router

```typescript
// components/analytics.tsx
import { useEffect } from 'react';
import { useLocation } from 'react-router-dom';

const GA_MEASUREMENT_ID = import.meta.env.VITE_GA_MEASUREMENT_ID;

export function usePageTracking() {
  const location = useLocation();

  useEffect(() => {
    if (typeof window.gtag === 'function') {
      window.gtag('config', GA_MEASUREMENT_ID, {
        page_path: location.pathname + location.search,
      });
    }
  }, [location]);
}
```

### Add to index.html

```html
<!-- In index.html <head> -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXX');
</script>
```

---

## Consent Integration

### Cookie Consent with GA4

```typescript
// components/analytics/consent.tsx
'use client';

export function initConsent() {
  // Default: deny all
  window.gtag('consent', 'default', {
    analytics_storage: 'denied',
    ad_storage: 'denied',
    ad_user_data: 'denied',
    ad_personalization: 'denied',
  });
}

export function grantConsent(preferences: {
  analytics?: boolean;
  advertising?: boolean;
}) {
  window.gtag('consent', 'update', {
    analytics_storage: preferences.analytics ? 'granted' : 'denied',
    ad_storage: preferences.advertising ? 'granted' : 'denied',
    ad_user_data: preferences.advertising ? 'granted' : 'denied',
    ad_personalization: preferences.advertising ? 'granted' : 'denied',
  });
}
```

### Integration with Cookie Banner

```typescript
// In cookie banner component
import { grantConsent } from '@/components/analytics/consent';

function handleAcceptAll() {
  grantConsent({ analytics: true, advertising: true });
  setCookiePreference('all');
}

function handleAcceptNecessary() {
  grantConsent({ analytics: false, advertising: false });
  setCookiePreference('necessary');
}
```

---

## GTM in SPA (Alternative to gtag.js)

### GTM Container Setup

```typescript
// components/analytics/gtm.tsx
'use client';

import Script from 'next/script';

const GTM_ID = process.env.NEXT_PUBLIC_GTM_ID;

export function GoogleTagManager() {
  if (!GTM_ID) return null;

  return (
    <>
      <Script id="gtm-init" strategy="afterInteractive">
        {`
          window.dataLayer = window.dataLayer || [];
          (function(w,d,s,l,i){w[l]=w[l]||[];w[l].push({'gtm.start':
          new Date().getTime(),event:'gtm.js'});var f=d.getElementsByTagName(s)[0],
          j=d.createElement(s),dl=l!='dataLayer'?'&l='+l:'';j.async=true;j.src=
          'https://www.googletagmanager.com/gtm.js?id='+i+dl;f.parentNode.insertBefore(j,f);
          })(window,document,'script','dataLayer','${GTM_ID}');
        `}
      </Script>
      <noscript>
        <iframe
          src={`https://www.googletagmanager.com/ns.html?id=${GTM_ID}`}
          height="0"
          width="0"
          style={{ display: 'none', visibility: 'hidden' }}
        />
      </noscript>
    </>
  );
}
```

### SPA Route Change via Data Layer

```typescript
// components/analytics/route-tracker.tsx
'use client';

import { usePathname } from 'next/navigation';
import { useEffect } from 'react';

export function GTMRouteTracker() {
  const pathname = usePathname();

  useEffect(() => {
    window.dataLayer?.push({
      event: 'virtual_pageview',
      page_path: pathname,
      page_title: document.title,
    });
  }, [pathname]);

  return null;
}
```

---

## Common Pitfalls

### 1. Double Page Views

**Problem:** GA4 enhanced measurement tracks History API changes + custom page_view events = double counting.

**Solution:** Either disable enhanced measurement page views (in GA4 Admin) and rely on custom tracking, OR don't send custom page_view events.

### 2. Missing Initial Page View

**Problem:** SPA loads, GA4 script initializes asynchronously, first page view is missed.

**Solution:** `gtag('config', 'G-XXXXXXXX')` automatically sends a page_view. Ensure the config call happens after the script loads.

### 3. Stale Page Titles

**Problem:** `document.title` hasn't updated when the route change event fires.

**Solution:** Use `requestAnimationFrame` or `setTimeout` to delay title capture:

```typescript
useEffect(() => {
  requestAnimationFrame(() => {
    window.gtag('event', 'page_view', {
      page_title: document.title,
      page_path: pathname,
    });
  });
}, [pathname]);
```

### 4. Search Params Not Tracked

**Problem:** Route changes that only change search params (e.g., filters) aren't tracked.

**Solution:** Include `searchParams` in the useEffect dependency array (shown in the App Router example above).

### 5. Server Components Sending Events

**Problem:** Attempting to call `gtag()` in a Server Component.

**Solution:** All analytics code must be in `'use client'` components. Use event handlers or useEffect for tracking.
