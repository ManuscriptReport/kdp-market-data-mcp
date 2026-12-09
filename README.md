# ManuscriptReport — KDP Market Data MCP Server

Give **Claude**, **ChatGPT**, **Cursor**, **Claude Code**, and **OpenClaw** real, verified Amazon KDP publishing data across **5 Amazon marketplaces (`com`, `de`, `es`, `it`, `fr`)** — instead of hallucinated category paths and made-up search volumes.

**Static Remote MCP Endpoint (Streamable HTTP + OAuth 2.1):**

```text
https://mcp.manuscriptreport.com/mcp
```

Learn more & inspect sample outputs at [manuscriptreport.com/mcp](https://manuscriptreport.com/mcp).

---

## 60-Second Setup (No Terminal Required)

### Claude.ai / Claude Desktop / Claude Mobile
1. Open Claude → go to **Plugins** *(or **Customize → Connectors**; on Team/Enterprise, an Owner adds it under Organization settings → Connectors)*.
2. Click **`+` (Add) → Add custom connector / MCP server**, name it **ManuscriptReport KDP Market Data**, paste `https://mcp.manuscriptreport.com/mcp`, and click **Add / Sign in**.
3. Enter your email, type the **6-digit verification code** from **ManuscriptReport** (`mcp@mail.manuscriptreport.com`), and click **Verify & Allow Access**.
4. In any chat, click **`+` → Plugins / Connectors** to confirm it's toggled on. New accounts automatically start with **5 free live credits** (no credit card required).

### ChatGPT
1. Open `chatgpt.com` → go to **Plugins** *(or **Apps → `+`**; if custom MCP servers are hidden, enable **Developer Mode** under Settings → Security and sign-in)*.
2. Click **Add custom MCP server**, name it **ManuscriptReport KDP Market Data**, paste `https://mcp.manuscriptreport.com/mcp`, and choose **OAuth**.
3. Acknowledge the notice, sign in with your email + 6-digit verification code from **ManuscriptReport**, and approve access.

### Claude Code / Cursor
```bash
claude mcp add --transport http kdp-data https://mcp.manuscriptreport.com/mcp
```

### Headless Scripts / n8n / Make (REST + Bearer Key)
Generate or rotate a Bearer API key at [manuscriptreport.com/mcp/account](https://manuscriptreport.com/mcp/account), then call `/v1/*`:

```bash
curl -X POST https://mcp.manuscriptreport.com/v1/analyze-book \
  -H "Authorization: Bearer mrk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"synopsis": "Your 1-3 paragraph book pitch...", "marketplace": "com"}'
```

---

## Tools Included

Every tool accepts a `synopsis` (1–5 paragraphs) plus optional `marketplace` (`com` | `de` | `es` | `it` | `fr`, default `com`), `title`, and `genre`. Every pick includes a `why_chosen` rationale, and every response includes an `account` object showing your remaining credits at zero extra cost.

| Tool | Credits | What It Returns |
|---|---:|---|
| `get_kdp_categories` | 1 | 3 verified Amazon browse categories (`node_id`, exact path, competition verdict, BSR & sales/day ranges on US, `%indie`), alternates, shelves to avoid, and shelf briefing |
| `get_kdp_keywords` | 1 | 7 packed `<=50`-character KDP backend keyword slots with Amazon search volumes, strategic purpose, and alternates |
| `get_comp_titles` | 1 | 5–10 live verified Kindle comparable titles with ASINs, BSR ranks, ratings, pricing, and reader-overlap rationale |
| `get_ad_targets` | 1 | Amazon Ads product (ASIN) targets from Customers Also Bought overlap + verified high-intent keyword targets |
| `analyze_book_market` | 3 *(save 25%)* | Full KDP Launch Pack combining all 4 tools in one call with live progress notifications |

### Built-In MCP Prompts
- **`kdp_launch_pack`** — Runs `analyze_book_market` and formats a copy-paste Amazon KDP upload & Amazon Ads checklist.
- **`kdp_categories_and_keywords`** — Lightweight 2-credit workflow for KDP upload metadata only.

---

## Pricing
- **Free:** `$0` — **5 live credits** (one-time per verified email)
- **Builder:** `$19/month` — **80 live credits/month**
- **Studio:** `$49/month` — **250 live credits/month** (higher rate limit for multi-pen-name / studio workflows)

*Daily sales-per-day ranges are calibrated for `amazon.com` only. On `de`, `es`, `it`, and `fr`, tools return real Amazon categories, BSR ranks, pricing, live keyword search volumes, verified comps, and ad targets with `est_daily_sales_range: null`.*

## Privacy & Support
- Synopses are never stored in our database and never used to train AI models.
- Privacy policy: [manuscriptreport.com/privacy](https://manuscriptreport.com/privacy)
- Terms: [manuscriptreport.com/terms](https://manuscriptreport.com/terms)
- Account & billing: [manuscriptreport.com/mcp/account](https://manuscriptreport.com/mcp/account)
