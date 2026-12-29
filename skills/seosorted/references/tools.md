# SEOsorted MCP tools

100 tools, each doing one job. All of them act on the workspace chosen at sign-in. If the user connected all their workspaces, every tool except `list_workspaces` also takes an optional `workspace` (id, website domain or name). Long operations return a job id; poll with `check_job_status`. Tools marked "confirm" need `confirm: true`, set only after the user agrees; `schedule_article`, `publish_article`, `update_live_article` and `delete_article` also take `dryRun: true`.

Tools marked "AI image" are not offered in Claude, and articles or custom pages started from Claude are written without AI images.

"Lookup" means 1 keyword lookup credit. "Free" means no monthly credit; some free tools have an hourly cap.

## Workspaces and settings

| Tool | Options | Cost |
|---|---|---|
| `list_workspaces` | — | free |
| `get_site_overview` | — | free |
| `check_job_status` | `job_id` or `run_id`, `wait_seconds` | free |
| `get_site_settings` | — | free |
| `update_site_settings` | `settings` | free |
| `set_auto_publishing` | auto-publish, Autopilot and their limits | free; confirm |
| `analyze_brand` | `kind`: voice, color | free; saves nothing |
| `refresh_business_profile` | — | free |

## Articles

| Tool | Options | Cost |
|---|---|---|
| `list_articles` | `status`, `search` | free |
| `get_article` | `article_id` | free |
| `create_article_draft` | `primary_keyword`, `title`, `content_type`, `brief` | free |
| `write_articles` | `keywords` or `article_ids`, up to 25 | 1 article per finished article |
| `cancel_article_writing` | `run_id` or `article_ids` | free |
| `update_article` | title, body, meta, slug, keywords, category, tags | free |
| `review_article` | `view`: score, fixes, questions | free |
| `suggest_article_changes` | `kind`: meta, links, keywords | free; changes nothing |
| `rewrite_article` | `scope`: passage, whole | free; saves straight away |
| `save_author_answers` | `answers` | free |
| `suggest_titles` | `for`: article, video, video_from_rankings | free; video_from_rankings 1 lookup |
| `delete_article` | `article_id` | free; confirm |

## Images

| Tool | Options | Cost |
|---|---|---|
| `list_article_images` | `article_id` | free |
| `set_stock_featured_image` | `query`, `alt` | free |
| `generate_featured_image` | `prompt`, `alt` | free; AI image |
| `generate_article_image` | `heading` or `prompt` | free; AI image |
| `list_image_presets` | — | free |
| `create_image_preset` | `name`, `prompt`, or `copy_from` | free |
| `update_image_preset` | `preset_id` | free |
| `delete_image_preset` | `preset_id` | free; confirm |
| `preview_image_preset` | `prompt` | free; AI image |

## Planning and publishing

| Tool | Options | Cost |
|---|---|---|
| `list_content_ideas` | `source`: ideas, site_analysis | free |
| `generate_content_ideas` | `kind`: ideas, titles; `count` | free |
| `write_content_brief` | `term` or `keyword_id` | free; saves nothing |
| `get_publishing_calendar` | `view`: calendar, destinations, deliveries | free |
| `schedule_article` | `article_id`, `scheduled_for` | free; confirm |
| `unschedule_article` | `article_id` | free |
| `publish_article` | `article_id`, `integration_id` | free; confirm |
| `update_live_article` | `article_id` | free; confirm |

## Custom pages

| Tool | Options | Cost |
|---|---|---|
| `get_custom_page_plan` | `slot`, `page_type_key` | free |
| `scan_site_for_pages` | — | free |
| `set_page_structure` | `page_type_key`, `blocks` | free |
| `add_custom_pages` | `slot`, `page_type_label`, `pages` | free |
| `remove_custom_pages` | `page_ids` | free; confirm |
| `build_custom_pages` | `page_ids`, up to 10 | 1 article per page |

## Keywords, competitors and Google results

