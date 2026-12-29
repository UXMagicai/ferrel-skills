# SEOsorted Skills

**SEO and AI-search visibility for your AI agent.** 36 agent skills plus the hosted [SEOsorted](https://seosorted.ai) MCP server: audit a site or any page, research keywords by volume and difficulty, read live Google results, check any domain's DR and backlinks, check cannibalization against Google's live results, generate and publish articles in your brand's voice, read Search Console, and track how often ChatGPT, Claude, Perplexity, Gemini and Google AI Overviews cite you.

Works with Claude Code, Claude Desktop and any agent that supports Agent Skills and remote MCP servers.

## Install

**Claude Code (plugin, recommended)**

```
/plugin marketplace add UXMagicai/seosorted-skills
/plugin install seosorted@seosorted
```

Then run `/mcp`, choose **seosorted**, and sign in. A browser opens on seosorted.ai; pick the workspace (website) the agent should work on. No API key to paste.

**Skills only (any agent)**

```
npx skills add UXMagicai/seosorted-skills
```

and add the MCP server yourself: `https://seosorted.ai/api/mcp` (streamable HTTP, OAuth 2.1). For headless use, send a workspace API key from Settings → API keys as `Authorization: Bearer sk_ss_live_…`.

**No account?** The three free checks below work without one (and do more with one). Everything else needs a [SEOsorted](https://seosorted.ai) workspace.

## Skills

### Core SEO loop
| Skill | What it does |
|---|---|
| `seosorted` | Start here. Connects, reads the workspace, routes to the right skill in the right order |
| `seo-audit` | Technical and on-page audit with a prioritized fix list and fix tracking |
| `keyword-research` | Ideas with volume, difficulty, CPC and intent, ranked quick win → long term |
| `topic-clusters` | Pillar pages and supporting articles for topical authority |
| `cannibalization-check` | Compares Google's live top 10 so you never write two pages for one query |
| `write-article` | One article: research, citations, internal links, images, meta |
| `bulk-content-run` | 10–100+ articles, prioritized, deduplicated, overlap-checked, paced |
| `content-calendar` | Calendar, destinations, failed deliveries, content ideas and scheduling |
| `publish-to-cms` | Publish or republish to WordPress, Webflow, Shopify, Strapi, Ghost, HubSpot, Notion or a webhook |
| `content-refresh` | Lift page-2 and decaying pages using Search Console and GA4 |
| `update-and-republish` | Edit an article's text, meta, links and images, then republish |

### AI search (GEO / AEO)
| Skill | What it does |
|---|---|
| `ai-visibility-tracker` | Share of voice in ChatGPT, Claude, Perplexity, Gemini and AI Overviews, plus AI readiness |
| `ai-citation-outreach` | The sites AI engines cite for your buyer questions, and whether each can be contacted |
| `ai-crawler-analytics` | Which AI bots crawl you, what they read, which missing pages they request |
| `youtube-citation-strategy` | Videos AI engines cite for your topics, a plan to beat them, and scripts |
| `youtube-creator-outreach` | Creators worth partnering with, chosen by AI citations and vetted with live stats |

### Competitors, links and authority
| Skill | What it does |
|---|---|
| `competitor-analysis` | Side-by-side DR, traffic and keywords, keyword gap, live rankings, AI share of voice |
| `domain-authority-check` | DR and referring domains for up to 50 domains at once, or a full domain overview |
| `serp-analysis` | Live Google top 10, SERP features and AI Overview sources; rank checks for any domain |
| `comparison-pages` | Honest "you vs competitor" pages that convert |
| `backlinks` | Backlink profile, anchors, new and lost links, gap vs competitors |
| `link-reclamation` | Dead pages that still have backlinks, with a 301 redirect map |
| `backlink-outreach` | Link-intersect and AI-cited prospects, vetted by DR, with drafted pitches |
| `link-building-playbooks` | Broken links, unlinked mentions, outdated stats, resource pages, AI listicles |
| `statistics-page` | A sourced statistics page that earns links and AI citations |

### YouTube
| Skill | What it does |
|---|---|
| `youtube-keyword-research` | Video keywords with volume and a YouTube competition reading, plus title ideas |
| `youtube-outliers` | Videos far above their channel's median views, trending charts, and why they worked |
| `youtube-channel-audit` | Metadata audit and stats for any public channel or video |

### Reporting, planning and setup
| Skill | What it does |
|---|---|
| `seo-report` | Search Console and GA4 report: what moved, why, what next |
| `seo-master-plan` | A 90-day plan from live data, or the $49 done-for-you SEO Master Plan |
| `brand-voice-setup` | Voice, audience and rules so every article sounds like you |
| `site-settings` | Article defaults, image styles, brand color, auto-publish and destinations |
| `page-seo-audit` | On-page SEO, schema, broken links and Core Web Vitals for any URL (no credits) |

### Free checks (no account needed)
| Skill | What it does |
|---|---|
| `technical-seo-check` | robots.txt (incl. AI crawlers), sitemap, canonicals, titles, broken links |
| `technical-audit-report` | Full-site technical audit + Lighthouse for every page, delivered as a client-ready Excel workbook (runs locally, no API keys) |
| `find-questions` | Real questions people ask, grouped into FAQs and article ideas |
| `llms-txt-generator` | A ready-to-upload `llms.txt` for your site |

## Try it

- "Audit my site and tell me what to fix first."
- "Find 50 low-difficulty keywords we don't cover yet and check them for cannibalization."
- "Write and schedule 20 articles for next month, two a day."
- "Are we showing up in ChatGPT for 'best CRM for small business'? Who should we pitch?"
- "Which AI crawlers visited us this month and what 404s are they hitting?"
- "Which sites link to two of our competitors but not to us? Draft a pitch for the top ten."
- "Find outlier videos in our niche and turn the best three into scripts."

## How it works

The skills hold the playbooks; the [SEOsorted MCP server](https://seosorted.ai/api/mcp) does the work against your workspace. Writing uses SEOsorted's own pipeline — your brand voice, image style presets, research with citations and internal links — so your agent spends its effort on choosing the right targets and checking the results.

The server has 100 tools, and each one does one job. In Claude there are 97: the three that make images with AI are not offered, and articles started from Claude are written without AI images.

| Job | MCP tools |
|---|---|
| Workspaces and settings | `list_workspaces`, `get_site_overview`, `check_job_status`, `get_site_settings`, `update_site_settings`, `set_auto_publishing`, `analyze_brand`, `refresh_business_profile` |
| Articles | `list_articles`, `get_article`, `create_article_draft`, `write_articles`, `cancel_article_writing`, `update_article`, `review_article`, `suggest_article_changes`, `rewrite_article`, `save_author_answers`, `suggest_titles`, `delete_article` |
| Images | `list_article_images`, `set_stock_featured_image`, `generate_featured_image`, `generate_article_image`, `list_image_presets`, `create_image_preset`, `update_image_preset`, `delete_image_preset`, `preview_image_preset` |
| Planning and publishing | `list_content_ideas`, `generate_content_ideas`, `write_content_brief`, `get_publishing_calendar`, `schedule_article`, `unschedule_article`, `publish_article`, `update_live_article` |
| Custom pages | `get_custom_page_plan`, `scan_site_for_pages`, `set_page_structure`, `add_custom_pages`, `remove_custom_pages`, `build_custom_pages` |
| Keywords, competitors and Google results | `find_keyword_ideas`, `get_keyword_metrics`, `check_keyword_overlap`, `list_saved_keywords`, `save_keywords`, `update_saved_keyword`, `delete_saved_keywords`, `list_competitors`, `add_competitor`, `update_competitor`, `remove_competitor`, `analyze_domain`, `compare_domains`, `get_google_results`, `check_google_rankings` |
| Audits and traffic | `start_site_audit`, `get_site_audit`, `update_audit_issue`, `audit_page`, `get_search_traffic`, `get_website_traffic`, `get_performance_summary` |
| Backlinks | `get_backlinks`, `find_broken_backlinks`, `find_backlink_gaps`, `find_backlink_prospects`, `draft_outreach_email` |
| AI search | `get_ai_visibility`, `add_tracked_prompts`, `remove_tracked_prompt`, `update_ai_scan_settings`, `start_ai_scan`, `get_ai_readiness`, `get_ai_citations`, `refresh_ai_checks`, `get_ai_bot_traffic` |
| YouTube | `get_video_plan`, `generate_video_topics`, `add_video_topic`, `update_video_topic`, `delete_video_topics`, `set_inspiration_channels`, `list_video_scripts`, `get_video_script`, `write_video_script`, `update_video_script`, `revise_video_script`, `duplicate_video_script`, `delete_video_script`, `get_my_channel`, `run_channel_analysis`, `update_channel_video`, `research_youtube_keywords`, `search_youtube`, `get_youtube_video`, `audit_youtube_channel`, `find_youtube_videos_cited_by_ai` |

Options and costs for each: [tools.md](skills/seosorted/references/tools.md).

Credits follow your SEOsorted plan; tools report what is left before you spend it. Anything that publishes, deletes or changes something outside SEOsorted asks for confirmation first; outreach is drafted, never sent.

## Contributing

Each skill is `skills/<name>/SKILL.md` (kept under ~5k tokens) with optional `references/`. Run `node scripts/validate.mjs` before opening a PR.

## License

MIT — see [LICENSE](LICENSE).

## ChatGPT plugin package

`chatgpt/` holds the manifest (`plugin.json`), the MCP sign-in config (`mcp.json`) and the icons for the ChatGPT plugin directory. Build the upload ZIP with:

```bash
node scripts/build-chatgpt.mjs   # → dist/seosorted-chatgpt.zip
```

Upload it at https://platform.openai.com/plugins. Bump `version` in `chatgpt/plugin.json` for every new upload.
