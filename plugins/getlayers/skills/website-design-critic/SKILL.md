---
name: website-design-critic
description: Use this AFTER a website page is composed, and again after its motion pass, when the built page needs an honest second look before it ships — "review the design", "critique this page", "is it ready to ship", "what is wrong with it", "does it look generic", "check the typography" — on a GetLayers build or an existing project using the GetLayers MCP. It looks at the page at 390 and 1440 wide, writes down what it sees before re-reading the direction, checks the first screen, each section against its layout skeleton, the Style contract, the refuse list, the type and the pictures as a set, and after motion the page as a person sees it with its hover, focus and form states, then returns one word (ship, fix or rebuild) with at most eight ranked fixes and one thing to keep. It changes nothing until the list is agreed and never changes a Style token.
---

<!-- GENERATED from src/prompts.ts by `npx tsx tools/test-prompts.mts --write`. Do not edit by hand. -->

This is ONE stage of a GetLayers build, not the whole flow. If the `getlayers` skill is installed, load it. Either way call `getlayers_start` first if it has not been called in this conversation: its guide is authoritative and this stage only narrows it. The user asked for this stage by name, so do not present the nine modes again; go straight to the steps.

# Website design critic

A separate pass on a page that is ALREADY built. Run it once after the page is composed and its media is placed, and again after the motion pass. It looks, lists and ranks. **It changes nothing until the list is agreed with the user.**

Where the client has subagents, run this stage in a FRESH one, given only the pictures (the two full pages; on the second run the person-view frames as well), `getlayers.json` and the committed Style's contract. Whoever built the page reads their own intentions into it; a reader who was not there sees the page.

## Steps

1. **Find out what kind of project this is.** Read `package.json`. A `verify` script, `qa:*` scripts and a `tools/qa/` folder mean it was built on the GetLayers Next.js starter, which ships its own checks that nothing runs by default. Use them, as "On the starter" below says, instead of guessing. Any other stack, or plain HTML and CSS: the pictures come from whatever browser this client has, and the source goes to `getlayers_check`.
2. **Look at the page a person sees.** Open it at 390 wide and at 1440 wide and take a full-page picture of each. Which view you need depends on the run:
   - **First run (composition): the page at rest is enough.** Every reveal finished, nothing mid-way. Elsewhere than the starter, scroll to the bottom first so every reveal has landed.
   - **Second run (after motion): the PERSON view, and the rest form beside it.** A normal browser user agent, motion on, clips playing. Scroll the page top to bottom, capture frames mid-scroll, one of them inside each pinned section, and watch each clip play. A script-driven browser often announces itself as headless, and a site may answer that with a robot form: every reveal finished, no clips, the loader skipped. The starter does exactly this. A critic that saw only the robot form has judged motion it never saw, so say beside every picture which view it is.

   If this client cannot render a page, say so in the first line and label the whole review **"unseen"**. This is mandatory: a review read from code is a guess about the page, and the user must know which of the two they got.
