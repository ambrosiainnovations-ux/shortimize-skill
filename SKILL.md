---
name: shortimize
description: "Use this skill for any task involving Shortimize — tracking social media accounts or videos, analysing performance, managing collections, or reporting on competitors. Triggers include: 'track this account', 'how is X performing', 'give me a report on my competitors', 'add to collection', 'which videos are doing best', 'show me org stats'. Do NOT use for general social media advice unrelated to Shortimize data."
---

# Shortimize Skill

Shortimize is a social media tracking platform. This skill covers all interactions with the Shortimize API: tracking accounts and videos, reading performance data, and organising everything into collections.

Base URL: `https://api.shortimize.com`
Auth: All requests require `Authorization: Bearer <API_KEY>` header.

---

## Data sources

This skill uses **two data sources**:

1. **Supabase DB** (pre-computed, synced every 3 hours) — for analytics and reporting reads
2. **Shortimize API** (live) — for tracking writes, collection management, and single-item deep detail

**Default to DB for reads.** The DB contains pre-aggregated stats via RPC functions that return instant, ready-to-use results. This avoids rate limits and keeps responses fast.

**Use the API only when:**
- Tracking/untracking accounts or videos (write operations)
- Managing collections (CRUD operations)
- You need real-time single-item detail not in the DB (`increase_7d`, `increase_1d`, daily history)

**Multi-tenant scoping:** All DB queries are scoped by `organisation_id`. Your Shortimize API key identifies your organisation. Before making DB queries, resolve your `organisation_id` by calling `GET /accounts` and reading the `organisation_id` field from any account in the response. Cache this for the session. All RPC calls require `p_organisation_id` as the first parameter. All direct table queries require `?organisation_id=eq.{org_id}`.

**DB connection:**
- URL: `https://xvotmqdlkaxvbnlwxqmq.supabase.co`
- Anon key: `eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6Inh2b3RtcWRsa2F4dmJubHd4cW1xIiwicm9sZSI6ImFub24iLCJpYXQiOjE3NzQ0NTM1MTQsImV4cCI6MjA5MDAyOTUxNH0.UBIUFqutW_mlWYrhmnO_X7aSioepRiADx2xngfc-kp4`
- All REST API calls require headers: `Authorization: Bearer <anon_key>` and `apikey: <anon_key>`

See `references/db-schema.md` for tables/RPC functions and `references/db-queries.md` for query patterns.

---

## Step 1 — Understand what the user wants

Read the user's message and classify it into one of these intents:

| Intent | Keywords | Load |
|---|---|---|
| Track or untrack accounts/videos | "track", "add", "follow", "untrack", "remove from tracking", URLs | `tracking/SKILL.md` | **API** |
| Analyse performance (collection/portfolio) | "report", "best", "worst", "top videos", "top creators", "growth" | `analytics/SKILL.md` | **DB first** |
| Analyse performance (single item detail) | "how is [account] doing", "increase_7d", daily history | `analytics/SKILL.md` | **API** |
| Manage collections | "collection", "group", "organise", "move", "create collection", "add to", "remove from" | `collections/SKILL.md` | **API** |
| Org-level overview | "how are we doing overall", "total accounts", "total videos", "org history" | `analytics/SKILL.md` | **DB** |

If the request spans multiple intents (e.g. "add these URLs to my competitor collection and tell me how they're performing"), load tracking first, complete the write operation, then load analytics.

---

## Step 2 — Resolve collection context if mentioned

If the user references a named collection ("my accounts", "competitors", "US brands"), you MUST resolve the collection name to an ID before proceeding.

```
GET /collections
```

Match the user's name (case-insensitive) against the returned `name` fields. If:
- **1 match** → use that collection ID, proceed
- **0 matches** → ask: "I couldn't find a collection called '[name]'. Here are your collections: [list]. Which did you mean?"
- **2+ matches** → ask the user to clarify which one
- **User says "my accounts" with no collection name** → if there is only 1 collection, use it; if multiple, ask which one

Collections can be nested (parent/child). If a parent collection is matched, ask: "Did you mean just '[parent]' or all sub-collections too?"

---

## Step 3 — Load the subskill and execute

Read the appropriate subskill SKILL.md file and follow its instructions precisely.

---

## Global rules — apply in every subskill

**Always use bulk endpoints when there is more than 1 item.** Never loop single-item calls when a `/bulk` endpoint exists. Max 100 items per bulk call — chunk if needed.

**Prefer list endpoints with filters over per-item loops.** Use `?collections=name` on `GET /accounts` or `GET /videos` instead of fetching collection members then looping over each. See `references/query-patterns.md`.

**Rate limits matter.** Read/analytics endpoints are capped at 30 rpm. Tracking endpoints allow 120 rpm. Never fire parallel loops against read endpoints. See `references/rate-limits.md`.

**API enforces access control.** Do not pre-check tiers. Attempt the call. If a `401` or `403` is returned on a GET endpoint, tell the user: "This requires a Premium plan on Shortimize." Do not retry.

**Handle 429 gracefully.** If rate limited, wait the duration indicated in the `RateLimit-Reset` header, then retry once. Tell the user if retrying.

**URL-encode path parameters.** When passing an account URL or video URL as a path parameter (e.g. `/accounts/{account_id}`), URL-encode it first.

**For errors beyond 401/403/429**, surface the API's error message to the user directly rather than guessing at the cause.
