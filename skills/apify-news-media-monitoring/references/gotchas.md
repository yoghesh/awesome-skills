# Gotchas — apify-news-media-monitoring

Cost guardrails, error recovery, and pitfalls specific to news/media
monitoring. The agent reads this on demand when building inputs or when a run fails.

## Cost guardrails

Check the pricing model before running any Actor:

    apify actors info "ACTOR_ID" --json 2>/dev/null   # look at pricingInfo

| Model | What to watch for |
|-------|-------------------|
| `FREE` | No cost — safe to run. |
| `PAY_PER_EVENT` | Cost scales with `maxArticles`/`maxItems`. Estimate before running. |
| `FLAT_PRICE_PER_MONTH` | Subscription. |

### Extraction cost summary

| Actor | Per-article cost | When to use |
|-------|-----------------|-------------|
| `apify/rag-web-browser` | Low | Open web, soft-paywall sites |
| `workhard3000/news-intelligence-rag-extractor` | ~$0.025 | Hard paywalls only |

**Triage before extracting.** Run discovery first (very cheap), filter to the
relevant articles, then extract only those. Never extract the full discovery
output without filtering — for a `maxArticles: 100` run that costs fractions
of a cent to discover, extraction of all 100 articles at $0.025 each = $2.50.

### Confirmation thresholds (suggested)

- Estimated cost **>$5** → warn the user.
- Estimated cost **>$20** → require explicit confirmation before running.
- Always present cost as a **rough estimate** ("around $X"), not a guarantee.

## The #1 silent failure: missing `decodeUrls: true`

`data_xplorer/google-news-scraper-fast` returns URLs as Google-encoded
redirects (`https://news.google.com/rss/articles/CBMi...`) unless you set
`decodeUrls: true`. Passing an encoded URL to any extractor returns 0 chars
with no error. This is the most common failure mode.

**Fix:** always include `"decodeUrls": true` in every Google News input.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| Extractor returns 0 chars, no error | Encoded Google News URL passed to extractor (`decodeUrls` omitted) | Re-run discovery with `"decodeUrls": true`; re-extract. |
| Reuters returns ~386 chars | `rag-web-browser` fails on Reuters ~60% of the time | Switch to `workhard3000/news-intelligence-rag-extractor` with `RESIDENTIAL` proxy. |
| FT returns "Client Challenge" (16 chars) | `rag-web-browser` cannot bypass FT paywall | Use `workhard3000/news-intelligence-rag-extractor` with `RESIDENTIAL` proxy. |
| WSJ returns 0 chars | Same paywall issue | Same fix: `workhard3000` + residential proxy. |
| RSS aggregator fails / times out | >10 feed URLs in one run | Split into batches of ≤10 feeds. |
| Google News returns stock/quote/tag pages | Broad keyword returns non-article pages | Filter URLs containing `/quote/`, `/tag/`, `/topic/`, `/sitemap`, `/author/`, `/profile/`, `redirectUrl=`. |
| Boolean operators (OR/AND) return wrong results | Google News treats them inconsistently | Use separate `keywords` array entries instead of boolean syntax. |
| No results for brand name | Brand name too generic or too short | Wrap in quotes: `"\"Acme Corp\""`. Pair short names with a qualifier: `"\"Acme\" funding OR acquisition"`. |
| `timeframe: "30d"` rejected | Invalid value | Valid values: `1h`, `1d`, `7d`, `1y`, `all`. Use `1y` and filter client-side on `publishedAt` for custom windows. |

## Actor-specific notes

### `data_xplorer/google-news-scraper-fast`

- `decodeUrls: true` is **mandatory** — see above.
- `extractDescriptions: true` fetches article snippets (useful for relevance
  filtering and journalist byline detection without running extraction).
- Duplicate URLs can appear when the same article matches multiple keywords in
  your array — dedupe on `url` before passing to extractors.
- `region_language` controls which Google News edition to search. For
  non-English coverage, set the appropriate locale (e.g. `DE:de`, `FR:fr`,
  `JP:ja`).

### `louvre/rss-news-aggregator`

- Hard cap of 10 feed URLs per run. For larger feed lists, batch into separate
  runs and merge results.
- RSS output is unfiltered — all items from all feeds. Filter client-side by
  company name/keyword in `title` or `description`.
- Some RSS feeds (especially newswires) update hourly. Set `maxItems` to
  control cost on high-volume feeds.

### `workhard3000/news-intelligence-rag-extractor`

- Needs `RESIDENTIAL` proxy for paywalled sources — DATACENTER proxy fails.
- Output is already clean text — no readability post-processing needed.
- Use selectively: triage in discovery first, extract only high-value articles.
- Known to work on: FT, WSJ, Reuters, The Economist, Nikkei (Asia), Caixin,
  Zawya, Euobserver, Morningstar.com (not .co.uk — fails on UK URLs).

### `apify/rag-web-browser`

- Use `outputFormats: ["html"]` and strip nav/menus/ads with readability-lxml
  (`from readability import Document`) to reduce noise by 30–70%.
- Output passes through as-is for already-clean sources — no extra work needed.
- Fails on: Reuters (~60% failure), FT ("Client Challenge"), WSJ, Barron's.

## Content-quality signals (for PR pickup reports)

When generating a PR pickup report, rank articles by outlet tier:

| Tier | Examples | Signal |
|------|----------|--------|
| Tier 1 | WSJ, FT, Reuters, Bloomberg, NYT | High editorial bar; strongest signal |
| Tier 2 | TechCrunch, VentureBeat, Axios, trade press | Strong within vertical |
| Tier 3 | Regional papers, niche blogs, aggregators | Directional; lower weight |
| Tier 4 | Content farms, auto-aggregated sites | Exclude or mark low-confidence |

Filter non-articles (stock pages, tag pages, author bios) before assigning
tiers — they inflate counts without adding coverage value.
