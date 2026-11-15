# 3D models — getting a good one, and getting it onto the page

Read this before `getlayers_generate_model`, `getlayers_texture_model` or
`getlayers_remesh_model`, and again when a model is done.

## 0. The workflow

**generate → (texture) → (remesh) → deliver.** Each step makes a NEW version of
the same model in their Studio library; the old versions stay, so nothing is
lost by trying a texture or a lighter mesh.

| Step | Tool | When |
|---|---|---|
| Make it | `getlayers_generate_model` | always first, unless they already have the model |
| Find one they have | `getlayers_my_models` | a model made earlier, in the Studio or another conversation, or uploaded there |
| Texture it | `getlayers_texture_model` | it came out bare (`textured: false`), or they want a new look |
| Remesh it | `getlayers_remesh_model` | it is too heavy for the page, or they want quads to edit it |
| Deliver it | `getlayers_model_status` / `getlayers_my_models` with `delivery` | section 2 below |

The id every edit takes is a **`versionId`**: `model.versionId` from
`getlayers_model_status` once a run is done, or one from `getlayers_my_models`
(usually the model's `latestVersionId`). Never invent one.

### Every paid step, the same way

1. Call the tool with `dryRun: true` (and every other input it will run with).
   Nothing starts. You get `quote.credits`, their `balance` and `enough`.
2. Tell them in one line what it does and what it costs ("Texturing the chair
   from your photo costs 100 credits — you have 5,900. Go ahead?") and wait for
   a yes. Not enough credits: say so and give the top-up link the tool returns;
   never buy for them.
3. Call again without `dryRun`, with the same inputs, `expectedCredits` = the
   quoted number and a NEW random `requestKey`. A failure or timeout → retry with
   the SAME key: it never starts or charges twice. If the price went up, nothing
   starts and you get the new price: confirm again.
4. Poll `getlayers_model_status` with the returned `run.id` and
   `waitSeconds: 45` until `done` or `failed`. Never start it again while it
   runs; a started model can't be cancelled. A failed run gives its credits
   back: tell them `error.message` and offer another try (new `requestKey`).

`getlayers_generation_models({ media: "model" })` lists every price up front:
`models3d` for generating, `models3dEdits` for texture and remesh.

## 1. Ask for photos first

**Image → 3D beats text → 3D.** From a prompt the model invents the shape and
the texture; from photos it reconstructs the real object. Ask once, plainly:

> "Do you have photos of it? Three views work best — front, side and back — up
> to four. Plain background, the whole object in frame, even light."

- 1 photo → image → 3D. 2–4 photos of the SAME object → multi-view, better
  geometry and the back side is not guessed.
- Each photo: `getlayers_generation_upload` (PNG, JPEG or WebP), PUT the bytes,
  pass the keys together in `imageKeys`. A picture they just generated with
  `getlayers_generate` can go straight in via `fromImageRuns`.
- No photos → text → 3D. Describe ONE object, its material and shape, no scene:
  "a matte black ceramic coffee mug with a thick rounded handle".
- `textured: false` is cheaper, for a model they will give a material in code
  (or texture later with `getlayers_texture_model`). `character: true` for a
  person or creature, made in an A-pose.
- `textureResolution`: `2k` (default, right for the web), `8k` for print or
  extreme close-ups (dearer). `enablePbr: false` only if they want colour alone.
- Rigging and animation are not offered through the MCP; a character made with
  `character: true` is ready to rig in Blender or Mixamo.

## 1b. Texture a model — `getlayers_texture_model`

Pick ONE source of the look:

| They have / want | Pass | What happens |
|---|---|---|
| Words: "walnut with brass fittings" | `prompt` (material, colour, finish) | the look is painted from the description |
| A picture whose style it should take (a fabric, a painting, a mood shot) | 1 key in `imageKeys` (or 1 id in `fromImageRuns`) | the style comes from the picture; any `prompt` is ignored |
| Photos of THIS object | 2–4 keys, **front first**, then side / back | the texture matches the real object; any `prompt` is ignored |
| An untextured text → 3D model, nothing else | nothing | it is textured from its own original prompt (the most faithful) |

- Pictures are uploads (`getlayers_generation_upload` → `key`) or finished
  `getlayers_generate` picture runs (`fromImageRuns`): at most 4 in all.
- A texture goes on the model's geometry — a remeshed version keeps its new mesh.
  Passing a version that is itself a texture just restyles the same geometry.
- Up to 5 textures per model; past that, texture another model.
- The quote's `fromVersionId` says which version it really starts from.

## 1c. Remesh a model — `getlayers_remesh_model`

Rebuilds the mesh; the texture is kept. One flat price, whatever the count.

| `targetPolycount` | For |
|---|---|
| `3000` | background props, many models on one page, low-end phones |
| `10000` | a light hero model on mobile web |
| `30000` (default) | most web use |
| `100000` | detailed close-ups, product configurators on desktop |

`topology`: `quad` (default) — clean to edit in Blender or Maya; `triangle` —
what real-time engines draw, slightly lighter. Remesh before delivering a heavy
model to a website; for a download to edit, quads.

## 2. Ask where it is going

Before or right after it is made, ask one question: **"Where will you use it —
on your website, in a GetLayers scene, or just as a file?"** Then:

Ask `getlayers_model_status` (a run) or `getlayers_my_models` with the
`versionId` (any version they have) for the copy:

| Destination | Ask for | Why |
|---|---|---|
| Their website (three.js / R3F) | `delivery: { quality: "1k", geometry: "draco" }` | 1K WebP textures + Draco: a fraction of the master's size, loads fast on phones |
| A hero / product close-up | `delivery: { quality: "2k" }` | sharper textures, still compressed |
| GPU-heavy page, many models | `delivery: { quality: "1k", textureFormat: "ktx2", geometry: "meshopt" }` | textures stay compressed on the GPU |
| A GetLayers scene (Studio / `getlayers_scene_lab`) | nothing — the master `model.url` | the Studio compresses on export |
| Just a download (Blender, another tool) | nothing — the master `model.url` | full quality, plain GLB, no decoder needed |

What the options mean (say it in one line if they ask):

- **quality** `1k` / `2k` / `4k` — texture size. 1K is right for most web use.
- **textureFormat** `webp` (default, small), `avif` (smaller, newer browsers),
  `jpeg`, `ktx2` (GPU-compressed; needs `KTX2Loader`).
- **geometry** `draco` (default, smallest mesh; needs `DRACOLoader`),
  `meshopt` (fast to decode; needs `MeshoptDecoder`), `none` (plain).
- **simplify** `0.75` / `0.5` / `0.25` — keep that share of the triangles.

Compression shrinks the file a lot, but the page then needs the matching
decoder in its loader — the snippets below. Links expire after an hour:
download into the project (`public/models/…`) right away.

## 3. Loading it

three.js, Draco copy:

```js
import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js'
import { DRACOLoader } from 'three/examples/jsm/loaders/DRACOLoader.js'

const draco = new DRACOLoader().setDecoderPath('https://www.gstatic.com/draco/versioned/decoders/1.5.7/')
const loader = new GLTFLoader().setDRACOLoader(draco)
loader.load('/models/mug.glb', (gltf) => scene.add(gltf.scene))
```

Meshopt copy: `import { MeshoptDecoder } from 'three/examples/jsm/libs/meshopt_decoder.module.js'`
and `loader.setMeshoptDecoder(MeshoptDecoder)`.
KTX2 textures: `new KTX2Loader().setTranscoderPath('/basis/').detectSupport(renderer)`
and `loader.setKTX2Loader(ktx2)` (copy `three/examples/jsm/libs/basis/` to `public/basis/`).

React Three Fiber: `useGLTF('/models/mug.glb', true)` — the `true` turns on the
Draco decoder (drei).

Light it: a model from photos is lit by its own texture — give it soft
environment light (`RoomEnvironment` or a drei `<Environment preset="studio" />`)
rather than one hard light.
