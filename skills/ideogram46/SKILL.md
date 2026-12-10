---
name: ideogram46
description: Ideogram 4.6 in Comfiest — native typography-first text-to-image and snapback reference editing, 12-step CFG-1 distilled profile, magic-prompt rewriter, ComfyUI 0.48.
---

# Ideogram 4.6 — typography-first images and snapback edits

Operating rules live in `../SKILL.md`. Ideogram 4.6 is Ideogram's open-weights image model: the
backbone that made its name on **in-image text that spells correctly** — posters, covers,
packaging, signage — plus **single-change reference edits** where a snapback pass restores every
pixel you did not ask to touch. It is native ComfyUI **0.48.0+**
(`comfy_extras/nodes_ideogram4.py`), no custom node pack, and it samples at **12 steps, CFG 1**
on a distilled logit-normal schedule.

Two graphs ship: text-to-image with the optional magic-prompt rewriter, and the reference edit
with the snapback pass. Both are the official Comfy-Org template topology, sanitized and
API-mirrored.

## Files

Files live in `../../workflows/ideogram46/`. UI files are for the frontend; the `api/` mirrors
are pre-slimmed for `run_workflow`.

| File | Task | Nodes | Output | Save prefix |
| - | - | - | - | - |
| `ideogram46-t2i.json` | UI text → image | 21 | Resolution Selector size | `IDEOGRAM46/T2I` |
| `ideogram46-edit.json` | UI reference edit | 26 | reference size | `IDEOGRAM46/EDIT` |
| `api/ideogram46-t2i.api.json` | API text → image | 19 | Resolution Selector size | `IDEOGRAM46/T2I` |
| `api/ideogram46-edit.api.json` | API reference edit | 21 | reference size | `IDEOGRAM46/EDIT` |

The API edit mirror drops the UI-only `ImageCompare` preview widget (node 63) and the bypassed
`ResizeImageMaskNode` resolves to direct wiring. The source graphs were verified before
sanitization by completed character-sheet and pose waves on the reference target; the public
copies were statically and live-validated and re-rendered end-to-end.

## Requirements

- **ComfyUI 0.48.0 or newer.** `Ideogram4Scheduler`, `Ideogram46MagicPrompt`, and
  `Ideogram46Snapback` first appear in `comfy_extras/nodes_ideogram4.py` after v0.47.0. Verify
  `/object_info/Ideogram46MagicPrompt` and `/object_info/Ideogram46Snapback`; a 200 with an
  empty body is a stale build, not a working node.
- No custom node pack. The magic-prompt LoRA is core `LoraLoader`; everything else is core.
- 24 GB-class GPU. The int8 pair leaves room for the text-encoder pass plus the DiT.

## Models

| Role | File | Source | Size |
| - | - | - | - |
| DiT (default) | `ideogram_4.6_int8_convrot.safetensors` | `ideogram-ai/Ideogram-4.6-dev-Comfy` `diffusion_models/` | 8.9 GB |
| DiT (80 GB) | `ideogram_4.6_bf16.safetensors` | same repo | 17.3 GB |
| Text encoder | `qwen3vl_8b_int8_convrot.safetensors` (`CLIPLoader` type `ideogram4`) | `Comfy-Org/Qwen3-VL` `text_encoders/` | 8.7 GB |
| Magic-prompt LoRA | `qwen3vl_8b_ideogram_4.6_magic_prompt_lora_bf16.safetensors` | `ideogram-ai/Ideogram-4.6-dev-Comfy` `loras/` | 0.8 GB |
| VAE | `flux2-vae.safetensors` | `Comfy-Org/flux2-dev` — already installed for Flux/MOSS | 0.3 GB |

The DiT and the LoRA live in the **gated** `ideogram-ai/Ideogram-4.6-dev-Comfy` repo: accept the
terms on the page, then `hf auth login`. File names use **underscores** (`ideogram_4.6_…`), not
hyphens. int8 DiT + int8 encoder is the 24 GB default; swap in the bf16 pair together on 80 GB.
`--only ideogram` in `scripts/download_models.py` fetches the full set including the shared VAE.

The magic-prompt LoRA loads through `LoraLoader` with **strength_model 0 / strength_clip 1** — it
is a text-encoder adapter, never on the MODEL path. `CLIPTextEncode` reads the **raw** CLIPLoader
output; only the magic-prompt node sees the LoRA-applied CLIP.

## Graph

