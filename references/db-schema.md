# Database Schema Reference

Load this file when you need to query the Supabase database for analytics. The DB is synced from the Shortimize API every 3 hours.

**Multi-tenant:** All tables are scoped by `organisation_id`. Every query must include this filter. Your `organisation_id` is resolved from your Shortimize API key — call `GET /accounts` and read it from any account response.

---

## Connection

All DB queries use the Supabase REST API:
- Base URL: `https://xvotmqdlkaxvbnlwxqmq.supabase.co/rest/v1/`
- Headers: `Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Inh2b3RtcWRsa2F4dmJubHd4cW1xIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzQ0NTM1MTQsImV4cCI6MjA5MDAyOTUxNH0.UBIUFqutW_mlWYrhmnO_X7aSioepRiADx2xngfc-kp4` and `apikey: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Inh2b3RtcWRsa2F4dmJubHd4cW1xIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzQ0NTM1MTQsImV4cCI6MjA5MDAyOTUxNH0.UBIUFqutW_mlWYrhmnO_X7aSioepRiADx2xngfc-kp4`
- For RPC calls: `POST https://xvotmqdlkaxvbnlwxqmq.supabase.co/rest/v1/rpc/{function_name}`

---

## Tables

### shortimize_creators

Tracked creator/account stats. One row per org + account.

| Column | Type | Notes |
|--------|------|-------|
| id | uuid | Primary key |
| organisation_id | text | Org scoping (NOT NULL) |
| account_id | text | Shortimize UUID (unique per org) |
| username | text | @handle |
| platform | text | tiktok, instagram, youtube |
| followers | bigint | Latest follower count |
| mean_views | bigint | Average views per video |
| median_views | bigint | Median views (middle value) |
| median_views_non_zero | bigint | Median excluding 0-view videos (more reliable) |
| percent_outperform_10x | numeric | % of videos that got 10x median views |
| percent_outperform_25x | numeric | % of videos that got 25x median views |
| total_videos_tracked | integer | Number of tracked videos |
| total_views | bigint | Sum of all video views |
| total_likes | bigint | Sum of all video likes |
| total_engagement | bigint | Sum of likes+comments+shares+bookmarks |
| last_uploaded_at | timestamptz | Date of most recent video |
| last_synced_at | timestamptz | When this row was last updated by sync |

Unique constraint: `(organisation_id, account_id)`

### shortimize_videos

Tracked video metrics. One row per org + video.

| Column | Type | Notes |
|--------|------|-------|
| id | uuid | Primary key |
| organisation_id | text | Org scoping (NOT NULL) |
| video_id | text | Shortimize ad_id (unique per org) |
| creator_account_id | text | Links to shortimize_creators.account_id |
| creator_id | uuid | FK to shortimize_creators.id |
| platform | text | tiktok, instagram, youtube |
| views | bigint | Current total views |
| likes | bigint | Current total likes |
| comments | bigint | Total comments |
| shares | bigint | Total shares |
| bookmarks | bigint | Total bookmarks |
| engagement | bigint | likes+comments+shares+bookmarks |
| outlier_multiplier | numeric | Views / account median — how much this video outperforms |
| video_length | integer | Duration in seconds |
| posted_at | timestamptz | When the video was uploaded |
| url | text | Video URL |
| title | text | Video title/caption |
| last_synced_at | timestamptz | When this row was last updated by sync |

Unique constraint: `(organisation_id, video_id)`

### daily_stats

Pre-computed daily aggregate snapshot. One row per org per day.

| Column | Type | Notes |
|--------|------|-------|
| organisation_id | text | Org scoping (NOT NULL) |
| date | date | Day (unique per org) |
| total_views | bigint | Sum of all video views at time of sync |
| total_videos | integer | Total tracked videos |
| total_creators | integer | Total tracked creators |
| total_likes | bigint | Sum of all likes |
| total_comments | bigint | Sum of all comments |
| total_shares | bigint | Sum of all shares |
| total_bookmarks | bigint | Sum of all bookmarks |
| total_engagement | bigint | Sum of all engagement |
| avg_views_per_video | bigint | total_views / total_videos |
| new_videos_count | integer | Videos posted on this date |

Unique constraint: `(organisation_id, date)`

### sync_logs

Audit trail for sync runs.

| Column | Type | Notes |
|--------|------|-------|
| organisation_id | text | Which org was synced |
| status | text | running, success, error |
| started_at | timestamptz | When sync started |
| completed_at | timestamptz | When sync finished |
| creators_synced | integer | Number of creators processed |
| videos_synced | integer | Number of videos processed |
| api_calls_made | integer | Total Shortimize API calls |
| error_message | text | Error details (if status = error) |

---

## RPC Functions

All functions take `p_organisation_id text` as the **first parameter**.

### get_video_stats(p_organisation_id)

Returns all-time totals as JSON.

```
POST /rest/v1/rpc/get_video_stats
Body: { "p_organisation_id": "{org_id}" }
```

Returns: `{ total_views, total_videos, total_engagement, avg_views_per_video }`

### get_creator_count(p_organisation_id)

Returns integer count of tracked creators.

```
POST /rest/v1/rpc/get_creator_count
Body: { "p_organisation_id": "{org_id}" }
```

### get_period_stats(p_organisation_id, p_start_date, p_end_date)

Returns period stats with comparison to previous period of equal length.

```
POST /rest/v1/rpc/get_period_stats
Body: { "p_organisation_id": "{org_id}", "p_start_date": "2026-03-18", "p_end_date": "2026-03-25" }
```

Returns: `{ period: { start_date, end_date, days, videos_posted, views, likes, creators_active, avg_views }, comparison: { prev_views, prev_videos_posted, views_change_pct, videos_change_pct } }`

Omit date params for default 7-day window.

### get_overview(p_organisation_id, p_start_date, p_end_date)

Comprehensive org overview with growth, platform breakdown, and content performance.

```
POST /rest/v1/rpc/get_overview
Body: { "p_organisation_id": "{org_id}", "p_start_date": "2026-03-01", "p_end_date": "2026-03-25" }
```

Returns:
- `portfolio` — all-time totals from latest daily_stats snapshot
- `growth` — period stats + comparison + WoW/MoM (when using default 7-day window)
- `platform_breakdown` — video_count, total_views, avg_views per platform
- `content_performance` — median_views, breakout/viral thresholds and counts

Omit date params for default 7-day window with WoW + MoM growth.

### get_top_videos(p_organisation_id, p_limit, p_start_date, p_end_date)

Returns top N videos by views with creator username joined.

```
POST /rest/v1/rpc/get_top_videos
Body: { "p_organisation_id": "{org_id}", "p_limit": 10 }
```

### get_top_creators(p_organisation_id, p_limit)

Returns top N creators by total_views.

```
POST /rest/v1/rpc/get_top_creators
Body: { "p_organisation_id": "{org_id}", "p_limit": 10 }
```

---

## Data freshness

The sync runs every 3 hours. Check `last_synced_at` on any row to see when it was last updated. Check `sync_logs` for the most recent successful sync:

```
GET /rest/v1/sync_logs?organisation_id=eq.{org_id}&status=eq.success&order=started_at.desc&limit=1
```

Always note the data freshness when reporting to the user.