3. **Write down what you see BEFORE re-reading the direction.** Three or four plain lines: what the first screen shows, where the eye goes first, what the page seems to be for. Only then open `getlayers.json` (the Style, `placed[].compositionId`, `media[]` with where each file is used, `direction.memoryLine` and `direction.refuse`) and the direction paragraph. Once you know what was meant, you stop seeing what is there.
4. **Check, in this order:**
   - **a. The first screen.** Would someone describe it to a friend an hour later, or only its mood? Set your note from step 3 beside the direction's memory line (what a visitor was to remember, and the usual page this one was not to be). If your note names only a mood, or describes the usual page, that is the first fix.
   - **b. Each section against its skeleton.** Read the chosen composition's record (`getlayers_compositions({ ids })`: slots, type scale, wireframe). Is every slot filled as drawn, at the proportions drawn, on the scale the skeleton gives? Did a section slide back into a centred stack?
   - **c. The Style contract.** The faces: only the Style's, each doing its own job. The scale: the Style's steps, not sizes in between. The accent: list every place it went and hold each one against what the contract allows.
   - **d. The refuse list** (the plan's `refuse`). Unless the chosen skeleton's slots or the Style's contract ask for it by name, each of these is a fix: a small tracked label above a heading; 01 / 02 / 03 on things that are not steps; three or more equal cards of icon + title + sentence; gradient-filled text; a glow or a blur that no slot calls for; emoji or arrows standing in for icons; one word of a headline in another colour or in italic. What a skeleton asks for is allowed ONCE, where its record draws it: the same small label repeated above every heading on the page is the habit again, and a fix.
   - **e. The type pass,** below.
   - **f. The skeleton test.** Picture each section with its copy replaced by grey bars. Does the structure still say what it is (a stage, an index, a statement, a track)? Or was the boldness only font size?
   - **g. The pictures as a set.** Put every photo and clip poster on the page next to each other. Is it one picture repeated: the same distance, the same angle, the same wall and light? Are two frames near-duplicates? Is one picture used twice? Is the product the subject of more than about a third of them? Each is a fix. A re-shoot spends credits, so the fix says what it costs.
5. **On the second run, also check,** in the person view:
   - **Motion as it runs.** Nothing jumps, overlaps or stays hidden mid-scroll; each pinned section releases; each clip plays and loops without a jump. The house choreography is not review material; whether it ran is.
   - **Hover.** Every link, button and card answers the pointer, in the Style's own terms.
   - **Focus.** Tab through the page: the focus ring is visible on every control, and the order follows the page.
   - **Form states.** Each field empty, filled and invalid, then the form sent: the error and the success are shown and readable.
6. **If a tool named `getlayers_check` exists, run it** on the page's own source: `files: [{ path, content }]` (or the `html` / `css` shorthands for a single page) plus the `styleId`. Sort its report into your list. The tool only reports. You decide what counts and how much it costs the page. Run it on the starter too: fonts, colours and accent that drifted from the Style are something the starter's scripts know nothing about.
7. **Return the verdict,** in the form under "What comes back", and wait for the user to agree the list.
8. **Fix what was agreed, then score. Do not hunt again.** Take new pictures and mark every item on the agreed list **resolved**, **partial** or **open**, and write the run into `getlayers.json` (`critic[]`: `stage`, `verdict`, `fixes` with each `status`, `keep`). A second search for problems never ends, and the page never ships. Something new and serious gets one line under the scores.

## On the starter

Look in `package.json` and run the scripts that EXIST. Never require one blindly. A fresh clone of the starter has `verify`, `qa:setup`, `qa:axe`, `qa:motion`, `qa:resize` and `qa:shots`; it has NO `qa:shot` and NO `qa:layout`, which only some projects built on it add. Use those two when they are present. When a script is absent, do what the "otherwise" column says and name the script in the review as not run.

| the check | on the starter | otherwise, or when the script is absent |
|---|---|---|
| Pictures at 390 and 1440, page at rest | `qa:shot --url <url> --full --sizes 390x844,1440x900` | the client's own browser, full page at 390x844 and 1440x900 |
| The person view, on the second run | a capture through `tools/qa/lib/chrome.mjs`, see below | a normal user agent, motion on; scroll through, frames mid-scroll and inside each pinned section |
| Mechanical source rules | `verify` (reads `src`, no server) | none; read the source |
| Overflow, overlaps, clipped text, across widths and short windows | `qa:layout --url <url>` | by script at 390 and at 1440: `document.documentElement.scrollWidth > document.documentElement.clientWidth` must be false; then the pictures |
| Reduced motion does not hang the page; the copy is readable without JavaScript | `qa:motion --url <url>` | load once with reduced motion emulated; read the served HTML |
| Contrast and target size | `qa:axe --url <url>` | by eye, and say it was not measured |
| A resized window lands where a fresh load does (only when the page has a scene or a one-screen layout) | `qa:resize --url <url>` | resize the window by hand |
| Fonts, colours and accent against the Style | `getlayers_check` | `getlayers_check` |

- **How to run them.** Through the project's package manager (the starter uses yarn: `yarn qa:axe --url http://localhost:4500/`). Every `qa:*` tool takes `--url` and needs a running server. They expect a PRODUCTION build (`yarn build && yarn start -p 4500`) and stop with exit 2 on `next dev`. `--allow-dev` lifts that and is fair for `qa:shot` and `qa:layout` (layout is static), never for `qa:motion` or `qa:axe`. `verify` needs no server.
- **Once per machine:** `yarn qa:setup --check` says whether the tools' browser packages are installed; if not, `yarn qa:setup` (it installs outside the project and needs Google Chrome).
- **The person view and the robot form.** The starter's `src/proxy.ts` serves `/` as a robot form to every user agent on its bot list, and that list includes `HeadlessChrome`, the default of a script-driven Chrome. The starter's own `qa:*` tools set a plain browser user agent for this reason. For your own pictures do the same: in a short script import `launch` and `emulate` from the project's `tools/qa/lib/chrome.mjs` and call `emulate(page, "desktop")` or `emulate(page, "mobile", { cpu: false, net: false })` before `page.goto` (1440x900 and 390x844, a person's user agent); in any other browser script, set a normal Chrome user agent string before loading. Then confirm what you got: `document.querySelector('meta[name="x-robot-view"]')` is `null` in the person view. `qa:shots --url <url> --shots "hero=#hero,range=#range"` also shoots named sections as a person, at 1440 only. The rest form on purpose is the default headless user agent.
- **Reading the results.** Exit 0 is a pass, 1 a failed verdict, 2 means the tool could not run, which is not a pass. A FAIL goes into the fix list and is ranked by damage with everything else; several FAILs of one kind are one fix. A WARN is triaged: fix it or say why it stands. Each tool prints where it wrote its report and pictures: open the pictures, the numbers only flag.
- **The starter warns about itself.** `verify` on an untouched clone already prints WARNs (the cookie banner's pixel values, the legal pages, a `console.log` in the contact route, hexes and TODO placeholders in `src/lib/site.ts`). Ignore a WARN in a file the build did not touch: it is not a finding about this page.
- **Which script answers which check.** `qa:layout`, or the overflow script in its place, is the evidence for the type pass at 390 (`h-scroll`, `clipped`, `outside`, `overlaps`) and for check b (`spill`, block heights). The full-page pictures are what you look at for a, b, f and g, and for last lines and heading space. `verify` and `getlayers_check` feed c. `qa:motion`, `qa:resize` and the person view matter most on the second run, after the motion pass.
- **A skeleton's decorative ghost text** (a giant near-transparent wordmark) is decoration: mark it `aria-hidden`, or raise it to readable contrast if it is the only wordmark. If `qa:axe` still fails it as text, draw it as a picture (an SVG).

## The type pass

Run it with the page's copy in place, because type cannot be judged on empty boxes. Every value comes from the Style's scale: this pass checks how the values were APPLIED and never changes a token.

- **Measure.** Body lines run 45 to 75 characters. Shorter reads as a list, longer loses the next line.
- **Headings are balanced.** No single word alone on the last line (`text-wrap: balance` on headings, `text-wrap: pretty` on body).
- **Nothing is clipped or overflows at 390.** A display line that leaves the screen, a word cut by its container, a button label on two lines.
- **More space above a heading than below it.** A heading belongs to the text it opens, not to the text before it.
- **Light text on a dark ground gets a little more leading** than the same text dark on light.

## What comes back

- **One word: ship, fix or rebuild.** Ship: nothing below would be missed. Fix: the direction holds and the list is the work. Rebuild: the first screen or the structure fails, and patching would only polish it.
- **At most eight fixes, the most damaging first.** Each one says WHERE it is (the section, the element, the width it shows at) and what to do. Eight is the ceiling, not the target; a ninth is noise the first three get lost in.
- **One "keep" line:** the thing this page does that must not be diluted while fixing the rest.
- **What was not seen,** in one line: any view, state or script this run could not look at or run.

## Do not

- Change anything before the list is agreed.
- Change a Style token. A fix moves how a value is applied (which step, which place); the Style's values stay.
- Touch a layer the Style contract or an asset's contract marks as preserved (`preserve`). The motion of a pulled section and the house reveal choreography are not review material.
- List stand-in content as a fault. Demo copy, sample names and sample figures are welcome while the real content does not exist yet.
- Score the page with numbers or grades. The verdict is one word and a ranked list.
