# ManuscriptReport — KDP Market Data MCP Server

[![ManuscriptReport KDP Market Data MCP connector](https://glama.ai/mcp/connectors/com.manuscriptreport.mcp/manuscript-report-kdp-market-data/badges/score.svg)](https://glama.ai/mcp/connectors/com.manuscriptreport.mcp/manuscript-report-kdp-market-data)

Let **Claude**, **ChatGPT**, **Cursor**, **Claude Code**, and **OpenClaw** pick the best KDP categories, 7 backend keywords, comparable titles, and Amazon Ads targets for your book, with the reasoning and market figures behind each choice, across **5 Amazon marketplaces (`com`, `de`, `es`, `it`, `fr`)**.

How it decides: an AI analysis of your book (genre, tropes, audience) produces candidates; ManuscriptReport's selection rules score them against Amazon market signals, keyword search volumes, and our own sales-estimate model, and keep the best fit.

**Static Remote MCP Endpoint (Streamable HTTP + OAuth 2.1):**

```text
https://mcp.manuscriptreport.com/mcp
```

Learn more & inspect sample outputs at [manuscriptreport.com/mcp](https://manuscriptreport.com/mcp), or see the connector's listing [on Glama](https://glama.ai/mcp/connectors/com.manuscriptreport.mcp/manuscript-report-kdp-market-data).

---

## 60-Second Setup (No Terminal Required)

The link to paste:

```
https://mcp.manuscriptreport.com/mcp
```

### Claude.ai / Claude Desktop / Claude Mobile
1. Open Claude → go to **Plugins** *(or **Customize → Connectors**)*.
2. Click **`+` → Add custom connector / MCP server**, name it **ManuscriptReport**, paste the link above, and click **Add / Sign in**.
3. Enter your email and the **6-digit code** we send you, then click **Verify & Allow Access**.
4. Start a new chat and paste your synopsis. New accounts start with **5 free credits** (no credit card required). *(If nothing happens, check **ManuscriptReport** is on under **`+` → Plugins / Connectors**.)*

### ChatGPT (web)
1. Open `chatgpt.com` → go to **Plugins**.
2. Click **`+` → Add custom MCP server**, name it **ManuscriptReport**, paste the link above, and choose **OAuth**.
3. Tick **I understand and want to continue**, click **Create**, then sign in with your email and the **6-digit code** we send you.

### Claude Code plugin (connector + skill in one install)
```text
/plugin marketplace add ManuscriptReport/kdp-market-data-mcp
/plugin install kdp-market-data@manuscriptreport
```

### Claude Code / Cursor (connector only)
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
| `get_kdp_categories` | 1 | The 3 categories that fit the book best and are realistic to rank in (`node_id`, exact path, competition verdict, BSR & sales/day ranges on US, `%indie`), alternates, shelves to avoid, and shelf briefing |
| `get_kdp_keywords` | 1 | 7 packed `<=50`-character KDP backend keyword slots with Amazon search volumes, strategic purpose, and alternates |
| `get_comp_titles` | 1 | 5–10 comparable Kindle titles that share the book's readers, with reader-overlap rationale, ASINs, BSR ranks, ratings, and pricing |
| `get_ad_targets` | 1 | Amazon Ads product (ASIN) targets that readers of the comparable titles also buy, plus high-intent keyword targets |
| `analyze_book_market` | 3 *(save 25%)* | Full KDP Launch Pack combining all 4 tools in one call, with progress notifications |

### Built-In MCP Prompts
- **`kdp_launch_pack`** — Runs `analyze_book_market` and formats a copy-paste Amazon KDP upload & Amazon Ads checklist.
- **`kdp_categories_and_keywords`** — Lightweight 2-credit workflow for KDP upload metadata only.

---

## Pricing
- **Free:** `$0` — **5 credits** (one-time per email address)
- **Builder:** `$19/month` — **80 credits/month**
- **Studio:** `$49/month` — **250 credits/month** (higher rate limit for multi-pen-name / studio workflows)

*Daily sales-per-day ranges are calibrated for `amazon.com` only. On `de`, `es`, `it`, and `fr`, tools return categories, BSR ranks, pricing, keyword search volumes, comparable titles, and ad targets with `est_daily_sales_range: null`.*

## Privacy & Support
- Synopses are never stored in our database and never used to train AI models.
- Privacy policy: [manuscriptreport.com/privacy](https://manuscriptreport.com/privacy)
- Terms: [manuscriptreport.com/terms](https://manuscriptreport.com/terms)
- Account & billing: [manuscriptreport.com/mcp/account](https://manuscriptreport.com/mcp/account)
- Delete your account and data: write to us through the [contact page](https://manuscriptreport.com/contact) ([how deletion works](https://manuscriptreport.com/privacy#delete-your-data))
