---
name: comparison-pages
description: Create "Brand vs Competitor" and alternative comparison pages with SEOsorted, built from the workspace's real competitor data, with comparison tables, an honest "where they offer more" section, FAQ and CTA. Use when the user asks for comparison pages, "X vs Y" articles, competitor alternative pages, or bottom-of-funnel content that converts.
---

# Comparison pages

Comparison searches ("brand vs competitor", "competitor alternatives") come from buyers close to deciding. These pages convert well if they are credible, which means stating where the competitor is genuinely better.

## Steps

1. `list_competitors`. If a key competitor is missing, add it: `add_competitor` with its `url` (EDITOR).
2. `get_custom_page_plan` to see which comparison and alternatives pages are already planned, and each page type's key and collection.
3. Prioritise: competitors the user loses deals to, and competitors with the highest search interest. Check volume for "<competitor> alternative" and "<brand> vs <competitor>" with `get_keyword_metrics`.
4. If a page is not in the plan, add it with `add_custom_pages`: `slot` (collection A to F), `page_type_label` (such as "Comparison") and `pages` (each with `name`, `main_query` and a `why`). If the page type has no structure yet, set one with `set_page_structure`; put positioning points and sourced pricing facts in the block instructions.
5. Confirm credits (one article credit each), then `build_custom_pages` with the `page_ids`, up to 10 per call. It returns an article id per page and writes the drafts in the background. Nothing is published unless the workspace has auto-publish on; check with `get_site_settings` first.
6. Check progress and review with `get_article`: every competitor claim must be sourced and current, and the "where they offer more" section must be real.

## Guardrails

Never disparage a competitor or state unverifiable claims about them — they will read the page. Prices must carry a source and date.
