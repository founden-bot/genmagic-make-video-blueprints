# GenMagic Make.com Video & Batch Blueprints

6 ready-to-import **Make.com** (`.json`) video and batch automation blueprints built on the official public **GenMagic** app (`app#genmagic:makeApiCall` for `/v1/batches`, `app#genmagic:createVideo`, `app#genmagic:getVideo`) supporting Muse Video 2 (#1 LMArena, 1612 Elo), Veo 3.1 Lite, Wan 3.0, HappyWan, and Seedance 2.6/2.5 from one pay-as-you-go balance ($5 min, never expires).

## Blueprints Included

1. `blueprints/01-shopify-product-to-video-ad.json` - Watch new Shopify products -> render 9:16 product video with `google/veo-3.1-lite` + native audio -> upload MP4 to Google Drive.
2. `blueprints/02-airtable-queue-to-seedance-video.json` - Watch Airtable prompts -> render with `bytedance/seedance-2.5-flash` -> write finished MP4 URL back to Airtable.
3. `blueprints/03-notion-calendar-to-vertical-reels.json` - Watch Notion content calendar -> render 9:16 Reels with `x-ai/grok-imagine-video-1.5-lite` -> update Notion item.
4. `blueprints/04-webhook-ondemand-video-renderer.json` - Accept any HTTP POST prompt -> render video -> return JSON with `url` and `status`.
5. `blueprints/05-batch-product-reels-with-spend-cap.json` - **$0 dry-run batch quote (`estimate_only: true`) -> balance/budget filter -> `Make an API call` (`POST /v1/batches`) with hard `max_total_cents` spend cap -> Webhook Response**. Renders 1-12 items on pay-as-you-go or up to **100 items per batch** on monthly/annual plans.
6. `blueprints/06-google-sheets-batch-ugc-ads-with-spend-cap.json` - Read ready product rows from Google Sheets -> aggregate into one batch -> dry-run price for $0 -> render 9:16 UGC product reels with `alibaba/wan-3.0` under a hard spend cap under the live approved GenMagic Make app (`POST /v1/batches`).

## How to Import into Make

1. Create a new Scenario in Make -> click `...` (More) at the bottom toolbar -> **Import Blueprint**.
2. Upload any `.json` file from `blueprints/` (or download directly from [genmagic.co/make#blueprints](https://genmagic.co/make?utm_source=github&utm_medium=repo&utm_campaign=make-video-blueprints#blueprints)).
3. Connect your **GenMagic** API key from [genmagic.co/get-api-key](https://genmagic.co/get-api-key?utm_source=github&utm_medium=repo&utm_campaign=make-video-blueprints) ($0.50 free starter credit, pay-as-you-go from $5, unused credit never expires).
4. Run once with `estimate_only: true` to verify exact pricing ($0 charged), then enable scheduling.

## Live Video Model Pricing (Verified Dec 26, 2026 via `/api/v1/models`)

| Model ID | Best For | Resolutions | Starting Price |
| --- | --- | --- | --- |
| `bytedance/seedance-2.0-mini` | Lowest-cost drafts & fast product clips | 480p, 720p | $0.0285/sec |
| `x-ai/grok-imagine-video-1.5-lite` | Ultra-low-cost batch shorts with sound | 480p, 720p, 1080p | $0.030/sec |
| `alibaba/wan-3.0` | Image-to-video & character/product references | 480p, 720p, 1080p | $0.045/sec |
| `bytedance/seedance-2.5-flash` | Multi-reference consistent characters | 480p, 720p | $0.0656/sec |
| `alibaba/happywan` | Consistent characters & up to 45s clips | 480p, 720p, 1080p | $0.075/sec |
| `google/veo-3.1-lite` | Fast 720p/1080p clips with native audio | 720p, 1080p | $0.075/sec |
| `bytedance/seedance-2.6-flash` | High-motion commercial product ads | 720p, 1080p | $0.099/sec |
| `black-forest-labs/flux-3-1-video` | High-detail 1080p-4K visuals | 720p, 1080p, 2K, 4K | $0.135/sec |
| `google/veo-3.1-fast` | Commercial 1080p/4K shots | 720p, 1080p, 4K | $0.150/sec |

Failed renders are retried automatically and billed **$0**.

## Scaling to 100-Item Batches & Recurring Plans

- **Pay-as-you-go:** 1-12 items per batch, top up from $5, unused credit never expires.
- **Monthly & Annual Plans:** Unlock **up to 100 items per batch**, +11% to +12% free monthly bonus credit (or **20% upfront 12-month credit with zero monthly expiry** on Annual plans), up to 10 free team seats, and plan-rate bonuses on Auto Top-Up refills. See [genmagic.co/pricing](https://genmagic.co/pricing?utm_source=github&utm_medium=repo&utm_campaign=make-video-blueprints).

## Other Automation Ecosystems

- **Zapier (v1.0.6, 1-step Generate Video + Start Batch):** [genmagic.co/zapier](https://genmagic.co/zapier?utm_source=github&utm_medium=repo&utm_campaign=make-video-blueprints) | [genmagic-zapier-video-workflows](https://github.com/founden-bot/genmagic-make-video-blueprints/blob/main/zapier/README.md)
- **n8n Verified Node (v0.2.0 Batch resource):** [genmagic.co/n8n](https://genmagic.co/n8n?utm_source=github&utm_medium=repo&utm_campaign=make-video-blueprints) | [genmagic-n8n-video-workflows](https://github.com/founden-bot/genmagic-n8n-video-workflows)
- **Batch Video & Image REST API + Python/JS SDKs (`genmagic` 0.5.x):** [genmagic.co/batch-video-api](https://genmagic.co/batch-video-api?utm_source=github&utm_medium=repo&utm_campaign=make-video-blueprints)

## Batch Video & Image API Starters + 23 Live Packages (Dec 2026)

Need to render **12 to 100 video clips or images in one API request** with `estimate_only: true` dry-run pricing, `max_total_cents` spend caps, webhooks, and **$0 charged on failed clips**?

- **Runnable starters (Next.js + Vercel AI SDK, Remotion + Lyria 4, FastAPI + Standard Webhooks, LangChain / CrewAI / OpenAI Agents / MCP, n8n / Zapier / Make / Sanity / Directus):** [founden-bot/genmagic-plugin/starters](https://github.com/founden-bot/genmagic-plugin/tree/main/starters)
- **Live pricing matrix script (no API key needed):** `GET https://genmagic.co/api/v1/models` (`xai/grok-imagine-video` $0.075/s, `wan/wan-3.0-i2v-fast` $0.08/s, `google/veo-3.1-lite` $0.09/s w/ audio, `bytedance/seedance-2.6-fast` $0.10/s w/ audio, `kuaishou/kling-4.5-preview` $0.20/s w/ audio, `recraft/remove-background` $0.015/cutout, `google/lyria-4` $0.15/song).
- **23 live Batch SDK/agent/CMS packages:** `genmagic` (npm 0.5.0 / PyPI 0.5.1), `genmagic-mcp@1.1.0`, `n8n-nodes-genmagic@0.2.0`, `genmagic-ai-provider@0.2.1`, `genmagic-tanstack-ai@0.2.0`, `langchain-genmagic@1.1.0`, `openai-agents-genmagic@1.1.0`, `claude-agent-sdk-genmagic@1.1.0`, `mastra-genmagic@1.1.0`, `llamaindex-genmagic@1.1.0`, `google-adk-genmagic@1.1.0`, `crewai-genmagic@1.1.0`, `pydantic-ai-genmagic@1.1.0`, `agno-genmagic@1.1.0`, `flowise-genmagic@1.1.0`, `directus-extension-genmagic@1.1.0`, `sanity-plugin-genmagic@1.1.0`, `genmagic-pi@0.2.0`.
- **Batch API docs & $0.50 free verified starter credit:** [genmagic.co/batch-video-api](https://genmagic.co/batch-video-api?utm_source=github&utm_medium=workflow-repo) | [genmagic.co/get-api-key](https://genmagic.co/get-api-key?utm_source=github&utm_medium=workflow-repo)
