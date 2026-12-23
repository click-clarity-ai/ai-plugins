---
name: ad-account-changes
description: Reports what changed in connected Meta Ads, Google Ads and Amazon Ads accounts and what followed. Use for change history, who edited budgets, status, bids or targeting, Customer Match uploads, or whether an account edit lines up with a metric move.
---

# Ad account changes

Answer "what changed?" from live change history, then compare performance before and after the material changes.

## Tools

| Platform       | Tool                                                                                                  | Returns                                                                                                                                         |
| -------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Meta Ads       | `ads_get_activity_history`                                                                            | Budget (old to new), status, bid, targeting, placement, optimization, creative and schedule edits, ad review outcomes, with actor and timestamp |
| Google Ads     | `gads_get_change_history`                                                                             | Campaign, budget, ad, asset, bidding and criteria changes. Google keeps about 30 days                                                           |
| Google Ads     | `gads_get_data_segment_changes`                                                                       | Customer Match and data segment uploads, which change history often omits                                                                       |
| Amazon Ads     | `amazon_ads_get_history`                                                                              | Budget, status, bid and name changes on campaigns, ad groups and keywords. About 90 days of history                                             |
| Stored history | `bci_what_changed`, `bci_get_business_timeline`, `bci_get_event_impact`, `bci_get_business_learnings` | Store pricing, stock and discount changes, email sends, older history and recurring patterns. Not a substitute for the live calls above         |

If the user names one platform, call only that platform's tools. Otherwise cover every connected ad platform in scope.

## Workflow

1. **Set the window.** Use the user's dates. When explaining a metric move, start at least 7 days before it. Say so if the request goes past Google's 30-day limit.
2. **Fetch changes.** For Google, always call both `gads_get_change_history` and `gads_get_data_segment_changes`.
3. **Pick the material changes:** budget moves of 20% or more, status changes on entities that were spending, bid strategy or optimization goal changes, targeting or placement changes, new or edited creative on top spenders, ad rejections, and Customer Match list replacements. Skip renames unless asked.
4. **Fetch what followed.** For the affected entities, pull performance for equal-length windows before and after with `ads_get_ad_entities`, `ads_insights_time_series`, `gads_get_campaign_performance` or `amazon_ads_list_campaigns`. Change rows are not performance evidence.
5. **Connect the two** using the rules below.

## Rules

- Write "followed by", "associated with" or "coincided with". Do not claim that a change caused a result.
- Flag overlapping edits within about 3 days, seasonality, promotions, day of week and tracking changes. If confounded, say the effect cannot be isolated.
- Cite platform, timestamp, entity, old and new value, and actor for each change.
- Label confidence low, medium or high. Fewer than 3 days of data after the change is low.
- Significant Meta edits can restart learning. Confirm with `get_learning_phase_status` when it matters.
- An empty result does not prove a quiet account. Meta's log omits delivery automation, and Google's omits most segment uploads.
- For segment jobs, `SUCCESS` means the upload finished, `RUNNING` or `PENDING` means it is in progress, and `FAILED` is not a replacement. Jobs are listed newest first and may fall outside the requested window.
- Recommend changes for the user to make. Never imply that an account was edited.

## Answer format

1. Summary: number of material changes per platform, the most notable ones and what followed.
2. Timeline table, newest first: date, platform, level, entity, old to new, actor.
3. What followed: metric before and after, confidence and overlapping changes.
4. Data notes: window, timezone, platforms not checked and history limits.
