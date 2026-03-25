# Rate Limits Reference

---

## Limits by plan and endpoint type

| Plan | Standard read endpoints | Tracking & history endpoints |
|---|---|---|
| Limited (trial) | 5 rpm | 5 rpm |
| Basic | 15 rpm | 15 rpm |
| Premium | 30 rpm | 120 rpm |

---

## Which endpoints fall in which category

**Standard read (30 rpm on Premium):**
- `GET /accounts`
- `GET /accounts/{id}`
- `GET /collections`
- `GET /collections/{id}`
- `GET /collections/{id}/accounts`
- `GET /collections/{id}/videos`
- `GET /videos`
- `GET /videos/{id}`
- `GET /total/accounts`
- `GET /total/videos`

**Tracking & history (120 rpm on Premium):**
- `POST /accounts`, `POST /accounts/bulk`
- `DELETE /accounts`, `DELETE /accounts/bulk`
- `POST /videos`, `POST /videos/bulk`
- `DELETE /videos`, `DELETE /videos/bulk`
- `GET /accounts/{id}/history`
- `GET /videos/{id}/history`
- `GET /organisation/history`
- `POST /collections/{id}/accounts`
- `POST /collections/{id}/videos`

---

## Practical rules for the agent

**Never loop standard read endpoints per-item** when a list endpoint with filters exists. Example: do not call `GET /accounts/{id}` 20 times when `GET /accounts?collections=name` returns all 20 in one call.

**For history lookups across many accounts**, batch your work. 30 accounts × 1 history call each = 30 calls against the 120 rpm limit — fine. But 300 accounts would require pacing.

**On a 429 response:**
1. Read the `RateLimit-Reset` header for when the window resets
2. Wait that duration
3. Retry the request once
4. If it fails again, surface to the user: "Hit rate limit — please try again in [X] seconds."

**On Limited/Basic plans (5–15 rpm):** Avoid any multi-call patterns where possible. Stick to the single-call shortcuts in `query-patterns.md`. If a task genuinely requires many calls, warn the user: "This will require multiple API calls — it may be slow on your current plan."

---

## Database reads — no rate limit

For analytics and reporting queries, **always prefer the Supabase database** over hitting the Shortimize API directly. DB reads have no rate limit and return pre-computed data instantly.

See `references/db-queries.md` for query patterns and `references/db-schema.md` for the schema.

**When to use DB vs API:**

| Query type | Use DB | Use API |
|---|---|---|
| Collection/portfolio reports | Yes — `shortimize_creators` + `shortimize_videos` tables | |
| Top videos / top creators | Yes — `get_top_videos()` / `get_top_creators()` RPC | |
| Org overview / totals | Yes — `get_overview()` RPC | |
| Period comparison | Yes — `get_period_stats()` RPC | |
| Daily trends | Yes — `daily_stats` table | |
| Single account deep detail | | Yes — `GET /accounts/{id}` for `increase_7d` etc. |
| Account daily history | | Yes — `GET /accounts/{id}/history` |
| Video daily history | | Yes — `GET /videos/{id}/history` |
| Track/untrack operations | | Yes — `POST/DELETE` endpoints |
| Collection management | | Yes — collection CRUD endpoints |

The DB is synced every 3 hours. Always note the data freshness when reporting.
