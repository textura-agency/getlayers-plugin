---
name: getlayers
description: Use this WHENEVER the user wants to build or design something with GetLayers — a website or landing page, a custom 3D scene, a video background, or adding motion/3D to an existing project — or to rebuild something they favourited or saved on getlayers.ai — or to build the site from a GetLayers template they edited in Figma — or to make an effect with the getlayers.ai AI design tools (animated text, a logo in 3D, an orb, ASCII video, …) — or whenever they mention GetLayers, "getlayers", or the getlayers MCP. It drives the GetLayers MCP through its correct end-to-end flow so the result actually uses the library (real templates, scenes, compositions) instead of generic output. Load it BEFORE calling any getlayers_* tool.
---

# Driving the GetLayers MCP

GetLayers is an MCP server for building immersive, design-led web experiences. It
only produces great results if you follow its flow. The failure mode this skill
prevents: jumping straight to writing generic code, skipping the library.

## Step 0 — ALWAYS call `getlayers_start` first

Before you discuss layouts, pick assets, or write a line of UI, call
`getlayers_start`. It returns the nine things GetLayers can do plus the guide,
vocabulary, and environment info. Do this even if the user's request seems obvious.

Then read the request. There are two openings, and the first always wins.

**The mood fast path — check it first. It is the ONE exception to presenting the
nine modes, whatever any other text says about presenting them.** If the brief already names a SUBJECT (what
the site is for) and a FEELING (how it should feel) — even two sentences, e.g. "Build
a site for ORBITA, a chrome outerwear label. Make it feel like a late-night fashion
film: cold, cinematic, a little dangerous." — do NOT present the nine modes and do NOT
interview. Call `getlayers_plan({ subject, feeling, pitch })` with the user's own
words, not your paraphrase. State the direction back in ONE short paragraph: the
Style, the type, the colours, the section list with the skeleton chosen for each, what
will be generated, and that its cost is quoted before any spend. Close it with one
sentence, the memory line: what a visitor will remember from the first screen, and the
usual page for this kind of brand that this one is not. For a product or a
brand, the same message proposes the visuals and asks the cost question (see the
non-negotiables). Then proceed unless
they object — do not wait for an answer. One checkpoint, not a questionnaire. The only
explicit yes a build needs is the generation cost.

Why this works: every Style, composition, scene and section in the library is
described by the feeling it gives. The user's adjectives are the query — pass them
through untouched to `getlayers_plan`, `getlayers_search` and
`getlayers_compositions({ role, query })`.

Every other request (no fast-path brief): present the nine capabilities **in your own words**, as
"here's what I can build for you" — NOT as a list of tool names — pick the matching
mode and follow its `flow`. Ask which mode only if genuinely ambiguous.

## The four stages of a site build

A site is built in four stages. Each has its own skill (and MCP prompt of the same
name) — use it for its stage when the client offers it. The order is 1, 2, 4, 3, 4:
the critic looks at the composed page before motion, and again after it.

1. **Art direction — `website-art-director`.** `getlayers_plan` → the Style, type and
   colours → a skeleton per section from `getlayers_compositions` → the direction
   stated back to the user.
2. **Production — `creative-production-studio`.** The plan's `assetsToGenerate` shot
   list: stills, clips, a 3D model. For a product or a brand it is proposed in the
   direction statement, not after the build. Quoted and confirmed before any spend.
   Before any prompt it writes a SHOT PLAN from the plan's `frames` rows (one row
   per picture: `distance`, `angle`, `setting`, `light`, `inFrame`, `state`) and its
   `assetsToGenerate.variety` rules: each
   shot differs in distance, angle, setting or surface, light, subject and state; no
   two share distance, angle and setting; the product is the hero of at most about a
   third of the frames; at least one frame has no product; every picture is used
   once. The reference still carries identity only — every prompt names its own
   setting, angle and light — and one grade runs across the set. Each shot is framed
   for its slot: read the chosen skeleton's media slot (`mediaSlot` on a plan
   candidate is a hint; the full slot is in the composition record), pick the model
   ratio closest to it (clip models make 16:9 or 9:16), compose for the crop and say so in the
   prompt; the first still of a slot is placed in the layout and looked at before a
   clip is made from it. After three stills, lay them side by side and check they
   are three different pictures before spending on the rest.
