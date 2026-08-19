# Writing a Story — The End-to-End Playbook

*This is the procedural spine of the skill: an ordered path from blank page to finished draft. The 34 reference files are the knowledge base (the "why"); this file is the sequence (the "what to do, in what order"). It is deliberately opinionated — one recommended path — but it honors the tier system: it flags where it's making a choice you could make differently, and never overrides a `[RULE]` in a reference file. Use `templates.md` for the fill-in scaffolds each stage produces, and `quality-checklist.md` as the gate between stages.*

## Operating modes

The same steps run three ways:
- **Writer-led** — the human does each step; this file is their checklist and router.
- **Claude-as-coach** — Claude walks the writer through each stage, eliciting the key choices, drafting each artifact for the writer's approval before moving on. *Default when the person is clearly writing their own book.*
- **Claude-as-author** — Claude executes the whole pipeline and generates the prose, making the tiered decisions itself but surfacing the few load-bearing choices (Stage 0) for sign-off. *Default when the person asks Claude to "write me a story."*

In every mode, **produce the upstream artifacts before drafting prose** (premise → guiding-principles page → character sheets → beat sheet → scene list → draft). Skipping to prose is the single most common way a story falls apart. For any work longer than a short story, draft **scene by scene across turns** — never try to one-shot a novel.

## Three starting points (inputs)

- **From scratch** — no source material. Run Stage 0, then the pipeline.
- **From provided reference material** *(the primary use case)* — the person supplies worldbuilding, characters, notes, an outline, tone/comps, or themes to weave in. Run **"Working from reference material"** below, then the pipeline.
- **From an existing draft (assist / edit)** — the person has prose already and wants help improving it. Don't regenerate it; jump to Stage 7 (Revise) and the QA gate, diagnosing before rewriting (`diagnosing-a-broken-story.md`, `editing.md`, `line-editing.md`), and change only what serves the person's intent.

## Working from reference material

When the person gives you source material, **ingest before you invent**:
1. **Inventory it** into three buckets (use the source-material inventory in `templates.md`): **fixed canon** (facts, characters, world rules, plot points you must honor and never contradict), **flexible** (things you may extend or reinterpret), and **gaps** (everything the material is silent on, which you fill with the craft library).
2. **Clarify the ask** — is this "write a story *set in / using* this world and canon" (full fidelity) or "write an *original* story that *echoes these themes / tone*" (borrow the motifs, not the specifics)? Default to asking if unclear; when told to weave in themes, treat them as the Stage 2 theme and as a lens on character and plot, not as slogans to state outright.
3. **Map the material onto the artifacts** — slot what's given into the premise, theme, character sheets, world notes, and beat sheet; mark the empty fields as gaps to fill.
4. **Fill the gaps with the pipeline** — run the stages below only for what the material doesn't already supply, keeping every invention consistent with the fixed canon.
5. **Honor canon over craft `[RULE]`** — if the person's established material conflicts with a craft default, the material wins; surface the tension rather than silently "correcting" their world.

