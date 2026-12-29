---
name: backlinks
description: Analyse a site's backlink profile and find link opportunities with SEOsorted — live backlinks, anchor-text distribution, links gained and lost, Domain Rating, the backlink gap versus competitors and managed backlink package progress. Use when the user asks about backlinks, link building targets, domain authority, who links to competitors, lost links, anchor text, or their backlink package progress.
---

# Backlinks

Link data comes from a live backlink index. `get_backlinks` defaults to the workspace's own site; pass `domain` for any other.

## 1. Where the site stands

1. `get_backlinks` `view: "my_profile"` — stored profile: backlinks, referring domains, spam score, domain rank with 30-day change, and the directory-package progress (live, in review, to do) if the workspace has one. Free.
2. `compare_domains` `view: "authority"` with `domains: [the site, its competitors]` — Domain Rating, Domain Rank and referring domains side by side (1 keyword lookup credit per 10 domains).
3. `get_backlinks` `view: "links"` with `dofollow_only: true`, `one_per_domain: true` — the strongest live links (1 keyword lookup credit).
4. `get_backlinks` `view: "anchors"`, with `keyword` set to the money keyword — anchor distribution; exact match above 10% is flagged as over-optimised (1 credit).
5. `get_backlinks` `view: "new_and_lost"` with `days: 30` (or 7 / 90) — links gained and lost with dates (1 credit). Lost links from strong domains are worth a polite follow-up.

## 2. Where the gaps are

1. `list_competitors`; pick the competitor ranking for the user's most valuable keywords.
2. `find_backlink_gaps` with that one domain in `competitors` — domains linking to them but not to the user. Paid plans only; if it is not included, say so and move on.
3. For several competitors at once, `find_backlink_gaps` with `competitors` (2–5 domains) and `min_competitors: 2` — domains linking to at least two of them but not to the user (1 credit per competitor domain). These are the warmest prospects.
4. Group the gap by type: industry publications, directories and listings, resource pages, blogs and podcasts, partners and integrations. Drop high spam scores.

## 3. Turn it into work

- Dead pages on the site that still have links → `link-reclamation`.
- Gap domains → `backlink-outreach` (drafts a pitch per prospect).
- Editorial links need a linkable asset → `statistics-page`; other tactics → `link-building-playbooks`.

Quote credits before running several of these: the user's keyword lookup allowance is shared with keyword research.

## Guardrails

No paid links, link farms or PBNs — they put the site at risk. Recommend links a real editor would give. Numbers come from the tools; never estimate DR or link counts.
