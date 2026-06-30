# Gotchas — apify-web-change-monitor

Cost guardrails, false-positive traps, and failure modes specific to web
change monitoring. The agent reads this when building inputs or when a run
produces unexpected results.

## Cost guardrails

Check pricing before running:

    apify actors info "ACTOR_ID" --json 2>/dev/null   # look at pricingInfo

| Actor | Model | Watch for |
|-------|-------|-----------|
| `apify/rag-web-browser` | `PAY_PER_EVENT` | Scales with `maxResults`. Use `maxResults: 1` for monitoring. |
| `apify/website-content-crawler` | `PAY_PER_EVENT` | Scales with `maxCrawlPages`. Keep low for monitoring — 1 page per URL. |
| `apify/ai-web-scraper` | `PAY_PER_EVENT` | Most expensive fetcher — AI processing per page. Use only when structured extraction is required; do NOT use for text-diff mode. |
| `andok/wayback-machine-scraper` | `FREE` | No cost — safe to run for baseline. |

### Confirmation thresholds (suggested)

- Estimated run cost **>$5** → warn the user.
- Estimated run cost **>$20** → require explicit confirmation.
- For **recurring scheduled monitors**, multiply per-run cost × runs/month before agreeing to set up the schedule.

## False positives — the #1 operational problem

A false positive fires an "alert" when the page content changed due to dynamic
noise, not a real update. Common noise sources:

| Noise type | Example | Fix |
|------------|---------|-----|
| Timestamps | `Last updated: June 30, 2026` | Strip with regex before hashing |
| Visitor counters | `14,302 people are viewing this` | Strip |
| Ad slots | Banner HTML changes every load | Use structured-field mode to ignore layout |
| Session IDs / CSRF tokens | `__RequestVerificationToken` embedded in HTML | Strip or use markdown output (not raw HTML) |
| Cookie banners | Full-page overlay text varies | Strip known banner phrases |
| A/B test variants | Page serves different headline randomly | Monitor specific structural fields instead |

**Best practice:** On the first run after establishing a baseline, fetch the page
twice and compare the two fetches before comparing to the baseline. If the two
live fetches differ, the page has noise — add noise filters before persisting.

## Snapshot storage pitfalls

| Issue | Cause | Fix |
|-------|-------|-----|
| Record not found on second run | Stored in an unnamed store (records expire after 7 days) | Always use a **named** KV Store |
| Reading from wrong store | `storeId` differs between runs | Save `storeId` returned at store creation; do not re-create the store each run |
| Hash collision (extremely rare) | Two different page states produce the same SHA-256 | Always store the full normalised text alongside the hash for line-diff |
| KV Store record too large | Page content > 9 MB | Store only the normalised text, not raw HTML |

## Actor-specific failure modes

### `apify/rag-web-browser`

- Returns thin content (<500 chars) on **JS-rendered pages** — the browser isn't used, so React/Vue/Angular SPAs return only the shell HTML. Switch to `apify/website-content-crawler` with `"useBrowserCrawler": true`.
- Returns 0 chars on sites with aggressive **bot detection** — add `"proxyConfiguration": {"useApifyProxy": true, "apifyProxyGroups": ["RESIDENTIAL"]}`.

### `apify/website-content-crawler`

- `proxyConfiguration` is **required** on many sites — omitting it triggers 403s or CAPTCHAs.
- `useBrowserCrawler: true` significantly increases per-page cost and run time — only enable it when `rag-web-browser` fails.
- Multi-page crawls can drift: a `maxCrawlPages: 10` run may follow different links each time, making text-diff noisy. For monitoring, fix to a single URL or use `crawlPatterns` to restrict scope.

### `apify/ai-web-scraper`

- Extraction instructions must be **unambiguous** — vague prompts produce inconsistent JSON structure between runs, breaking field-diff. Always include: field names, value types (`number|null`), and `"Return ONLY the JSON array, no prose."`.
- Fails on **JS-gated content** (content loaded after user interaction) — consider `website-content-crawler` to get the rendered HTML first, then pass to AI extraction manually.
- High per-page cost — do NOT use for text-diff mode where any change is the signal; it adds AI cost with no benefit over `rag-web-browser`.

### `andok/wayback-machine-scraper`

- Returns `"error": "Wayback CDX HTTP 503"` during Wayback Machine API overload — this is transient. Retry after a few minutes.
- `latestSnapshot` may be **weeks or months old** if the page was rarely crawled by the Wayback Machine (common for niche pages). Check `snapshots[0].timestamp` before using it as a baseline.
- No `maxSnapshots` parameter exists — the Actor always returns the full snapshot index. Use only `latestSnapshot` or a specific index entry.

## Scheduling pitfalls

| Issue | Cause | Fix |
|-------|-------|-----|
| launchd not firing | Plist not loaded or has a syntax error | `launchctl list | grep apify`; validate with `plutil -lint <plist>` |
| cron not firing | Relative path to `claude` binary | Use `which claude` to get the absolute path; cron does not inherit `$PATH` |
| Duplicate alerts | Two schedule entries for same monitor | Check `crontab -l` and `~/Library/LaunchAgents/` for duplicates |
| Monitor runs but sends no output | Claude session exits silently | Add `>> ~/logs/web-monitor.log 2>&1` to the cron entry to capture output |

## Useful heuristics for cadence

Too-frequent polling wastes Apify credits and rarely adds value — pages do not change faster than their update cadence:

| Page type | Realistic update cadence | Suggested polling cadence |
|-----------|--------------------------|--------------------------|
| Regulatory / gov pages | Weeks to months | Weekly |
| Competitor pricing | Days to weeks | Daily |
| Product feature page | Days to weeks | Daily |
| Job postings | Hours to days | Daily |
| Inventory / restock | Minutes to hours | Hourly (cap daily total credits first) |
| Press release / blog | Days | Daily |
