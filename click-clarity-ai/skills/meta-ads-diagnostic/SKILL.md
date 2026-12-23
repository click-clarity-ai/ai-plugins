---
name: meta-ads-diagnostic
description: Diagnoses Meta Ads performance for the connected account. Use for top or worst ads, video views, 3-second hook rate, hold rate, ThruPlays, creative fatigue or burnout, frequency, learning phase, auction rankings, average daily spend, or audience targeting.
---

# Meta Ads diagnostic

Pick the section that matches the question. The main metric must be the one the user asked about. Other metrics add context but do not replace it.

## Rules for every request

- Use the user's dates. On follow-ups, keep the earlier dates unless the user changes them.
- Check the dates each tool returns and cite them. A `date_preset` can override the requested range, so use the dates the result reports. If they differ from the request, use `ads_get_ad_entities` with explicit dates or disclose the difference.
- `time_range` is a JSON string, such as `"{\"since\":\"YYYY-MM-DD\",\"until\":\"YYYY-MM-DD\"}"`.
- Some tools require `ad_account_id`. Get it from `ads_get_ad_accounts`. ClickClarity limits every call to the account connected to the workspace.
- Keep `ad_id` beside `ad_name`, because names can repeat.
- If the user challenges a finding, recheck the original calculation before changing dates or metrics. If it was unsupported, say so and correct it.
- Recommend changes for the user to make. Never imply that an account was edited.

## A. Performance ranking

| Question           | Main metric and tool                                                                          |
| ------------------ | --------------------------------------------------------------------------------------------- |
| Most video views   | 3-second views, `get_video_performance_metrics` with `rank_by: "video_3_sec_watched_actions"` |
| Best or worst hook | Hook rate, section B                                                                          |
| Best hold          | ThruPlays divided by 3-second views                                                           |
| Fatigue or burnout | Trend in frequency and CPA, section C                                                         |
| Best converting    | ROAS, CPA and order value, `analyze_meta_ads_live_performance`                                |

- For the biggest spenders, rank by spend, highest first, with a limit of 10 or more.
- Review `fullPullScan.roasOutliers` before concluding. If `fullPullScan.followUpRequired` is set, run the suggested audience breakdown first.
- Use `roas` and `aov` from the tool. Do not rely on cost per result alone when order values vary.
- State the conversion event, attribution setting and dates.
- For weekly or daily charts, use `ads_get_ad_entities` or `ads_insights_time_series`, not a period summary.
- For learning status across the account, call `get_learning_phase_status` without a list of entity IDs. For specific ads or ad sets, use `query_mode: "entities"` with a short `entity_id` list.
- Use `get_auction_diagnostics` when rankings help explain the main metric.

## B. Hook rate

Hook quality is a rate, not a count. More 3-second views usually just means more delivery.

- Hook rate = 3-second views / video plays
- If plays are unavailable, use 3-second views / impressions and label it a proxy.
- Hold rate = ThruPlays / 3-second views

Call `get_video_performance_metrics`:

```json
{ "rank_by": "hook_rate", "rank_order": "asc", "min_impressions": 1000, "limit": 15 }
```

- An ascending result lists the weakest hooks first. Its `ranking_winner` is the worst hook, not the best ad.
- Compare each ad with `median_hook_rate`, over the same dates and with enough impressions.
- Include video ads only. Rows with zero plays and zero 3-second views are not weak hooks.
- If `hook_diagnosis_supported` is false, explain the limit and do not diagnose the hook.
- Never use link clicks as the denominator. 25% views and 30-second views do not replace 3-second views.
- Report hook and hold separately. High ThruPlay volume does not prove a strong hook.
- ThruPlay means 15 seconds, or completion for shorter videos, so note large differences in length.

Show impressions, plays, 3-second views, hook rate, ThruPlays and hold rate. Suggest new openings for weak hooks and changes to the body for weak holds.

## C. Creative fatigue

A single-period snapshot cannot prove fatigue. Make two calls over the same dates, defaulting to the last 30 days.

1. **Screen** active ads by spend with `ads_get_ad_entities`:

   ```json
   {
     "level": "ad",
     "date_preset": "last_30d",
     "fields": [
       "id",
       "name",
       "spend",
       "frequency",
       "reach",
       "impressions",
       "ctr",
       "cpm",
       "actions",
       "cost_per_action_type"
     ],
     "filtering": [{ "field": "ad.effective_status", "operator": "IN", "value": ["ACTIVE"] }],
     "sort": "spend_descending",
     "limit": 25
   }
   ```

2. **Confirm** up to about 6 suspects with `ads_insights_time_series`, passing their IDs in `entity_ids`. Leave `granularity` unset for automatic daily or weekly buckets.

Read `burnout_signal`, `frequency_trend` and `cpa_trend`. Ignore buckets where `bucket_complete` is not true.

| Pattern                                       | Reading                                  |
| --------------------------------------------- | ---------------------------------------- |
| Frequency and CPA both rise over full buckets | Fatigue supported                        |
| High frequency, CPA steady or falling         | Audience repetition, not fatigue         |
| Frequency flat, reach down, CPM up            | Higher delivery cost, not fatigue        |
| No usable trend data                          | Suspected only. Do not call it confirmed |

Weekly buckets start on the first day of the range, not on calendar weeks. Suggest a creative refresh only for supported fatigue.

## D. Average daily spend since the account started

Use actual spend, not budgets. Call `ads_get_ad_entities` at `level: "account"` with `fields: ["spend"]`:

1. `date_preset: "maximum"` with `time_increment: "monthly"` to find the first month with spend.
2. `time_range` from that month to the latest full day with `time_increment: "1"`.
3. `date_preset: "maximum"` with no increment to check the total.

Average daily spend = total spend / days with spend above zero. Do not divide by calendar days or guess active days from monthly rows. Meta's history is limited to about 37 months and uses the account's timezone.

## E. Audience targeting

1. Find the ad ID, using `fetch_meta_ads_live_data` if needed.
2. Call `get_audience_targeting` once with `entity_level: "ad"`. Do not use campaign level for Advantage+ campaigns.
3. List location, age, gender, interests, custom audiences, exclusions and Advantage+ settings.

## Answer format

1. The finding, with dates.
2. A table of up to five ads on the metric asked about, or a list for targeting.
3. Why, using the supporting metrics.
4. Specific recommendations for Ads Manager.
5. Data notes: metric definitions, attribution, minimum delivery, row limits and partial periods.
