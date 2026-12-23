---
name: cross-platform-analysis
description: Compares Google Ads, Meta Ads, Amazon Ads, GA4, organic social and store results over the same dates. Use when the user asks how a change on one platform relates to another, whether ads lifted site traffic, or how channels compare on efficiency.
---

# Cross-platform analysis

Fetch each platform with its own tool, align the dates, then compare. Choose the matching pattern below and run its tools directly.

## Tools

| Question                                     | Tool                                                                                                                                |
| -------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Google Ads spend, CPC, conversions, PMax     | `gads_get_campaign_performance`                                                                                                     |
| Google search queries (excludes PMax)        | `gads_get_search_terms`                                                                                                             |
| PMax search categories                       | `gads_get_pmax_search_term_insights`                                                                                                |
| PMax queries for one campaign                | `gads_get_pmax_search_terms`                                                                                                        |
| Amazon Ads spend, sales, ROAS, campaigns     | `amazon_ads_get_campaign_performance` or `amazon_ads_list_campaigns`. Stored daily metrics; `source: "pending"` means still syncing |
| Meta Ads delivery, CPC, ROAS                 | `analyze_meta_ads_live_performance`, or `ads_get_ad_entities` for exact dates                                                       |
| Site sessions by Meta paid creative          | `ga4_rank_meta_ads_creative_site_traffic`                                                                                           |
| Site sessions by channel, source or campaign | `ga4_run_report`                                                                                                                    |
| Facebook and Instagram organic               | `analyze_meta_page_live_performance`                                                                                                |
| Store orders, net sales, refunds             | `shopify_get_order_summary`                                                                                                         |

## Rules

1. GA4 is the source for sessions, visitors and site traffic. Ad clicks are not sessions.
2. Shopify is the source for store revenue. Never add Meta, Google and Amazon attributed revenue together, because more than one platform can claim the same order.
3. Use the same dates for every platform. For a before-and-after question, also pull the prior period of equal length.
4. Check the date range each tool returns. If one used a different window, retry with a tool that accepts explicit dates or disclose the mismatch.
5. Two metrics moving together is a correlation, not proof of cause.
6. If a platform is disconnected, say so and continue with the rest.

## Patterns

**A. Spillover: a campaign changed. What happened elsewhere?**

1. Confirm the change on the original platform, current and prior period.
2. Pull the other ad platform for the same windows: spend, CPC, impressions and clicks.
3. Pull GA4 sessions by `sessionDefaultChannelGroup` and `sessionSourceMedium`.
4. Say whether the evidence looks like substitution (one down, one up, total flat) or a lift (total site sessions also up).

**B. Lift: did Meta campaigns raise site traffic?**

1. Rank Meta paid sessions with `ga4_rank_meta_ads_creative_site_traffic`.
2. Compare with Meta spend and clicks for the same dates.

**C. Channel efficiency snapshot**

1. Top Google campaigns by cost.
2. Top Meta campaigns by spend.
3. Top Amazon Ads campaigns by spend, when Amazon Ads is connected.
4. GA4 sessions by channel group.
5. If Shopify is connected, calculate MER as Shopify net sales divided by total ad spend, and state that definition.

**D. Paid versus organic social**

1. Paid delivery from Meta Ads.
2. Organic reach and engagement from the Page tool.
3. GA4 social sessions, split by source and medium.

## Answer format

1. What changed: metric, entity, period and size.
2. What moved elsewhere in the same period.
3. Site or store impact.
4. Interpretation: one or two explanations, ranked by strength of evidence.
5. What the data cannot show, such as view-through, offline sales or attribution overlap.
6. Next checks.
