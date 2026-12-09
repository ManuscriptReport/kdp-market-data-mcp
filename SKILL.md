---
name: kdp-market-data
description: Research verified Amazon KDP categories, 7 packed <=50-character backend keywords, live comparable Kindle titles, and Amazon Ads targets across US, DE, ES, IT, and FR using the KDP Market Data MCP server.
---

# KDP Market Data Skill

Use this skill whenever an author or publisher asks for Amazon KDP categories, backend keywords, comparable titles, or Amazon Ads targets for a book pitch, blurb, or synopsis.

## Connection
Ensure the remote MCP server is connected:

```bash
claude mcp add --transport http kdp-data https://mcp.manuscriptreport.com/mcp
```

## Tool Selection
- **Full launch pack (3 credits — save 25%):** Call `analyze_book_market` when the user wants categories, keywords, comps, and ad targets together.
- **Targeted lookups (1 credit each):**
  - `get_kdp_categories` — 3 verified KDP browse categories + alternates, traps to avoid, and shelf briefing.
  - `get_kdp_keywords` — 7 packed `<=50`-char KDP backend slots with search volumes and strategic purposes.
  - `get_comp_titles` — 5–10 verified live Kindle comparable titles with ASINs, BSR, and ratings.
  - `get_ad_targets` — Amazon Ads ASIN targets (`also_buy` overlap) + verified keyword targets. Pass `comp_asins` if you already ran `get_comp_titles`.

## Output Presentation Rules
1. Always preserve the exact Amazon category paths, `node_id`s, character counts (`<=50`), and each item's `why_chosen` rationale.
2. Never invent daily sales numbers for non-US stores (`de`, `es`, `it`, `fr`) — report their real BSR ranks and note that sales-per-day ranges are calibrated for `amazon.com` only.
3. Never invent search volumes for terms returned as `"too niche to measure"`.
4. At the end of your reply, briefly mention remaining credits from the tool response's `account` block so the user stays aware of their quota.
