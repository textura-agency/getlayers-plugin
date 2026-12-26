---
name: website-design-critic
description: Use this AFTER a website page is composed, and again after its motion pass, when the built page needs an honest second look before it ships — "review the design", "critique this page", "is it ready to ship", "what is wrong with it", "does it look generic", "check the typography" — on a GetLayers build or an existing project using the GetLayers MCP. It looks at the page at 390 and 1440 wide, writes down what it sees before re-reading the direction, checks the first screen, each section against its layout skeleton, the Style contract, the refuse list and the type, then returns one word (ship, fix or rebuild) with at most eight ranked fixes and one thing to keep. It changes nothing until the list is agreed and never changes a Style token.
---

<!-- GENERATED from src/prompts.ts by `npx tsx tools/test-prompts.mts --write`. Do not edit by hand. -->

This is ONE stage of a GetLayers build, not the whole flow. If the `getlayers` skill is installed, load it. Either way call `getlayers_start` first if it has not been called in this conversation: its guide is authoritative and this stage only narrows it. The user asked for this stage by name, so do not present the nine modes again; go straight to the steps.

# Website design critic

A separate pass on a page that is ALREADY built. Run it once after the page is composed and its media is placed, and again after the motion pass. It looks, lists and ranks. **It changes nothing until the list is agreed with the user.**

Where the client has subagents, run this stage in a FRESH one, given only the two pictures, `getlayers.json` and the committed Style's contract. Whoever built the page reads their own intentions into it; a reader who was not there sees the page.

## Steps

1. **Find out what kind of project this is.** Read `package.json`. A `verify` script, `qa:*` scripts and a `tools/qa/` folder mean it was built on the GetLayers Next.js starter, which ships its own checks that nothing runs by default. Use them, as "On the starter" below says, instead of guessing. Any other stack, or plain HTML and CSS: the pictures come from whatever browser this client has, and the source goes to `getlayers_check`.
2. **Look at the page.** Open it at 390 wide and at 1440 wide and take a full-page picture of each (on the starter: `qa:shot`, which gives the page at rest). Elsewhere, after the motion pass, scroll to the bottom first so every reveal has landed. If this client cannot render a page, say so in the first line and label the whole review **"unseen"**. This is mandatory: a review read from code is a guess about the page, and the user must know which of the two they got.
3. **Write down what you see BEFORE re-reading the direction.** Three or four plain lines: what the first screen shows, where the eye goes first, what the page seems to be for. Only then open `getlayers.json` and the direction paragraph. Once you know what was meant, you stop seeing what is there.
4. **Check, in this order:**
   - **a. The first screen.** Would someone describe it to a friend an hour later, or only its mood? Set your note from step 3 beside the direction's memory line (what a visitor was to remember, and the usual page this one was not to be). If your note names only a mood, or describes the usual page, that is the first fix.
   - **b. Each section against its skeleton.** Read the chosen composition's record (`getlayers_compositions({ ids })`: slots, type scale, wireframe). Is every slot filled as drawn, at the proportions drawn, on the scale the skeleton gives? Did a section slide back into a centred stack?
   - **c. The Style contract.** The faces: only the Style's, each doing its own job. The scale: the Style's steps, not sizes in between. The accent: list every place it went and hold each one against what the contract allows.
   - **d. The refuse list** (the plan's `refuse`). Unless the chosen skeleton's slots or the Style's contract ask for it by name, each of these is a fix: a small tracked label above a heading; 01 / 02 / 03 on things that are not steps; three or more equal cards of icon + title + sentence; gradient-filled text; a glow or a blur that no slot calls for; emoji or arrows standing in for icons; one word of a headline in another colour or in italic.
   - **e. The type pass,** below.
   - **f. The skeleton test.** Picture each section with its copy replaced by grey bars. Does the structure still say what it is (a stage, an index, a statement, a track)? Or was the boldness only font size?
5. **If a tool named `getlayers_check` exists, run it** on the page's own source: `files: [{ path, content }]` (or the `html` / `css` shorthands for a single page) plus the `styleId`. Sort its report into your list. The tool only reports. You decide what counts and how much it costs the page. Run it on the starter too: fonts, colours and accent that drifted from the Style are something the starter's scripts know nothing about.
6. **Return the verdict,** in the form under "What comes back", and wait for the user to agree the list.
7. **Fix what was agreed, then score. Do not hunt again.** Take new pictures and mark every item on the agreed list **resolved**, **partial** or **open**. A second search for problems never ends, and the page never ships. Something new and serious gets one line under the scores.

## On the starter

Look in `package.json` and run the scripts that EXIST. Never require one blindly: an older copy of the starter lacks some (`qa:shot` and `qa:layout` are the newest), and a script that is missing is skipped and named in the review as not run.

| the check | on the starter | otherwise |
|---|---|---|
| Pictures at 390 and 1440, page at rest | `qa:shot --url <url> --full --sizes 390x844,1440x900` | the client's own browser, full page at both widths |
| Mechanical source rules | `verify` (reads `src`, no server) | none; read the source |
| Overflow, overlaps, clipped text, across widths and short windows | `qa:layout --url <url>` | measure at 390 in the browser, then the pictures |
| Reduced motion does not hang the page; the copy is readable without JavaScript | `qa:motion --url <url>` | load once with reduced motion emulated; read the served HTML |
| Contrast and target size | `qa:axe --url <url>` | by eye, and say it was not measured |
| A resized window lands where a fresh load does (only when the page has a scene or a one-screen layout) | `qa:resize --url <url>` | resize the window by hand |
| Fonts, colours and accent against the Style | `getlayers_check` | `getlayers_check` |

- **How to run them.** Through the project's package manager (the starter uses yarn: `yarn qa:layout --url http://localhost:4500/`). Every `qa:*` tool takes `--url` and needs a running server. They expect a PRODUCTION build (`yarn build && yarn start -p 4500`) and stop with exit 2 on `next dev`. `--allow-dev` lifts that and is fair for `qa:shot` and `qa:layout` (layout is static), never for `qa:motion` or `qa:axe`. `verify` needs no server.
- **Once per machine:** `yarn qa:setup --check` says whether the tools' browser packages are installed; if not, `yarn qa:setup` (it installs outside the project and needs Google Chrome).
- **Reading the results.** Exit 0 is a pass, 1 a failed verdict, 2 means the tool could not run, which is not a pass. A FAIL goes into the fix list and is ranked by damage with everything else; several FAILs of one kind are one fix. A WARN is triaged: fix it or say why it stands. Each tool prints where it wrote its report and pictures: open the pictures, the numbers only flag.
- **Which script answers which check.** `qa:layout` is the evidence for the type pass at 390 (`h-scroll`, `clipped`, `outside`, `overlaps`) and for check b (`spill`, block heights). `qa:shot` is what you look at for a, b and f, and for last lines and heading space. `verify` and `getlayers_check` feed c. `qa:motion` and `qa:resize` matter most on the second run, after the motion pass.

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

## Do not

- Change anything before the list is agreed.
- Change a Style token. A fix moves how a value is applied (which step, which place); the Style's values stay.
- Touch a layer the Style contract or an asset's contract marks as preserved (`preserve`). The motion of a pulled section and the house reveal choreography are not review material.
- List stand-in content as a fault. Demo copy, sample names and sample figures are welcome while the real content does not exist yet.
- Score the page with numbers or grades. The verdict is one word and a ranked list.