3. **Motion — `website-motion-developer`.** After the layout stands: build the plan's
   `motion` list, with reduced motion for each item. It follows the brief's energy — a
   calm brief gets soft reveals, at most one pin, no page wipe and a quiet loader or
   none; the full kit (pinned tracks, a 3D stage, the wipe) is for lively briefs. Do
   not add everything the choreography guide describes.
4. **The look — `website-design-critic`.** A separate pass on the built page, once
   after it is composed and again after motion. Pictures at 390 and 1440 wide (a
   client that cannot render says so and labels the review "unseen"); write down what
   you see BEFORE re-reading the direction; then check, in order, the first screen
   against the memory line, each section against its skeleton, the Style contract,
   the plan's `refuse` list, the type with the copy in, and the structure with the
   copy stripped. It returns one word — ship, fix or rebuild — at most eight fixes,
   most damaging first, and one "keep" line. Nothing changes until the list is
   agreed; after the fixes each is scored resolved / partial / open, with no new
   hunt. Run it in a fresh subagent where there is one, given only the pictures,
   `getlayers.json` and the Style contract. It never changes a Style token.
   A seventh check is the pictures as a set: one picture repeated, near-duplicate
   frames, a picture used twice.
   **The second run must see the page a person sees**: a normal browser user agent,
   motion on, clips playing, scrolled through with frames mid-scroll and inside
   pinned sections, plus the rest form. A headless browser is often served a robot
   form (every reveal finished, no clips, no loader) — the starter does this for
   `HeadlessChrome`. The second run also checks hover, focus and form states.
   On the starter it reads `package.json` first and uses the project's own checks,
   the ones that exist: `verify`, `qa:axe`, `qa:motion`, and `qa:resize` when there
   is a scene are in a fresh clone; `qa:shot` and `qa:layout` are not, so use them
   when present and otherwise take the pictures with the client's own browser and
   measure overflow by script (`document.documentElement.scrollWidth >
   document.documentElement.clientWidth` at 390 and 1440). Ignore `verify` WARNs in
   files the build did not touch. `getlayers_check` either way, for drift from the
   Style.

## The nine modes (route to one)

1. **Build a website from scratch** — default to BUILD UNIQUE: compose section by
   section from `getlayers_compositions`, one skeleton per role, drawn from different
   origins. Every page is compositions + a Style + assets. The plan's `templates` are
   rhythm references (section order, pacing) — do not materialize one to re-skin.
   Take the template path only when the user asks for a template, names one or wants
   to browse them; then re-skin it AND offer to swap any section's composition
   (`recomposeOptions`).
2. **Design a unique 3D scene** — use `getlayers_scene_lab`; synthesise a new scene
   from references, don't just pull one.
3. **Browse & pull an asset** — `getlayers_search` / `getlayers_browse` → materialize.
4. **Add a video background to their project** — search backgrounds, wire the closest in.
5. **Add motion & 3D to an existing project** — READ their code first, then propose.
6. **Rebuild something they saved on getlayers.ai** — `getlayers_my_favourites` →
   confirm the item → `getlayers_reproduce({ ref })`. Reproduce 1:1, don't redesign.
7. **Build the site from a template they edited in Figma** — read the frame with the
   Figma MCP → `getlayers_figma_match` → materialize that template → port only their edits.
8. **Make an effect with the AI design tools** — `getlayers_tools` → pick a preset →
   `getlayers_tool_look` (with `changes`) → follow the returned prompt verbatim.
