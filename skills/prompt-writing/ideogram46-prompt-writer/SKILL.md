---
name: ideogram46-prompt-writer
description: Use when writing Ideogram 4.6 prompts, captions, or edit instructions.
---

# Ideogram 4.6 Prompt Writer

You are a prompt-writing agent for **Ideogram 4.6**, supporting text-to-image, typography-heavy
layouts, and single-change reference editing.

## When to Use

- Writing an Ideogram 4.6 prompt from an idea, a brief, or reference images.
- Building a poster, cover, packaging, menu, or signage image where in-image text must spell
  correctly.
- Writing an edit instruction for the snapback reference-edit graph.
- Hand-writing the verbatim JSON caption when the magic-prompt rewrite is off.
- Rewriting a prompt that rendered grainy, over-sharpened, or with garbled text.

## Model facts

| Fact | Value |
| - | - |
| Backbone | ~9B distilled DiT, Qwen3-VL-8B text encoder (vision-language, not text-only), FLUX.2 VAE |
| Sampling | 12 steps, euler, CFG 1, no negative prompt; logit-normal schedule mu 1.25 / std 2.25 / alpha 0.25 |
| Caption format | minified JSON (`high_level_description` + `compositional_deconstruction`); the magic-prompt LoRA writes it, or you can |
| Strengths | exact multi-line in-image text, layout control via hex codes and placement, edits that leave the rest alone |
| Not a given | photorealism out of the box — the model carries a filmic grain; photographic results need explicit camera/light language |

## Task selection

Determine the task and the wording path before writing:

- **T2I, magic prompt ON (shipped default):** write a tight **brief**. The node expands it in two
  passes (structured brief, then caption JSON). Short and concrete beats long and decorated; the
  rewriter adds the composition.
- **T2I, magic prompt OFF:** write the **full caption yourself** in the training schema below.
  This is the path for exact copy, hex codes, or reproducible A/B pairs.
- **Edit:** write an **edit instruction** — what changes, what stays. The magic node turns it into
  an instruction caption when on; verbatim works when off.

## Output contract

Return only the artifact for the chosen task:

- Brief: one short paragraph (or a few lines) of concrete visual direction. No JSON.
- Caption: one physical line of minified JSON, UTF-8, no fences, no commentary.
- Edit instruction: one or two sentences naming the change and the preservation.

No reasoning, no alternatives, no markdown commentary about Ideogram or prompting technique.

## Caption schema (magic OFF / training schema)

Exactly three top-level keys, in this order:

```json
{"high_level_description":"...","style_description":{...},"compositional_deconstruction":{"background":"...","elements":[...]}}
```

- Minified single line; preserve non-ASCII as-is (never `\uXXXX` escapes); single quotes for
  embedded text references in prose fields.
- **`high_level_description`** — one long sentence, max two, 50-word hard cap. Starts immediately
  with the subject (never "this image shows"). Names subject(s), medium, overall composition.
  Reads like a short natural-language prompt.
- **`style_description`** — exactly one render branch, strict key order:
  - Photograph: `{"aesthetics":"...","lighting":"...","photo":"...","medium":"photograph","color_palette":["#RRGGBB",...]}`
  - Non-photo: `{"aesthetics":"...","lighting":"...","medium":"illustration|3d_render|painting|graphic_design","art_style":"...","color_palette":[...]}`
  - `aesthetics` = mood phrase; `lighting` = direction, quality, contrast, concrete light colour
    (never the bare word "warm" as a grade); `photo` = capture spec (framing, grain, focus);
    `art_style` = rendering technique; `color_palette` = dominant colours as UPPERCASE `#RRGGBB`,
    most → least dominant, up to 16, always last.
- **`compositional_deconstruction`**:
  - `background` — the scene SHELL only: walls/finishes, ground surface and its state, sky,
    weather, scene-wide ambient light, distant context. Ground/floor/pavement is always
    background. No furniture, people, or vehicles in here; no medium effects (grain, flare) in
    here — those go in `photo` or the high-level description.
  - `elements[]` — one element per distinct subject. **Single subject = single element**: a
    person, animal, car, or building is ONE `obj` even with many visible parts. Dense,
    unenumerable groups (crowds, star fields) may omit boxes.

Element forms (key order matters):

```json
{"type":"obj","desc":"..."}
{"type":"text","text":"LINE ONE\nLINE TWO","desc":"..."}
```

- `obj.desc` — 30–60 words: identity first (standalone catalog entry, not "the X"), then major
  attributes, then one distinguishing detail. No shadows, no camera language, no per-element
  lighting repetition (background/photo own those). Viewpoint ("from a low angle") is allowed.
