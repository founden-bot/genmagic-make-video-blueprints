# GenMagic Zapier v1.0.6 Workflows (1-Step Generate Video + Spend-Capped Batch)

Official public Zapier app (**v1.0.6** live in the [Zapier App Directory](https://zapier.com/apps/genmagic/integrations) and documented at [genmagic.co/zapier](https://genmagic.co/zapier?utm_source=github&utm_medium=repo&utm_campaign=make-zapier-workflows)):

- **`Generate Video` (1-step callback):** Orders a clip from a prompt, opening image, end frame, or up to 9 character/product reference images, pauses the Zap until GenMagic finishes rendering, and hands the finished MP4 directly to the next step (zero Delay or Find Video steps needed).
- **`Start Batch (Videos or Images)` + `Find Batch`:** Quote exact batch costs for **$0** (`Estimate Only: Yes`), enforce a hard server-side budget ceiling (`Max Total Cents`), and render **1-12 items on pay-as-you-go** or **up to 100 items per batch on monthly/annual plans** with optional completion webhook delivery.

## Recipe 1: Google Sheets Row to Finished AI Video in 1 Step (No Delay)

1. **Trigger:** Google Sheets - *New or Updated Spreadsheet Row* (`sku`, `prompt`, `opening_image_url`, `aspect_ratio`)
2. **Action:** GenMagic - **Generate Video**
   - Model: `alibaba/wan-3.0` ($0.045/s) or `google/veo-3.1-lite` ($0.075/s with native audio)
   - Opening Image: `{{opening_image_url}}` (optional image-to-video)
   - Duration: `5`, Aspect Ratio: `9:16`, Generate Audio: `Yes`
3. **Action:** Google Drive - *Upload File* (`{{2.video}}`) -> Google Sheets - *Update Row* (`{{2.video}}`, `{{2.cost_usd}}`)

## Recipe 2: E-Commerce Catalog Batch Reels ($0 Dry-Run Quote + Hard Spend Cap)

1. **Trigger:** Schedule by Zapier or Webhooks by Zapier (*Catch Hook*)
2. **Action:** GenMagic - **Start Batch (Videos or Images)** with `Estimate Only: Yes` ($0 charged; returns `estimated_total_cents`, `balance_cents`, `covered`)
3. **Action:** Filter by Zapier: `estimated_total_cents <= 500` AND `covered == true`
4. **Action:** GenMagic - **Start Batch (Videos or Images)** with `Estimate Only: No`, `Max Total Cents: 500`, and `Webhook URL` pointing to your delivery Zap's Catch Hook
5. **Delivery Zap:** Webhooks by Zapier (*Catch Hook*) -> GenMagic **Find Batch** (`{{1.data__id}}`) -> Slack / Email / Sheets with every finished MP4 URL

## Recipe 3: Consistent-Character Video Series from Airtable

1. **Trigger:** Airtable - *New Record in View* (`Ready to Render`)
2. **Action:** GenMagic - **Generate Video** with `bytedance/seedance-2.5-flash` ($0.0656/s) or `alibaba/wan-3.0` ($0.045/s) and up to 9 reference image URLs
3. **Action:** Airtable - *Update Record* with `{{2.video}}` and `{{2.cost_usd}}`

## Scaling to 100-Item Batches & Recurring Plans

- **Pay-as-you-go:** 1-12 items per batch, top up from $5, credit is valid for 12 months.
- **Monthly & Annual Plans:** Unlock **up to 100 items per batch**, +11% to +12% free monthly bonus credit (or **20% upfront 12-month credit with zero monthly expiry** on Annual plans), up to 10 free team seats, and plan-rate bonuses on Auto Top-Up refills. See [genmagic.co/pricing](https://genmagic.co/pricing?utm_source=github&utm_medium=repo&utm_campaign=make-zapier-workflows).
