---
name: creative-production-studio
description: Use this when a website being built with GetLayers needs its media made — "generate the photos", "make the hero clip", "we need product shots", "make a 3D model of the product for the page", "produce the assets for these sections" — or once an art-direction brief lists sections that need a photo, a clip or a 3D model. It plans a shot list, quotes the credits and waits for an explicit yes, runs one cheap test, then generates stills, clips (from the stills as first frames) and image → 3D with the GetLayers generation tools and downloads the results. Not for picking existing library assets.
---

<!-- GENERATED from src/prompts.ts by `npx tsx tools/test-prompts.mts --write`. Do not edit by hand. -->

This is ONE stage of a GetLayers build, not the whole flow. If the `getlayers` skill is installed, load it. Either way call `getlayers_start` first if it has not been called in this conversation: its guide is authoritative and this stage only narrows it. The user asked for this stage by name, so do not present the nine modes again; go straight to the steps.

# Creative production studio

Plan the photos, clips and 3D the sections need, quote the cost and get a yes, then generate them in this chat. Generation spends the user's real GetLayers credits.

## Steps

1. **Shot list.** From the brief (or the sections given), list every asset: the section it serves, what it is (still, clip or 3D model), its aspect ratio as the layout will show it, and one line on what is in it. Use only what the page needs.
2. **Quote.** Call `getlayers_generation_models`. Per asset pick a model (the cheapest `creditsAtDefaults` that fits when the user named none; never invent a model id), then show the list with the cost of each line, the total and their balance.
3. **Get an explicit yes. NEVER spend credits without it.** No yes, no generation. A change to the list or the models means a new quote and a new yes. Not enough credits: say the balance and give the top-up link the tool returns; never buy anything for them.
4. **One cheap test before a batch.** Run ONE still first, show it, and let the user correct the look. Only then run the rest.
5. **Stills:** `getlayers_generate` with `media: "image"`, the agreed model and the aspect ratio from the shot list, and a NEW `requestKey` per run (on a failure or timeout retry with the SAME key: it cannot charge twice).
6. **Clips come from the generated stills.** Make the still first and use it as the clip's FIRST FRAME (`frames: [{ type: "first_frame", fromImageRun: <the still's generation id> }]`; no upload. `getlayers_generation_upload` is only for the user's own files). That keeps the person or product the same in every clip. The clip's prompt describes the MOTION, not the picture again.
7. **3D:** image → 3D from a CLEAN product still (the whole object, plain background, even light): `getlayers_generate_model` with `dryRun: true` for the quote, then with `expectedCredits` = the agreed cost. A finished picture run can go straight in (`fromImageRuns`).
8. **Poll, do not restart.** `getlayers_generation_status` / `getlayers_model_status` with `waitSeconds` 30–45 until every run is done or failed. A failed run returns its credits: say why and offer another try.
9. **Download at once.** Show each result (`preview`) and save every `url` into the project right away: the links expire. For the website, fetch a model with `delivery: { quality: "1k" }`: a Draco-compressed GLB, loaded with GLTFLoader + DRACOLoader.

## Rules that save a reshoot

- **First frame in the clip's target aspect ratio.** A 16:9 clip needs a 16:9 still. A mismatched frame comes back with black bars.
- **Every image prompt ends with "no text, no logo, no watermark".** Models write the brand name into the picture, and the page then shows the wordmark twice.
- **One look across the set.** Repeat the same light, lens and palette words (from the committed Style) in every prompt.
- **Report plainly:** what was made, what it cost, and where each file was saved. No raw JSON, no ids.
