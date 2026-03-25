# Ordering Rules Reference

Hard sequencing rules the agent must always follow.

---

## Rule 1: Track before adding to collection

An account or video MUST be tracked (have a UUID in Shortimize) before it can be added to a collection via `POST /collections/{id}/accounts` or `POST /collections/{id}/videos`.

**Correct sequence:**
1. `POST /accounts/bulk` with the links → get back UUIDs
2. `POST /collections/{id}/accounts` with those UUIDs

**Shortcut:** For single accounts, pass `collection_names` directly in `POST /accounts` body — the API handles both steps atomically.

**What happens if you skip step 1:** The collection add call will return a 404 or 400 because the account UUID doesn't exist yet.

---

## Rule 2: Resolve collection ID before membership operations

You cannot call `POST /collections/{id}/accounts` without the collection's UUID. Name alone is not accepted.

**Correct sequence:**
1. `GET /collections` → find collection by name → extract `id`
2. Use that `id` in subsequent calls

**Exception:** `POST /accounts` and `POST /videos` accept `collection_names` as strings — the API resolves the ID internally.

---

## Rule 3: Delete from collection before stopping tracking (if intended)

If the user wants to both remove from a collection AND stop tracking:

1. `DELETE /collections/{id}/accounts` — remove from collection
2. `DELETE /accounts/bulk` — stop tracking

Doing it in reverse (stop tracking first) leaves the collection with stale references. Always clean collection membership first.

---

## Rule 4: Confirm destructive operations before executing

Before calling any `DELETE` endpoint, confirm with the user:

- Deleting a collection: "This will delete '[name]' and remove all associations. Accounts and videos remain tracked. Proceed?"
- Bulk stop tracking: "This will stop tracking [N] accounts. Historical data is preserved. Proceed?"
- `leave_videos` on account delete: "Should I also stop tracking the videos linked to these accounts?"

Do not execute destructive operations without an explicit "yes" or equivalent confirmation in the conversation.

---

## Rule 5: Bulk when N > 1, always

Never call single-item endpoints in a loop when bulk endpoints exist:

| Instead of | Use |
|---|---|
| `POST /accounts` × N | `POST /accounts/bulk` |
| `DELETE /accounts` × N | `DELETE /accounts/bulk` |
| `POST /videos` × N | `POST /videos/bulk` |
| `DELETE /videos` × N | `DELETE /videos/bulk` |

Maximum per bulk call: 100 items. If N > 100, chunk into batches of 100 and call sequentially.

---

## Rule 6: Check `results` array after every bulk call

Bulk endpoints return partial success (HTTP 207). Always check the `results` array for per-item failures:

```json
{
  "success": true,
  "summary": { "total": 5, "succeeded": 4, "failed": 1 },
  "results": [
    { "link": "url1", "success": true, "account_id": "uuid" },
    { "link": "url2", "success": false, "error": "Account not found" }
  ]
}
```

Report failures to the user explicitly. Do not silently swallow partial failures.
