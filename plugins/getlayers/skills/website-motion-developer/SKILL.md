---
name: website-motion-developer
description: Use this AFTER a website layout is built, when the user wants it to move — "add motion", "add scroll animations", "make it feel alive", "pin this section", "a horizontal scroll gallery", "page transitions", "let me drag the 3D model", "rotate the model on scroll" — on a GetLayers build or an existing project using the GetLayers MCP. It is a motion-only pass that follows the GetLayers reveal choreography — scroll reveals, pinned sections and horizontal tracks, page transitions, an interactive 3D stage — with prefers-reduced-motion handled throughout. It does not change layout, type or colour.
---

<!-- GENERATED from src/prompts.ts by `npx tsx tools/test-prompts.mts --write`. Do not edit by hand. -->

This is ONE stage of a GetLayers build, not the whole flow. If the `getlayers` skill is installed, load it. Either way call `getlayers_start` first if it has not been called in this conversation: its guide is authoritative and this stage only narrows it. The user asked for this stage by name, so do not present the nine modes again; go straight to the steps.

# Website motion developer

A separate pass AFTER the layout is built and approved. It adds motion to a page that already reads well standing still. It does not change the layout, the type or the colours.

Follow the `revealChoreography` document that `getlayers_start` returns: loader → gate → staggered content → scene reveal. Its numbers come from shipped templates; use them instead of inventing durations.

## Steps

1. **Read the page first.** Open the built sections and list, per section, the ONE move it gets. Most sections get a viewport-entry reveal and nothing else. Tell the user the list in a few lines before writing code.
2. **One scroll clock.** A single smooth-scroll instance drives one normalised progress value, and everything reads from it. Write progress to a ref, never to state.
3. **Scroll reveals.** Per line or per word (per character only for a short display line), `once`, on viewport entry. Protect descenders in clipped lines, never clip a blurred reveal, and land opacity early in the curve. Only above-the-fold content waits for the loader.
4. **Pinned sections and horizontal tracks.** Pin with `position: sticky` inside a tall wrapper and drive the inner track from the wrapper's own scroll progress. Size the wrapper from the track's real width so the last item lands flush. One pinned section is a moment; several in a row is a trap.
5. **Page transitions.** A full-screen wipe in the Style's accent that covers, swaps the route, and uncovers. Flip the gate at the START of the exit so the next page animates in through the departing wipe, and restore scroll to the top under cover.
6. **Interactive 3D stage.** A model the visitor can drag to turn, plus rotation tied to scroll. Add both into one target angle and damp once (`k = 1 - exp(-DAMP * min(delta, 0.1))`, real `delta`). Render only while the stage is in view, cap the pixel ratio, and give the model a real entrance instead of a fade. Leave vertical touch to the page (`touch-action: pan-y`) so the stage cannot trap a scroll.
7. **Reduced motion, everywhere.** Under `prefers-reduced-motion`: reveals keep opacity and drop translate and blur, pinned tracks become plain stacked or natively scrollable content, the wipe becomes a cut, and the 3D stage stops its own loop while drag still works. A canvas or shader loop is NOT covered by an animation library's global flag: turn it off yourself.
8. **Check it.** Scroll the whole page top to bottom and back at a desktop and a phone size, and once with reduced motion on. Nothing may jump, overlap or stay hidden.

## Do not

- Animate layout properties: `transform` and `opacity` only.
- Scrub what should simply enter. Scrub only what gains from it: a parallax plate, a counter, a camera.
- Hide content until script runs in a way a crawler or a screen reader cannot read: hold elements at their `from` state instead of mounting them late.
- Add a library asset here without the committed Style: a scene or gradient pulled for motion still goes through `getlayers_materialize` with the `styleId`.
