# Djinni.co Tech Jobs Scraper

Extract structured data from [djinni.co](https://djinni.co) — djinni.co — Ukraine and Eastern Europe's largest IT job board — for structured tech listings with salary, English level, and remote flags.

**[Djinni.co Tech Jobs Scraper on Apify →](https://apify.com/blackfalcondata/djinni-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by 📝 description format, and more.

**Detail enrichment** — Fetch full job descriptions, salary data, employer profiles for each listing.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run repost detection across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per listing to control output size and cost.

**Result cap** — Stop after N listings (up to 1.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from djinni.co on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from djinni.co.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**Compensation benchmarking**
Aggregate salary ranges across roles, industries, and locations on djinni.co to inform pricing decisions, hiring plans, or candidate negotiations.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "python",
  "maxResults": 50,
  "includeDetails": true
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Keyword(s) to search for (e.g. "python", "java", "devops"). Use a JSON array ["python","go"] for multi-query. Leave empty to browse all tech jobs. |
| `location` | string | — | City, country, or region. Use a JSON array for multi-location. Applied as a post-fetch filter against the listing's location text. |
| `startUrls` | array | — | Direct djinni.co search or job detail URLs (e.g. https://djinni.co/jobs/keyword-python/). |
| `experienceLevel` | string | — | Filter to listings requesting exactly N years of experience. Use a JSON array like ["1","3"] for multi-select. Applied post-fetch. |
| `englishLevel` | string | — | Filter by required English level (A1, A2, B1, B2, C1, C2). Use a JSON array for multi-select. Applied post-fetch. |
| `isRemote` | boolean | `false` | Restrict to full-remote listings (drops office and hybrid roles). Leave unchecked to return all. |
| `salaryFrom` | integer | `0` | Drop listings whose published salary range is below this amount. 0 = no minimum. |
| `salaryTo` | integer | `0` | Drop listings whose published salary range exceeds this amount. 0 = no maximum. |
| `maxResults` | integer | `25` | Maximum total job listings to return (0 = unlimited). Primary cost control — Apify charges per emitted record. |
| `maxPages` | integer | `5` | Maximum SERP pages to scrape per source. Defensive bound — maxResults is the primary cap. |
| `includeKeywords` | object | — | Require at least one of these keywords in title/description. Example: {"keywords":["react","node"],"matchTitle":true,"matchDescription":true}. |
| `excludeKeywords` | object | — | Exclude jobs containing any of these keywords. Same config shape as includeKeywords. |
| `fromDate` | string | — | Only include jobs posted on or after this date. Accepts YYYY-MM-DD or ISO-8601. |
| `toDate` | string | — | Only include jobs posted on or before this date. |
| `maxAgeMinutes` | integer | `0` | Only include jobs posted within the last N minutes. 0 = no limit. Pairs well with scheduled runs (e.g. 60 for hourly cron). |
| `customFilters` | array | — | Array of rules applied to any output field. Each rule: {"field":"<name>","op":"includes\|notIncludes\|equals\|notEquals\|gt\|gte\|lt\|lte","value":...}. |
| `includeDetails` | boolean | `true` | Fetch each job's detail page for full description, salary range, employment type, industry, English level, and category. |
| `descriptionFormat` | enum | `"all"` | Pick a single description representation. `all` keeps every variant; `text` / `html` / `markdown` drop the others. |
| `descriptionMaxLength` | integer | `0` | Truncate description to this many characters. 0 = no truncation. |
| `compact` | boolean | `false` | Output only core fields (for AI-agent / MCP workflows). |
| `excludeEmptyFields` | boolean | `false` | Drop null, empty-string, and empty-array fields from each record before push. Smaller payloads for AI agents and dashboards. |
| `outputFields` | array | — | Project the output to a specific list of fields. Empty = include all fields. Example: ["title","company","salaryMin","salaryMax","canonicalUrl"]. |
| `incrementalMode` | boolean | `false` | Compare against previous run state. stateKey is optional — when omitted, it's auto-derived from your search inputs so different filter sets never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked search universe (e.g. "djinni-python-remote"). Leave empty to auto-generate. |
| `emitUnchanged` | boolean | `false` | When incremental, also emit records that haven't changed. |
| `emitExpired` | boolean | `false` | When incremental, also emit records no longer found. |
| `skipReposts` | boolean | `false` | When incremental, skip jobs whose content matches an expired job from a prior run (cross-run repost detection). |
| `dedupStoreName` | string | — | Optional. Reuse a named key-value store across runs to dedup by jobId (or another field). |
| `dedupKey` | string | `"jobId"` | Which output field to use as the dedup key. Default: jobId. |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h. |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID. Required when whatsappAccessToken is set. |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "380441234567"). |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `notificationLimit` | integer | `5` | Maximum number of jobs included in each notification message (1–20). |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED jobs. |
| `includeRunMetadata` | boolean | `true` | Prepend a one-line summary (query + total count) to each notification batch. |

---

## Output fields

Every listing returns the same 55-field schema. Missing values are `null` — never omitted.

- `jobId`
- `jobKey`
- `title`
- `company`
- `companyLogo`
- `companyUrl`
- `location`
- `description`
- `descriptionText`
- `descriptionHtml`
- `descriptionMarkdown`
- `descriptionLength`
- `salaryText`
- `salaryMin`
- `salaryMax`
- `salaryCurrency`
- `salaryPeriod`
- `employmentType`
- `industry`
- `category`
- `experienceMonths`
- `experienceYears`
- `englishLevel`
- `isRemote`
- `remoteText`
- `jobLocationType`
- `directApply`
- `postedAt`
- `postedAtRaw`
- `validThrough`
- `canonicalUrl`
- `sourceUrl`
- `sourceDomain`
- `sourceCountry`
- `searchQuery`
- `searchUrl`
- `isSponsored`
- `fetchedAt`
- `detailFetched`
- `contentQuality`
- `contentHash`
- `extractedEmails`
- `extractedPhones`
- `extractedUrls`
- `socialProfiles`
- `isRepost`
- `repostOfId`
- `repostDetectedAt`
- `changeType`
- `trackedHash`
- `firstSeenAt`
- `lastSeenAt`
- `previousSeenAt`
- `expiredAt`
- `stateKey`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "jobId": "bf8f24800b9c4380ac6f40cf36993ebf0af480112af432ea703bf21fe9bdb827",
  "jobKey": "825548",
  "title": "AI Engineer — Agentic Systems, RAG (LangGraph / Vertex AI)",
  "company": "DataFlux Software",
  "companyLogo": "https://p.djinni.co/f0/3d2fbd9eb7696b18017842d5a5d019/dataflux_software_logo_400.jpeg",
  "companyUrl": "https://datafluxsoft.com",
  "location": "Europe",
  "description": "As an AI Engineer, you will be at the forefront of our innovation engine, architecting the next generation of intelligent agentic systems. This isn't just about prompt engineering;…",
  "descriptionText": "As an AI Engineer, you will be at the forefront of our innovation engine, architecting the next generation of intelligent agentic systems. This isn't just about prompt engineering;…",
  "descriptionHtml": "\n            <p>As an AI Engineer, you will be at the forefront of our innovation engine, architecting the next generation of intelligent agentic systems. This isn't just about pro…",
  "descriptionMarkdown": "As an AI Engineer, you will be at the forefront of our innovation engine, architecting the next generation of intelligent agentic systems. This isn't just about prompt engineering;…",
  "descriptionLength": 1493
}
```

*Truncated — full records contain 55 fields. See Output fields for the complete schema.*

**[Try Djinni.co Tech Jobs Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/djinni-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.003 |
| Result | $0.0015 |

See the [actor on Apify](https://apify.com/blackfalcondata/djinni-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape djinni.co?**
Use this actor on Apify to extract structured data from djinni.co. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get djinni.co data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape djinni.co?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check djinni.co's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [StepStone Scraper](https://apify.com/blackfalcondata/stepstone-scraper?fpr=1h3gvi) — Job listings from 18 European portals
- [Indeed Job Scraper](https://apify.com/blackfalcondata/indeed-job-scraper?fpr=1h3gvi) — Indeed job listings with salary data
- [Glassdoor Job Scraper](https://apify.com/blackfalcondata/glassdoor-job-scraper?fpr=1h3gvi) — Glassdoor listings with company ratings
- [Arbeitsagentur Scraper](https://apify.com/blackfalcondata/arbeitsagentur-scraper?fpr=1h3gvi) — Germany's official job portal (1M+ listings)
- [SEEK Scraper](https://apify.com/blackfalcondata/seek-scraper?fpr=1h3gvi) — Australia & NZ's largest job board
- [Naukri Scraper](https://apify.com/blackfalcondata/naukri-scraper?fpr=1h3gvi) — India's largest job portal

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Djinni.co Tech Jobs Scraper](https://apify.com/blackfalcondata/djinni-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 05*
