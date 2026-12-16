# claude-skill-yandex-scraper-bulk-serp

A [Claude and agent skill](https://agentskills.io/specification) that collects Yandex search results in volume with a bill you can estimate up front, powered by the [Scrape Yandex](https://apify.com/johnvc/Scrape-Yandex?fpr=9n7kx3&fp_sid=skillrepo) Actor on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Run a keyword list through Yandex across 6 domains, 19 languages, and any lr region. Each run returns structured items with organic rows (position, title, link, displayed link, snippet) plus optional ads, knowledge graph, and inline media. Billing is a setup fee per run plus a fee per page, so a batch estimate is keywords times (setup plus pages times page fee).

## Install

```bash
npx skills add johnisanerd/claude-skill-yandex-scraper-bulk-serp
```

The skill lives in the `apify-yandex-scraper-bulk-serp/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Scrape Yandex](https://apify.com/johnvc/Scrape-Yandex?fpr=9n7kx3&fp_sid=skillrepo) (pay per event: a setup fee per run plus a fee per page, MCP-ready)
- Companion skill: [claude-skill-yandex-rank-tracker](https://github.com/johnisanerd/claude-skill-yandex-rank-tracker)
