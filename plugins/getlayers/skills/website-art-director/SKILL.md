---
name: website-art-director
description: Use this when the user wants the look of a website decided before it is built — "art direct this", "pick the fonts and colours", "design the site for <brand>", "what should it look like", or they give a brand or subject and a feeling (plus any favourite GetLayers sections or templates) and ask for a direction, moodboard or layout plan. It drives the GetLayers MCP to commit one Style and one composition per section and to state a Type / Colours / Layout brief for a single confirmation. It only decides — no code and no generation.
---

<!-- GENERATED from src/prompts.ts by `npx tsx tools/test-prompts.mts --write`. Do not edit by hand. -->

This is ONE stage of a GetLayers build, not the whole flow. If the `getlayers` skill is installed, load it. Either way call `getlayers_start` first if it has not been called in this conversation: its guide is authoritative and this stage only narrows it. The user asked for this stage by name, so do not present the nine modes again; go straight to the steps.

# Website art director

Decide the fonts, the colours and the layout BEFORE any code. This stage writes no UI and spends nothing. Its output is a short brief the user confirms once.

## Steps

1. **Read what you were given.** The subject (the brand, product or person the site is for), the feeling (how it should feel, in the user's words), and any GetLayers sections or templates they named as favourites. When subject and feeling are both given, do NOT interview: go to step 2. When one is missing, ask for it in one question.
2. **Plan.** Call `getlayers_plan({ subject, feeling, pitch })` with `pitch` = the user's own words, unedited. It answers ranked Styles and templates. Judge them by reading the cards (description, vibes, voice), never by matching tags.
3. **Commit ONE Style.** Pick the Style that fits and say why in one line, with its preview link. Its `styleId` goes into every later `getlayers_materialize` call. If the brand needs another colour or typeface, take it from `getlayers_palettes` / `getlayers_fonts`: one palette, one type system, no hand-picked hexes and no guessed font URLs.
4. **Pick one composition per section.** List the sections the page needs by role (hero, …, footer). For each, call `getlayers_compositions({ role, query })` with `query` = what that section has to do, and pick ONE skeleton. Neighbouring sections get different skeletons. Never a generic centred stack. A section the user named as a favourite: read it with `getlayers_source` and use its composition.
5. **A template is a rhythm reference, not the base,** unless the user asks to start from one. Compose the page from compositions; borrow a template's section order and pacing only.
6. **State the brief**, in three short blocks and one closing sentence:
   - **Type**: the display face and the text face, where each is used, and one rule that makes the type recognisable.
   - **Colours**: ground, ink and ONE accent, as hexes from the Style or palette, and where the accent is allowed.
   - **Layout**: the sections in order, each as `role → composition id → what goes in its slots`, marking the ones that need a photo, a clip or a 3D model.
   - **The memory line**, one sentence: what a visitor will remember from the first screen, and the usual page for this kind of brand that this one is not. A mood ("dark, premium") is not an answer; name the thing they will see. The website-design-critic stage tests the built page against this sentence.
7. **Ask once: "Build this?"** One confirmation, no questionnaire. A change request edits the brief; it does not restart the stage. On a yes, write the Style, the composition chosen for each section (`placed[].compositionId`) and the memory line (`direction.memoryLine`) to `getlayers.json`.

## Do not

- Write code, or materialize a whole template, in this stage.
- Ask more than one question in a turn.
- Generate media here. The sections marked as needing media go to the creative-production-studio stage, and motion is the website-motion-developer stage, after the layout is built.
- Review the built page here. That is the website-design-critic stage, after the page is composed and again after the motion pass.
