---
name: kdp-market-data
description: Research verified Amazon KDP browse categories, 7 packed <=50-character backend keywords with search volumes, live Kindle comparable titles, and Amazon Ads targets across US (com), DE, ES, IT, and FR using the KDP Market Data MCP server.
---

# KDP Market Data Skill

Use this skill whenever an author or publisher asks for Amazon KDP categories, backend keywords, comparable titles, or Amazon Ads targets for a book pitch, blurb, or synopsis.

## Required Inputs
Before calling a tool, confirm two things (or ask for anything missing):
1. **Book synopsis or blurb** (1-5 paragraphs covering the plot, tropes, and target audience; optional `title` and `genre` help sharpen picks).
2. **Amazon marketplace** (`marketplace`, default `com`):
   - Supported stores: `com` (US), `de` (Germany), `es` (Spain), `it` (Italy), or `fr` (France).
   - Other Amazon stores such as `co.uk`, `ca`, or `com.au` are **not** supported — tell the user clearly if they request an unsupported store rather than substituting `com` silently.

## Tool Selection & Credit Costs
Be transparent about credit costs and account balance:
- **Full Launch Pack (`analyze_book_market`, 3 credits — saves 25% vs. 4 separate calls):** Call this when the user wants categories, 7 backend keywords, comparable titles, and Amazon Ads targets together.
- **Individual Tools (1 credit each):**
  - `get_kdp_categories` — 3 verified KDP browse categories (`node_id`, path, competition verdict, `%indie`, sales/day thresholds on `com`), alternates, shelves to avoid, and a shelf briefing.
  - `get_kdp_keywords` — 7 copy-paste `<=50`-character KDP backend keyword slots packed with search-volume-backed phrases, strategic purposes, and alternates.
  - `get_comp_titles` — 5-10 live verified Kindle comparable titles with ASINs, BSR ranks, ratings, prices, and reader-overlap rationale.
  - `get_ad_targets` — Amazon Ads product (ASIN) targets from *Customers Also Bought* overlap plus verified exact/phrase keyword targets. Pass optional `comp_asins` if `get_comp_titles` was already run.

New verified accounts start with **5 free live credits** one-time (enough for 1 full launch pack + 2 extra individual tools).

## Output Presentation Rules
1. Always preserve exact Amazon category paths, `node_id`s, character counts (`<=50`), verified ASINs/BSRs, and each pick's `why_chosen` rationale.
2. Never invent daily sales-per-day figures for non-US stores (`de`, `es`, `it`, `fr`) — report their real BSR ranks and pricing, and clearly note that daily sales estimates are calibrated for `amazon.com` only.
3. Never invent search volumes for terms marked `"too niche to measure"`.
4. Always show the user's remaining credits from the tool response's `account` object.
5. If a tool returns a `credit_limit_reached` error, explain clearly that their account quota is exhausted (not a server error) and direct them to `https://manuscriptreport.com/mcp/account` to manage their account or upgrade.
