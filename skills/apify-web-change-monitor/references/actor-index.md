# Actor index — apify-web-change-monitor

Full routing table for web change monitoring. The agent reads this after
`SKILL.md` to pick the right Actor for a specific URL or page type. Always
confirm the input schema with `apify actors info "ACTOR_ID" --input --json`
before running — field names vary between Actor versions.

## Fetching Actors

| Page type | Actor ID | Tier | When to use | Key input fields |
|-----------|----------|------|-------------|-----------------|
| Standard HTML page (most sites) | `apify/rag-web-browser` | apify | Default for text-diff mode. Fast, returns clean markdown. | `query` (URL string), `maxResults: 1`, `outputFormats: ["markdown"]`, `requestTimeoutSecs: 40` |
| JS-rendered / SPA page | `apify/website-content-crawler` | apify | When `rag-web-browser` returns <500 chars. Launches a real browser. | `startUrls: [{"url": "..."}]`, `maxCrawlPages: 1`, `outputMarkdown: true`, `useBrowserCrawler: true` |
| Multi-page crawl (e.g., full docs site) | `apify/website-content-crawler` | apify | Monitoring an entire section, not one URL. | Same as above + `maxCrawlPages: N`, `crawlPatterns: ["/docs/*"]` |
| Structured field extraction | `apify/ai-web-scraper` | apify | Structured-field mode. Extracts specific named values via an AI prompt. | `startUrls: [{"url": "..."}]`, `instructions: "<extraction prompt>"`, `maxPagesPerCrawl: 1` |
| Historical baseline | `andok/wayback-machine-scraper` | community | Initialise a baseline from an archived snapshot. | `url: "<page URL>"` (no `maxSnapshots` param — use full URL including path) |

## Input schemas (confirmed in sibling skills)

### `apify/rag-web-browser`

```json
{
  "query": "https://example.com/pricing",
  "maxResults": 1,
  "outputFormats": ["markdown"],
  "requestTimeoutSecs": 40
}
```

Output key: `markdown` (full page in markdown). Also `url`, `title`, `text`.

### `apify/website-content-crawler`

```json
{
  "startUrls": [{"url": "https://example.com/pricing"}],
  "maxCrawlPages": 1,
  "outputMarkdown": true,
  "useBrowserCrawler": true,
  "proxyConfiguration": {"useApifyProxy": true}
}
```

Output key: `markdown` (page content). Also `url`, `title`, `html`, `text`.
`proxyConfiguration` is required to avoid bot-detection on many sites.

### `apify/ai-web-scraper`

```json
{
  "startUrls": [{"url": "https://example.com/pricing"}],
  "instructions": "Extract all pricing plans as a JSON array. Each item: {\"plan\": string, \"monthlyPrice\": number|null, \"annualPrice\": number|null, \"currency\": string, \"features\": string[]}. Return ONLY the JSON array, no prose.",
  "maxPagesPerCrawl": 1
}
```

Output: a dataset item per page containing the AI-extracted object. The exact
output key depends on the extraction prompt — the Actor tries to match it to
the JSON shape you described. Always validate with a test run before relying on it.

### `andok/wayback-machine-scraper`

```json
{ "url": "https://example.com/pricing" }
```

Output keys: `inputUrl`, `snapshotCount`, `snapshots[]`, `latestSnapshot`,
`latestHtml`, `checkedAt`, `error`. Use `latestHtml` or `snapshots[0].url`
as the historical baseline. May return `"error": "Wayback CDX HTTP 503"` on
Wayback overload — retry later.

## Apify KV Store REST API (snapshot storage)

Named KV Stores persist indefinitely. Records in unnamed stores expire after 7 days.

```bash
# Create a named store (first run only — save the returned storeId)
curl -s -X POST \
  "https://api.apify.com/v2/key-value-stores?name=<STORE_NAME>" \
  -H "Authorization: Bearer $APIFY_TOKEN"

# Write a snapshot
curl -s -X PUT \
  "https://api.apify.com/v2/key-value-stores/<STORE_ID>/records/<KEY>" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"fetchedAt":"<ISO>","contentHash":"<SHA256>","content":"<TEXT_OR_JSON>"}'

# Read the previous snapshot
curl -s \
  "https://api.apify.com/v2/key-value-stores/<STORE_ID>/records/<KEY>" \
  -H "Authorization: Bearer $APIFY_TOKEN"
```

`KEY` convention: use a URL-safe slug derived from the monitored URL
(e.g. `example-com-pricing`). One record per monitored URL.

## Use-case → Actor chain

| Use case | Actor chain |
|----------|------------|
| Regulatory / ToS page update | `apify/rag-web-browser` (text-diff) → KV Store compare |
| Competitor pricing change | `apify/ai-web-scraper` (structured-field) → KV Store compare |
| Restock / availability alert | `apify/ai-web-scraper` (extract `{inStock: bool, price: number}`) → KV Store compare |
| JS-heavy product feature page | `apify/website-content-crawler` (text-diff) → KV Store compare |
| Initialise from past state | `andok/wayback-machine-scraper` → store `latestHtml` as baseline |
| Multi-page site diff | `apify/website-content-crawler` (maxCrawlPages: N) → per-URL hash map in KV Store |

## How to extend

1. Search for alternatives: `apify actors search "web monitor change detection" --json --limit 20 2>/dev/null`
2. Fetch input schema: `apify actors info "ACTOR_ID" --input --json 2>/dev/null`
3. Add a row to the table above. Note: whether it supports `proxyConfiguration`, whether it returns markdown/HTML/JSON, and its pricing model.
