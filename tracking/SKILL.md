---
name: shortimize-tracking
description: "Handles all write operations: tracking and untracking accounts and videos, single or bulk, with optional collection assignment."
---

# Shortimize — Tracking Subskill

This subskill covers all tracking write operations. Available on all tiers (Limited, Basic, Premium).

---

## Intent patterns and which endpoint to use

| User says | Endpoint |
|---|---|
| "track this account: [url]" | `POST /accounts` |
| "track these accounts: [url, url, url]" | `POST /accounts/bulk` |
| "stop tracking [account]" | `DELETE /accounts` |
| "stop tracking all of these: [list]" | `DELETE /accounts/bulk` |
| "track this video: [url]" | `POST /videos` |
| "track these videos: [url, url, url]" | `POST /videos/bulk` |
| "stop tracking this video" | `DELETE /videos` |
| "add these accounts to [collection]" | Track first → `POST /collections/{id}/accounts` |
| "track these and put them in [collection]" | `POST /accounts` with `collection_names` in body |

---

## Tracking accounts

### Single account

```
POST /accounts
Content-Type: application/json

{
  "link": "<account_url>",
  "collection_names": ["<collection_name>"],   // optional — creates if not exists
  "collection_ids": ["<uuid>"],                // optional — use if ID already known
  "tracking_type": "latest_30"                 // optional — omit to use org default
}
```

Returns: `directUrl` (link to Shortimize dashboard) and the new `account_id`.

### Bulk accounts (2 or more URLs)

```
POST /accounts/bulk
Content-Type: application/json

{
  "links": ["<url1>", "<url2>", ...],  // max 100
  "label_ids": ["<collection_uuid>"],  // optional
  "tracking_type": "latest_30"         // optional
}
```

Returns: `summary` with `total`, `succeeded`, `failed` counts, and per-item `results`.

**Always use bulk when there are 2+ URLs.** Never call `POST /accounts` in a loop.

After a bulk call, check `results` for any failures and report them to the user: "Tracked X of Y accounts. Failed: [list with reasons]."

### Collection assignment shortcut

If the user says "track these and add to [collection name]" and you do NOT already have the collection ID:

1. Pass `collection_names: ["<name>"]` in the request body — the API will create the collection if it doesn't exist and associate in one call.
2. Only use `collection_ids` if you already resolved the ID in Step 2 of the root skill.

### Tracking types

If the user specifies how many videos to track per account, map it:

| User says | `tracking_type` value |
|---|---|
| "last 30 videos" / default | `latest_30` |
| "last 10" | `latest_10` |
| "last 60" | `latest_60` |
| "last 100" | `latest_100` |
| "last 200" | `latest_200` |
| "all videos" | `all_videos` |

---

## Stopping tracking

### Single account

```
DELETE /accounts
{ "id": "<account_id>" }
```

Note: requires the `account_id` UUID, not the URL. If you only have the URL, first call `GET /accounts/{url-encoded-url}` to resolve the ID — but this is a Premium endpoint. If the user is not on Premium, ask them to provide the account ID directly.

### Bulk stop (2 or more)

```
DELETE /accounts/bulk
{
  "ids": ["<uuid1>", "<uuid2>"],  // max 100
  "leave_videos": false           // set true if user wants to keep video history
}
```

Ask the user: "Should I also stop tracking the videos linked to these accounts, or keep them?" before setting `leave_videos`.

---

## Tracking videos

Same patterns as accounts. Use `POST /videos` for single, `POST /videos/bulk` for 2+.

```
POST /videos/bulk
Content-Type: application/json

{
  "links": ["<video_url1>", "<video_url2>"],
  "label_ids": ["<collection_uuid>"]  // optional
}
```

Note: videos do not have a `tracking_type` — the field only applies to accounts.

---

## Adding already-tracked items to a collection

If the user says "add these accounts to [collection]" and the accounts are already being tracked (i.e. they have UUIDs):

1. Resolve the collection ID from root SKILL.md Step 2
2. Call:

```
POST /collections/{collection_id}/accounts
{ "account_ids": ["<uuid1>", "<uuid2>"] }  // max 100
```

**Do not re-track accounts that are already tracked.** If unsure whether an account is already tracked, you may call `GET /accounts/{url-encoded-url}` (Premium) to check. If not on Premium, proceed with `POST /accounts` — the API returns `error: "already tracked"` in the response body without failing, so it is safe to call idempotently.

---

## Confirming results to the user

After every write operation, summarise clearly:

- For single: "✓ Now tracking [@username] on [platform]."
- For bulk: "Tracked X of Y accounts successfully. [If any failed: Could not track: [list] — reason: [api error].]"
- For stop: "✓ Stopped tracking [X accounts / Y videos]."
- For collection add: "✓ Added [N] accounts to '[collection name]'."
