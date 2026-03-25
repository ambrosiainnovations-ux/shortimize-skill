# Field Semantics Reference

Load this file whenever you need to interpret, rank, or explain performance metrics from the Shortimize API. Do not present raw field names to users — always translate them using this guide.

---

## The most important field: `outlier_multiplier`

**What it is:** How many times more views this video got compared to the account's median view count.

**Formula (conceptual):** `outlier_multiplier = video_latest_views / account_median_views`

**How to explain it to users:**
- `1.0` = performing at the account's average
- `2.5` = 2.5× the account's typical performance
- `5.0+` = a strong outlier — this video is significantly outperforming the account's norm

**When to use it:** Use `outlier_multiplier` as the primary ranking signal for "which videos/accounts are doing best". It is better than raw view counts because it is normalised per account — a creator with 1M median views and a video at 2M (1x) is less remarkable than a creator with 10K median views and a video at 100K (10x).

---

## Account-level metrics

| Field | Plain English | Good for |
|---|---|---|
| `median_views` | Typical video view count for this account (middle value, not average) | Baseline for what's "normal" for this creator |
| `median_views_non_zero` | Same but ignores videos with 0 views | More reliable baseline — use this over `median_views` when available |
| `mean_views` | Average view count — skewed by viral outliers | Less useful for "typical" performance |
| `most_viewed` | Single highest-viewed video | Peak potential |
| `percent_outperform_10x` | % of this account's videos that got 10× their median | Consistency of outperformance |
| `percent_outperform_25x` | % of this account's videos that got 25× their median | Exceptional consistency — a high value here is rare and significant |
| `total_engagement` | Sum of likes + comments + shares + bookmarks across all tracked videos | Absolute engagement volume |
| `total_views` | Sum of views across all tracked videos | Absolute reach |
| `last_uploaded_at` | Date of most recent video | Recency/activity signal |
| `latest_followers_count` | Most recent follower count | Audience size |
| `checked_at` | When Shortimize last updated this account's data | Data freshness — always note this when reporting |

### Ranking accounts for "who's doing best"

Sort by these fields in this priority order:
1. `percent_outperform_25x` descending — accounts that consistently go viral
2. `median_views_non_zero` descending — accounts with the highest typical performance
3. `outlier_multiplier` on their best video (from `/accounts/{id}/videos`) — peak potential

Do not rank purely by `total_views` or `latest_followers_count` — large accounts skew these unfairly.

---

## Video-level metrics

| Field | Plain English | Good for |
|---|---|---|
| `outlier_multiplier` | Views ÷ account median — how much this video outperforms | Primary ranking signal (see above) |
| `latest_views` | Current total view count | Absolute reach |
| `latest_engagement` | Total likes + comments + shares + bookmarks | Engagement volume |
| `increase_1d` | % view growth in the last 1 day | Currently viral / rapidly growing |
| `increase_7d` | % view growth in the last 7 days | Short-term momentum |
| `increase_14d` | % view growth over 14 days | Medium-term growth |
| `increase_30d` | % view growth over 30 days | Long-term growth / evergreen content |
| `uploaded_at` | Date the video was posted | Age of content |
| `video_length` | Duration in seconds | Content format signal |
| `song_name` | Audio used | Trend audio identification |
| `ad_info_shop` | Whether it's a TikTok Shop ad | Ad format filter |
| `hidden_stats` | Platform is hiding the stats | Data unavailable — note to user |

### Ranking videos for "best performing right now"

Sort by:
1. `outlier_multiplier` desc — for overall outperformance
2. `increase_7d` desc — for what's currently growing fastest
3. `latest_views` desc — for absolute reach (secondary signal only)

### Ranking videos for "recently viral"

Sort by `increase_1d` desc, filtered to `uploaded_at` within last 7 days.

---

## History endpoint fields

Both `GET /accounts/{id}/history` and `GET /videos/{id}/history` return daily arrays with:

| Field | Meaning |
|---|---|
| `date` | The day (YYYY-MM-DD) |
| `views` | Total views recorded that day |
| `likes` | Total likes that day |
| `comments` | Total comments that day |
| `shares` | Total shares that day |
| `bookmarks` | Total bookmarks that day |
| `engagements` | views+likes+comments+shares+bookmarks for that day |
| `ads_upload_count` | Number of new videos uploaded that day (account history only) |
| `total_ads` | Total videos being tracked on that day |

**How to summarise a history array:**
- Calculate total views over the period: sum of `views`
- Identify the peak day: max `views`
- Calculate upload cadence: sum of `ads_upload_count` ÷ number of days
- Direction: compare first 3 days average vs last 3 days average to determine up/down/flat

---

## Tier-gated fields

These fields return masked/null values on Limited and Basic plans:

- `history_array` on `GET /accounts` (deprecated field — use the dedicated history endpoint)
- `GET /organisation/history` returns only 1 result on Limited/Basic
- All `GET /accounts/{id}`, `GET /videos/{id}` and history endpoints are Premium-only

When a field is null or masked, note it in the report rather than silently omitting it.
