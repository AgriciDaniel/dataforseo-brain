---
type: entity
title: "DataForSEO (the vendor)"
domain: dataforseo
subdomain: market
status: stable
created: 2026-06-26
updated: 2026-12-16
tags: [dataforseo, vendor, market, pricing]
related:
  - "[[ent-dataforseo-mcp-server]]"
  - "[[cap-platform-architecture]]"
---

# DataForSEO (the vendor)

> The API-first SEO data provider behind this brain: raw structured SEO data over a v3 REST API, pay-as-you-go, no dashboard. Sits under [[index|DataForSEO Brain]] → [[entities/_index|Entities]].

## Overview
DataForSEO is a programmatic data provider, not a dashboard SaaS. It runs its own SERP scraper infrastructure, its own backlink crawler, and pulls keyword volume from the Google Ads and Bing Ads APIs, augmented with clickstream panels. The product is delivered as structured JSON over a single v3 API surface ([[cap-platform-architecture]]), priced per request or per result with no per-seat subscription. The positioning is explicit: it "scrapes only publicly available information from SERPs" and supplies it in structured form for engineering-led teams and SaaS products that embed SEO data into their own UIs.

## What it covers
- Self-run SERP scraper farm feeding the [[cap-serp-api]] (Google, Bing, Yahoo, Baidu, Naver, YouTube, Seznam).
- Own backlink crawler described as crawling "the web each second nonstop", feeding [[cap-backlinks-api]].
- Keyword volume "collected using Google Ads and Bing Ads services" plus clickstream, feeding [[cap-keywords-data-api]] and [[ent-clickstream-data]].
- Pre-indexed databases and the Labs engine ([[cap-databases]], [[cap-labs-keyword-research]]) layered on top of stored data.
- Newer AI-search surfaces: AI Overview / AI Mode in SERP and the [[cap-ai-optimization-api]].

## Reported scale (live "Our Data" counters, 2026-06-26)
- Google keyword database: ~8.08 billion keywords; Bing: ~4.35 billion keywords.
- Backlinks index: ~1.96 trillion live backlinks across ~197.8 billion live pages and ~681.7 million backlink domains.
- SERP index: ~544 million stored Google SERPs.
- Note a flagged discrepancy: vendor blog/database pages cite ~2.02 trillion live backlinks / 289.5M domains; the live counter is the more current figure.

## Pricing philosophy
- Pure pay-as-you-go: deposit and pay per request/result, no seats. $50 minimum deposit; $1 free credit at signup usable for an unlimited period.
- A million Google Organic top 10 tasks cost $600 Standard Normal or $2,000 Live through 20 December 2026. From 21 December 2026 the defaults are $1,200 or $4,000. See [[cap-serp-api]].
- 10,000 requests/minute rate limit (raised from 2000 on 2026-10-19 per the DataForSEO updates feed) ([[cap-rate-limits-throughput]]).
- See [[cap-queue-priority-cost-model]] for the per-result vs per-request billing model and the `cost` field.

## Trust / adoption
- Positioned as an API-first data layer trusted by 750+ SEO software companies/agencies and, per marketing, 10,000+ companies (agencies, SaaS platforms, AI teams).
- Homepage displays enterprise logos (Samsung, Amazon, Adobe, HubSpot, Oracle), though formal partner vs customer status is not specified. Treat the 750+ vs 10,000+ figures as different marketing snapshots.

## When to use / how it fits
- Default choice for engineering-led teams where data-acquisition cost is a margin line item.
- Feeds every workflow in this brain, from [[play-keyword-research-workflow]] to [[play-cost-optimized-pipeline]].
- Job-to-module routing lives in [[dec-which-api-for-which-job]].

## Gotchas / limits
- No native dashboard: returns raw JSON, requiring engineering or a no-code layer (n8n, Sheets, Looker) to be usable.
- Default plain search volume mirrors Google Keyword Planner averages unless you opt into the clickstream-refined endpoint (`use_clickstream`).
- Cost-control footguns: accidental Live-queue usage costs ~3.3x the Standard batch rate; the learning curve is real ([[dec-cost-control-strategy]]).
- Backlink index is about 1.96T live links; confirm depth fits link-led deliverables.
- Not a fit for tiny volume, non-technical teams, or per-user latency budgets.

## Quick facts
- $50 minimum deposit, $1 free credit at signup, no per-seat fee.
- 10,000 requests/minute; Standard task results retained 30 days, re-collectable at no extra charge.
- 12 API modules under one v3 envelope, from SERP and Keywords Data to Backlinks, OnPage, and AI Optimization.
- Delivered as structured JSON; usable in production via the official Python client, the MCP server, or no-code nodes (n8n/Make/Zapier).

## Related
- [[index]]
- [[entities/_index]]
- [[ent-dataforseo-mcp-server]]
- [[ent-clickstream-data]]
- [[cap-platform-architecture]]
- [[cap-queue-priority-cost-model]]
- [[dec-which-api-for-which-job]]
- [[dec-cost-control-strategy]]

## Sources
- DataForSEO - Transparent Pay-As-You-Go Pricing - https://dataforseo.com/pricing - retrieved 2026-06-26
- DataForSEO - Our Data (live index counters) - https://dataforseo.com/our-data - retrieved 2026-06-26
- DataForSEO - Backlinks API - https://dataforseo.com/apis/backlinks-api - retrieved 2026-06-26
- DataForSEO - SERP API Pricing - https://dataforseo.com/apis/serp-api/pricing - retrieved 2026-06-26
- G2 - DataForSEO Reviews - https://www.g2.com/products/dataforseo/reviews - retrieved 2026-06-26
