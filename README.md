# Google News Scraper & API: articles, sources and dates

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-0b57d0)](https://apify.com/automationnation/google-news-scraper)

Google News Scraper is an Apify Actor that returns Google News results for any topic, company or keyword: headline, source, publish date, snippet and the article URL, with time filters (past hour to past year), sort by date and any country and language, up to 300 articles per search, at $1 per 1,000 articles.

**Price:** $1 per 1,000 articles ($0.80 on Gold and above) · **Run it:** [https://apify.com/automationnation/google-news-scraper](https://apify.com/automationnation/google-news-scraper) · **Guide:** [https://retracn.github.io/automationnation-actors/google-news-scraper/](https://retracn.github.io/automationnation-actors/google-news-scraper/)

## Quick facts

- One row per article: headline, snippet, source, publish time (ISO) and the publisher's article URL.
- Time filters: past hour, day, week, month or year; sort by relevance or date.
- Any country and language, up to 300 articles per search.
- Monitoring: with Only new results on, a scheduled run returns only articles earlier runs didn't (a Google Alerts feed you can use in code). Guide: https://retracn.github.io/automationnation-actors/guides/google-alerts-api/
- Price: $1 per 1,000 articles; the free $5 monthly credit covers 5,000 articles.

## Example input

```json
{
  "queries": [
    "apple earnings"
  ],
  "time": "week",
  "maxResultsPerQuery": 30
}
```

## Run it from code

**REST API**

```bash
curl -X POST "https://api.apify.com/v2/acts/automationnation~google-news-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"queries": ["apple earnings"], "time": "week", "maxResultsPerQuery": 30}'
```

**Python** — see [`examples/python_example.py`](examples/python_example.py)

```python
# pip install apify-client
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("automationnation/google-news-scraper").call(run_input={
  "queries": [
    "apple earnings"
  ],
  "time": "week",
  "maxResultsPerQuery": 30
})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item.get("title"), item.get("source"), item.get("publishedAt"), item.get("url"))
```

**JavaScript** — see [`examples/node_example.mjs`](examples/node_example.mjs)

```js
// npm install apify-client
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
const run = await client.actor('automationnation/google-news-scraper').call({
  "queries": [
    "apple earnings"
  ],
  "time": "week",
  "maxResultsPerQuery": 30
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) console.log(item.title, item.source, item.publishedAt, item.url);
```

## Use it with AI agents (MCP)

Hosted MCP server URL (Claude, ChatGPT, Cursor and other clients with remote MCP support):

```
https://mcp.apify.com?tools=automationnation/google-news-scraper
```

Local config for Claude Desktop / Cursor — [`mcp/claude_desktop_config.json`](mcp/claude_desktop_config.json):

```json
{
  "mcpServers": {
    "google-news-scraper": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--tools",
        "automationnation/google-news-scraper"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

## FAQ

**Is there an official Google News API?**
No. Google retired the Google News API years ago. Google News Scraper on Apify returns Google News results as data through Apify's API, clients and MCP.

**Do I get the full article text?**
You get the headline, snippet, source, date and URL; pass the URLs to a content crawler for full text.

**Is there a Google Alerts API?**
No. Google Alerts arrive by email or RSS only. Schedule this Actor with Only new results on to get each new article about your query as JSON, Slack, Sheets or a webhook.

## More from AutomationNation

- [AI Visibility Tracker](https://apify.com/automationnation/ai-visibility-tracker) — $0.05 per answer checked ($0.04 on Gold) + $0.50 per optional report · [GitHub examples](https://github.com/retracn/ai-visibility-tracker)
- [Google Jobs Scraper](https://apify.com/automationnation/google-jobs-scraper) — $3.50 per 1,000 jobs from 21 Dec 2026 ($2 until then; $2.75 on Gold and above) + $0.03 per search · [GitHub examples](https://github.com/retracn/google-jobs-scraper)
- [YouTube Transcript Scraper](https://apify.com/automationnation/youtube-transcript-scraper) — $1 per 1,000 transcripts ($0.70 on Gold and above) · [GitHub examples](https://github.com/retracn/youtube-transcript-api)
- [Google Shopping Scraper](https://apify.com/automationnation/google-shopping-scraper) — $1 per 1,000 products ($0.80 on Gold and above) · [GitHub examples](https://github.com/retracn/google-shopping-scraper)
- [Google Flights Scraper](https://apify.com/automationnation/google-flights-scraper) — $0.50 per 1,000 flights ($0.35 on Gold and above) · [GitHub examples](https://github.com/retracn/google-flights-scraper)
- [Google Hotels Scraper](https://apify.com/automationnation/google-hotels-scraper) — $1 per 1,000 hotels ($0.80 on Gold and above) · [GitHub examples](https://github.com/retracn/google-hotels-scraper)
- [Google Ads Transparency Scraper](https://apify.com/automationnation/google-ads-transparency-scraper) — $1 per 1,000 ads ($0.80 on Gold and above) · [GitHub examples](https://github.com/retracn/google-ads-transparency-scraper)
- [Google Images Scraper](https://apify.com/automationnation/google-images-scraper) — $0.25 per 1,000 images ($0.20 on Gold and above) · [GitHub examples](https://github.com/retracn/google-images-scraper)
- [Google Custom Search API Alternative](https://apify.com/automationnation/google-custom-search-api) — $5 per 1,000 searches of up to 10 results ($4 on Gold and above) · [GitHub examples](https://github.com/retracn/google-custom-search-api-alternative)
- [Google Videos Scraper](https://apify.com/automationnation/google-videos-scraper) — $1 per 1,000 videos ($0.80 on Gold and above) · [GitHub examples](https://github.com/retracn/google-videos-scraper)
- [Google Trends Scraper](https://apify.com/automationnation/google-trends-scraper) — $1 per 1,000 keyword reports ($0.27–$0.90 on paid plans) · $0.50 per 1,000 trending searches · [GitHub examples](https://github.com/retracn/google-trends-scraper)
- [App Store Reviews Scraper](https://apify.com/automationnation/app-store-reviews-scraper) — $0.08 per 1,000 reviews ($0.05–$0.07 on paid plans) · [GitHub examples](https://github.com/retracn/app-store-reviews-scraper)
- [Google Play Reviews Scraper](https://apify.com/automationnation/google-play-reviews-scraper) — $0.08 per 1,000 reviews ($0.05–$0.07 on paid plans) · [GitHub examples](https://github.com/retracn/google-play-reviews-scraper)
- [AEO & GEO Tracker — Google AI Overview Citation Checker](https://apify.com/automationnation/aeo-auditor) — $0.04 per keyword ($0.036 on Silver, $0.032 on Gold), no run fee · [GitHub examples](https://github.com/retracn/google-ai-overview-tracker)
- [Google Maps Leads Scraper](https://apify.com/automationnation/google-maps-leads) — $0.015 per lead ($0.012 on Gold); $0.05 per business found with the no-website or unclaimed filters · [GitHub examples](https://github.com/retracn/google-maps-leads-scraper)
- [Google Maps Leads Scraper UK](https://apify.com/automationnation/uk-business-leads) — $0.025 per lead ($0.02 on Gold) · [GitHub examples](https://github.com/retracn/uk-business-leads-google-maps)
- [UK Companies House Leads — Filing Signals & AI Outreach](https://apify.com/automationnation/companies-house-leads) — $0.005 per lead
- [Company Email Finder: Website Emails & UK Directors](https://apify.com/automationnation/contact-waterfall-enrichment) — $0.015 per company
- [Firecrawl-Compatible API](https://apify.com/automationnation/firecrawl-compatible-api) — $1 per 1,000 pages, $5 per 1,000 searches, $2 per 1,000 maps ($0.80 per 1,000 pages on Gold and above) · [GitHub examples](https://github.com/retracn/firecrawl-v1-api-alternative)
- [Career Site Jobs API](https://apify.com/automationnation/career-site-jobs-api) — $2 per 1,000 jobs ($1.50 on Gold and above) · [GitHub examples](https://github.com/retracn/greenhouse-lever-ashby-jobs-api)
- [YouTube Search & Channel Scraper](https://apify.com/automationnation/youtube-search-scraper) — $1 per 1,000 results + $1.50 per 1,000 full video details ($0.80 / $1.20 on Gold and above) · [GitHub examples](https://github.com/retracn/youtube-search-api-no-quota)
- [Keyword Suggestions Scraper](https://apify.com/automationnation/keyword-suggestions-scraper) — $0.50 per 1,000 keywords ($0.40 on Gold and above) · [GitHub examples](https://github.com/retracn/keyword-suggestions-api)
- [PDF & Word to Markdown](https://apify.com/automationnation/document-to-markdown) — $2 per 1,000 documents ($1.50 on Gold and above) · [GitHub examples](https://github.com/retracn/pdf-to-markdown-api)
- [Website Screenshot API](https://apify.com/automationnation/website-screenshot-api) — $1.50 per 1,000 screenshots ($1.20 on Gold and above) · [GitHub examples](https://github.com/retracn/website-screenshot-api)
- [YouTube Comments Scraper](https://apify.com/automationnation/youtube-comments-scraper) — $0.50 per 1,000 comments ($0.40 on Gold and above)
- [Website Technology Lookup](https://apify.com/automationnation/website-tech-detector) — $2 per 1,000 websites ($1.50 on Gold and above)
- [All Actors and guides](https://retracn.github.io/automationnation-actors/) · [AI visibility trackers compared](https://retracn.github.io/automationnation-actors/compare/ai-visibility-trackers/) · [Google Jobs scrapers compared](https://retracn.github.io/automationnation-actors/compare/google-jobs-scrapers/) · [Google Trends scrapers compared](https://retracn.github.io/automationnation-actors/compare/google-trends-scrapers/) · [App Store review scrapers compared](https://retracn.github.io/automationnation-actors/compare/app-store-review-scrapers/) · [Google Play review scrapers compared](https://retracn.github.io/automationnation-actors/compare/google-play-review-scrapers/) · [YouTube transcript scrapers compared](https://retracn.github.io/automationnation-actors/compare/youtube-transcript-scrapers/) · [Google Flights scrapers compared](https://retracn.github.io/automationnation-actors/compare/google-flights-scrapers/) · [Google Hotels scrapers compared](https://retracn.github.io/automationnation-actors/compare/google-hotels-scrapers/) · [Google Ads Transparency scrapers compared](https://retracn.github.io/automationnation-actors/compare/google-ads-transparency-scrapers/) · [Google Shopping scrapers compared](https://retracn.github.io/automationnation-actors/compare/google-shopping-scrapers/) · [Google News scrapers compared](https://retracn.github.io/automationnation-actors/compare/google-news-scrapers/) · [Google Search APIs compared](https://retracn.github.io/automationnation-actors/compare/google-search-apis/) · [Website to markdown crawlers compared](https://retracn.github.io/automationnation-actors/compare/website-to-markdown-scrapers/) · [AI Overview trackers compared](https://retracn.github.io/automationnation-actors/compare/ai-overview-trackers/) · [Keyword suggestion scrapers compared](https://retracn.github.io/automationnation-actors/compare/keyword-suggestion-scrapers/) · [Career site job scrapers compared](https://retracn.github.io/automationnation-actors/compare/career-site-job-scrapers/) · [YouTube search scrapers compared](https://retracn.github.io/automationnation-actors/compare/youtube-search-scrapers/) · [PDF to Markdown converters compared](https://retracn.github.io/automationnation-actors/compare/pdf-to-markdown-converters/) · [Website screenshot APIs compared](https://retracn.github.io/automationnation-actors/compare/website-screenshot-apis/)

---

This repository holds usage examples. The scraper itself runs on the [Apify platform](https://apify.com/automationnation/google-news-scraper); you need a free Apify account and API token. Examples are MIT licensed.
