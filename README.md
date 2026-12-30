# Make video workflows for GenMagic

## Start with a price comparison

[Download the Make blueprint](https://raw.githubusercontent.com/founden-bot/genmagic-make-video-blueprints/main/pricing/alternate-cuts.json) or [inspect the JSON](pricing/alternate-cuts.json). It reads two live estimates. No GenMagic account, prompts, media or key are needed. Running it uses Make operations.

1. Open a blank scenario in Make. Choose **Import blueprint** from the three-dot menu, select `alternate-cuts.json` and save.
2. Enter the number of openings in the first module and the number of shared shots in the second. Use positive whole numbers. Keep the total number of positions within 100.
3. Choose **Run once**. Open the last module to see the shot counts, totals and difference in US cents. If one price is missing, check both HTTP responses before planning any production.

The example uses three openings and two shared shots. Each edit is 18 seconds long. Generating every slot would take 3 × (1 + 2) = 9 clips. Reusing the same two shots takes 3 + 2 = 5 clips. Both quotes are for silent, six-second, 720p clips on the same model, with no retakes. To compare other settings, change both requests together.

[Make the five clips and join the three edits in Python or Colab](https://github.com/founden-bot/genmagic-plugin/tree/main/starters/studio-cuts) or [set up a batch in GenMagic](https://genmagic.co/bulk-ai-video-generator?utm_source=github&utm_medium=make&utm_campaign=studio-cuts-make). The calculator places no orders.

## Production workflows

**Connecting these files and running them can spend credit.** Leave schedules off and keep webhooks private during setup. In 05 to 08 the quote is followed by a separate order as soon as the balance and budget checks pass. To test with a quote alone, use the calculator above or disconnect the second GenMagic module before running the production scenario. A spending cap applies to each run. Replaying a trigger can start another order.

1. `blueprints/01-shopify-product-to-video-ad.json` - Watch new Shopify products -> render 9:16 product video with `google/veo-3.1-lite` + native audio -> upload MP4 to Google Drive.
2. `blueprints/02-airtable-queue-to-seedance-video.json` - Watch Airtable prompts -> render with `bytedance/seedance-2.5-flash` -> write finished MP4 URL back to Airtable.
3. `blueprints/03-notion-calendar-to-vertical-reels.json` - Watch Notion content calendar -> render 9:16 Reels with `x-ai/grok-imagine-video-1.5-lite` -> update Notion item.
4. `blueprints/04-webhook-ondemand-video-renderer.json` - Accept any HTTP POST prompt -> render video -> return JSON with `url` and `status`.
5. `blueprints/05-batch-product-reels-with-spend-cap.json` - **$0 dry-run batch quote (`estimate_only: true`) -> balance/budget filter -> `Make an API call` (`POST /v1/batches`) with hard `max_total_cents` spend cap -> Webhook Response**. Renders 1-12 items on pay-as-you-go or up to **100 items per batch** on monthly/annual plans.
6. `blueprints/06-google-sheets-batch-ugc-ads-with-spend-cap.json` - Read ready product rows from Google Sheets -> aggregate into one batch -> dry-run price for $0 -> render 9:16 UGC product reels with `alibaba/wan-3.0` under a hard spend cap under the live approved GenMagic Make app (`POST /v1/batches`).
7. [Product image batches](blueprints/07-batch-product-images-with-spend-cap.json) turn a list of prompts into a price check and capped image order.
8. [Vertical video batches](blueprints/08-batch-ugc-video-ads-veo-with-spend-cap.json) use a list of prompts for four-second videos with sound.

### Every new blog post as a finished short

[Download the blueprint](https://raw.githubusercontent.com/founden-bot/genmagic-make-video-blueprints/main/blueprints/10-new-blog-post-to-finished-short.json). It watches the RSS feed of a blog. For each new post one request writes a script from the article, narrates it, films the scenes and adds captions and music, and the finished vertical MP4 goes to Google Drive.

1. Import it in a blank scenario, put the address of your feed in the first module and leave its limit at 1.
2. Choose your GenMagic connection in the two GenMagic modules and your Google Drive folder in the last one.
3. Right-click the first module, **Choose where to start**, and pick your newest post to try it at once. As it comes it makes about 12 seconds at 480p and never spends more than the `max_cost_cents` in module 2.
4. For your channel, set `duration` to 30 or more and `resolution` to `720p` in module 2, then switch the schedule on.

On 29 December 2026 it turned one article into a 12-second short in 64 seconds, for $0.36.

[The same from a list of ideas in Google Sheets](https://raw.githubusercontent.com/founden-bot/genmagic-make-video-blueprints/main/blueprints/11-finished-short-every-day-from-google-sheets.json): one idea or one whole script per row, one short per run. What each length costs: [genmagic.co/shorts-api](https://genmagic.co/shorts-api?utm_source=github&utm_medium=make&utm_campaign=blog-post-to-short).

### One ad, a version for every presenter or product

[Download the blueprint](https://raw.githubusercontent.com/founden-bot/genmagic-make-video-blueprints/main/blueprints/09-one-ad-many-presenters.json). It needs no other app than GenMagic. Give the link to an ad you already have and a list of pictures. Each picture becomes its own version of the ad, with the same shots, room and movement.

1. Import it in a blank scenario and choose your GenMagic connection in the two GenMagic modules.
2. In the first module, keep one line for the first test: a name, the https link to the picture, and what to replace. Put new spoken words in quotes.
3. In the second module, set the public link to your ad (MP4, MOV or WebM, 4 to 30 seconds) and `max_cost_cents`, the most **one** version may cost. Ten lines can cost ten times that amount.
4. Choose **Run once**. **This starts paid work.** The last module shows each version's name, link and cost.

A version of a 6-second ad cost $0.71 in December 2026, and a 10-second one $1.18, at 720p with sound. A picture that cannot be opened, or a version above your limit, is skipped and costs nothing; the reason is in that module's run details. The scenario waits a little over three minutes for the videos. If a version still says `queued` or `processing`, open it later with **Get a video** and its `video_id`: running the scenario again would order it again. Use only videos you have the rights to, and only pictures of adults who agreed to appear in your ad.

The same [without Make](https://genmagic.co/replace-person-in-video?utm_source=github&utm_medium=make&utm_campaign=one-ad-many-presenters), [in n8n](https://github.com/founden-bot/genmagic-n8n-video-workflows/blob/main/setup/presenters.md) or [in Python](https://github.com/founden-bot/genmagic-plugin/tree/main/starters/ad-versions).

### Check the ad variants before publishing

Save two to four MP4s from the last module. In [Blind video review](https://founden-bot.github.io/ai-video-blind-test/), choose the local files together and check product details and lip movement before the filenames appear. You can reject all the variants or save your pick and notes as JSON. Local clips stay on your device.

### Set up production

Select your own accounts, sheet columns and folders after import. Add [your GenMagic key](https://genmagic.co/get-api-key?utm_source=github&utm_medium=make&utm_campaign=studio-cuts-make) to the GenMagic connection only. Keep the key out of the blueprint and the webhook payload.

Check the price and your balance before connecting the order step. Set the same cap in the Make filter and the order's `max_total_cents`. Keep the batch ID. If the reply is interrupted, check its status with `GET /v1/batches/{id}` in **Make an API call** before resubmitting. For a spreadsheet, move completed rows out of the ready queue before running it again.

Pay as you go for up to 12 items per batch. A monthly plan allows up to 100. Your monthly volume can span many batches. [Compare credit and plan limits](https://genmagic.co/pricing?utm_source=github&utm_medium=make&utm_campaign=studio-cuts-make) or [read the batch API documentation](https://genmagic.co/batch-video-api?utm_source=github&utm_medium=make&utm_campaign=studio-cuts-make).

## Related workflows

- [Daily shot lists, Shopify product photos and property tours in n8n](https://github.com/founden-bot/genmagic-n8n-video-workflows)
- [Openings and shared footage in Claude](https://github.com/founden-bot/genmagic-plugin/tree/main/skills/genmagic-video-cuts)
- [Zapier actions](https://genmagic.co/zapier?utm_source=github&utm_medium=make&utm_campaign=studio-cuts-make)

## Live 43-Model Commercial Cost Estimator & Agency Plans

- **[Interactive 43-Model Agency & API Cost Estimator](https://founden-bot.github.io/ai-video-agency-kit/)**: live per-second pricing across Meta Muse Video 2, Seedance 2.6 Flash & Edit, Kling 4.5, Veo 3.1, Wan 3.0, and HappyWan with copyable Batch API payloads.
- **[1-Click Google Colab Batch Pipeline](https://colab.research.google.com/github/founden-bot/ai-video-agency-kit/blob/main/notebooks/commercial_video_batch_pipeline.ipynb)** & **[StackBlitz Remotion Starter](https://stackblitz.com/github/founden-bot/ai-video-agency-kit/tree/main/remotion-commercial-ad-starter)**
- **Pay-per-result packs ($5 to $1,000, valid 12 months, Holiday +20% bonus through Jan 1) & Studio ($49/mo, $490/yr) / Agency ($149/mo, $1,490/yr) plans**: [genmagic.co/pricing](https://genmagic.co/pricing?utm_source=github-workflows&utm_medium=readme&utm_campaign=commercial-dec30)

## Live GenMagic Make App Modules (Updated Dec 30, 2026)

The public GenMagic Make app (`https://www.make.com/en/integrations/genmagic`) now ships **15 modules**, including:
- **Estimate cost (`POST /api/v1/estimate`)**: $0 dry-run quote and balance coverage check before spending credit.
- **Join video clips (`POST /api/v1/videos/join`)**: $0 MP4 stitching of 2+ clips or a completed batch with optional voiceover/music mixing.
- **Create a batch (`POST /api/v1/batches`)**: 1 to 12 items pay-as-you-go (up to 100 items on Studio/Team plans) with `estimate_only` and `max_total_cents`.
