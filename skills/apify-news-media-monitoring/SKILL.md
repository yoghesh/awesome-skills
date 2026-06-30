---
name: apify-news-media-monitoring
description: Monitor earned media, track press mentions, and measure share of voice across news outlets using Apify Actors. Covers five workflows: coverage monitoring (ongoing brand/topic mentions across Google News and custom RSS feeds), PR launch tracking (which outlets picked up your announcement and when), share-of-voice benchmarking (your brand vs competitors in news volume), journalist mapping (who writes about your beat and at which outlet), and crisis detection (volume spikes or sentiment keywords). Use when the user says track our press mentions, monitor brand in news, which outlets covered our launch, PR pickup report, news coverage for investor relations, share of voice in media, find journalists who write about X, alert on negative coverage, or earned media report. Chains Google News discovery to RSS feeds to full-text extraction. Always sets decodeUrls: true — without it, Google News redirect URLs break all extractors silently.
---

# News & media monitoring for PR, comms, and investor relations

Turn Google News, RSS feeds, and open-web news sources into a structured earned-media intelligence feed. This skill covers the gap between **review monitoring** (ratings/sentiment on G2, Trustpilot) and **social listening** (Reddit, X) — it owns **earned media**: news coverage, press pickups, journalist tracking, share of voice, and crisis signals.

## The key insight

Earned media monitoring is a **three-layer pipeline**:

1. **Discovery** — find article URLs (Google News, RSS, headline scrapers). This is fast and cheap.
2. **Extraction** — fetch the full article text for articles that matter (open sources via `rag-web-browser`, paywalled sources via `news-intelligence-rag-extractor`).
3. **Analysis** — count, rank, compare (coverage volume, outlet tier, journalist, sentiment keyword).

The first mistake is skipping layer 1 and going straight to extraction — you pay per article and need to triage first. The second mistake is forgetting `decodeUrls: true` in Google News — without it, every URL is an encoded redirect that breaks all extractors silently, with no error.

### The five workflows

| Workflow | Layers used | Trigger phrases |
|----------|------------|----------------|
| **Coverage monitoring** | Discovery → (Extraction) | "track press mentions", "monitor brand in news" |
| **PR launch tracking** | Discovery → Extraction | "which outlets covered our launch", "PR pickup report" |
| **Share-of-voice benchmarking** | Discovery (counts only) | "share of voice vs competitors", "who gets more coverage" |
| **Journalist mapping** | Discovery → SERP enrichment | "find journalists who cover X", "build a media list" |
| **Crisis detection** | Discovery + keyword filter | "alert on negative coverage", "crisis signals" |

## Prerequisites

