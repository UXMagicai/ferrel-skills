---
name: site-settings
description: Read and change how SEOsorted writes, illustrates and publishes for a site — business profile, article defaults (length, tone, perspective, model, research depth, internal links, table of contents, CTAs), image styles and presets, brand color, YouTube embeds, the default publishing destination and auto-publish. Use when the user asks to change article settings, default article length, image style, featured images, brand color, auto-publish, the blog path, or wants to see the workspace's current settings.
---

# Site settings

Reading is free; changes apply to new drafts, not to articles already written.

## Read

- `get_site_settings` — business profile, brand voice, article defaults, media settings, publishing defaults and connected integrations.
- `list_image_presets` — built-in image styles and the workspace's custom presets, with the default marked.

## Change article and publishing defaults (ADMIN)

`update_site_settings` with `settings` containing only the keys to change (null clears a value). Common ones:
- Writing: `defaultLength` (auto, short, medium, long, comprehensive), `defaultTone`, `defaultPerspective`, `defaultVoicePreset`, `defaultAiModel`, `defaultResearchDepth`, `defaultInternalLinksPerArticle`, `tocEnabled`, `ctaEnabled`, `globalArticleInstructions`.
- Media: `defaultGenerateFeaturedImage`, `defaultGenerateInArticleImages`, `titleBasedFeaturedImage`, `brandColor`, `defaultEmbedYoutubeVideos`, `youtubeMode`, `youtubeChannelUrl`.
- Publishing: `defaultPublishIntegrationId` (id from `get_site_settings`), `blogPathPrefix`.

Show the before and after and get a yes.

## Auto-publish and Autopilot (ADMIN)

`set_auto_publishing` with `autoPublishEnabled` or `autopilotEnabled` (and the Autopilot limits), plus `confirm: true`. Paid plans only. Turning on `autoPublishEnabled` means every finished article goes live without review; Autopilot also rewrites and republishes live articles by itself. Explain that and get an explicit yes before setting `confirm`.

## Image styles

- `preview_image_preset` with `prompt` — renders one AI sample (EDITOR, paid plan; no article credit; not offered in Claude).
- `create_image_preset` with `name`, `prompt` and optional reference `samples`, or `copy_from` to start from a built-in style; `update_image_preset` with `preset_id`.
- To change the default style: `update_site_settings` with `settings: {defaultImageStylePreset}` set to a custom id or SKETCH, WATERCOLOR, REALISTIC, ILLUSTRATION, BRAND_TEXT (ADMIN).
- `delete_image_preset` needs `confirm: true` — only after the user agrees; anything using it falls back to the default.

## Other

- `analyze_brand` `kind: "color"` reads the color from the website; save it with `update_site_settings` `brandColor`.
- `refresh_business_profile` re-crawls the site and rewrites the business profile (background job; poll `check_job_status`).
- Brand voice → `brand-voice-setup`.