| Tool | Options | Cost |
|---|---|---|
| `find_keyword_ideas` | `seed`, `kind`: related, questions | 1 lookup |
| `get_keyword_metrics` | `terms`, up to 100 | 1 lookup |
| `check_keyword_overlap` | `terms`, `compare_existing` | 1 lookup per results page fetched |
| `list_saved_keywords` | `opportunity`, `without_article`, `sort` | free |
| `save_keywords` | `terms` | 1 lookup |
| `update_saved_keyword` | `keyword_id` | free |
| `delete_saved_keywords` | `keyword_ids` | free; confirm |
| `list_competitors` | — | free |
| `add_competitor` | `url`, `name` | free |
| `update_competitor` | `competitor_id` and `url`, or `measure_missing` | free |
| `remove_competitor` | `competitor_id` | free; confirm |
| `analyze_domain` | `domain`, `view`: overview, keywords, pages | 1 lookup |
| `compare_domains` | `domains`, `view`: metrics, authority, keyword_gap | metrics 1 lookup per site; authority 1 per 10 sites; keyword_gap 1 |
| `get_google_results` | `keyword` | 1 lookup |
| `check_google_rankings` | `domain`, `keywords`, up to 20 | 1 lookup per keyword |

## Audits and traffic

| Tool | Options | Cost |
|---|---|---|
| `start_site_audit` | — | 1 site audit |
| `get_site_audit` | `view`: report, issues, history | free |
| `update_audit_issue` | `issue_id`, `step_id`, `done` | free |
| `audit_page` | `url`, `check`: seo, links, robots, sitemap, speed | free |
| `get_search_traffic` | `view`: overview, opportunities, decaying, top_pages, page | free |
| `get_website_traffic` | `view`: traffic, articles, sources | free |
| `get_performance_summary` | `view`: numbers, changes | free |

## Backlinks

| Tool | Options | Cost |
|---|---|---|
| `get_backlinks` | `view`: my_profile, profile, links, anchors, new_and_lost | my_profile free; others 1 lookup |
| `find_broken_backlinks` | `domain` | 1 lookup |
| `find_backlink_gaps` | `competitors`, 1 to 5 | 1 competitor free; 2 or more 1 lookup each; paid plans |
| `find_backlink_prospects` | `prompts`, `surfaces`, `country` | free from the last AI visibility scan; live checks 1 lookup per question, engine and country |
| `draft_outreach_email` | `prospect`, `pitch_type` | free; drafts only |

## AI search

| Tool | Options | Cost |
|---|---|---|
| `get_ai_visibility` | `view`: summary, insights, questions, settings | free |
| `add_tracked_prompts` | `prompts` | free |
| `remove_tracked_prompt` | `prompt_id` | free; confirm |
| `update_ai_scan_settings` | `regions`, `weekly_scan` | free |
| `start_ai_scan` | — | 1 AI visibility scan |
| `get_ai_readiness` | — | free |
| `get_ai_citations` | `days` | free |
| `refresh_ai_checks` | `check`: readiness, citations, missing_pages | free |
| `get_ai_bot_traffic` | `view`: summary, missing_pages, fixes, company_pages | free |

## YouTube

| Tool | Options | Cost |
|---|---|---|
| `get_video_plan` | `view`: topics, strategy, inspiration | free |
| `generate_video_topics` | `source`: research, website | free |
| `add_video_topic` | `title`, `target_keyword`, `format`, `brief` | free |
| `update_video_topic` | `topic_id` | free |
| `delete_video_topics` | `topic_ids` | free; confirm |
| `set_inspiration_channels` | `channels`, the full new list | free |
| `list_video_scripts` | — | free |
| `get_video_script` | `script_id` or `topic_id`, `format`: full, markdown, spoken_text | free |
| `write_video_script` | `topic_id` | 1 YouTube script |
| `update_video_script` | `script_id`, `body`, SEO fields, `base_version` | free |
| `revise_video_script` | `script_id`, `instruction` | 1 or more AI credits |
| `duplicate_video_script` | `script_id` | free |
| `delete_video_script` | `script_id` | free; confirm |
| `get_my_channel` | `view`: videos, analysis | free |
| `run_channel_analysis` | `force` | free |
| `update_channel_video` | `video_id` | free |
| `research_youtube_keywords` | `query`, `competition_for` | 1 lookup |
| `search_youtube` | `find`: videos, channels, popular, trending | videos and popular by query 1 lookup; the rest free |
| `get_youtube_video` | `video`, `comments`, `transcript` | free |
| `audit_youtube_channel` | `channel` or `videos`, `view`: review, stats | free; `ai_profile: true` 1 lookup |
| `find_youtube_videos_cited_by_ai` | `intents`, `country` | 1 lookup per search and country |