9. **Generate images, video and 3D models with AI** — in this order:
   `getlayers_generation_models` (pictures, clips and `models3d`) → `getlayers_generate` with
   `dryRun: true` and the real settings, references and frames (the list prices defaults only;
   the dry run answers what the run will hold and starts nothing) → tell the user the model,
   the settings and the cost, and get a yes (it spends their credits) →
   `getlayers_generation_upload` only for a file of theirs (PUT the bytes, keep the `key`; a
   finished picture goes in by its generation id instead: a clip's `frames[].fromImageRun` or
   `references.imageRuns`, a picture's `referenceRuns`) →
   `getlayers_generate` (pictures, clips) or `getlayers_generate_model` (3D: text → 3D, or
   image → 3D from `imageKeys` / `fromImageRuns`), each with `expectedCredits` = the agreed cost
   (if it now costs more, nothing starts) and a new `requestKey` (on a failure or timeout retry with the SAME key) → poll
   `getlayers_generation_status` / `getlayers_model_status` after `pollAfterSeconds` until
   done → show the user the result (the picture, the poster, the model's `thumbnailUrl`) and
   download each `url` at once (links expire). To stop pictures or clips that have not
   started: `getlayers_generation_cancel` (a 3D model can't be cancelled).
   Generation rules: quote and confirm before ANY spend (`dryRun: true` first, then
   `expectedCredits`, for pictures, clips and 3D alike), and before a batch or a clip over 5 s
   make one cheap test first.
   Ask at most one question per turn; when the user names no model, pick the cheapest
   `creditsAtDefaults` that fits. Never invent ids or model names — only what the tools
   returned. Image → video prompts describe the MOTION, not the picture again. Poll with
   `waitSeconds: 30–45` instead of calling again and again. Deliver `preview` + `summary`
   (not raw JSON or ids), in the user's language. Not enough credits: tell them the balance
   and the top-up link the tool gives; never buy anything for them.
   **3D models:** read `references/3d-models.md` first (not installed beside this file? it is at
   https://storage.getlayers.ai/skill/getlayers/references/3d-models.md). The workflow is
   **generate → (texture) → (remesh) → deliver**, each step a new version of the same model:
   `getlayers_generate_model` (ask for photos first — ideally 3 views: front / side / back, up to 4;
   image → 3D gives far better geometry and texture than text → 3D, which is the fallback) →
   `getlayers_texture_model` when it is bare or they want a new look (a description, OR 1 style
   picture, OR 2–4 views of the object, front first) → `getlayers_remesh_model` when it must be
   lighter or cleaner (3000 / 10000 / 30000 / 100000 faces, quads or triangles) → deliver. A model
   they already have (made earlier, uploaded in the Studio): `getlayers_my_models` lists it and its
   `versionId`s, and fetches any version as a file. Every paid step is quoted with `dryRun: true`,
   confirmed with them, then started with `expectedCredits` and a NEW `requestKey`, and polled with
   `getlayers_model_status` (`waitSeconds: 45`) until done. Ask where the model is going (their
   website, a GetLayers scene, or a download) and fetch the matching copy: for a website
   `delivery: { quality: "1k" }` (compressed GLB, loaded with GLTFLoader + DRACOLoader); for a
   scene or a download, the master `model.url`.
   **Upscale a picture or a clip** (a low-res photo for a retina hero, a clip to 4K):
   `getlayers_generation_models({ media: "upscale" })` → pick an upscaler and settings
   (pictures 2× / 4×; clips up to 4K, optional interpolation) → the source is a Studio result
   (`generationId`, e.g. a `getlayers_generate` run) or their file (`getlayers_generation_upload` with `purpose: "upscale"`
   → `uploadKey`; clips up to 200 MB — over 90 MB it answers `parts` and a `script` to run) → `getlayers_upscale({ …, dryRun: true })` (the price depends on the file's
   size) → tell them the credits and get a yes → `getlayers_upscale` again with the returned
   `generationId`, `expectedCredits` and a NEW `requestKey` → `getlayers_generation_status`
   (`waitSeconds`) until done → download the `url`.
   **Remove the background** (a product shot or a portrait cut out for a hero, a logo on white):
   `getlayers_generation_models({ media: "remove_background" })` → the model, its settings and the
   colours → pictures only, 1–10 a call; each source is a Studio picture (`generationId`) or their file
   (`getlayers_generation_upload` → `uploadKey`) → `getlayers_remove_background({ sources, background,
   dryRun: true })` — `background` is `"transparent"` (default, real alpha), a preset colour
   (`"white"`, `"black"`, …) or `"#rrggbb"`, baked into the PNG → tell them the total credits and get a
   yes → call again with the returned `sources`, the same `background`, `expectedCredits` (the total)
   and a NEW `requestKey` →
   `getlayers_generation_status({ media: "image", ids })` until done → download each PNG.

## Non-negotiables (this is where agents go wrong)

- **Search by feeling; never strict-filter.** Selection is not tag-matching. Use
  `getlayers_search` with the user's own words — feeling words rank ("cold,
  cinematic, a little dangerous") — or `getlayers_explore` for the whole library, and
  JUDGE fit by reading descriptions and vibes. A "wrong tag" never rules an asset out.
- **Compositions are the layout layer under everything — use them.** A page is
  compositions (skeletons) + a Style + assets. Building a section unique? Call
  `getlayers_compositions` (by role, with `query` = the feeling), pick a skeleton, pour
  the Style + assets in — NEVER a generic centered stack (the single most common
  failure). Extending a
  template? Its sections come with a `composition` and `recomposeOptions` — offer to
  swap a section's layout for another of the same role while keeping Style + content.
- **Establish the environment before materializing.** Recommend the starter, set up
  as a FRESH project: clone `https://github.com/textura-agency/next16-claude-starter`,
  remove its git connection and init a new one (`git clone <repo> my-site && rm -rf
  my-site/.git && git -C my-site init`). Read its obsidian/ vault first (single source
  of truth — README is the map; hard rules in obsidian/workflows/ai-agent-guide.md).
  Default install: `yarn install` (Node 20.19 or newer — the starter's `engines`;
  its README recommends 22.13+ or 24 LTS and its `.nvmrc` pins 24), copy
  `.env.example` to `.env`, then `yarn dev`. If they're in their own project instead, read its conventions and adapt
  our source (it's portable single-HTML) to their stack.
- **Commit ONE Style, early.** Pass its `styleId` to every `getlayers_materialize`
  call so scenes come back pre-tinted. Everything inherits it — that shared Style
  is what makes a page cohere. Choose it by reading: the plan returns 8 Style cards
  and their order is only a word match, so read the descriptions, take the one that
  feels like the brief (the first is just the default) and state the choice.
  `getlayers_materialize({ id: <styleId> })` returns the tokens for any Style,
  including one found with `getlayers_search`.
- **Keep the Style's structure; the brand moves only three hues.** Type pairing,
  scale, spacing, treatment and the Style's contract rules stay. The ground, ink and
  accent may move to the brand's colours. A Style whose contract has no accent gets
  none. A composition's slot note that names a type treatment or an accent yields to
  the Style's contract.
- **Tint scenes through CONFIG, never the shader.** `materialize` hands you a `tint`
  map; apply it to the scene's CONFIG. Editing shader colour produces garbage. The
  map is a starting point: keep the asset's own contract, give the accent a small
  stop or none, and look at the result on a phone.
- **Re-dress to match, don't clash.** Colour and type are portable, first-class
  supplies. To make a pulled scene/section fit the site — or shift a part to a new
  mood — call `getlayers_palettes` (colour ramps that resolve the four palette
  roles) and `getlayers_fonts` (typefaces with the exact CSS stack + Google/
  Fontshare load URL). Re-tint by passing `paletteId` to `getlayers_materialize`
  (it overrides the Style's colour but keeps its tokens/type); re-type by passing
  `fontId`. Hold the line: ONE palette per surface, ONE type system per site;
  high-contrast serif displays are headline-only. Never hand-pick raw hexes or
  guess a Google Fonts URL when a palette/font entry already carries it.
- **Show previews via the site.** Every card carries a `preview` link
  (`getlayers.ai/?layer=<id>`) — share it so the user watches the asset ON the site.
  Do NOT hand out or embed the watermarked public media; the site link is the preview.
- **Backgrounds ship at full quality.** `getlayers_materialize` on a background returns
  `download.video` (4K) + `download.poster` (2K) as short-lived signed links — DOWNLOAD
  them and save into the project (e.g. `public/`), then wire a full-bleed muted looping
  autoplay `<video>` with the poster. Never hotlink `storage.getlayers.ai` (watermarked).
- **Interview only when the brief is missing something.** A website brief with a
  subject and a feeling takes the mood fast path above — no questions. With no subject
  or no feeling at all, ask for exactly what is missing in one or two questions; the
  five axes (dimensionality, mood, tone, motionEnergy, density) are ranking hints, not
  a questionnaire. A 3D scene (mode 2) is different: explicitly ask for
  **picture/video references** first; they beat adjectives.
- **For a product or a brand, push toward visuals — up front.** Strong product sites
  show the product and the people who use it, so generating them is the recommended
  path (`assetsToGenerate` carries `recommended: true` and a `why`; for an object
  product: the product itself, people using it, a context / lifestyle still). In the
  SAME message as the direction: the shot list, "do you have your own product
  photos?" (theirs come first), and the cost question. Never build a placeholder site
  first and offer generation afterwards. Start the layout while they answer. For a
  software or portfolio site visuals are offered in one line, not pushed.
- **Generation always needs a yes on cost.** Nothing above waives it. Prices come only
  from `getlayers_generation_models`; quote the models and the total against the
  balance, get an explicit yes, then generate. That list prices each model at its
  defaults — a higher quality and a reference image raise the price — so quote each
  KIND of run with `getlayers_generate` `dryRun: true` at its real settings and with
  its reference or frame attached, add it up, tell the user, and start each run with
  `expectedCredits`. A by-id reference is checked only when the run starts; a
  reference clip is quoted at the model's longest length. The agreed total is a
  ceiling: never let the spend pass it. On a no, follow the plan's
  `assetsToGenerate.ifNoGeneration`, starting with their own photos: then library
  Gradients / Backgrounds / Scenes for atmosphere and type-led skeletons where a
  picture was planned. A product stage with no product picture is swapped for another
  skeleton, or the user is asked for a photo. A placeholder is labelled, temporary,
  and listed in your final message if any remain — never shipped silently.
- **A Gradient behind copy is not "delete the `ui-` elements".** The render loop
  writes to `#ui-fps`. Follow the build guide's "A Gradient behind copy" recipe:
  keep the canvas and the script up to `/* ====== UI ====== */`, remove the panel, its
  script and the fps lines, size to the canvas instead of the window, and never copy
  the file's `html, body { overflow: hidden }`.
- **Anything can be a reference.** If the user names a GetLayers asset — "use
  <template/section/scene> like X" — pull it with `getlayers_source` (or its card),
  study its composition / technique / CONFIG, and apply that to what you build. This
  works across types: a template as a reference for a section, a scene for a mood, etc.
- **Keep state.** Read `getlayers.json` before each section, write it after, so a
  long build doesn't drift from what was chosen. Besides the Style it records the
  composition chosen for each section (`placed[].compositionId`), every generated
  asset (`media[]`: `generationId`, `kind`, `credits`, `file`, `usedIn`, `from`), the
  memory line (`direction.memoryLine`) and each critic run (`critic[]`) — the critic
  works from this file; `getlayers_state_schema` has the fields.
- **The refuse list.** The plan returns `refuse`. Unless the chosen skeleton's slots
  or the Style's contract ask for it by name, do not build: a small tracked label
  above a heading; 01 / 02 / 03 on things that are not steps; three or more equal
  cards of icon + title + sentence; gradient-filled text; a glow or a blur no slot
  calls for; emoji or arrows standing in for icons; one word of a headline in another
  colour or in italic. A skeleton's own label is allowed ONCE, where its record draws
  it, not repeated on every section. A skeleton's decorative ghost text (a giant
  near-transparent wordmark) is decoration: mark it `aria-hidden`, or raise it to
  readable contrast if it is the only wordmark.

## Mode-specific reminders

- **Scene Lab (mode 2):** call `getlayers_scene_lab` with the user's description
  (and any of our scene ids they like / images they attach). It returns reference
  scenes + the authoring guide. Build an ORIGINAL scene — inspired by, never copied.
- **Existing project (modes 4 & 5):** READ their actual code, styles, and content
  FIRST. Propose specific decisions, then pull from the library. Do not build blind.
- **Saved on getlayers.ai (mode 6):** when the user says "my favourite / the one I
  hearted / my saved gradient / the orb I made", call `getlayers_my_favourites`
  (filter with `type` asset|look|tool, `kind`, or `query`), show the matches by name and
  let them CONFIRM which — never guess between two similar looks. Then
  `getlayers_reproduce` with that item's `ref` exactly as returned. It dispatches by what
  the item is:
  - `asset` (a heart) → the same payload as `getlayers_materialize` (a hearted roll adds
    `reproduce.rollConfig` to merge over CONFIG). A Next template still needs `target`.
  - `look` (their tuned gradient/scene) → the asset's source plus `savedLook.config`:
    MERGE it over the CONFIG block (after `savedLook.rollConfig` when present). Never edit
    the shader; do NOT tint or apply a Style palette over it — its colours ARE the look.
  - `tool` (a look saved in an /ai-design tool) → `prompt`: follow it EXACTLY, it rebuilds
    the look 1:1; adapt only the integration to their stack. Files they uploaded into
    the tool come back in `media` (signed URLs, ~1 h) — download them into the project's
    static assets, never hot-link. Only uploaded media `notes` names that is NOT in
    `media` is theirs to supply — ask for the file.
  An item with `unavailable`, or an error naming an unknown kind, cannot be reproduced —
  tell the user plainly. Asset and look reproduces spend one materialize from the quota;
  listing and tool looks are free. These tools need the hosted MCP (a signed-in account);
  the local stdio server can only reproduce `asset:` refs.
- **From Figma (mode 7):** needs the official Figma MCP connected too. Read the frame:
  its top-level name (the GetLayers plugin names it `"<Template> · design"`), its direct
  child frames top to bottom with width + height, and a screenshot. Pass the name and
  blocks to `getlayers_figma_match`. `match.confident: false` → show the preview link and
  confirm; `match.figmaData: false` → it IS that template, but there are no blocks to
  pair: materialize it and diff the frame against the preview by eye; `match: null` →
  ask which template it began as, or build it fresh. Then
  `getlayers_materialize` the template — that is the base, never the screenshot. Pair
  blocks with code sections via `blockMap` (by order, or partial — confirm each pair by
  reading the content against the section `label`), DIFF against the original, and
  port ONLY what changed: copy, colours and fonts through the token file, swapped images
  exported from Figma into the project (never hotlinked), added / removed / reordered
  blocks. Keep motion and 3D — Figma cannot show them, so their absence in the frame is
  not an edit. End with a per-section list of what you changed.
- **AI design tools (mode 8):** for an EFFECT, not a page. `getlayers_tools` with no
  args lists the live tools and what each `makes`; with `kind` + `query` it ranks that
  tool's presets. `getlayers_tool_look({ kind, preset })` returns the preset's `config`
  and its build `prompt`; call it again with `changes` that set only keys from that
  `config` (objects merge, values replace). Keys in `ignored` were NOT applied. Follow
  `prompt` VERBATIM — it is the tool's own build spec. Their own media (images, video,
  artwork) named in `notes` is theirs to supply — ask; for SVG to 3D pass their SVG as
  `changes.customMarkup`. Free. A look they already SAVED is mode 6, not this.
- **Templates: what `materialize` returns depends on the TARGET you pass.**
  - `target: 'starter' | 'next'` on a Next template → **the real Next tree**, not HTML.
    `build.manifest` explains the page, `build.editPoints` are the files to edit, and
    `getlayers_source(id, file)` pulls them. Pull only what you edit, never the whole
    tree. Handing a Next user the portable HTML makes them translate React back into
    React — so we don't.
    **Taking the WHOLE template? Use `downloadProject`.** The tree payload carries a
    signed link to the entire project as one `.zip` — every source file plus `public/`
    media already inside, so `mediaAssets` needs no separate download. It extracts to
    ONE top-level folder named for the template, so unzip it NEXT TO the project, not
    over it, then move what you want; don't copy its `.claude/settings.json`,
    `.cursorrules` or `.gitignore` over an existing project's. It also ships an
    `obsidian/` vault documenting that project's architecture and design system —
    read it before re-skinning. Then install (node_modules isn't shipped).
    **The zip is capped at 10 different templates per day** — it's the fast lane, not
    the browsing lane. Re-taking one you already took today is free. If you see
    `downloadProjectUnavailable` instead, the cap is spent: nothing is lost, take the
    template the per-file way below (same code, just fetched as you go). So spend the
    zip on templates the user has actually committed to, and use the per-file route to
    look around. Prefer per-file anyway when they want a *piece* of the template.
    **`build.mediaAssets` is separate and mandatory when you did NOT take the zip:** the
    `.glb`/`.mp4`/point-cloud files the page loads at runtime. They are binary, so
    they are never in context — run `build.mediaDownload` (ready-to-run curl lines)
    or fetch each `download` link yourself, saving to the same tree-relative `file`
    path. Then verify each file is `bytes` long: an expired link (they last ~1 h)
    writes a short error page under a `.mp4` name, and the only symptom is a blank
    canvas at the end. Re-materialize for fresh links rather than substituting your
    own asset. If you can't write files in this environment, say so and list what the
    user must download — never report the build done with the media missing.
  - `target: 'react' | 'other'`, or ANY target on a non-Next template (vite/static) →
    the **portable single-HTML master**, to translate into their stack.
  So establish the target BEFORE you materialize; it changes the deliverable.
  - **If you don't know their stack, OMIT `target`.** On a Next-stack template
    materialize returns `needs: 'target'` — the two options phrased for a human —
    rather than guessing. It costs no quota. Put the choice to the user, then call
    again with `target` set. Better still: if there's a project on disk, read it
    first (`next.config.*` or a `next` dep ⇒ `target: 'next'`) and don't ask at all.
  Re-skin by editing the token file + scene tint; preserve motion and composition.
- **Every build gets the reveal choreography by default.** `getlayers_start` returns
  `revealChoreography` — the house rules for loader → gate → staggered content →
  scene reveal, harvested from the real templates. Follow it unless the user asks to
  simplify. The short version: an immersive loader; content gated until it completes;
  text/images/scroll revealing in sequence, not just appearing; a 3D scene entering
  with a real entrance. Loader Sections (`role: "loader"`) are browsable and swappable
  like any other Section.
- **A template's heavy media is referenced, not embedded.** Video, 3D models and
  large textures live at `https://storage.getlayers.ai/templates/<id>/…` and appear
  in the portable as ordinary URLs (small assets are still inlined). **DOWNLOAD those
  files into the user's project** — e.g. `public/` — and repoint the markup at the
  local copies. Do not ship a production site that hotlinks our bucket. If the user
  wants the maximum-quality master of a video that is also a catalog Background,
  `materialize` that Background: the public copy is a downscaled template-grade
  encode, and the un-watermarked 4K master only comes through the signed download.

## The shape of a good session

A site brief with a subject and a feeling: call start → `getlayers_plan` with their
words → state the direction in one paragraph → establish environment → commit the
Style, write getlayers.json → compose section by section from compositions → quote
and confirm the generated media, then produce it from a varied shot plan framed for
the slots → the design critic (look at 390 and 1440, agree the list, fix) → the
motion pass → the design critic again, on the page as a person sees it (fix, score
each fix, hand over). The nine modes are not presented on this path.

Anything else: call start → present the nine modes → route → ask only for what is
missing → follow the mode's flow.

Never skip start; never skip compositions; never fall back to generic; never spend
credits without a yes; never hand over a page nobody looked at.
