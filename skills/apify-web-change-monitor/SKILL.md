---
name: apify-web-change-monitor
description: Monitor web pages for changes on a recurring schedule and alert when content differs — competitor pricing updates, regulatory page edits, restock events, product feature changes, and job posting additions. The only continuous monitoring skill in this collection; the agent is the differ, Apify is the fetching layer. Use when the user says monitor this page for changes, alert me when competitor pricing changes, watch this regulatory page for updates, notify me when this product is back in stock, track competitor feature page diffs, detect when this page is updated, or set up a web change alert. Two modes: text-diff (hash raw content — triggers on any change) and structured-field (extract specific values like price or availability via AI each run, then compare JSON). Snapshots stored in a named Apify Key-Value Store between runs. Historical baseline available from Wayback Machine. Schedules via cron or launchd.
---

# Web change monitor

Detect when a web page changes and report exactly what is different. Every other skill in this repo is a one-shot data pull. This is the only **continuous monitoring** skill — the agent fetches a page, compares it to the previous snapshot, reports the diff, and schedules the next check.

**The agent is the differ.** Apify provides the fetching layer; the agent holds the comparison logic, stores snapshots, and decides what constitutes a meaningful change.

## The two monitoring modes

Choose based on what you want to detect:

| Mode | When to use | How it works |
|------|-------------|-------------|
| **Text-diff** | Detect *any* change — regulatory pages, ToS, product changelogs, press release pages | Fetch → normalise text → SHA-256 hash → compare to stored hash → if different, line-diff the content |
| **Structured-field** | Detect changes in *specific values* — pricing tiers, prices, availability, headcount, role listings | Fetch → extract named fields via AI prompt → compare JSON field-by-field → report old vs new per field |

Use text-diff mode as the default. Switch to structured-field mode when:
- The page has noisy content (timestamps, ads, session IDs) that would trigger false positives in text-diff.
- You only care about a specific value (e.g. price), not the whole page.

## Prerequisites

