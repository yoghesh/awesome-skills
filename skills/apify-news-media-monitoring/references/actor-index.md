# Actor index — apify-news-media-monitoring

Full routing table for news & media monitoring. The agent reads this after
`SKILL.md` to pick the right Actor for a specific user intent. Always confirm
the input schema with `apify actors info "ACTOR_ID" --input --json` before
running — Actor inputs evolve over time.

## Discovery Actors

| User intent | Actor ID | Tier | Key inputs | Output |
|-------------|----------|------|-----------|--------|
| Google News discovery (primary) | `data_xplorer/google-news-scraper-fast` | community | `keywords` (array), `maxArticles`, `timeframe` (`1h`/`1d`/`7d`/`1y`/`all`), `region_language` (e.g. `US:en`, `GB:en`, `DE:de`), **`decodeUrls: true` (mandatory)**, `extractDescriptions: true` | `title`, `url`, `source`, `publishedAt` (ISO), `publishedTimestamp`, `description`, `metadata.keyword` |
| RSS feed aggregation | `louvre/rss-news-aggregator` | community | `urls` (array of RSS URLs, max 10/run — batch if needed), `maxItems` | Standard RSS fields: `title`, `link`, `pubDate`, `description`, `author` |
| Outlet headline discovery | `rodrigo_pacelli/headline-news-scraper` | community | URL of outlet's news/tag page | `title`, `url`, `source`, `publishedAt`. Supported: CNBC, SCMP, Nikkei, Handelsblatt. |
| SERP lookup for journalist / outlet | `apify/google-search-scraper` | apify | `queries` (string or array), `maxPagesPerQuery`, `resultsPerPage`, `countryCode`, `languageCode` | `organicResults[].title`, `.url`, `.description` |

## Extraction Actors

| Paywall level | Actor ID | Tier | Cost | Notes |
|--------------|----------|------|------|-------|
| Open / soft paywall | `apify/rag-web-browser` | apify | Low | Use `outputFormats: ["html"]`; post-process with readability-lxml to strip nav/ads. |
| Hard paywall (FT, WSJ, Reuters, Economist, Nikkei, Caixin, Zawya) | `workhard3000/news-intelligence-rag-extractor` | community | ~$0.025/article | Use `RESIDENTIAL` proxy. Returns clean body text — no readability post-processing needed. `rag-web-browser` fails on these sources. |

## Input schema — `data_xplorer/google-news-scraper-fast`

```json
{
  "keywords": ["\"Acme Corp\""],
  "maxArticles": 50,
  "timeframe": "7d",
  "region_language": "US:en",
  "decodeUrls": true,
  "extractDescriptions": true,
  "extractImages": false
}
```

**Critical:** `decodeUrls: true` is mandatory. Google News wraps every URL in
an encoded redirect (`https://news.google.com/rss/articles/...`). Without
`decodeUrls`, extractors receive the redirect URL and return 0 chars.

**Multi-keyword:** put each search term as a separate array entry; the Actor
runs a separate query per entry and merges results. Boolean operators (AND/OR)
are unreliable — use separate entries instead.

**Timeframe values:** `1h`, `1d`, `7d`, `1y`, `all`. There is no `30d` — use
`1y` and filter client-side by `publishedAt` if you need a custom window.

## Input schema — `louvre/rss-news-aggregator`

```json
{
  "urls": [
    "https://feeds.prnewswire.com/feeds/rss/main/full",
    "https://feeds.businesswire.com/rss/home/?rss=G1"
  ],
  "maxItems": 50
}
```

Max 10 RSS URLs per run. Split larger feed lists into batches.

## Common RSS feeds for PR / earned media

| Source | Feed URL | Best for |
|--------|---------|---------|
| PR Newswire | `https://feeds.prnewswire.com/feeds/rss/main/full` | Press release pickups |
| BusinessWire | `https://feeds.businesswire.com/rss/home/?rss=G1` | Press release pickups |
| AP News | `https://rsshub.app/apnews/topics/apf-business` | Wire pickups |
| TechCrunch | `https://techcrunch.com/feed/` | Tech press |
| VentureBeat | `https://feeds.feedburner.com/venturebeat/SZYF` | Tech/AI press |

Confirm feed URLs are live before using (RSS feeds change without notice).

## Workflow → Actor chains

- **Coverage monitoring** → `data_xplorer/google-news-scraper-fast` (discovery) → filter non-articles → report headlines table.
- **PR launch tracking** → `data_xplorer/google-news-scraper-fast` (`timeframe: 7d`) + `louvre/rss-news-aggregator` (newswire feeds) → `apify/rag-web-browser` (extract key articles) → pickup report (outlet, tier, date, title).
- **Share of voice** → `data_xplorer/google-news-scraper-fast` per brand (same timeframe, same query structure) → count articles per `metadata.keyword` → SOV table.
- **Journalist mapping** → `data_xplorer/google-news-scraper-fast` (discover articles with bylines in descriptions) + `apify/google-search-scraper` ("journalists who cover <beat>") → dedupe by author → media list.
- **Crisis detection** → `data_xplorer/google-news-scraper-fast` (`timeframe: 1d`) → filter titles/descriptions for negative sentiment keywords (lawsuit, recall, breach, layoff, fraud) → alert if count exceeds baseline.

## How to extend

1. Search for candidates: `apify actors search "news media rss" --json --limit 20 2>/dev/null`
2. Fetch input schema: `apify actors info "ACTOR_ID" --input --json 2>/dev/null`
3. Add a row above, note the input key for the URL/query, whether it needs `decodeUrls`, and its cost model.
