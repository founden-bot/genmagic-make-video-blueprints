# GenMagic Make.com Video Blueprints

4 ready-to-import **Make.com** (`.json`) video automation blueprints built on the official public **GenMagic** app (`app#genmagic:createVideo` and `app#genmagic:getVideo`).

## Blueprints Included

1. `blueprints/01-shopify-product-to-video-ad.json` - Watch new Shopify products -> render 9:16 product video with `google/veo-3.1-lite` + native audio -> upload MP4 to Google Drive.
2. `blueprints/02-airtable-queue-to-seedance-video.json` - Watch Airtable prompts -> render with `bytedance/seedance-2.0-fast` -> write finished MP4 URL back to Airtable.
3. `blueprints/03-notion-calendar-to-vertical-reels.json` - Watch Notion content calendar -> render 9:16 Reels with `x-ai/grok-imagine-video-1.5-lite` -> update Notion item.
4. `blueprints/04-webhook-ondemand-video-renderer.json` - Accept any HTTP POST prompt -> render video -> return JSON with `url` and `status`.

## How to Import into Make

1. Create a new Scenario in Make -> click `...` (More) at the bottom toolbar -> **Import Blueprint**.
2. Upload any `.json` file from `blueprints/`.
3. Connect your **GenMagic** API key from [genmagic.co/get-api-key](https://genmagic.co/get-api-key?utm_source=github&utm_medium=repo&utm_campaign=make-video-blueprints) ($0.50 starter credit, pay-as-you-go from $5).
4. Run once to test, then turn scheduling on.

## Supported Video Models

| Model ID | Best For | Resolutions | Durations | Native Audio | Starting Price |
|---|---|---|---|---|---|
| `google/veo-3.1-lite` | Fast high-volume clips, first+last frame | 720p, 1080p | 4s, 6s, 8s | Yes | $0.045/sec (720p) |
| `google/veo-3.1-fast` | Crisp 1080p/4K commercial shots | 720p, 1080p, 4K | 4s, 6s, 8s | Yes | $0.12/sec (720p) |
| `x-ai/grok-imagine-video-1.5-lite` | Ultra-low-cost batch shorts & drafts | 480p, 720p, 1080p | 1s-15s | Yes | $0.03/sec (480p) |
| `alibaba/happywan` | Consistent characters & up to 45s clips | 480p, 720p, 1080p | 2s-45s | Yes | $0.075/sec (480p) |
| `bytedance/seedance-2.0-fast` | Dynamic motion & product ads | 480p, 720p | 4s-15s | Yes | $0.081/sec (480p) |
| `bytedance/seedance-2.5-flash` | Multi-reference consistent characters | 480p, 720p | 4s-30s | Yes | $0.101/sec (480p) |
| `black-forest-labs/flux-3-1-video` | High-detail 1080p-4K product visuals | 720p, 1080p, 2K, 4K | 5s-20s | Yes | $0.09/sec (720p) |
| `runway/gen-4.5` | Cinematic camera control | 720p | 2s-10s | No | $0.18/sec (720p) |
| `minimax/hailuo-2.3` | Stylized character motion | 1080p | 6s, 10s | No | $0.123/sec (1080p) |


## Agencies & Affiliate Partners

- Bulk agency credit packs ($100-$1,000, non-expiring, VAT/tax-ID invoices): [genmagic.co/pricing](https://genmagic.co/pricing?utm_source=github&utm_medium=repo&utm_campaign=make-video-blueprints)
- **Monthly API Plans (+12% free credit every month + 12% Auto Top-Up bonus):** Pro (- Bulk agency credit packs ($100-$1,000, non-expiring, VAT/tax-ID invoices): [genmagic.co/pricing](https://genmagic.co/pricing?utm_source=github&utm_medium=repo&utm_campaign=make-video-blueprints)8/mo -> $20 credit), Studio ($49/mo -> $55 credit), and Team & Agency (- Bulk agency credit packs ($100-$1,000, non-expiring, VAT/tax-ID invoices): [genmagic.co/pricing](https://genmagic.co/pricing?utm_source=github&utm_medium=repo&utm_campaign=make-video-blueprints)49/mo -> - Bulk agency credit packs ($100-$1,000, non-expiring, VAT/tax-ID invoices): [genmagic.co/pricing](https://genmagic.co/pricing?utm_source=github&utm_medium=repo&utm_campaign=make-video-blueprints)67 credit) with 60-day rollover, up to 25 free team seats, and 1-click cancel: [genmagic.co/pricing#plans](https://genmagic.co/pricing#plans?utm_source=github&utm_medium=repo&utm_campaign=make-video-blueprints)
- Earn **15% cash** on a referred customer's first 30 days of payments + **10% credit** for months 2-12: [genmagic.co/affiliates](https://genmagic.co/affiliates?utm_source=github&utm_medium=repo&utm_campaign=make-video-blueprints)
## Official SDKs, CLI & MCP (`genmagic@0.2.0`)

Prefer code, CLI, or an AI coding agent alongside visual workflows? Every tool shares the exact same `GENMAGIC_API_KEY` and pay-as-you-go balance (or Annual Pro `$180/yr` -> `$216` credit / Studio `$490/yr` -> `$588` credit):

```bash
# Python SDK, CLI & built-in MCP server
pip install genmagic
uvx --from genmagic genmagic-mcp

# JavaScript / TypeScript SDK & CLI
npm install genmagic

# LangChain / LangGraph & Flowise packages
pip install langchain-genmagic
npm install langchain-genmagic flowise-genmagic
```

Get your instant `$0.50` starter API key at [genmagic.co/get-api-key](https://genmagic.co/get-api-key?utm_source=github&utm_medium=repo&utm_campaign=sdk-020).

## Live Pay-As-You-Go Pricing (Dec 2026, No Subscription)

One non-expiring GenMagic balance ($0.50 free verified starter credit, top-ups from $5, $0 billed on failed renders) powers every workflow:

- **Video:** [from $0.037/clip](https://genmagic.co/pay-as-you-go-ai-video-generator) (Veo 3.1, Seedance 2.0 & 2.5, Wan 3.0, HappyWan, Grok Imagine, Runway Gen-4.5; [per-second table](https://genmagic.co/video-api-pricing))
- **Images:** [from $0.01/image](https://genmagic.co/pay-as-you-go-ai-image-generator) (Nano Banana 3, GPT Image 2.6 Sunburst, FLUX 3, Seedream 5)
- **Vector SVG & Cutouts:** [Recraft Vector SVG API](https://genmagic.co/svg-api) (from $0.075/SVG, $0.12 for V4.1 Vector) and [Background Removal API](https://genmagic.co/background-removal-api) ($0.015/image)
- **Music:** [Google Lyria 4 ($0.15/song) & Lyria 3 ($0.12/song, $0.06/30s clip)](https://genmagic.co/pay-as-you-go/lyria)
- **Platform Guide & Direct Top-Up:** [Make.com integration page](https://genmagic.co/make) and [all integrations](https://genmagic.co/integrations)
- **Unified OpenAI-compatible API:** [Pay-as-you-go AI API](https://genmagic.co/pay-as-you-go-ai-api) (`GET https://genmagic.co/api/v1/models`)

## Plans & Agency/Team Billing

Every model runs on one balance (pay-as-you-go top-ups from $5 that never expire, or Monthly & Annual API/Studio plans):

| Plan | Monthly | Annual (2 months free, 12 months upfront) | Perks |
| --- | --- | --- | --- |
| **Pro** | $18/mo ($20 credit) | $180/yr ($216 upfront credit) | +12% Auto Top-Up refills, VAT/tax-ID invoices |
| **Studio** | $49/mo ($55 credit) | **$490/yr ($588 upfront credit)** | Zero monthly reset on annual pool, up to 25 free team seats |
| **Team & Agency** | $149/mo ($167 credit) | **$1,490/yr ($1,788 upfront credit)** | Zero monthly reset on annual pool, up to 25 free team seats, white-label API |

- **Agencies & production studios:** [genmagic.co/agencies](https://genmagic.co/agencies)
- **White-label AI video & image API (unbranded outputs, `X-Cost-Cents` per-call headers):** [genmagic.co/white-label-ai-video-api](https://genmagic.co/white-label-ai-video-api)
- **Claude & Gemini Agent SDKs:** `npm install claude-agent-sdk-genmagic google-adk-genmagic` / `pip install google-adk-genmagic`
## Batch Video & Image API, Official SDKs (`v0.5`) & MCP (`co.genmagic/genmagic-mcp` v1.1.0)

Need to render a whole product catalog, ad-variant matrix, or multi-shot storyboard in one call without writing a polling loop? Use the **Batch Video & Image API** (`POST https://genmagic.co/api/v1/batches`) on the same `GENMAGIC_API_KEY` and balance (1 to 12 items per batch on pay-as-you-go, up to 100 items per batch on any monthly plan; `$0` billed on failed items; `estimate_only: true` dry-run pricing + `max_total_cents` spend guard + signed webhook callback):

```bash
# Python SDK (v0.5.1) & local stdio MCP server (v1.1.0)
pip install "genmagic>=0.5.1"
uvx genmagic-mcp

# JavaScript / TypeScript SDK (v0.5.0) & local stdio MCP server (v1.1.0)
npm install genmagic
npx -y genmagic-mcp

# Claude Code / Cursor / Codex (Official MCP Registry: co.genmagic/genmagic-mcp)
claude mcp add genmagic -e GENMAGIC_API_KEY=gm_live_YOUR_KEY -- npx -y genmagic-mcp
```

- **Batch Video & Image API docs:** [genmagic.co/batch-video-api](https://genmagic.co/batch-video-api?utm_source=github&utm_medium=repo&utm_campaign=batch-api)
- **Zero-code bulk video & image uploader:** [genmagic.co/bulk-ai-video-generator](https://genmagic.co/bulk-ai-video-generator?utm_source=github&utm_medium=repo&utm_campaign=batch-api)
- **Zero-signup commercial showcase templates & ROI estimator:** [genmagic.co/commercial-templates](https://genmagic.co/commercial-templates?utm_source=github&utm_medium=repo&utm_campaign=batch-api)
- **Live video API per-second pricing (Seedance 2.6, Kling 4.5, Veo 3.1, Wan 3.0, Muse Video 2):** [genmagic.co/video-api-pricing](https://genmagic.co/video-api-pricing?utm_source=github&utm_medium=repo&utm_campaign=batch-api)

### New: Make Batch Video & Image Blueprint (`createBatch` + `getBatch`)

- Import [`blueprints/05-batch-product-reels-with-spend-cap.json`](./blueprints/05-batch-product-reels-with-spend-cap.json) to run price-first batch generation using the live **`Create a batch`** (`estimate_only: true` dry-run + `max_total_cents` hard spend cap) and **`Get a batch`** modules in the official Make GenMagic app (1-12 items on pay-as-you-go, up to 100 items on monthly plans).
