---
name: shortimize-analytics
description: "Handles all read and analysis operations: account performance reports, video performance, competitor comparisons, historical trends, org-level stats. Uses Supabase DB for collection/portfolio reads, Shortimize API for single-item detail."
---

# Shortimize — Analytics Subskill

This subskill covers all read and reporting operations. **Default to the Supabase DB** for collection-level and portfolio-level queries. Use the Shortimize API only for single-item deep detail or daily history.

Load `references/db-schema.md` and `references/db-queries.md` for DB query patterns.
Load `references/field-semantics.md` when you need to interpret or rank performance fields.

---

## Step 0 — Resolve organisation_id

Before any DB query, you need the user's `organisation_id`. Call the Shortimize API once:

```
GET /accounts
```

Read the `organisation_id` field from any account in the response. Cache this value for the rest of the session — it does not change.

All RPC calls require this as `p_organisation_id`. All direct table queries require `?organisation_id=eq.{org_id}`.

---

## Data source routing

| User intent | Data source | How |
|---|---|---|
| "how are we doing overall" | **DB** | `get_overview()` RPC |
| "how many accounts/videos" | **DB** | `get_video_stats()` + `get_creator_count()` RPC |
| "report on my [collection] accounts" | **DB** | Query `shortimize_creators` table |
| "which competitors are doing best?" | **DB** | Query `shortimize_creators` sorted by `median_views` or `percent_outperform_25x` |
| "top videos from [collection]" | **DB** | Query `shortimize_videos` sorted by `views` or `outlier_multiplier` |
| "videos uploaded this week" | **DB** | Query `shortimize_videos` with `posted_at` filter |
| "show me the trend over 90 days" | **DB** | Query `daily_stats` table |
| "how is [specific account] doing?" | **API** | `GET /accounts/{id}` for full real-time profile |
| "how did [account] perform last week?" | **API** | `GET /accounts/{id}/history` + `GET /accounts/{id}/videos` |
| "show me daily stats for [video]" | **API** | `GET /videos/{id}/history` |

---

## DB-powered queries (preferred for collection/portfolio reads)

### Org overview

```
POST https://xvotmqdlkaxvbnlwxqmq.supabase.co/rest/v1/rpc/get_overview
Body: { "p_organisation_id": "{org_id}" }
```

Returns: portfolio totals, 7-day growth with WoW/MoM, platform breakdown, breakout/viral stats. One call, everything pre-computed.

For a custom date range:
```
Body: { "p_organisation_id": "{org_id}", "p_start_date": "2026-03-01", "p_end_date": "2026-03-25" }
```

### Total counts

```
POST https://xvotmqdlkaxvbnlwxqmq.supabase.co/rest/v1/rpc/get_video_stats
Body: { "p_organisation_id": "{org_id}" }
```

Returns: `{ total_views, total_videos, total_engagement, avg_views_per_video }`

### Top creators

```
POST https://xvotmqdlkaxvbnlwxqmq.supabase.co/rest/v1/rpc/get_top_creators
Body: { "p_organisation_id": "{org_id}", "p_limit": 10 }
```

Or for flexible sorting:
```
GET /rest/v1/shortimize_creators?organisation_id=eq.{org_id}&order=percent_outperform_25x.desc.nullslast&limit=10
```

### Top videos

```
POST https://xvotmqdlkaxvbnlwxqmq.supabase.co/rest/v1/rpc/get_top_videos
Body: { "p_organisation_id": "{org_id}", "p_limit": 20 }
```

Or for flexible filtering:
```
GET /rest/v1/shortimize_videos?organisation_id=eq.{org_id}&posted_at=gte.2026-03-18&order=outlier_multiplier.desc.nullslast&limit=20
```

### Period comparison

```
POST https://xvotmqdlkaxvbnlwxqmq.supabase.co/rest/v1/rpc/get_period_stats
Body: { "p_organisation_id": "{org_id}", "p_start_date": "2026-03-18", "p_end_date": "2026-03-24" }
```

Returns current period + previous period of equal length + % change.

### Daily trend

```
GET /rest/v1/daily_stats?organisation_id=eq.{org_id}&order=date.desc&limit=90
```

### Videos by creator

```
GET /rest/v1/shortimize_videos?organisation_id=eq.{org_id}&creator_account_id=eq.{account_id}&order=views.desc.nullslast
```

See `references/db-queries.md` for the full set of patterns and filter syntax.

---

## API-powered queries (for single-item detail)

Use these only when the DB doesn't have the data — specifically `increase_1d`, `increase_7d`, `increase_14d`, `increase_30d`, and daily history arrays.

### Single account detail

```
GET /accounts/{account_id}
```

`account_id` can be the UUID or the URL-encoded account URL.

Read `references/field-semantics.md` to interpret the response.

### Account historical performance

**Use two calls:**

1. Daily aggregated metrics:
```
GET /accounts/{account_id}/history?start_date=YYYY-MM-DD&end_date=YYYY-MM-DD
```
Returns: daily `views`, `likes`, `comments`, `shares`, `bookmarks`, `engagements`, `ads_upload_count`.

2. Videos uploaded in that period:
```
GET /accounts/{account_id}/videos?start_date=YYYY-MM-DD&end_date=YYYY-MM-DD
```
Returns: all tracked videos with `outlier_multiplier`, `increase_7d`.

Synthesise both: daily trend from history, standout videos from the video list.

### Single video deep detail

```
GET /videos/{ad_id}
```

For daily history:
```
GET /videos/{ad_id}/history?start_date=YYYY-MM-DD&end_date=YYYY-MM-DD
```

---

## Date handling

When the user says a relative time range, convert to absolute dates:

| User says | `start_date` | `end_date` |
|---|---|---|
| "last week" | today − 7 days | today |
| "last month" | today − 30 days | today |
| "this week" | Monday of current week | today |
| "yesterday" | yesterday | yesterday |
| "last 90 days" | today − 90 days | today |

All date params use `YYYY-MM-DD` format. Maximum lookback is 90 days on API history endpoints. DB has no such limit.

---

## Formatting reports

Always load `references/field-semantics.md` before writing any report that includes performance metrics.

**For a collection-level account report**, structure your output as:

1. **Summary line** — e.g. "Tracking 12 accounts. Top performer: @username (outlier multiplier: 4.2x)."
2. **Ranked table** — accounts sorted by the relevant metric, with 2–3 key fields per row
3. **Standout insight** — call out any account with `percent_outperform_25x > 0` or `outlier_multiplier > 3`
4. **Data freshness** — note the `last_synced_at` timestamp so the user knows when data was last updated

**For an org overview report** (from `get_overview()` RPC), present:

1. **Portfolio totals** — total views, videos, creators, engagement
2. **Growth** — period views/videos with % change vs previous period, WoW/MoM if available
3. **Platform breakdown** — video count and avg views per platform
4. **Content performance** — median views, breakout rate, viral rate
5. **Data freshness** — note when last synced

**For a single account report**, include:
- Profile: username, platform, followers, last upload date
- Performance snapshot: median views, mean views, total engagement
- Trend: summarise the history array as direction (up/down/flat) over the period
- Top videos: list top 3 by `outlier_multiplier` with title and view count

**For a video report**, include:
- Title, platform, upload date, account
- Current metrics: views, likes, shares, engagement
- Outlier score: `outlier_multiplier` (see field-semantics.md for how to explain this)
- Growth: `increase_1d`, `increase_7d` as % gains (API only)