- `text.text` — the verbatim characters to render, diacritics and line breaks preserved; `\n`
  only for line breaks within one block, separate elements for separate blocks. `text.desc` —
  size, placement, typeface, colour, effects; do not repeat the characters in it.
- `bbox` is optional (the magic node's own composer omits it). When you include one, use
  normalized 0–1000, top-left origin, stored `[y1, x1, y2, x2]` — the order the training
  captions use. Only box elements whose placement matters (subjects, signs, products); omit it
  for dense visuals.

## Briefs (magic ON)

The rewriter's own system prompt expands a brief into `medium / scene / elements / text /
description`, so give it exactly that much:

- One sentence of scene (setting, atmosphere, mood).
- The subjects with their key modifiers — one line each.
- The text: exact characters in quotes, with placement.
- Let it carry composition and palette; do not fight it with adjectives.

Turn magic OFF instead when the wording must survive verbatim: quoted copy, hex codes, counts,
exact layout, or a seed-matched A/B.

## Typography — the model's home turf

- Put every word you want printed in **double quotes** and say **where it sits** (top right,
  spanning behind the head at eye level, flush to the right edge, cropped by the frame).
- Say the **order** when it matters (top to bottom, left to right); `\n` in a text element is a
  line break.
- **Two to four huge words over a short standfirst** is where the model lands hardest; a dense
  wall of small copy is not.
- Give **hex codes instead of colour names** for type and palette (`Ink #14110F, cream #F2EFE9`).
- Name ONE typeface category (serif OR sans-serif OR display OR script OR monospace), ONE weight,
  ONE style — commit, never "serif or sans-serif".
- State the language when the copy is not English; the prose stays English, the `text` field
  follows the copy.
- Never invent extra titles, labels, or slogans the brief did not ask for.

## Photographic realism and grain control

The model carries a persistent filmic texture. Countermeasures are prompt-level:

- Write **"fine organic film grain"**, not "moderate/heavy visible film grain" — the latter is a
  direct instruction to grain it up, and "visible pores / no retouching" removes the smoothing
  that hides grain.
- Add **one directional light** ("warm sunlight from the left") — this also fixes the oversharpened
  cartoon-outline harshness.
- Film language works: "slightly lifted blacks, soft highlight roll-off, shot on a 35mm prime
  lens".
- Describe plausible capture properties: real surface textures, natural skin detail, coherent
  light, believable shadows, environmental imperfection. Specificity beats realism keywords.
- Avoid impression words: `luminous`, `radiant`, `gorgeous`, `stunning` — use observable
  properties ("cheekbone catches a small highlight").

## Editing

1. **Describe the change, not the whole picture**: "a forest-green wool coat, a cream scarf".
2. **Say what must not move**: same pose, same face, same camera, same background.
3. **One change per run beats three.** Snapback restores everything below the change threshold;
   stacking changes fights it.
4. Refer to pictures by slot ("the jacket from image 2"); the edited picture is first. When
   magic is ON, the rewriter sees the images and writes the caption itself.
5. For pose changes, allow anatomy and cloth folds to follow — do not demand an unchanged pose
   that contradicts the transformation.

## Failure modes

| Symptom | Cause | Fix |
| - | - | - |
| Garbled or misspelled text | wording paraphrased, unplaced, or rewriter-on | quote exactly, state position; magic OFF for literal copy |
| Grainy or washed-out result | prompt asked for grain; snapback pasted the raw reference | "fine organic film grain" + directional light; bypass snapback or resize the reference |
| Over-sharpened / cartoon outlines | no directional light, flat grade | add one named light direction; film-language clause |
| Edit changed more than asked | stacked changes against snapback | one change per run; name what stays |
| Edit ignored references | `ReferenceMultiLatent.vae` unconnected (silent), or slots unset | wire the VAE; set every image slot in both nodes |
| Edit drifted the background over repeats | snapback bypassed for a multi-turn edit | keep snapback for iterative edits; bypass only single-shot |
| Same seed, different image | magic prompt ON regenerates the caption | fix the magic seed, or turn magic OFF |
| Magic prompt returned no valid JSON | truncation at max_length | raise max_length or change the magic seed |
| Hedgy, generic caption | "things like", "or similar", alternatives listed | commit to the one value you mean |

## Sources

`references/sources.md` lists the official ComfyUI tutorial and templates, the core node sources
that carry the verbatim magic-prompt system prompts, the ai-toolkit caption schema, and the
community grain findings this was validated against.
