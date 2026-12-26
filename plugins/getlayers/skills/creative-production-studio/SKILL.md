---
name: creative-production-studio
description: Use this when a website being built with GetLayers needs its media made — "generate the photos", "make the hero clip", "we need product shots", "make a 3D model of the product for the page", "produce the assets for these sections" — or once an art-direction brief lists sections that need a photo, a clip or a 3D model. It writes a shot plan in which every picture differs (distance, angle, setting, light, subject) while the product or person stays the same, frames each shot for the slot it fills, quotes the credits and waits for an explicit yes, checks the first stills before the rest, then generates stills, clips (from the stills as first frames) and image → 3D with the GetLayers generation tools and downloads the results. Not for picking existing library assets.
---

<!-- GENERATED from src/prompts.ts by `npx tsx tools/test-prompts.mts --write`. Do not edit by hand. -->

This is ONE stage of a GetLayers build, not the whole flow. If the `getlayers` skill is installed, load it. Either way call `getlayers_start` first if it has not been called in this conversation: its guide is authoritative and this stage only narrows it. The user asked for this stage by name, so do not present the nine modes again; go straight to the steps.

# Creative production studio

Plan the photos, clips and 3D the sections need as a varied set with one identity, quote the cost and get a yes, then generate them in this chat. Generation spends the user's real GetLayers credits.

The failure this stage exists to prevent is one prompt repeated. The same wall, the same light and the product at the same angle in every frame is one picture bought ten times, and the page reads as generated.

## Steps

