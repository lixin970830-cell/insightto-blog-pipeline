# Insightto Blog Pipeline

Generate and publish blog articles for insightto.ai/blog. Covers the full pipeline: keyword trending → topic selection → article generation → hero image → WordPress draft push → Rank Math SEO → inline images.

## Workspace

All files live at `~/Desktop/insightto-blog-workspace/automation/`.

- `blog_generator.py` — main pipeline script
- `patch_seo_and_inline_images.py` — utility to patch existing posts
- `.env` — credentials (WP, Anthropic, idiaoyan)
- `wp_category_ids.json` — cached WP category IDs
- `output/` — generated drafts and images

## Commands

**Generate 1 new article and push to WP draft:**
```bash
cd ~/Desktop/insightto-blog-workspace/automation
python3 blog_generator.py --count 1
```

**Generate 3 articles (weekly batch):**
```bash
cd ~/Desktop/insightto-blog-workspace/automation
python3 blog_generator.py --count 3
```

**Dry run (local only, no WP push):**
```bash
python3 blog_generator.py --count 1 --dry-run
```

**Patch SEO + inline images on existing posts:**
```bash
python3 patch_seo_and_inline_images.py
```

## Pipeline steps

1. **Keyword trends** — pytrends Google Trends scoring (falls back to equal scores on failure)
2. **Topic selection** — Claude picks non-overlapping topics from `KEYWORD_POOL`, avoiding `EXISTING_ARTICLES`
3. **Article generation** — Claude with prompt caching (SOP + Playbook as system context), XML-tag response format
4. **Hero image** — idiaoyan gateway (`gpt-image-2`), resized to 1024×559 JPEG
5. **WP draft push** — REST API, Gutenberg block format
6. **Rank Math SEO** — XML-RPC transport (REST API doesn't expose Rank Math fields)
7. **Inline images** — 2 content-relevant images per article, inserted after paragraphs 3 and 7

## WordPress

- URL: `https://www.insightto.ai/blog`
- XML-RPC endpoint: `/xmlrpc.php`
- Categories: `NPS in Practice` (8), `Experience Management` (6), `From Feedback to Growth` (7), `AI for NPS and Feedback` (1)
- Hero image spec: 1024×559 JPEG
- Inline image spec: 1024×559 JPEG

## Credentials (in .env)

- `WP_URL`, `WP_USERNAME`, `WP_APP_PASSWORD`
- `ANTHROPIC_API_KEY`
- `IDIAOYAN_API_KEY`, `IDIAOYAN_BASE_URL`, `IDIAOYAN_IMAGE_MODEL`

## Key implementation notes

- **Rank Math via XML-RPC**: Rank Math meta fields (`rank_math_title`, `rank_math_description`, `rank_math_focus_keyword`) are not registered with `show_in_rest: true`, so REST API silently ignores them. Use `xmlrpc.client.dumps()` for encoding + `requests.post()` for HTTP transport (avoids Mac SSL cert issues with `xmlrpc.client.ServerProxy`).
- **Article format**: Claude returns XML tags `<meta>`, `<content>`, `<image_prompt>` to avoid JSON multiline parsing errors.
- **Summary strip**: Claude sometimes prepends a Summary block — stripped with `re.sub(r'^\s*\*{0,2}Summary:?\*{0,2}.*?(?=\n##|\n\*\*|\Z)', '', content, flags=re.DOTALL|re.IGNORECASE)`.
- **pytrends fallback**: Entire `get_trending_scores()` body wrapped in try/except — returns `{kw: 50.0}` dict on any failure.
- **Image generation**: idiaoyan OpenAI-compatible gateway, model `gpt-image-2`, size `1536x1024`, then Pillow resize to `1024x559`.

## Published articles (do not overlap)

1. Why NPS Still Matters — When You Use It Well
2. How AI Helps Teams Respond Faster to Unhappy Customers
3. How AI Turns NPS Responses Into Clearer Next Steps
4. What Happens When Feedback and Behavior Data Work Together
5. Smarter NPS Starts With Better Timing
6. Why Relationship Surveys Miss the Moment Before Conversion Drops
7. Customer Feedback Programs Break Down in the Gap Between Signal and Decision
8. CSAT Works Best When the Team Knows Which Moment It Is Measuring
9. Your Promoters Are Telling You Something — Most Teams Never Ask What
10. Not All Feedback Deserves Equal Weight
11. CES Measures Something NPS and CSAT Cannot
12. Your Promoters Are Doing Nothing Because You Never Asked Them To
13. Not All Feedback Deserves to Move
14. CES Measures the One Thing NPS and CSAT Both Miss
15. What NPS Is Actually Good For

## When user says "帮我生成博文" or "generate blog"

1. Update `EXISTING_ARTICLES` in `blog_generator.py` if new posts have been published since last run
2. Run `python3 blog_generator.py --count N` from the automation directory
3. Report the WP draft edit URLs when done
