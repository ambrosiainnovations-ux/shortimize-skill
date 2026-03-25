---
name: shortimize-collections
description: "Handles creating, updating, deleting collections, and managing which accounts/videos belong to them. Use when the user wants to organise, group, or restructure their tracking portfolio."
---

# Shortimize — Collections Subskill

Collections are named groups that organise accounts and videos. They can be nested (parent → children). Creating collections and managing members is available on all tiers. Reading collection contents requires Premium.

---

## Intent → endpoint mapping

| User intent | Endpoint |
|---|---|
| "create a collection called X" | `POST /collections` |
| "delete collection X" | `DELETE /collections/{id}` |
| "rename collection X to Y" | `PATCH /collections/{id}` |
| "show me my collections" | `GET /collections` |
| "what's in [collection]?" | `GET /collections/{id}/accounts` + `GET /collections/{id}/videos` |
| "add [accounts] to [collection]" | `POST /collections/{id}/accounts` |
| "remove [accounts] from [collection]" | `DELETE /collections/{id}/accounts` |
| "move [accounts] from X to Y" | `DELETE /collections/{X}/accounts` then `POST /collections/{Y}/accounts` |
| "create a sub-collection of X" | `POST /collections` with `parent_id` |

---

## Creating a collection

```
POST /collections
Content-Type: application/json

{
  "name": "<name>",           // max 100 chars, required
  "parent_id": "<uuid>",      // optional — for nested collections
  "access": "private"         // private | public | protected — default: private
}
```

Returns: the new collection `id`. Store this if you need to immediately add members.

**Access levels:**
- `private` — only your org can see it (default, use unless user specifies otherwise)
- `public` — visible to anyone with the link
- `protected` — password-protected; requires `password` field (min 8 chars) on `PATCH` after creation

---

## Listing and browsing collections

```
GET /collections                           // all root-level collections
GET /collections?include_children=true     // include nested
GET /collections?parent_id=<uuid>          // children of a specific parent
GET /collections/{id}?include_counts=true  // single collection with video/account counts
```

Use `include_counts=true` when the user asks "how many accounts/videos are in [collection]?" — avoids loading all members just to count them.

---

## Reading collection contents (Premium)

```
GET /collections/{id}/accounts?order_by=created_at&order_direction=desc&limit=100
GET /collections/{id}/videos?order_by=created_at&order_direction=desc&limit=100
```

Both support pagination (`page`, `limit` up to 5000). For large collections, page through results rather than setting limit to max in one call.

**Note:** These are Premium endpoints. If the user is on Basic or Limited, the API will return 401/403. Tell the user: "Reading collection contents requires a Premium plan."

---

## Adding members to a collection

```
POST /collections/{collection_id}/accounts
{ "account_ids": ["<uuid1>", "<uuid2>"] }  // max 100

POST /collections/{collection_id}/videos
{ "video_ids": ["<uuid1>", "<uuid2>"] }    // max 100
```

**Important ordering rule:** An account or video must already be tracked before it can be added to a collection. If you're not sure whether items are already tracked, use the tracking subskill first. The `POST /accounts` and `POST /videos` endpoints are safe to call idempotently — already-tracked items return an `error` field in the response but still succeed overall.

---

## Removing members from a collection

```
DELETE /collections/{collection_id}/accounts
{ "account_ids": ["<uuid1>", "<uuid2>"] }

DELETE /collections/{collection_id}/videos
{ "video_ids": ["<uuid1>", "<uuid2>"] }
```

Removing from a collection does NOT stop tracking the account or video. If the user wants to stop tracking entirely, use the tracking subskill after removing.

---

## Moving items between collections

There is no move endpoint. Execute as two steps:

1. Remove from source: `DELETE /collections/{source_id}/accounts`
2. Add to destination: `POST /collections/{dest_id}/accounts`

Confirm both steps succeeded before telling the user the move is complete.

---

## Updating a collection

```
PATCH /collections/{collection_id}
{
  "name": "<new name>",
  "parent_id": "<uuid> or null",   // null to make it a root collection
  "access": "private"
}
```

To make a collection protected (password-gated):
```
PATCH /collections/{collection_id}
{
  "access": "protected",
  "password": "<min 8 chars>"
}
```

---

## Deleting a collection

```
DELETE /collections/{collection_id}
```

**Warn the user before deleting:** "This will delete the collection and remove all associations with accounts and videos. The accounts and videos themselves will remain tracked. Proceed?"

Only delete after explicit confirmation.

---

## Nested collections

Collections support one level of meaningful nesting via `parent_id`. Example structure a user might have:

```
Competitors (parent)
├── TikTok competitors
├── Instagram competitors
└── YouTube competitors
```

When a user says "competitor collection" and a parent + children exist, ask: "Did you mean the top-level Competitors collection, or one of the sub-collections (TikTok, Instagram, YouTube)?"

To create a child collection:
```
POST /collections
{ "name": "TikTok competitors", "parent_id": "<competitors_uuid>" }
```
