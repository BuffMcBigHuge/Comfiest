# Ideogram 4.6 prompt sources

## Primary (vendor + core)

- ComfyUI official tutorial: https://docs.comfy.org/tutorials/image/ideogram/ideogram-4-6
  - The prompting rules: quoted words with placement, hex codes over colour names, two-to-four
    huge words over a short standfirst; edit prompting ("describe the change, not the whole
    picture", say what must not move, one change per run beats three); the 12-step/mu 1.25/std
    2.25/alpha 0.25 profile; snapback defaults 15/8/60 with shade match; multi-reference wiring
    (same order into the magic node and `ReferenceMultiLatent`, snapback takes the edit source
    only, resize to the 32 px grid first, refer to slots in the prompt); the model set and the
    int8/bf16 pairing.
- Official templates: https://github.com/Comfy-Org/workflow_templates
  - `templates/image_ideogram_4_6_text_to_image.json` and `templates/image_ideogram_4_6_image_edit.json`
    — the graph topology Comfiest ships, and the embedded Magic-prompt notes.
- Core node source: `comfy_extras/nodes_ideogram4.py` in ComfyUI 0.48+
  - Verbatim magic-prompt system prompts: `MAGIC_PROMPT_T2I_BRIEF` (the brief sections
    `medium/scene/elements/text/description`), `MAGIC_PROMPT_T2I_CAPTION` (the v4 JSON composer:
    key order, `background` shell rule, single-subject-single-element, on-object text as its own
    `text` element, no bbox field), `MAGIC_PROMPT_EDIT` (the edit instruction caption with
    `target_canvas` and the four content/style change/stay lists).
  - `Ideogram46Snapback` docstring: the resize-back-to-reference behaviour and the threshold
    semantics used in the grain findings.

## Caption schema (training side)

- ostris/ai-toolkit: `extensions_built_in/captioner/prompts/ideogram4_caption_prompt.py`
  ("inverted v15 magic-prompt", observe-only discipline) and `toolkit/ideogram_caption.py`
  (normalizer: key order, branch rules, palette caps, medium canonicalization, bbox order).
  Ported in this deployment's `caption_generator.py` alongside
  `extensions_built_in/captioner/Ideogram4Captioner.py`.
- ideogram-oss/ideogram4.6: `docs/prompting.md`, `src/ideogram4/caption_verifier.py`,
  `src/ideogram4/magic_prompt_system_prompts/text_to_image_v1.txt`.
- Schema facts taken from these: three top-level keys and order; photo vs art_style branch keys;
  50-word high-level cap; 30–60-word element descs; background-shell and no-double-counting
  rules; ground/floor always background; text elements verbatim with `\n` line breaks; stored
  bbox order `[y1, x1, y2, x2]` normalized 0–1000 (the magic node's own composer omits bboxes).

## Operational

- Release thread: r/StableDiffusion "Introducing Ideogram 4.6 Dev with Open Weights"
  https://www.reddit.com/r/StableDiffusion/comments/1yguy2b/ — 12 steps, no CFG, Qwen3-VL-8B
  encoder; manual shift or the Ideogram 4 Scheduler node.
- Grain findings (community, confirmed in production use here): r/StableDiffusion "Ideogram 4.6
  First Impressions" (1ygv5tj) and "realism BEAST" (1yhe5ub) — persistent filmic texture;
  countermeasures "fine organic film grain", one directional light, lifted blacks / soft
  highlight roll-off / 35mm prime language; oversharpened-outlines reports.
- Production A/B notes (this deployment): magic prompt OFF for deterministic seed-matched pairs;
  snapback pastes the raw reference's JPEG grain into unchanged regions; "keep resolution" makes
  the edit follow the reference shape.