- Apify account ([sign up](https://apify.com))
- Authentication via one of:
  - `apify login` (OAuth, if using the Apify CLI)
  - `APIFY_TOKEN` environment variable
  - Token from [Apify Console → Settings → Integrations](https://console.apify.com/settings/integrations)

## Workflow

### Step 1 — Collect inputs

Before monitoring, gather:

| Input | Notes |
|-------|-------|
| URL(s) to monitor | One or more. Multi-URL sets share a snapshot store. |
| Monitoring mode | Text-diff (default) or structured-field |
| Extraction prompt | Structured-field mode only. Example: `"Extract: plan names, monthly price, annual price, currency."` |
| Snapshot store name | A short slug for the named Apify KV Store. Example: `acme-pricing-monitor`. The same name is used every run to persist snapshots. |
| Cadence | `hourly` / `daily` / `weekly` — drives the cron/launchd entry |
| Noise filters | For text-diff: patterns to strip before hashing (e.g. `Last updated:.*`, `\d+ visitors online`) |

### Step 2 — Establish a baseline snapshot

On the first run, there is nothing to compare against. Two options:

**Option A — Live baseline (most common):** Fetch the page now, store as snapshot, report "baseline established — will alert on next change."

**Option B — Historical baseline:** Use `andok/wayback-machine-scraper` to retrieve what the page looked like N days ago, store that as the baseline. Useful when you want to detect changes that already happened before monitoring started.

    # Option B: historical baseline from Wayback Machine
    apify actors call "andok/wayback-machine-scraper" \
      -i '{"url":"https://example.com/pricing"}' \
      --json \
      --user-agent apify-awesome-skills/apify-web-change-monitor \
      2>/dev/null
    # Use output.latestSnapshot or output.snapshots[N].url for the baseline HTML

### Step 3 — Fetch current page content

**Text-diff mode** — use `apify/rag-web-browser` for single pages (fast, clean markdown):

    apify actors call "apify/rag-web-browser" \
      -i '{"query":"https://example.com/pricing","maxResults":1,"outputFormats":["markdown"],"requestTimeoutSecs":40}' \
      --json \
      --user-agent apify-awesome-skills/apify-web-change-monitor \
      2>/dev/null

If the page is JavaScript-rendered and `rag-web-browser` returns thin content (<500 chars), switch to `apify/website-content-crawler`:

    apify actors call "apify/website-content-crawler" \
      -i '{"startUrls":[{"url":"https://example.com/pricing"}],"maxCrawlPages":1,"outputMarkdown":true,"useBrowserCrawler":true}' \
      --json \
      --user-agent apify-awesome-skills/apify-web-change-monitor \
      2>/dev/null

**Structured-field mode** — use `apify/ai-web-scraper` with a custom extraction prompt:

    apify actors call "apify/ai-web-scraper" \
      -i '{"startUrls":[{"url":"https://example.com/pricing"}],"instructions":"Extract all pricing plans as a JSON array. Each item: {\"plan\": string, \"monthlyPrice\": number|null, \"annualPrice\": number|null, \"currency\": string, \"features\": string[]}.","maxPagesPerCrawl":1}' \
      --json \
      --user-agent apify-awesome-skills/apify-web-change-monitor \
      2>/dev/null

### Step 4 — Store and compare

**Store the snapshot** in a named Apify KV Store via the REST API:

    # Write current snapshot (replace STORE_ID and KEY with your values)
    curl -s -X PUT \
      "https://api.apify.com/v2/key-value-stores/STORE_ID/records/KEY" \
      -H "Authorization: Bearer $APIFY_TOKEN" \
      -H "Content-Type: application/json" \
      -d '{"fetchedAt":"<ISO_TIMESTAMP>","contentHash":"<SHA256>","content":"<TEXT_OR_JSON>"}'

    # Read previous snapshot
    curl -s \
      "https://api.apify.com/v2/key-value-stores/STORE_ID/records/KEY" \
      -H "Authorization: Bearer $APIFY_TOKEN"

    # Create a named store (first run only — returns storeId)
    curl -s -X POST \
      "https://api.apify.com/v2/key-value-stores?name=acme-pricing-monitor" \
      -H "Authorization: Bearer $APIFY_TOKEN"

**Compare logic the agent applies:**

- **Text-diff mode:** Normalise content (strip noise patterns, collapse whitespace) → hash with SHA-256 → compare to stored hash. On mismatch: compute unified line-diff of normalised text → report added/removed lines.
- **Structured-field mode:** Parse extracted JSON → compare field-by-field → report `{field: {old: X, new: Y}}` for each changed field. Flag fields that went from a value to `null` (e.g. a plan disappeared).

### Step 5 — Report the diff

For a **text change**, report:
- Summary: "3 lines changed on `example.com/pricing` since `<last_check_date>`"
- The actual diff (added lines in green, removed in red — use markdown code block for portability)
- Link to the live page and the console run

For a **field change**, report a table:

```
Pricing change detected on example.com/pricing (checked: 2026-06-30 09:00 UTC)

| Plan | Field | Previous | Current |
|------|-------|----------|---------|
| Pro  | monthlyPrice | $49 | $59 |
| Pro  | annualPrice  | $39 | $49 |
| Enterprise | features | [14 items] | [16 items] |
```

If **no change**: confirm with timestamp — "No change detected. Last checked: `<ISO>`. Next check: `<ISO>`."

### Step 6 — Schedule recurring checks

**macOS (launchd):**

```xml
<!-- ~/Library/LaunchAgents/com.apify.web-change-monitor.plist -->
<key>ProgramArguments</key>
<array>
  <string>/usr/local/bin/claude</string>
  <string>-p</string>
  <string>Run the web change monitor for snapshot store "acme-pricing-monitor". Fetch example.com/pricing, compare to the stored snapshot, and report any changes.</string>
</array>
<key>StartCalendarInterval</key>
<dict><key>Hour</key><integer>9</integer><key>Minute</key><integer>0</integer></dict>
```

**Linux (cron):**

    # Daily at 09:00
    0 9 * * * /usr/local/bin/claude -p "Run the web change monitor for snapshot store acme-pricing-monitor. Check example.com/pricing and report changes." >> ~/logs/web-monitor.log 2>&1

**Cadence guide:**

| Use case | Recommended cadence |
|----------|---------------------|
| Competitor pricing | Daily |
| Regulatory / compliance pages | Daily or weekly |
| Restock / availability | Hourly |
| Job postings | Daily |
| Product feature pages | Weekly |

## Actor routing summary

| Need | Actor ID | Tier |
|------|----------|------|
| Fetch single page (clean text/markdown, most pages) | `apify/rag-web-browser` | apify |
| Fetch JS-heavy / SPA page or crawl multiple pages | `apify/website-content-crawler` | apify |
| Extract structured fields via AI prompt | `apify/ai-web-scraper` | apify |
| Historical page snapshot (baseline from the past) | `andok/wayback-machine-scraper` | community |

See [references/actor-index.md](references/actor-index.md) for full input schemas and output field notes.

## Troubleshooting

- **`rag-web-browser` returns <500 chars** → page is JS-rendered. Switch to `apify/website-content-crawler` with `"useBrowserCrawler": true`.
- **Text-diff triggers every run on a stable page** → page has dynamic content (timestamps, "X users online", session cookies embedded in HTML). Add those patterns to your noise filter list before hashing, or switch to structured-field mode.
- **`ai-web-scraper` returns wrong fields** → tighten the extraction prompt with exact field names and value types. Example: `"Return only a JSON array. Do NOT include explanatory text."` Test on a single page before scaling.
- **KV Store record not found** → either the store name doesn't exist yet (create it first), or you're reading from a different store than you wrote to. Confirm the `storeId` matches.
- **`andok/wayback-machine-scraper` returns 503** → Wayback Machine CDX API is overloaded. Retry after a few minutes; it's transient.
- **Schedule not firing** → confirm the launchd plist is loaded (`launchctl list | grep apify`) or the crontab is saved (`crontab -l`). Check that the `claude` CLI path is absolute (which claude).
- For detailed cost notes, see [references/gotchas.md](references/gotchas.md).
