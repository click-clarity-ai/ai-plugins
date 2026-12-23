---
name: amazon-ads-performance
description: Analyzes Amazon Ads Sponsored Products, Sponsored Brands and Sponsored Display performance from stored daily metrics. Use for Amazon spend, sales, ACOS, Amazon ROAS, Amazon campaign tables, or Amazon budget, bid and status changes.
---

# Amazon Ads performance

Use this skill when the user asks about Amazon Ads, Sponsored Products, Sponsored Brands, Sponsored Display, ACOS, Amazon ROAS or Amazon campaign spend.

## Tools

| Need                           | Tool                                  | Returns                                                                                                                                                    |
| ------------------------------ | ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Profile totals and daily trend | `amazon_ads_get_campaign_performance` | Daily stored metrics for the workspace-selected Amazon Ads profile: `cost` (spend), `clicks`, `impressions`, `sales`, `purchases`                          |
| Campaign table                 | `amazon_ads_list_campaigns`           | Stored campaigns with `campaignId`, `name`, `adProduct`, `state` and date-range `cost`, `clicks`, `impressions`, `sales`, `purchases`, highest spend first |
| Change history                 | `amazon_ads_get_history`              | Live budget, status, bid and name changes for campaigns, ad groups and keywords                                                                            |
| Connection or region issues    | `amazon_ads_list_profiles`            | Advertising profiles available to the connected Login with Amazon grant                                                                                    |

All four tools are read-only and scoped to the workspace-selected Amazon Ads profile.

## Arguments

- `date_from` and `date_to` are inclusive `YYYY-MM-DD` dates. Pass them explicitly. If omitted, the connector uses the last 7 complete UTC days.
- `amazon_ads_get_history` covers about the last 90 days.

```json
{ "date_from": "YYYY-MM-DD", "date_to": "YYYY-MM-DD" }
```

## Workflow

1. For totals or a trend, call `amazon_ads_get_campaign_performance`.
2. For campaign rankings or a campaign table, call `amazon_ads_list_campaigns`.
3. When explaining a move, call `amazon_ads_get_history` for the same window and a few days before it.
4. Compare with the preceding period of equal length when useful.

## Rules

- Performance and campaign tools read already-synced daily metrics. Do not wait on live Amazon reports.
- If `source` is `pending`, say Amazon Ads metrics are still syncing and can take a few hours after the profile is connected. Do not treat it as a connection failure or retry the same call in this turn.
- Empty spend on a new or test profile is valid once sync completes.
- `cost` is spend. ROAS = `sales` / `cost`. ACOS = `cost` / `sales`. When sales are zero, say ROAS is 0 and ACOS is undefined.
- Amazon `sales` are Amazon-attributed sales. Do not add them to Meta or Google attributed revenue.
- If the tool reports missing Amazon Ads auth or no selected profile, say Amazon Ads is not connected for this workspace.
- Recommend changes for the user to make. Never imply that an Amazon campaign was paused, created or edited.

## Answer format

1. The finding, with dates.
2. A table of daily totals or top campaigns: spend, sales, purchases, ROAS and ACOS.
3. Changes in the same period, described as followed by or associated with the move.
4. Next checks.
5. Data notes: stored daily metrics, sync status and attribution.
