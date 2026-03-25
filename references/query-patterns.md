# Query Patterns Reference

This file documents the efficient patterns for common multi-step queries. Always check here before writing a sequence of API calls — there is usually a single-call shortcut.

---

## Pattern 1: Get all accounts in a named collection

❌ Slow (2+ calls, Premium-intensive):
```
GET /collections                          // find collection ID
GET /collections/{id}/accounts            // get member list
GET /accounts/{id} × N                    // loop per account
```

✅ Fast (1 call):
```
GET /accounts?collections=<url-encoded-collection-name>
```

Returns all accounts in that collection with full inline metrics. No loop needed.
Supports multiple collections: `?collections=competitors,brands`

---

## Pattern 2: Get all videos in a named collection

❌ Slow:
```
GET /collections/{id}/videos              // list of video IDs
GET /videos/{id} × N                      // loop for metrics
```

✅ Fast (1 call):
```
GET /videos?collections=<url-encoded-name>&order_by=outlier_multiplier&order_direction=desc
```

Returns all videos with full metrics including `outlier_multiplier`, `increase_7d`, etc.

---

## Pattern 3: Track accounts and assign to collection in one call

❌ Slow (2 calls):
```
POST /accounts/bulk  { links: [...] }
POST /collections/{id}/accounts  { account_ids: [...] }
```

✅ Fast (1 call, if collection name is known):
```
POST /accounts/bulk
{
  "links": ["url1", "url2"],
  "label_ids": ["<collection_uuid>"]    // if ID already known
}
```

Or for single account with collection name (no ID needed):
```
POST /accounts
{
  "link": "url",
  "collection_names": ["Competitors"]   // API creates if not exists
}
```

Note: `collection_names` is only on single `POST /accounts`, not on bulk. For bulk with collection assignment, you need the collection ID (`label_ids`).

---

## Pattern 4: "How did account X perform last week?"

Requires 2 calls — there is no single endpoint for this:

```
// Call 1: daily aggregated metrics
GET /accounts/{id}/history?start_date=YYYY-MM-DD&end_date=YYYY-MM-DD

// Call 2: videos uploaded in that period
GET /accounts/{id}/videos?start_date=YYYY-MM-DD&end_date=YYYY-MM-DD
```

Synthesise: use history for trend, use videos for standout content.

---

## Pattern 5: Rank competitors by performance

```
GET /accounts?collections=competitors&order_by=median_views&order_direction=desc
```

Then re-sort client-side by `percent_outperform_25x` for consistency ranking (the API's `order_by` does not support this field directly — sort after receiving).

Available `order_by` values on `GET /accounts`: check API docs — not all metric fields are sortable server-side. When in doubt, fetch and sort client-side.

---

## Pattern 6: Top videos right now across a collection

```
GET /videos?collections=competitors&order_by=outlier_multiplier&order_direction=desc&has_metrics=true&limit=20
```

`has_metrics=true` filters out videos that haven't been fetched yet (no data).

---

## Pattern 7: Recently uploaded viral videos

```
GET /videos?collections=<name>&order_by=increase_7d&order_direction=desc&uploaded_at_start=<7-days-ago>&has_metrics=true
```

Filters to videos uploaded in the last 7 days AND orders by 7-day view growth.

---

## Pattern 8: Check if an account is already tracked

❌ Wrong: `GET /accounts` and scan entire list
✅ Right: `GET /accounts/{url-encoded-account-url}` — returns 404 if not tracked, account data if tracked

Note: This is a Premium endpoint. On non-Premium plans, proceed with `POST /accounts` directly — it is idempotent.

---

## Pagination rules

- `GET /videos` default limit: 20,000 (effectively unpaginated for most orgs)
- `GET /collections/{id}/videos` default: 100, max: 5,000
- `GET /collections/{id}/accounts` default: 100, max: 5,000

For large collections (>500 members), page through with `page=1`, `page=2` etc. rather than setting limit to max.

---

## URL encoding reminder

Collection names in query params must be URL-encoded:
- "US Brands" → `US%20Brands`
- "Top 10 competitors" → `Top%2010%20competitors`

Account and video URLs used as path parameters must also be URL-encoded:
- `https://tiktok.com/@user` → `https%3A%2F%2Ftiktok.com%2F%40user`
