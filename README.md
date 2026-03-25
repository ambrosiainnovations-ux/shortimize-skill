# Shortimize Skill for Claude Code

Track social media accounts, analyse video performance, manage collections, and get competitor reports — all powered by the [Shortimize](https://shortimize.com) platform.

## What it does

Ask natural language questions about your Shortimize data:

- "How are we doing overall?"
- "Who are my top creators?"
- "Show me the best videos this week"
- "Track this account: https://tiktok.com/@username"
- "Add these accounts to my competitors collection"
- "How did @charlidamelio perform last month?"

The skill routes analytics reads through a pre-computed database layer for instant results, and uses the live Shortimize API for tracking operations and real-time detail.

## Setup

### 1. Get your Shortimize API key

You need a Shortimize account with an API key. Find it in your Shortimize dashboard under Settings > API.

### 2. Set the environment variable

In Claude Code, set your API key:

```bash
# Option A: Add to your Claude Code settings (~/.claude/settings.json)
{
  "env": {
    "SHORTIMIZE_API_KEY": "your_shortimize_api_key_here"
  }
}
```

```bash
# Option B: Set in your shell profile (.zshrc / .bashrc)
export SHORTIMIZE_API_KEY="your_shortimize_api_key_here"
```

### 3. Install the skill

Copy this folder to a location Claude Code can access. Then either:

- **Reference it directly** by opening Claude Code in this directory
- **Copy the files** into your project's `.claude/skills/` directory

### 4. Start using it

Open a new Claude Code session and ask any Shortimize-related question. The skill triggers automatically based on keywords like "track", "performing", "report", "collection", "top videos", etc.

## What's included

```
SKILL.md                    -- Main skill (intent routing + global rules)
analytics/SKILL.md          -- Performance reports, rankings, trends
tracking/SKILL.md           -- Track/untrack accounts and videos
collections/SKILL.md        -- Manage collection groups
references/
  db-schema.md              -- Database tables and RPC functions
  db-queries.md             -- Query patterns for analytics
  field-semantics.md        -- How to interpret performance metrics
  ordering-rules.md         -- Operation sequencing rules
  query-patterns.md         -- Efficient API call patterns
  rate-limits.md            -- Rate limits and when to use DB vs API
```

## How it works

The skill uses two data sources:

1. **Supabase DB** (pre-computed, synced every 3 hours) — for analytics and reporting. Returns instant, pre-aggregated results via RPC functions.
2. **Shortimize API** (live) — for tracking writes, collection management, and single-item deep detail (daily history, growth rates).

Your Shortimize API key identifies your organisation. All database queries are automatically scoped to your data only.

## Requirements

- A Shortimize account with API access
- Claude Code (CLI, desktop app, or IDE extension)
- Your organisation must be registered in the system (contact your admin if queries return empty results)
