# GA4 E-commerce Tracking

Complete implementation guide for GA4 e-commerce events from product view through purchase.

## Contents
- Event Flow
- Product Data Structure
- Implementation (gtag.js)
- Implementation (GTM/dataLayer)
- SaaS Subscription Tracking
- Debugging E-commerce

---

## Event Flow

Standard e-commerce funnel events:

```
view_item_list → view_item → add_to_cart → view_cart → begin_checkout → add_shipping_info → add_payment_info → purchase
```

Additional events:
- `remove_from_cart` — Item removed from cart
- `refund` — Full or partial refund
- `select_item` — Item clicked from a list
- `select_promotion` — Promotion clicked
- `view_promotion` — Promotion viewed

---

## Product Data Structure

### Item Object

Every e-commerce event includes an `items` array:

```javascript
{
  item_id: 'SKU123',           // Required
  item_name: 'Product Name',   // Required
  affiliation: 'Store Name',
  coupon: 'SUMMER20',
  discount: 20.00,
  index: 0,                    // Position in list
  item_brand: 'Brand Name',
  item_category: 'Category',
  item_category2: 'Sub Category',
  item_category3: 'Sub Sub Category',
  item_list_id: 'related_products',
  item_list_name: 'Related Products',
  item_variant: 'Blue / Large',
  location_id: 'L_12345',
  price: 99.99,
  quantity: 1
}
```

---

## Implementation (gtag.js)

### View Item List

```javascript
gtag('event', 'view_item_list', {
  item_list_id: 'products_page',
  item_list_name: 'Products',
  items: [
    { item_id: 'SKU1', item_name: 'Product 1', price: 29.99, index: 0 },
    { item_id: 'SKU2', item_name: 'Product 2', price: 49.99, index: 1 },
  ]
});
```

### View Item

```javascript
gtag('event', 'view_item', {
  currency: 'USD',
  value: 99.99,
  items: [{
    item_id: 'SKU123',
    item_name: 'Product Name',
    price: 99.99,
    item_category: 'Category',
    quantity: 1
  }]
});
```

### Add to Cart

```javascript
gtag('event', 'add_to_cart', {
  currency: 'USD',
  value: 99.99,
  items: [{
    item_id: 'SKU123',
    item_name: 'Product Name',
    price: 99.99,
    quantity: 1
  }]
});
```

### Begin Checkout

```javascript
gtag('event', 'begin_checkout', {
  currency: 'USD',
  value: 99.99,
  coupon: 'SUMMER20',
  items: [{
    item_id: 'SKU123',
    item_name: 'Product Name',
    price: 99.99,
    quantity: 1
  }]
});
```

### Add Payment Info

```javascript
gtag('event', 'add_payment_info', {
  currency: 'USD',
  value: 99.99,
  payment_type: 'credit_card',
  items: [{
    item_id: 'SKU123',
    item_name: 'Product Name',
    price: 99.99,
    quantity: 1
  }]
});
```

### Purchase

```javascript
gtag('event', 'purchase', {
  transaction_id: 'T12345',
  value: 99.99,
  tax: 5.00,
  shipping: 10.00,
  currency: 'USD',
  coupon: 'SUMMER20',
  items: [{
    item_id: 'SKU123',
    item_name: 'Product Name',
    price: 99.99,
    quantity: 1,
    coupon: 'SUMMER20'
  }]
});
```

### Refund

```javascript
// Full refund
gtag('event', 'refund', {
  transaction_id: 'T12345'
});

// Partial refund
gtag('event', 'refund', {
  transaction_id: 'T12345',
  value: 49.99,
  currency: 'USD',
  items: [{
    item_id: 'SKU123',
    price: 49.99,
    quantity: 1
  }]
});
```

---

## Implementation (GTM/dataLayer)

### Data Layer Push Pattern

Always clear ecommerce before pushing:

```javascript
// Clear previous ecommerce data
dataLayer.push({ ecommerce: null });

// Push new event
dataLayer.push({
  event: 'purchase',
  ecommerce: {
    transaction_id: 'T12345',
    value: 99.99,
    tax: 5.00,
    shipping: 10.00,
    currency: 'USD',
    items: [{
      item_id: 'SKU123',
      item_name: 'Product Name',
      price: 99.99,
      quantity: 1
    }]
  }
});
```

### GTM Tag Configuration

For each e-commerce event:
1. Create GA4 Event tag
2. Event name: match the standard name (e.g., `purchase`)
3. Enable "Send Ecommerce Data" checkbox
4. Trigger: Custom Event matching the `event` value in dataLayer

---

## SaaS Subscription Tracking

### Mapping SaaS to E-commerce Events

| SaaS Action | GA4 Event | Items |
|-------------|-----------|-------|
| View pricing page | `view_item_list` | Plans as items |
| View plan details | `view_item` | Selected plan |
| Start trial/signup | `begin_checkout` | Selected plan |
| Enter payment | `add_payment_info` | Selected plan |
| Subscribe | `purchase` | Plan with MRR as value |
| Upgrade | `purchase` | New plan (use coupon for promo) |
| Downgrade | `refund` | Difference in plan value |
| Cancel | `refund` | Remaining subscription value |

### Subscription Purchase Example

```javascript
gtag('event', 'purchase', {
  transaction_id: 'SUB_' + subscriptionId,
  value: monthlyPrice,
  currency: 'USD',
  items: [{
    item_id: planId,
    item_name: planName,
    item_category: 'Subscription',
    item_variant: billingCycle, // 'monthly' or 'annual'
    price: monthlyPrice,
    quantity: 1
  }]
});
```

---

## Debugging E-commerce

### Verification Checklist

- [ ] `items` array present in all e-commerce events
- [ ] `item_id` and `item_name` included in every item
- [ ] `transaction_id` unique for each purchase
- [ ] `value` and `currency` set on purchase events
- [ ] Ecommerce object cleared before each push (`dataLayer.push({ ecommerce: null })`)
- [ ] Events fire in logical order (view → add → checkout → purchase)
- [ ] No duplicate purchase events (guard with transaction ID check)

### Common Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| Revenue not showing | Missing `value` or `currency` | Add both to purchase event |
| Items not in reports | Missing `item_id` or `item_name` | Add required fields |
| Duplicate purchases | Event fires twice | Add transaction ID dedup guard |
| Wrong revenue | Tax/shipping included in item price | Set `value` as total, items at unit price |
| Ecommerce data mixed | Previous ecommerce not cleared | Push `{ ecommerce: null }` before each event |
