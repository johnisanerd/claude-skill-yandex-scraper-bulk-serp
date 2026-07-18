# Actor index: Yandex scraper, bulk SERP

The primary Actor for this skill, plus the Actors worth chaining for adjacent SERP intents. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| Yandex | Bulk SERP collection across a keyword list, billed per item | `johnvc/yandex-scrape-yandex-search-results-at-scale---per-result` | community | Pay per dataset item. Inputs: `text` (required, one query per run), `yandex_domain`, `lang`, `lr` region string, include flags per result type, `max_pages`. Items tagged `item_type`, rows nested per type. |

## Chain with adjacent Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| Track one keyword's position over time | `johnvc/yandex-scrape-yandex-search-results-at-scale---per-result` | Same Actor, different workflow. See the companion Yandex rank tracker skill. |
| A single deep SERP read billed per run and page | `johnvc/Scrape-Yandex` | Pay-per-event edition of the same data. |
| Find where an image appears on the Russian web | `johnvc/yandex-reverse-image-search` | Reverse image lookups. |
| Bulk Chinese SERP data | `johnvc/Baidu-Search-Scraper` | Baidu equivalent of this skill. |
| Bulk Korean SERP data | `johnvc/naver-search-api` | Web, news, image, video, shopping verticals. |

## How to extend

1. Search candidates: `apify actors search "yandex scraper" --json --limit 20 --user-agent apify-awesome-skills/apify-yandex-scraper-bulk-serp 2>/dev/null`
2. Fetch the input schema: `apify actors info "johnvc/yandex-scrape-yandex-search-results-at-scale---per-result" --input --json --user-agent apify-awesome-skills/apify-yandex-scraper-bulk-serp 2>/dev/null`
3. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
