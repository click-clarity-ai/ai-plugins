---
name: ga4-analysis
description: Analyzes GA4 website traffic for the connected property. Use for sessions, visitors, channel mix, source and medium, landing pages, high Direct or Unassigned traffic, suspected bot traffic, or which Meta creative drove site sessions.
---

# GA4 analysis

GA4 is the source for sessions, visitors and site traffic. Use ad platform tools for spend, impressions and clicks.

## Choose the tool

| Need | Tool |
|---|---|
| Channel, source, medium, campaign, page, device or country | `ga4_run_report` |
| Which Meta creative drove site sessions | `ga4_rank_meta_ads_creative_site_traffic` |
| Unsure of a dimension or metric name | `ga4_get_metadata`, once |

For why a metric moved, use the `ga4-cross-platform-investigation` skill.

## `ga4_run_report` arguments

Pass arrays, not stringified JSON. Use at most 9 dimensions and 10 metrics.

```json
{
  "dateRanges": [{ "startDate": "YYYY-MM-DD", "endDate": "YYYY-MM-DD" }],
  "dimensions": [
    { "name": "sessionDefaultChannelGroup" },
    { "name": "sessionSource" },
    { "name": "sessionMedium" }
  ],
  "metrics": [{ "name": "sessions" }, { "name": "activeUsers" }, { "name": "conversions" }]
}
```

If a call fails validation, correct its shape once. After two failures on the same tool, stop, use the evidence you have and report the gap.

## High Direct or Unassigned traffic

- **Direct**, `(direct) / (none)`: GA4 found no referrer or campaign. This often means lost attribution, not only typed-in visits.
- **Unassigned**, `(not set)`: GA4 could not assign a channel. This is a strong sign of a tagging, tracking or consent problem.

1. Pull the channel mix with the report above.
2. If either share is material, add `landingPage` with `sessions`, `averageSessionDuration`, `engagementRate` and `bounceRate`.
3. Match the pattern to likely causes: blocked or late tags, consent mode, lost cookies, missing UTM or click IDs, redirects that drop parameters, stripped referrers, or broken cross-domain linking.
4. High Unassigned points first to implementation and consent. High Direct alongside ad clicks with few paid sessions points first to lost attribution. Present these as hypotheses to verify.

## Suspected bot traffic

Pull `sessions`, `averageSessionDuration` and `engagementRate` by `country`, by `sessionSourceMedium` and `sessionCampaignName`, and by `landingPage`.

Flag a cluster only when both are true:

1. The volume or location is unusual for this business or against the prior period.
2. Average session duration is under 3 seconds, or engagement rate is far below the site baseline.

For each cluster, cite source, medium, campaign, page and session count. GA4 does not label bots, so call this a heuristic and suggest how to confirm it.

## Answer format

Lead with the finding and dates, then show the key numbers in a table, explain the likely cause and end with next checks. Report GA4 limits separately. Never invent missing totals.
