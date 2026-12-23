---
name: marketing-audit
description: Audits connected Google Ads, Meta Ads, Amazon Ads, GA4, organic social and Shopify data for wasted spend, weak performers and quick optimization opportunities. Use for account health checks, wasted-spend audits or broad performance reviews.
---

# Marketing audit

Review connected platforms over one date range, find waste and weak performers, and recommend prioritized next steps.

## Tools

| Question                                       | Tool                                                                                    |
| ---------------------------------------------- | --------------------------------------------------------------------------------------- |
| Google Display and Video placement waste       | `gads_get_wasted_placement_spend`                                                       |
| Google campaign and PMax performance           | `gads_get_campaign_performance`, `gads_get_pmax_performance`                            |
| PMax channel mix                               | `gads_get_pmax_channel_breakdown`                                                       |
| Google impression share                        | `gads_get_impression_share`                                                             |
| Google account changes                         | `gads_get_change_history` with `gads_get_data_segment_changes`                          |
| Amazon Ads spend, sales, ROAS and ACOS         | `amazon_ads_get_campaign_performance`, `amazon_ads_list_campaigns`                      |
| Amazon Ads account changes                     | `amazon_ads_get_history`                                                                |
| Meta performance ranking                       | `analyze_meta_ads_live_performance`                                                     |
| Meta performance for exact dates or breakdowns | `ads_get_ad_entities`                                                                   |
| Meta trends                                    | `ads_insights_time_series`                                                              |
| Meta video, auction and learning checks        | `get_video_performance_metrics`, `get_auction_diagnostics`, `get_learning_phase_status` |
| Site traffic                                   | `ga4_run_report`, `ga4_rank_meta_ads_creative_site_traffic`                             |
| Organic Facebook and Instagram                 | `analyze_meta_page_live_performance`                                                    |
| Store revenue                                  | `shopify_get_order_summary`, `shopify_get_daily_metrics`                                |

## Workflow

Cover the platforms that are connected and in scope.

1. **Google Ads**
   - Find placements with spend and no conversions. This tool excludes PMax and Demand Gen, so say so.
   - Review top-spending campaigns for ROAS and CPA outliers.
   - Suggest a PMax channel breakdown if PMax may explain the waste.
2. **Meta Ads**
   - Rank by spend, highest first, with at least 10 rows.
   - Review `fullPullScan.roasOutliers` across all returned rows, not just the top few.
   - Compare copied ads with their originals using `fullPullScan.copyOriginalPairs`.
   - If `fullPullScan.followUpRequired` is set, check the audience mix with `ads_get_ad_entities` and `breakdowns: ["user_segment_key"]` before calling an ad a winner.
3. **Amazon Ads**, when connected
   - Rank campaigns by `cost` and compare ROAS and ACOS. If `source` is `pending`, say metrics are still syncing.
4. **GA4**
   - Review sessions by channel group and source/medium. A high Unassigned or `(not set)` share is a tracking warning.
5. **Organic social and Shopify,** when connected and relevant.
6. **Combine.** Align dates, quantify waste and separate correlation from cause.

For low performers, check whether the trend is improving, stable or worsening with `ads_insights_time_series` before suggesting a pause. For creative fatigue, use the `meta-ads-diagnostic` skill.

## Rules

- Use the same dates everywhere and check the range that each tool returns.
- Use GA4 for sessions and Shopify for store revenue. Do not add attributed revenue across ad platforms.
- Judge value with ROAS and average order value when order values vary. Cost per result alone can mislead.
- Use the user's target ROAS or CPA. If none is given, state your assumption.
- Say when totals cover only the top rows and not the whole account.
- The last 1 to 3 days may still change.
- Google daily budgets belong to campaigns or shared budgets, not ad groups. When suggesting a shift, show before and after amounts that balance unless the user wants a different total.
- Do not cut brand-building or competitor campaigns only because branded search has a higher ROAS.
- Avoid repeating the same query for the same scope.
- Recommend actions only. Never imply that an account was changed.

## Answer format

1. Summary: largest opportunity and estimated waste, with dates.
2. Findings by platform, with a table when comparing three or more items.
3. Cross-platform patterns.
4. Up to five recommendations, marked high, medium or low priority, each tied to evidence.
5. Data notes: conversion definition, attribution, partial periods, row limits and platforms not checked.
