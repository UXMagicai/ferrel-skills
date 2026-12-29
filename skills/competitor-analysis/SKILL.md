---
name: competitor-analysis
description: Analyze SEO competitors with SEOsorted — side-by-side Domain Rating, traffic, ranking keywords and links, keyword gaps, who ranks for the money keywords on Google today, audit benchmarks, backlink gaps and AI share of voice — and turn them into a plan. Use when the user asks who their SEO competitors are, how they compare, why competitors outrank them, competitor traffic or keywords, or a competitive SEO analysis.
---

# Competitor analysis

## Steps

1. **Who.** `list_competitors` for tracked competitors. To find who really competes in search, `get_google_results` with `keyword` for 2–3 money keywords (1 keyword lookup credit each) — the domains in the top 10 are the search competitors, not only business rivals. Add missing ones with `add_competitor` and `url` (EDITOR); measure ones without numbers with `update_competitor` `measure_missing: true`, then poll `check_job_status`.
2. **Side by side.** `compare_domains` `view: "metrics"` with `domains: [the site, up to 4 competitors]` — authority, traffic, keywords and links (1 keyword lookup credit per domain).
3. **Keyword gap.** `compare_domains` `view: "keyword_gap"` with `domains: [the site, the competitor]` in that order and `mode: "missing"` — keywords they rank for and the site does not (1 credit). `mode: "shared"` shows both positions where they compete head-on.
4. **Their best pages.** `analyze_domain` `view: "pages"` with the competitor's `domain` (1 credit) — the topics driving their traffic.
5. **Where each ranks.** `check_google_rankings` with `keywords` (up to 20) and `domain` — run it for the site and the main competitor (1 credit per keyword).
6. **Benchmarks.** `get_site_audit` `view: "report"` for audit scores against competitors, if benchmarked.
7. **Links.** `find_backlink_gaps` with the strongest competitor in `competitors` (paid plans; if it is not included, say so and move on).
8. **AI search.** `get_ai_visibility` `view: "summary"` for share of voice against the same competitors.

Tell the user the credit total before steps 2–5; they share the keyword lookup allowance.

## Output

- Table: competitor, Domain Rating, estimated traffic, ranking keywords, AI share of voice, where they are ahead.
- Top 3 reasons they outrank the user, each backed by a number from the tools.
- Actions: keyword gaps (→ `keyword-research`, save with `save_keywords`), comparison pages (→ `comparison-pages`), link gaps (→ `backlinks`, `backlink-outreach`), technical gaps (→ `seo-audit`).

Traffic and keyword figures are modelled estimates for one Google market; say so.
