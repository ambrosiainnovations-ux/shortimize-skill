# Database Query Patterns

Efficient query patterns using the Supabase REST API. Always prefer these over hitting the Shortimize API directly for analytics reads.

**Important:** All queries must include `organisation_id` scoping. Replace `{org_id}` with the resolved organisation ID (see analytics SKILL.md Step 0).

All requests require these headers:
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Inh2b3RtcWRsa2F4dmJubHd4cW1xIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzQ0NTM1MTQsImV4cCI6MjA5MDAyOTUxNH0.UBIUFqutW_mlWYrhmnO_X7aSioepRiADx2xngfc-kp4
apikey: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Inh2b3RtcWRsa2F4dmJubHd4cW1xIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzQ0NTM1MTQsImV4cCI6MjA5MDAyOTUxNH0.UBIUFqutW_mlWYrhmnO_X7aSioepRiADx2xngfc-kp4
```

Base: `https://xvotmqdlkaxvbnlwxqmq.supabase.co/rest/v1`

---

## Pattern 0: Resolve your organisation_id

Before any DB query, call the Shortimize API once to get your org ID:

```
GET https://api.shortimize.com/accounts
Authorization: Bearer {SHORTIMIZE_API_KEY}
```

Read the `organisation_id` field from any account in the response. Cache this for the session.

---

## Pattern 1: Org overview ("how are we doing?")

**Best approach — single RPC call:**
```
POST /rest/v1/rpc/get_overview
Body: { "p_organisation_id": "{org_id}" }
```

Returns all-time totals, 7-day growth with WoW/MoM, platform breakdown, and breakout/viral stats in one response.

**With custom date range:**
```
Body: { "p_organisation_id": "{org_id}", "p_start_date": "2026-03-01", "p_end_date": "2026-03-25" }
```

---

## Pattern 2: Top creators ("who's doing best?")

**Via RPC (pre-aggregated):**
```
POST /rest/v1/rpc/get_top_creators
Body: { "p_organisation_id": "{org_id}", "p_limit": 10 }
```

**Via direct table query (more flexible):**
```
GET /rest/v1/shortimize_creators?organisation_id=eq.{org_id}&order=median_views.desc.nullslast&limit=10
```

Sort options:
- `total_views.desc` — absolute reach
- `median_views.desc` — typical performance
- `percent_outperform_25x.desc` — consistency of virality

---

## Pattern 3: Top videos ("best performing videos")

**Via RPC:**
```
POST /rest/v1/rpc/get_top_videos
Body: { "p_organisation_id": "{org_id}", "p_limit": 20 }
```

**Via direct query (more flexible):**
```
GET /rest/v1/shortimize_videos?organisation_id=eq.{org_id}&order=views.desc.nullslast&limit=20
```

**Top videos this week:**
```
GET /rest/v1/shortimize_videos?organisation_id=eq.{org_id}&posted_at=gte.2026-03-18&order=views.desc.nullslast&limit=20
```

**Top by outlier multiplier:**
```
GET /rest/v1/shortimize_videos?organisation_id=eq.{org_id}&order=outlier_multiplier.desc.nullslast&limit=20
```

---

## Pattern 4: Period comparison ("how did we do last week vs the week before?")

```
POST /rest/v1/rpc/get_period_stats
Body: { "p_organisation_id": "{org_id}", "p_start_date": "2026-03-18", "p_end_date": "2026-03-24" }
```

Returns current period stats + previous period of equal length + % change.

---

## Pattern 5: Daily trend ("show me the trend over last 90 days")

```
GET /rest/v1/daily_stats?organisation_id=eq.{org_id}&order=date.desc&limit=90
```

Returns one row per day with total_views, total_videos, total_creators, etc.

---

## Pattern 6: Videos by a specific creator

```
GET /rest/v1/shortimize_videos?organisation_id=eq.{org_id}&creator_account_id=eq.{account_id}&order=views.desc.nullslast
```

To find the `account_id`:
```
GET /rest/v1/shortimize_creators?organisation_id=eq.{org_id}&username=eq.{handle}
```

---

## Pattern 7: Recently uploaded videos

```
GET /rest/v1/shortimize_videos?organisation_id=eq.{org_id}&posted_at=gte.{date}&order=posted_at.desc
```

---

## Pattern 8: Total counts

```
POST /rest/v1/rpc/get_video_stats
Body: { "p_organisation_id": "{org_id}" }
```

Or for just creator count:
```
POST /rest/v1/rpc/get_creator_count
Body: { "p_organisation_id": "{org_id}" }
```

---

## Pattern 9: Check data freshness

```
GET /rest/v1/sync_logs?organisation_id=eq.{org_id}&status=eq.success&order=started_at.desc&limit=1
```

---

## Pattern 10: Videos by platform

```
GET /rest/v1/shortimize_videos?organisation_id=eq.{org_id}&platform=eq.tiktok&order=views.desc.nullslast&limit=20
```

---

## Supabase REST API filter syntax

| Operator | Syntax | Example |
|----------|--------|---------|
| equals | `eq.{value}` | `?platform=eq.tiktok` |
| greater than or equal | `gte.{value}` | `?posted_at=gte.2026-03-01` |
| less than | `lt.{value}` | `?posted_at=lt.2026-03-25` |
| in list | `in.({v1},{v2})` | `?platform=in.(tiktok,instagram)` |
| not null | `not.is.null` | `?views=not.is.null` |
| order | `?order={col}.desc` | `?order=views.desc.nullslast` |
| limit | `?limit={n}` | `?limit=20` |
| offset | `?offset={n}` | `?offset=20` |
| select columns | `?select={cols}` | `?select=username,views,platform` |
