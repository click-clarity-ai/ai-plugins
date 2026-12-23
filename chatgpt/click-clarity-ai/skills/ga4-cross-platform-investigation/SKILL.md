---
name: ga4-cross-platform-investigation
description: Investigates why a GA4 website metric moved, which channels or pages contributed, whether outliers or tracking explain it, and whether Google Ads or Meta Ads is a plausible driver. Not for routine GA4 lookups.
---

# GA4 cross-platform investigation

Narrow the movement to the smallest set of evidence that explains most of it.

## Minimum evidence

Make at least two different data calls before concluding:

1. `ga4_run_report` by `date`, with the exact metric and its underlying volumes.
2. A second `ga4_run_report` by channel, page, device or country, or the relevant ad platform tool.

To say a paid platform was involved, you need GA4 evidence plus `gads_get_campaign_performance` for Google Ads, `analyze_meta_ads_live_performance` / `ads_get_ad_entities` for Meta Ads, or `amazon_ads_get_campaign_performance` for Amazon Ads. Never say a platform was checked if its tool did not run.

## Reasoning rules

1. Rank segments by contribution to the change, not by size.
2. State the exact metric. `averageSessionDuration` is not engagement time. If you use a proxy, name it.
3. If "top" or "highest" is ambiguous for a duration metric, report both total and per-unit average.
4. Exclude today, or label it partial. GA4 data can keep settling for 24 to 48 hours.
5. Never average subgroup averages. Rebuild them from numerator and denominator.
6. Do not claim a contribution percentage without the arithmetic. Otherwise call it directional.
7. Never say tracking problems are ruled out. Reports alone cannot show that.
8. Timing or a UTM label alone does not show that an ad platform drove the change.

## Check the data first

- Material `(other)`, thresholding or sampling lowers confidence.
- If the row count equals the limit, assume truncation and raise the limit or narrow the dates.
- `sessions` adds up across session-scoped dimensions such as `landingPage` and `sessionSourceMedium`. It does not add up across `pagePath`.
- `activeUsers` and `totalUsers` do not add up across segments or days.
- Compare the breakdown with the unsegmented total. If they do not reconcile, fix the query before using it.
- On a failed or contradictory result, retry once with fewer dimensions or a narrower range. After two failures on a tool, move on and report the gap.

## Steps

Stop when the evidence is sufficient. Most cases need no more than 6 to 10 calls.

1. **Establish the change.** Use 14 to 30 days by `date`. Report baseline, window, absolute and percentage change, and counts. Say if it is within normal variation.
2. **Check the denominator.** Average up with sessions down suggests a mix effect. Total up with a flat average suggests volume. Average up with flat sessions and events suggests outliers or instrumentation.
3. **Break down acquisition** by `sessionDefaultChannelGroup` and `sessionSourceMedium`, then `sessionCampaignName`, for both periods.
4. **Break down pages.** This is required for duration or engagement questions. Use `landingPage` for session metrics, and `pagePath` with `userEngagementDuration`, `screenPageViews` and `eventCount` for page behavior.
5. **Check device and country** if the pattern is still unclear.
6. **Remove outliers and recompute.** Say whether the change survives and show the new number.
7. **Check ad platforms** only when the movement sits in paid traffic or the user asks. Align dates and timezones, then test whether delivery and landing-page traffic moved together.

## Contribution math

For additive metrics:

- `segment_delta = current - prior`
- `share_of_change = segment_delta / total_delta`

For averages, separate the rate effect (values changed within segments) from the mix effect (traffic moved between segments).

## Signs of a tracking problem

Implausible durations, unrelated pages moving together, a metric shift without traffic or events, self-referrals, sudden Direct or Unassigned growth, one browser or country dominating, or a change that starts at a site or tag release. Confirming this requires inspecting the tags and event stream.

## Answer format

1. Finding: metric, change, period and strongest explanation.
2. Evidence, in order of contribution, with volumes and arithmetic.
3. Outlier check: the recomputed metric, or why it was not possible.
4. Ad platform check, only if one ran, with attribution and click-versus-session caveats.
5. Interpretation: separate confirmed facts, inferences and open hypotheses.
6. Confidence: high, moderate or low, with the reason. Use moderate at most when data is partial, sampled, thresholded or directional.
7. One to three next checks tied to the findings.
