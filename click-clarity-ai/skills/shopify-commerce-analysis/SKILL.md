---
name: shopify-commerce-analysis
description: Analyzes the connected Shopify store's revenue, orders, average order value, refunds, discounts and products. Use for store performance, why sales changed, product contribution, or how store revenue compares with ad-platform revenue.
---

# Shopify commerce analysis

Shopify is the source for store orders and revenue. Ad platforms report attributed revenue, which is a different measure.

## Tools

- `shopify_get_order_summary` for period totals
- `shopify_get_daily_metrics` for daily trends
- `shopify_get_orders` for order detail
- `shopify_get_products` for product detail

## Rules

1. Use the user's dates and compare with the preceding period of equal length when useful.
2. When calculating from orders, fetch every page. Never report a full-period total from the first page.
3. Separate gross sales, discounts, refunds and net sales. Prefer net sales when refunds or discounts are material.
4. The number of refunded orders is not the refunded amount.
5. Average order value = sales / orders. State which sales figure you used.
6. Do not invent metrics that the tools did not return.
7. Report customer data in aggregate unless the user asks about a specific order.

## Why sales changed

Start with `revenue = orders x average order value`.

1. Measure the change in revenue, orders and average order value.
2. Check whether refunds or discounts explain the change in net sales.
3. Use daily data to find when it began.
4. Check which products contributed most.
5. Look at ad or GA4 data only if order volume changed and those platforms are connected.

Rank the drivers by contribution. Separate confirmed findings from possible explanations.

## Shopify versus ad platforms

1. Pull Shopify net sales, then spend and attributed revenue from each platform for the same dates. For Amazon Ads, use `amazon_ads_get_campaign_performance`.
2. Compare each platform with Shopify separately. Never add Meta, Google and Amazon attributed revenue and call it store revenue, because more than one platform can claim the same order.
3. If useful, calculate MER = Shopify net sales / total ad spend.
4. Explain gaps with possible causes such as attribution windows, view-through credit, refunds, timezones, consent loss or modeled conversions. Confirm one only if the data shows it.

## Answer format

1. What changed, with dates.
2. The main drivers, in order.
3. A short table of the metrics that matter.
4. What needs attention next.
5. Data notes: revenue definition, currency, timezone and incomplete data.