1. **Read the slots.** For every section that takes media, open the skeleton actually chosen. The plan's `mediaSlot` on a candidate is a hint, the record's own words on the shape, and it is absent when the record says nothing; the full slot and wireframe are in the composition record (`getlayers_compositions`). Write down the slot's shape and what the layout will crop. A hero band can be 2.6:1, a card 4:5. Choose the slot and the medium together: `getlayers_generation_models` lists the ratios each model makes, and most clip models make only 16:9 or 9:16, so a very wide or very tall slot may want a still, or another skeleton.
2. **Write the shot plan BEFORE any prompt.** Start from the plan: each shot in `assetsToGenerate` carries `frames` rows (`distance`, `angle`, `setting`, `light`, `inFrame`, `state`), one row per picture, and `assetsToGenerate.variety` carries what stays constant, what the reference is for, and the rules of the set. Keep the rows that fit, and extend or swap the rest for this brand and these slots. One line per picture: the section and slot it fills, whether it is a still, a clip or a 3D model, and what makes it its own picture:
   - **distance**: wide, medium or macro;
   - **angle**: eye level, from above, three-quarter, profile, low;
   - **setting or surface**: where it is and what it stands on;
   - **light**: its direction and its hour;
   - **subject** (the plan's `inFrame`): the product alone, hands, a person, the place without the product, a material detail, or the result (what the product makes);
   - **state**: before, in use or after.

   Then hold the plan to the `variety` rules, which come to these four, and rewrite it until all pass. On paper that costs nothing.
   - No two shots share distance, angle AND setting.
   - The product is the hero of at most about a third of the frames.
   - At least one frame has no product in it.
   - Every picture is used once on the page: one slot per shot, no shot planned for two slots, none without a slot.
3. **Quote every kind of run with a dry run.** Call `getlayers_generation_models`. Per asset pick a model (the cheapest `creditsAtDefaults` that fits when the user named none; never invent a model id). That list prices the DEFAULTS only (its `pricing` block says what moves the price): a still listed at 7 has cost 29 at high quality. So for each KIND of run in the plan (the anchor still; a still with the reference attached; each clip length; the cut-out, the upscale, the 3D model) call the tool with `dryRun: true` and the settings and attachments you will really send: quality, ratio, the reference, the first frame. It answers `quote.credits`, which is what the run will hold, and starts nothing. A by-id reference or frame is only counted by the quote and checked when the run starts, so any well-formed id stands in until the anchor exists. A reference clip is quoted at the model's longest length: a ceiling. Multiply by the number of runs of each kind, add it up, and show the shot plan with the cost of each line, the total and their balance.
4. **Get an explicit yes. NEVER spend credits without it.** No yes, no generation. The total they agree to is a ceiling: never let the spend pass it. A change to the plan or the models means a new quote and a new yes. Not enough credits: say the balance and give the top-up link the tool returns; never buy anything for them.
5. **The first still, then look.** Generate ONE still: the identity anchor, the product (or the person) whole and plainly lit. Show it and let the user correct the look before anything is made from it. A re-shot anchor is a new run: if it takes the plan past the agreed total, cut a shot or ask again.
6. **Three stills, side by side.** Make two more, the two that should differ most from the first. Lay the three next to each other and look: are they three different pictures, or one picture three times? If the wall, the light or the angle repeats, the prompts are leaning on the reference. Rewrite them before spending on the rest.
7. **Stills:** `getlayers_generate` with `media: "image"`, the agreed model, the ratio chosen for the slot, `expectedCredits` = the figure quoted for that kind of run (if the run now costs more, nothing starts and you are told the new cost), and a NEW `requestKey` per run (on a failure or timeout retry with the SAME key: it cannot charge twice). The answer leads with `credits.held`: keep a running total against the ceiling. The anchor goes in as the reference of every later still, by its generation id.
8. **Look in the layout before a clip.** The first still of a slot is placed in the built section and looked at, at 390 and 1440 wide, BEFORE a clip is made from it. A still that does not survive the slot's crop is re-shot for the price of a still, not of a clip.
9. **Clips come from the generated stills.** Use the placed still as the clip's FIRST FRAME (`frames: [{ type: "first_frame", fromImageRun: <the still's generation id> }]`; no upload. `getlayers_generation_upload` is only for the user's own files). That keeps the person or product the same in every clip. The clip's prompt describes the MOTION, not the picture again.
10. **3D:** image → 3D from a CLEAN product still (the whole object, plain background, even light): `getlayers_generate_model` with `dryRun: true` for the quote, then with `expectedCredits` = the agreed cost. A finished picture run can go straight in (`fromImageRuns`).
11. **Poll, do not restart.** `getlayers_generation_status` / `getlayers_model_status` with `waitSeconds` 30–45 until every run is done or failed. A failed run returns its credits: say why and offer another try.
12. **Download at once, and record it.** Show each result (`preview`) and save every `url` into the project right away: the links expire. Write each asset into `getlayers.json` under `media[]`: `generationId`, `kind`, `credits`, `file`, `usedIn` (empty when it ended up unused) and `from` for a clip made from a still. For the website, fetch a model with `delivery: { quality: "1k" }`: a Draco-compressed GLB, loaded with GLTFLoader + DRACOLoader.

## Rules that save a reshoot

- **The reference carries IDENTITY only.** It says what the product or the person looks like and nothing else. Every prompt names its OWN setting, angle, distance and light in words ("the same machine from above on a slate counter, cool window light from the left"), so the reference's composition does not leak into the new frame. A prompt that says only "the same machine in the kitchen" returns the reference again.
- **One grade across the set, not one picture.** Repeat the grade words from the committed Style in every prompt: the palette, the contrast, the grain, the colour temperature. Vary everything the shot plan lists.
- **Frame for the slot.** Pick the model ratio closest to the slot. When the slot will still crop the picture, compose for the crop: keep the subject inside the band that survives, leave air where the picture is cut, and say so in the prompt ("shown as a 2.6:1 band: keep the machine inside the middle third of the height, plain wall above and below").
- **First frame in the clip's target aspect ratio, already composed for the crop.** A 16:9 clip needs a 16:9 still, and a mismatched frame comes back with black bars. A clip cannot be re-framed afterwards: what the first frame cuts off, every frame cuts off.
- **Every image prompt ends with "no text, no logo, no watermark".** Models write the brand name into the picture, and the page then shows the wordmark twice.
- **Report plainly:** what was made, what it cost against what was agreed, where each file was saved and which slot it fills, and any picture that ended up unused. No raw JSON, no ids.
