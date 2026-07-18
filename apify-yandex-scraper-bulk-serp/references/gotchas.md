# Gotchas: Yandex scraper, bulk SERP (johnvc/yandex-scrape-yandex-search-results-at-scale---per-result)

Cost guardrails, error recovery, and input quirks for bulk collection. The agent reads this on demand when sizing a batch, building inputs, or when a run fails.

## Cost guardrails

Pricing model: pay per result, where one result means one dataset item. At the time of writing, about $0.015 per dataset item plus a start fee of about $0.00001 per run. Volume tiers on the Store card lower the per-item price. Confirm the live price with `apify actors info "johnvc/yandex-scrape-yandex-search-results-at-scale---per-result" --json --user-agent apify-awesome-skills/apify-yandex-scraper-bulk-serp 2>/dev/null` (look at `pricingInfo`), or on the Store card.

The estimate for a batch is items equals keywords times pages times result types enabled.

- 30 keywords, 1 page, organic only: 30 items, about $0.45.
- 30 keywords, 2 pages, organic only: 60 items, about $0.90.
- 30 keywords, 1 page, organic plus ads plus knowledge graph: up to 90 items, about $1.35, and fewer when a query does not trigger ads or an entity card.
- 500 keywords, 2 pages, organic only: 1,000 items, about $15. Confirm before running.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

Cheap habits that matter here:

- Start with organic only and one page, sample five keywords, then scale once the output looks right. A five-keyword pilot costs about $0.08.
- Turn on extra result types only for the subset of keywords that need them, not for the whole list.
- Reading a dataset is free. Export as often as you want with `apify datasets get-items` instead of re-running.
- `max_pages` 0 removes the cap entirely. Do not use it on a batch.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| Bill larger than the estimate | Extra result types counted as extra items per page | Recount as keywords times pages times enabled types, then disable the types you do not need. |
| Empty dataset for a keyword | No results on that domain and region | Broaden the query and verify it manually on the chosen `yandex_domain`. |
| Requested type produced no items | Yandex did not show that block for the query | Expected. Ads and knowledge graph are query-dependent. |
| Results in the wrong language | `lr` set without matching `lang` and domain | Set `yandex_domain`, `lang`, and `lr` together. |
| Fewer pages than `max_pages` | Yandex ran out of results | Expected. Check `pagination_limit_reached` and `pages_processed`. |
| Item with an `error` flag and empty arrays | Run started with no paid dataset items available | Add funds or raise the run budget, then retry. |
| CSV export looks like one row per page | Rows are nested, not flat | Flatten `organic_results` client-side, copying `text`, `search_timestamp`, and `page_number` down to each row. |

## Actor-specific notes

- `text` is the only required input, and it takes one query per run. Bulk work means orchestrating runs.
- Output shape confirmed on a live run: one dataset item per page per result type, tagged with `item_type`, with the actual rows nested in `organic_results`, `ads_results`, `knowledge_graph`, `inline_images`, `inline_videos`, `image_results`, or `video_results`. This edition is not flat despite the per-result billing name.
- Organic rows seen live carry `position`, `title`, `link`, `displayed_link`, and `snippet`.
- Arrays for types you did not enable are present but empty. Do not count them as results.
- `lr` is a string in the input schema, so pass `"213"` rather than `213`.
- Useful `lr` values: `213` Moscow, `2` Saint Petersburg, `65` Novosibirsk, `225` Russia, `84` USA. Any of the 123,000 plus Yandex location IDs work.
- Search operators that yandex.com supports work in `text`, including `site:` and quoted phrases, which is the cheapest way to narrow a bulk sweep.
- `sort_mode` set to `date` plus a `period` gives a recency slice, useful when the dataset is meant to be current rather than canonical.
- The dedicated Images and Videos verticals (`include_image_search`, `include_video_search`) return up to 30 rows per item and are billed the same per item, which makes them the best value per row when images or videos are the goal.
- Rank tracking of a single keyword over time belongs to the companion Yandex rank tracker skill. Pay-per-event billing on the same data lives on `johnvc/Scrape-Yandex`.
