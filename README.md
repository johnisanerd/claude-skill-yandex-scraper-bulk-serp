# claude-skill-yandex-scraper-bulk-serp

A [Claude and agent skill](https://agentskills.io/specification) that collects Yandex search results in volume with a predictable per-item bill, powered by the [Yandex Search Scraper, per-result edition](https://apify.com/johnvc/yandex-scrape-yandex-search-results-at-scale---per-result?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Run a keyword list through Yandex across 6 domains, 19 languages, and any lr region. Each run returns structured items with organic rows (position, title, link, displayed link, snippet) plus optional ads, knowledge graph, and inline media. Billing is per dataset item, so a batch estimate is keywords times pages times result types enabled.

## Install

```bash
npx skills add johnisanerd/claude-skill-yandex-scraper-bulk-serp
```

The skill lives in the `apify-yandex-scraper-bulk-serp/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Yandex Search Scraper, per-result edition](https://apify.com/johnvc/yandex-scrape-yandex-search-results-at-scale---per-result?fpr=9n7kx3&fp_sid=skillrepo) (pay per result, MCP-ready)
- Companion skill: [claude-skill-yandex-rank-tracker](https://github.com/johnisanerd/claude-skill-yandex-rank-tracker)