Text to image:

```text
UNETLoader -> BasicGuider (MODEL path; the LoraLoader MODEL output is unconnected)
CLIPLoader -> LoraLoader (clip only) -> Ideogram46MagicPrompt -> ComfySwitchNode
PrimitiveStringMultiline (prompt) -> ComfySwitchNode.on_false
ComfySwitchNode -> PreviewAny #52 -> CLIPTextEncode (no LoRA, raw CLIP)
ResolutionSelector #16 -> EmptyFlux2LatentImage #17 + Ideogram4Scheduler #15 + magic width/height
SamplerCustomAdvanced (euler, RandomNoise seed, sigmas from #15) -> VAEDecode -> SaveImage
```

Reference edit — the source image travels **three times**, always in the same order:

1. `LoadImage #55` -> `ReferenceMultiLatent #59` (`images.image0`, `keep resolution`) — encodes
   the reference into the conditioning and supplies the empty latent.
2. `LoadImage #55` -> `Ideogram46MagicPrompt #7` (`images.image1`) — the rewriter reads it while
   writing the edit-instruction caption.
3. `LoadImage #55` -> `Ideogram46Snapback #61` (`reference`) — restores untouched pixels after
   `VAEDecode #14`.

`GetImageSize #60` feeds the scheduler and the magic node from the reference, so the output
follows the reference's shape. Snapback output feeds `SaveImage #18`.

## Settings

- **12 steps**, `euler`, **no CFG** (`BasicGuider`, one conditioning, no negative prompt).
- `Ideogram4Scheduler` carries the 4.6 profile: **mu 1.25, std 2.25, alpha 0.25**. The schedule
  mean shifts with resolution: `mu + alpha * log(pixels / 512²)`. Keep all four together; the
  node's own defaults (steps 20, mu 0.0, std 1.75, alpha 0.5) are the older Ideogram 4 profile.
- T2I canvas comes from `ResolutionSelector #16`: default 2:3 at 2 MP, multiple 32. 4 MP still
  keeps type crisp and costs more to sample.
- Edit canvas comes from the reference (`keep resolution`): generation happens on the reference
  size floored to the 32 px grid and snapback resizes back to the reference's native size.
- Seeds: T2I ships fixed 42 (noise + magic). Edit ships `539463522881171` randomize. Fix the
  noise seed to reproduce a composition.
- No negative prompt anywhere. Everything you want to avoid goes into the positive caption.

## Magic prompt

`Ideogram46MagicPrompt` runs Qwen3-VL-8B with the magic-prompt LoRA and rewrites your text into
the JSON caption 4.6 was trained on:

- **T2I (no images):** two passes — a structured brief (`medium/scene/elements/text/description`),
  then the minified caption JSON (`high_level_description` + `compositional_deconstruction`).
- **Edit (images wired):** one pass — an `instruction_caption` JSON (high-level instruction plus
  content/style change and stay-the-same lists). References are re-encoded at ≤1024 px long side,
  JPEG q90, before the rewrite.

The `PrimitiveBoolean #6` switch picks caption (on, shipped default) vs your verbatim text (off).
**Turn it off when your wording must be sampled literally** — exact copy, hex codes, a hand-written
JSON caption, or a deterministic A/B pair. With it on, the same sampler seed does not reproduce
the same image: the caption is re-generated. Graph settings: seed 42 fixed, max_length 8192,
temperature 0.7, top_k 20, top_p 0.8.

Failure mode: *"The magic prompt returned no valid JSON"* — change the magic seed or raise
`max_length`; the node raises instead of guessing.

## Editing

- **Describe the change, not the whole picture**: "a forest-green wool coat, a cream scarf", plus
  what must not move. One change per run beats three.
- **`ReferenceMultiLatent.vae` must be connected.** Without the VAE the references are silently
  ignored and the image still renders — a validation-clean graph can produce an unconditioned edit.
- **Snapback** (`change_threshold` 15, `blur` 8, `feather` 60, `shade_match` on): any pixel whose
  blurred mean RGB moves less than 15 levels stays as it was, with a 60 px feathered blend and a
  LAB shade-match ring just outside the change. It exists so repeated edits do not drift.
- **Snapback takes the edit source only**, never a reference. It also pastes the *raw reference's*
  pixels back — including that file's grain and JPEG artifacts. For single-shot generations where
  nothing must be preserved, bypass it (wire `VAEDecode` straight to `SaveImage`) or feed it a
  resized reference; see the grain findings below.
