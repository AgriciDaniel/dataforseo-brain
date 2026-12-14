# Market Research - DataForSEO as a programmatic SEO data provider

Captured 2026-06-26 from a multi-source, fact-checked research pass (see
`.raw/sources/dataforseo-research/_research/competitive-market.md`, 35 cited sources).

## Buyer Hypothesis
SEO engineers, agencies, and AI/GEO builders who need a source-cited operating memory of the
DataForSEO API: endpoints, parameters, request lifecycle, costs, and adapters.

## Demand Questions
- Who pays for this workflow? Teams that build SEO tooling or run SEO at scale and want raw data, not a dashboard.
- What raw materials do they already have? API credentials, target domains/keywords, and an engineering stack.
- What output saves time or reduces risk? A reliable endpoint+cost map so they avoid the Live-queue cost footgun and pick the cheapest data tier.
- What would they screenshot in a sales page? The per-1000-SERPs cost table (Standard/Priority/Live) and the which-API router.
- What monthly loop brings them back? Pricing/endpoint drift re-verification and AI-visibility (GEO) tracking.

## Evidence Log
| Evidence | Source | Retrieved | Confidence | Notes |
|---|---|---:|---|---|
| DataForSEO SERP cost ~$0.60/$1.20/$2.00 per 1,000 (Standard/Priority/Live) | https://dataforseo.com/pricing | 2026-06-26 | high | live-confirmed ~$0.0020/query |
| DataForSEO is pay-as-you-go with a $50 minimum deposit | https://dataforseo.com/pricing | 2026-06-26 | high | no seats |
| DataForSEO runs its own SERP scraping and backlink crawler infrastructure | https://docs.dataforseo.com/v3/backlinks/overview/ | 2026-06-26 | high | self-sourced index |
| Keyword volume across all tools derives from Google Ads buckets; tool-to-tool variance 30-200% | https://www.searchenginejournal.com/ | 2026-06-26 | medium | treat as relative |
| DataForSEO has an official 10-module MCP server for agent integration | https://github.com/dataforseo/mcp-server-typescript | 2026-06-26 | high | agent-native |

## DataForSEO strengths and limits
- Strengths: low per-request cost at scale, breadth (12 modules), raw structured data, high request throughput, no seat fees, agent-native MCP, dedicated AI Optimization (GEO) endpoints.
- Limits: no dashboard (raw JSON requires engineering), default keyword volume is Google-Ads-average unless clickstream-refined, the Live-queue cost premium is easy to trigger accidentally. The live backlink index is about 1.96T links; check that depth fits link-led deliverables.
