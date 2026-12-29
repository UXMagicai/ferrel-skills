---
name: youtube-creator-outreach
description: Build and manage a list of YouTube creators to partner with or pitch in the user's niche — channels AI engines cite, found and vetted with live channel stats and SEOsorted's saved inspiration channels. Use when the user asks for YouTube influencer outreach, creator partnerships, sponsored video targets, or which YouTubers to work with.
---

# YouTube creator outreach

## Steps

1. **Find creators that matter for AI search:** `find_youtube_videos_cited_by_ai` with the business's key `intents` (1 keyword lookup credit per intent and country). Channels cited across several intents carry the most weight.
2. **Widen the pool:** `search_youtube` `find: "channels"` with `query` (free, 20 per hour) and `find: "videos"` with `query` (1 keyword lookup credit) for channels ranking on YouTube itself.
3. **Vet each candidate:** `audit_youtube_channel` `view: "stats"` with `channel` (URL, @handle or UC… id; free) — subscribers, median views, engagement rate, uploads in the last 30/90 days. For a deeper read, `audit_youtube_channel` with `channel` (metadata audit free; `ai_profile: true` adds content mix and tone for 1 keyword lookup).
4. **Read the existing list:** `get_video_plan` `view: "inspiration"`.
5. **Shortlist up to 10** (the list holds 10): topical fit, cited for buyer intents (not just entertainment), active recently, engagement over raw subscribers. Note the video that made each one relevant.
6. **Save:** `set_inspiration_channels` with `channels` (channel URLs or @handles; EDITOR). This replaces the list — include the ones you keep. Confirm with the user first.
7. **Draft a pitch per creator** referencing their cited video and offering something specific: data, a product to review, an expert interview.

## Guardrails

Numbers come from the tools — never invent subscriber counts or contact details. Draft messages for the user to send; never claim anything was sent.