- **Multi-reference wiring:** every picture goes into both the magic node's `images` and
  `ReferenceMultiLatent`'s `images`, same order; snapback's `reference` stays the edited picture
  only. Refer to slots in the prompt ("the jacket from image 2").
- Resize is optional in the shipped shape: the template's `ResizeImageMaskNode` ships bypassed and
  the /32 grid is handled downstream. Wire it active ("stretch to multiple", 32, lanczos) if you
  want the reference latent encoded from a clean grid image.

## Grain findings

Ideogram 4.6 renders with a persistent filmic texture — community-confirmed, and it stacks with
two controllable sources:

1. **The prompt asks for grain.** "Moderate visible film grain" is an instruction, and "visible
   pores / no retouching" removes the smoothing that hides it. Write **"fine organic film grain"**
   instead, and add one directional light ("warm sunlight from the left") — this also fixes the
   oversharpened cartoon-outline harshness. Film language helps: "slightly lifted blacks, soft
   highlight roll-off, shot on a 35mm prime lens".
2. **Snapback snaps to the raw reference JPEG.** Small web-crop references paste their sensor
   grain and JPEG blocks straight back into unchanged regions. Bypass snapback, raise the
   threshold, or feed a resized reference for single-shot work.
3. **The model's baked-in texture** is not fully removable; countermeasures are prompt-level.

Ruled out as causes: scheduler/sampler (the 12-step/mu/std/alpha profile is the official default)
and fp8/int8 quant noise (sub-visible at this scale).

## Prompt writing

Before filling a prompt, read
[`../prompt-writing/ideogram46-prompt-writer/SKILL.md`](../prompt-writing/ideogram46-prompt-writer/SKILL.md).
It encodes the training caption schema the magic prompt writes and the verbatim path you write
yourself, plus the typography and grain rules above.

## Gotchas

- **0.48.0 is the floor.** On 0.47.x the three Ideogram nodes are absent or partial. Update and
  re-query `/object_info`.
- **The LoraLoader MODEL output is deliberately unconnected.** The magic LoRA is encoder-only;
  do not "fix" the dangling MODEL output, and do not raise strength_model.
- **`CLIPTextEncode` uses the raw CLIP**, not the LoRA-applied one. Swapping its clip input to
  #4's output double-applies the adapter.
- **No CFG, no negative.** `BasicGuider` + one conditioning; a negative input does nothing here.
- **Keep the scheduler profile together.** Changing steps alone changes the schedule shape; the
  4.6 profile is 12 / 1.25 / 2.25 / 0.25 as a set.
- **Keep resolution means reference-driven size.** Edit outputs are the reference shape (floored
  to /32, snapback-resized back). For a fixed canvas, drive `ReferenceMultiLatent`'s resolution
  widget instead.
- **Save prefixes are `IDEOGRAM46/T2I` and `IDEOGRAM46/EDIT`.** Outputs are PNGs; collect by
  `prompt_id`.

## Verified runs (RTX 4090 24 GB, ComfyUI 0.48.0)

| Test | Size | Build | Notes | Bytes |
| - | - | - | - | - |
| T2I fox poster, magic ON | 1184×1760 | fp8 | caption JSON surfaced by `PreviewAny #52`: 7 elements, text blocks and hex palette intact | 3,834,472 |
| Edit → bookstore background, magic ON | 1184×1760 (= reference) | fp8 | instruction caption split content/style change vs stay-the-same; snapback kept the reference size | 3,113,830 |

Both ran from scratch copies swapped to the box's installed builds
(`ideogram_4.6_fp8.safetensors` + `ideogram46_magic_prompt_bf16.safetensors`); the public mirrors
name the public int8 files. The edit input was the T2I output staged as `example.png`.

## Verify before production

```bash
python scripts/validate_workflow.py workflows/ideogram46/api/ideogram46-t2i.api.json --url http://<host>:<port>
python scripts/validate_workflow.py workflows/ideogram46/api/ideogram46-edit.api.json --url http://<host>:<port>
comfy run --workflow workflows/ideogram46/ideogram46-t2i.json --print-prompt --host <host> --port <port>
comfy run --workflow workflows/ideogram46/ideogram46-edit.json --print-prompt --host <host> --port <port>
```

The public mirrors name the public int8 files; a target holding an equivalent build under a
different name fails only the loader-option check — everything else validates live.