- Apify account ([sign up](https://apify.com))
- Authentication via one of:
  - `apify login` (OAuth, if using the Apify CLI)
  - `APIFY_TOKEN` environment variable
  - Token from [Apify Console → Settings → Integrations](https://console.apify.com/settings/integrations)

## Workflow

1. **Collect inputs.** Ask for: brand/topic name(s), timeframe (`1h`/`1d`/`7d`/`1y`/`all`), competitors to include (optional), any custom RSS feed URLs (optional), and whether full article text is needed or just headlines/URLs.

2. **Run discovery.** Use `data_xplorer/google-news-scraper-fast` with the brand/topic as a quoted keyword. Always set `decodeUrls: true`. For recurring or RSS-backed sources (newswires, outlet-specific feeds), supplement with `louvre/rss-news-aggregator`.

3. **Triage the results.** Filter non-article URLs (tag pages, author bios, stock-data URLs, `/quote/`, `/sitemap`, `/topic/`). Classify by outlet tier (Tier 1 = recognized national/trade press; Tier 2 = blogs, aggregators). For share-of-voice and coverage volume, stop here — counts are enough.

4. **Extract full text (only when needed).** Route open/soft-paywall URLs to `apify/rag-web-browser`. Route hard-paywall URLs (FT, WSJ, Reuters, The Economist) to `workhard3000/news-intelligence-rag-extractor`. Confirm cost before running.

5. **Deliver.** Output a table: outlet, title, author, date, URL, tier. For share of voice: a count table by brand across the same timeframe. For journalist mapping: outlet × author × beat, sourced from bylines. Report cost spent.

## Actor routing

Never use a generic crawler (`website-content-crawler`, `rag-web-browser` direct) for news *discovery* — it cannot search or aggregate across sources. Use the dedicated discovery Actors below.

| Use | Actor ID | Tier | Notes |
|-----|----------|------|-------|
| Primary discovery | `data_xplorer/google-news-scraper-fast` | community | Google News across all outlets. **Always `decodeUrls: true`.** Multi-keyword array for parallel queries. Timeframes: `1h`, `1d`, `7d`, `1y`, `all`. |
| RSS feed aggregation | `louvre/rss-news-aggregator` | community | Max 10 feeds per run — batch if needed. Good for newswires (PR Newswire, BusinessWire, AP), trade press, and outlet-specific feeds. |
| Headline discovery | `rodrigo_pacelli/headline-news-scraper` | community | Headline-level discovery for select outlets (CNBC, SCMP, Handelsblatt). Supplement Google News when targeting specific outlets. |
| Full text — open web | `apify/rag-web-browser` | apify | Free and soft-paywall articles. Use `outputFormats: ["html"]` and clean with readability post-processor to strip nav/ads. |
| Full text — paywalls | `workhard3000/news-intelligence-rag-extractor` | community | FT, WSJ, Reuters, The Economist, Nikkei, Caixin, Zawya. ~$0.025/article. Use selectively for high-value articles. |
| Journalist/outlet research | `apify/google-search-scraper` | apify | SERP lookup to find a journalist's outlet, beat, and contact; or to discover trade outlets covering a topic. |

See [references/actor-index.md](references/actor-index.md) for the full table with input schemas and output field notes.

## Calling Actors — Apify CLI

Three flags on every call (`--json`, `--user-agent`, `2>/dev/null`):

    # 1. Coverage monitoring / PR launch tracking — Google News discovery
    apify actors call "data_xplorer/google-news-scraper-fast" \
      -i '{"keywords":["\"Acme Corp\""],"maxArticles":50,"timeframe":"7d","region_language":"US:en","decodeUrls":true,"extractDescriptions":true,"extractImages":false}' \
      --json \
      --user-agent apify-awesome-skills/apify-news-media-monitoring \
      2>/dev/null

    # 2. Share-of-voice — run the same query per brand, compare counts
    apify actors call "data_xplorer/google-news-scraper-fast" \
      -i '{"keywords":["\"Acme Corp\"","\"Rival Inc\"","\"CompetitorCo\""],"maxArticles":100,"timeframe":"30d","region_language":"US:en","decodeUrls":true,"extractDescriptions":false}' \
      --json \
      --user-agent apify-awesome-skills/apify-news-media-monitoring \
      2>/dev/null

    # 3. RSS aggregation — newswires and custom outlet feeds (max 10 feeds per run)
    apify actors call "louvre/rss-news-aggregator" \
      -i '{"urls":["https://feeds.prnewswire.com/feeds/rss/main/full","https://feeds.businesswire.com/rss/home/?rss=G1"],"maxItems":50}' \
      --json \
      --user-agent apify-awesome-skills/apify-news-media-monitoring \
      2>/dev/null

    # 4. Full text extraction — open/soft-paywall articles
    apify actors call "apify/rag-web-browser" \
      -i '{"query":"https://techcrunch.com/2026/01/15/acme-corp-raises-series-b/","maxResults":1,"outputFormats":["html"],"requestTimeoutSecs":40}' \
      --json \
      --user-agent apify-awesome-skills/apify-news-media-monitoring \
      2>/dev/null

    # 5. Full text extraction — paywalled articles (FT, WSJ, Reuters, Nikkei, etc.)
    apify actors call "workhard3000/news-intelligence-rag-extractor" \
      -i '{"url":"https://www.ft.com/content/ARTICLE-ID","proxyConfiguration":{"useApifyProxy":true,"apifyProxyGroups":["RESIDENTIAL"]}}' \
      --json \
      --user-agent apify-awesome-skills/apify-news-media-monitoring \
      2>/dev/null

    # 6. Journalist mapping — find who covers your beat via SERP
    apify actors call "apify/google-search-scraper" \
      -i '{"queries":"journalists who cover enterprise SaaS funding","maxPagesPerQuery":2,"resultsPerPage":10}' \
      --json \
      --user-agent apify-awesome-skills/apify-news-media-monitoring \
      2>/dev/null

    # Inspect input schema before first use / fetch dataset
    apify actors info "data_xplorer/google-news-scraper-fast" --input --json \
      --user-agent apify-awesome-skills/apify-news-media-monitoring 2>/dev/null
    apify datasets get-items DATASET_ID --format json \
      --user-agent apify-awesome-skills/apify-news-media-monitoring 2>/dev/null

The Apify MCP server (<https://mcp.apify.com>) and any MCP client (e.g. `mcpc`) are equivalent alternatives.

## Troubleshooting

- **Extractors return 0 or garbled text** → almost certainly missing `decodeUrls: true` in the Google News discovery step — the encoded redirect URL is passed as-is to the extractor, which can't resolve it. Re-run discovery with `decodeUrls: true`, then re-extract.
- **Reuters extraction fails or returns ~386 chars** → use `workhard3000/news-intelligence-rag-extractor` with `RESIDENTIAL` proxy; `rag-web-browser` fails on Reuters ~60% of the time.
- **FT returns "Client Challenge" (16 chars)** → same fix: `workhard3000/news-intelligence-rag-extractor` with residential proxy. `rag-web-browser` cannot bypass FT.
- **RSS aggregator rejects >10 feeds** → batch into multiple runs of ≤10 feeds each.
- **Google News returns unrelated results** → wrap the brand name in quotes in the keyword (`"Acme Corp"` not `Acme Corp`) to force exact-phrase matching. Boolean operators (OR/AND) produce unreliable results — use separate array entries instead.
- **Discovery returns stock/quote/tag pages** → filter out URLs containing `/quote/`, `/tag/`, `/topic/`, `/sitemap`, `/author/`, `/profile/`, `redirectUrl=` before routing to extractors.
- **Paywall extraction cost spikes** → `workhard3000` bills ~$0.025/article. Triage headlines in discovery first; only extract articles that pass your relevance filter. See [references/gotchas.md](references/gotchas.md).