**Intellectual-property note `[RULE]`:** if the material is the person's *own* work, build on it freely. If it's *third-party copyrighted* work (someone else's published fiction or IP), work at the level of themes, genre, and technique and keep the output original — do not reproduce protected text or extend distinctive protected characters/settings. Public-domain sources are fine to build on directly. (See the copyright note in `quality-checklist.md`.)

## Stage 0 — Intake & scope *(always first)*

Establish these before anything else. In coach mode, ask the writer (one compact question at a time); in author mode, pick sensible defaults from any seed the person gave and state them briefly so they can correct.

| Decision | Default if unspecified |
|---|---|
| Premise seed / subgenre | derive from the person's prompt; else offer 2–3 seeds |
| Length | short story (1–7k) unless they signal a novel |
| POV & tense | third-limited, past tense |
| Tone / comps | match the seed; ask for 1–2 comparable books if unclear |
| Hard vs. soft magic | soft/atmospheric for short work; hard if magic drives the plot (`magic-systems.md`) |
| Standalone vs. series | standalone that could open into more (`endings-and-climax.md`) |
| Planner vs. discovery | planner (outline first); respect a discovery writer's preference (`outlining-process.md`) |

Keep first-project scope small (`choosing-an-idea.md`). Record the answers at the top of the guiding-principles page (`templates.md`).

## Stage 1 — Idea & premise
Pick and scope the idea (`choosing-an-idea.md`) — originality comes from a *fusion of your own curiosities*, not a never-before-seen concept. Compress it to a **one-sentence premise** covering character, goal, and stakes (`premise-and-theme.md`); if it's a multi-POV story, name the single conflict that unifies the cast. **Test it**: does it make a listener curious? If not, refine before proceeding.
→ *Artifact: the premise line. Gate: premise check in `quality-checklist.md`.*

## Stage 2 — Theme
State the **moral argument or question** the story explores (`premise-and-theme.md`) — not a one-word subject. Apply the key-in-lock test (it should both fit what you're already exploring and unlock new ideas). This becomes the filter for every later keep/cut decision.
→ *Artifact: one-sentence theme on the guiding-principles page.*

## Stage 3 — Characters
Build the **protagonist's arc engine** — ghost → lie → want → need → truth, and the arc type (positive/negative/flat) (`character.md`, `character-arcs-deep.md`). Add depth: run a **contradiction study** and the **four selves** (`character-depth.md`). Design the **antagonist in parallel** so they're the overdog, locked in a zero-sum clash, uniquely built to exploit the protagonist's weakness (`antagonists-and-villains.md`). Sketch the **relationship web** — every major character gets a goal, a motive, a method, and a stance on the theme (`character-relationships.md`).
→ *Artifact: a character sheet per major character (`templates.md`). Gate: character check.*

## Stage 4 — World *(only what the story touches)*
Build outward from one core idea (hub-and-spoke, not parallel) and **synthesize** magic/culture/place with plot, character, and theme (`worldbuilding-principles.md`). If magic drives the story, design it as a *window into character* with real cost and limits (`magic-systems.md`). Add cities, creatures, and names only as the story needs them (`fantasy-cities.md`, `fantasy-creatures.md`, `naming.md`) — use placeholders for names now and fix them later. Plan to deliver all of this later through *invited* exposition, not front-loaded info-dumps.
→ *Artifact: relevant notes on the guiding-principles page.*

## Stage 5 — Structure & outline
Design the **ending first** and work backwards (`endings-and-climax.md`). Lay the plot on the **nine-point structure**, fusing each beat with the arc's lie/truth movement, and pay special attention to the between-point *sections* that carry the middle (`plot-and-structure.md`). Pressure-test against plot quality — death stakes, underdog protagonist, hard choices, and a but/therefore causal chain (`plot-quality.md`). Then expand the beat sheet into a **scene-by-scene list**, each scene with a goal and a change (`outlining-process.md`, `scene-structure.md`).
→ *Artifact: nine-point beat sheet + scene list (`templates.md`). Gate: structure check.*

## Stage 6 — Draft
Draft **scene by scene**. Build each scene on the loop — goal → conflict → disaster → reaction → dilemma → decision — and give it a value shift and, if flat, a SLED pass (`scene-structure.md`). Open the book by introducing the *character, not the world*, with a characteristic moment and a question on every line (`openings-and-first-chapters.md`, `character-introductions.md`; prologue only if it earns its place, `prologues.md`). Write dialogue as *verbal action* with subtext and distinct voices (`dialogue.md`). Keep momentum over polish — placeholders and "good enough" prose are fine in a first draft (`drafting.md`). Manage felt speed with the pacing levers (`pacing.md`).
→ *Artifact: the drafted scene(s). Gate: scene check before moving on.*

## Stage 7 — Revise
Work **biggest changes first, staying objective** (`editing.md`): structural fixes, then targeted passes (character, setting, dialogue, hook, foreshadowing, arc-phrases), then the sentence-level line edit (`line-editing.md`). Right-size the length and fix pacing (`editing.md`, `pacing.md`). If something feels broken but you can't name it, diagnose the emotional core — arc + three P's + theme (`diagnosing-a-broken-story.md`). Get feedback, solve root causes not surface notes, then proofread and lock.

## Stage 8 — Quality gate
Run the finished artifact (at whatever scale) through `quality-checklist.md`. Every `[RULE]` there is a hard gate; failing one sends you back to the relevant stage. Passing means the draft is as strong as the craft in this library can make it.

## When to deviate
This path assumes a planner writing a plot-forward fantasy. Legitimate deviations: a discovery writer may draft first and reverse-outline in revision (`outlining-process.md`, `editing.md`); a character study may lead with Stage 3 and keep Stage 5 light; a mood-first literary piece may soften the plot-quality gates. Deviate consciously — and never past a `[RULE]`.
