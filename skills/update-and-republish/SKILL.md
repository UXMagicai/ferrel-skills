---
name: update-and-republish
description: Edit an existing SEOsorted article and push the update live — score it, rewrite passages, humanise, fix the title, meta description and slug, add internal links, regenerate the featured image or add section images, then republish to the CMS with the user's confirmation. Use when the user asks to edit, update, improve, fix or rewrite an article, change its images, or push changes to a published post.
---

# Update and republish

None of these edits use article credits. Every body edit keeps the previous version as a revision.

## 1. Find and score

1. `list_articles` with `search` (title) to get the `article_id`; `get_article` for the body, meta and live URL.
2. `review_article` `view: "score"` — content score with each check, readability, keyword density and, if published, 30-day Search Console clicks and queries. `view: "fixes"` — prioritised fixes.

## 2. Edit

Pick what the user asked for (or what the recommendations call for):
- **Meta:** `suggest_article_changes` `kind: "meta"`; show it, then save the accepted version with `update_article` (`meta_title`, `meta_description`).
- **A passage:** `rewrite_article` `scope: "passage"` with `selection` (quoted exactly from the body) and `instruction` or `preset` (`concise`, `data`, `hook`, `humanise`, `formal`, `casual`). It saves the new passage straight away, with no preview; the previous version is kept.
- **Whole body reads machine-written:** `rewrite_article` `scope: "whole"`. This also saves straight away.
- **Internal links:** `suggest_article_changes` `kind: "links"` returns anchors already in the body with targets; add the ones the user accepts through `update_article`.
- **Missing keywords:** `suggest_article_changes` `kind: "keywords"`.
- **First-hand experience:** `review_article` `view: "questions"` returns author-interview questions; `save_author_answers` with `answers` (each `{question, answer}`) saves the user's replies for the next version.
- **Direct edits:** `update_article` with any of `title`, `meta_title`, `meta_description`, `slug`, `focus_keyword`, `secondary_keywords`, `brief`, or `body`. `body` replaces everything — read with `get_article` first and send the whole edited text. Changing the slug of a live post changes its URL; warn the user and recommend a redirect.

## 3. Images

All take `article_id` and use no article credits. The two AI tools take 10–40 seconds each and are not offered in Claude.
- `list_article_images` — current images and the style in effect.
- `generate_featured_image` — new AI featured image (optional `prompt`, `alt`).
- `set_stock_featured_image` — an Unsplash photo as the featured image (optional `query`, `alt`).
- `generate_article_image` with `heading` (exact H2–H4 text) to illustrate that section, or only `prompt` to get an image URL and markdown without placing it.

## 4. Push live

A published article keeps showing the old text and images until it is republished.

1. Re-run `review_article` `view: "score"` and summarise what changed.
2. `update_live_article` with `article_id` and `dryRun: true`; show what will happen.
3. Only after the user says yes, run it with `confirm: true`. It is refused when nothing changed since the last publish. Failures → `get_publishing_calendar` `view: "deliveries"` with `article_id`.

Deleting an article is a separate, permanent step (`delete_article`, needs `confirm: true`) — only when the user explicitly asks.
