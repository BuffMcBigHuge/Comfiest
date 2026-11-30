---
name: h3-ripple
description: H3 Ripple in Comfiest — carry one or two repainted anchor frames through a MiniMax H3 shot, keeping motion, camera and soundtrack; 480p on 24 GB, API + UI graphs.
---

# H3 Ripple — carry one edited frame through a shot

Operating rules live in `../SKILL.md`; the H3 family is in `../minimaxh3/SKILL.md`. H3 Ripple is a
298 MB LoRA for **MiniMax H3 FL2VA** plus a node pack. You repaint one or two frames of an existing clip
and the LoRA carries that edit through the shot, keeping motion, camera, timing and the source audio.
**No prompt describes the change** — the picture is the instruction.

Use Ripple for **one part of a shot**: a prop, garment, object removal, the weather, or a single
character. Use Viggle Remake (`../viggle-remake/SKILL.md`) when a six-section prompt should describe a
whole-scene recast. Ripple is the more controllable tool when the change can be painted.

## Files

Files live in `../../workflows/h3-ripple/`.

| File | Format | Anchors | Nodes | Save prefix |
| - | - | - | - | - |
| `h3-ripple-simple.json` | UI | 1 (uploaded on the marker card) | 16 | `COMFY_WORKFLOWS/RIPPLE_EDIT` |
| `api/ripple-one-anchor.api.json` | API | 1 (`edited_anchor_1`) | 16 | `COMFY_WORKFLOWS/RIPPLE_EDIT` |
| `api/ripple-two-anchor.api.json` | API | 2 (`edited_anchor_1`, `edited_anchor_2`) | 17 | `COMFY_WORKFLOWS/RIPPLE_EDIT2` |

The UI file is the patched official `H3_Ripple_Simple` workflow at the tested 124-frame / 0.41 MP
setting. The API files are the agent/MCP path and the tested graphs. The source graphs were verified
before sanitization; the public copies were conversion-validated and statically validated, not
re-rendered end-to-end.

## Requirements

- **ComfyUI 0.45.0 or newer.**
- **`ComfyUI-WepeNerd`** — MIT, **GitHub only** (not on the Comfy Registry). `scripts/install_nodes.py`
  clones it and installs its requirements (`Pillow`, `numpy`, `scipy`, `av`). Restart ComfyUI after
  installing; the `WN_*` nodes do not appear until then.
- Core `ModelAttentionBackend`, `lcm`, `ManualSigmas`/`BasicScheduler`, and the H3 loaders.
- No other custom pack is needed for this family.

## Models

| Role | File | Size |
| - | - | - |
| Ripple LoRA | `H3/minimax_H3_Ripple-v1.safetensors` | 0.3 GB |
| base | `minimax/minimax_h3_fl2va_pruned_int8_convrot.safetensors` | existing H3 |
| Pika Flex adapter | `minimax/pika/pika_h3_flex_fl2va_v1_bf16.safetensors` | existing H3 |
| text encoder | `qwen3vl_32b_minimax_h3_int8_convrot.safetensors` (`minimax`) | existing H3 |
| video VAE | `minimax/minimax_h3_video_vae_fp16.safetensors` | existing H3 |

The Ripple LoRA goes in `models/loras/H3/` (the graph loads `H3\minimax_H3_Ripple-v1.safetensors`).
`--only ripple` fetches just the LoRA; add `h3` for the shared base, adapters and VAEs
(`--only h3,ripple`).

## Graph

```text
UNETLoader(fl2va pruned int8)
  -> LoraLoaderModelOnly(Pika Flex, 1.0)
  -> LoraLoaderModelOnly(Ripple, 1.0)
  -> ModelAttentionBackend("comfy kitchen attention") -> BasicScheduler + BasicGuider
CLIPLoader(minimax) + VAELoader(h3 video vae)
WN_RippleClip(video, duration, megapixels, window_start, markers) -> ripple
LoadImage(edited anchor 1) -> WN_RippleApply.edited_anchor_1
WN_RippleApply -> positive + latent
RandomNoise -> SamplerCustomAdvanced(lcm, 6 steps, simple, CFG 1) -> VAEDecode
  -> WN_RippleOutput(save="shot + comparison")
```

`WN_RippleOutput` writes the MP4 itself (shot plus a silent source | result comparison), so there is no
separate `SaveVideo` node.

## API contract

- **`markers` is a JSON string**, not a widget list:
  `[{"id":1,"frame":40,"edited":"","edited_at":null}]`. `frame` is **0-based inside the window**.
  `40` is the 41st frame. Use `[]` or an empty string for one marker at the first frame.
- **`edited_anchor_N` binds to marker ID N**, not chronological order. Two anchors on a 124-frame clip:
  `frame` 40 and 99, `edited_anchor_1` and `edited_anchor_2`.
- **`duration` is seconds at 24 fps and snaps to H3's grid** (`17n+5`). `5.1667` s gives 124 frames.
- **`megapixels`** sets the output area. `0.4147` matches a 480×864 source; `1.0` gives 744×1340 from
  that source. Match the source canvas you want.
- The node **checks each edit against the frame it marked** and reports `frames 41 ✓` (or `?` with a
  note). A `?` means the anchor does not match its source frame — fix it before rendering.
- The public API graphs wire `edited_anchor_1` (and `2`); the UI file uses the marker-card upload.

## Anchors

An anchor is a frame of the source, repainted. Keep the clip's framing and aspect.

1. Extract the marker frame at 24 fps, 0-based:
   `ffmpeg -i source.mp4 -vf "select=eq(n\,40)" -frames:v 1 anchor_in.png`
2. Repaint it with the H3-Image edit graph (`../../workflows/h3-image/h3-image-edit.api.json`, copied to
   `work/scratch/`). Set `width`/`height` to the clip's aspect — 960×1728 for 9:16 — not the 2048²
   default. Keep the instruction local: "change only the umbrella… preserve face, pose, street, light".
   The tested anchors were painted this way.
3. Stage the result in the target's `input/` as `example.png` (or replace the filename in a scratch
   copy) and set the marker frame to the frame you painted.
4. One anchor is enough for a 5 s shot when the edit is visible at one moment. Add a second when the
   object changes size or leaves frame.

## Settings

- Pika Flex 1.0 → Ripple 1.0. **Do not** add the fastvideo/turbo stack on top.
- `lcm`, 6 steps, `simple`, CFG 1, denoise 1. Seed is fixed at 123456 in the public graphs.
- 124 frames / 5.1667 s, 24 fps, 0.4147 MP in the public graphs.
- Keep `WN_RippleApply`'s propagation prompt unchanged. Describe the edit in the picture, not the text.

## Results (RTX 4090 24 GB, 480×864 source, 124 f, 24 fps)

| Change | Signal | Source | Result | Repaint | Ripple |
| - | - | - | - | - | - |
| Coat → black leather biker jacket | yellow | 15.1 % | 0.5 % | 24.1 s | 72.9 s |
| Umbrella removed | red | 12.8 % | 0.6 % | 18.3 s | 63.5 s |
| Woman → white/orange robot | yellow | 15.1 % | 1.0 % | 17.8 s | 63.5 s |
| Heavy snowfall | white | 0.8 % | 28.4 % | 20.2 s | 74.7 s |
| Umbrella recolour at 1 MP | cyan | 0.3 % | 11.1 % | — | 201.0 s |

- **All five held for 124/124 frames.** The umbrella recolour test (turquoise polka dots) also carried
  through every frame, including all frames *before* the anchor: red 23.3 % → 1.7 %, cyan 0.58 % →
  20.9 %.
- **Object removal is the strongest case.** Buildings, neon and rain behind the umbrella are invented,
  yet it holds every frame with no colour leaking from the earlier edit.
- **A garment on a moving body works** as cleanly as a held prop; silhouette, trousers and walk stay put.
- **A whole-subject recast from one anchor survives** the shot and keeps the held prop.
- **Global weather works**, which the model card does not promise: white coverage 0.8 % → 28.4 %,
  including snow on shoulders and the umbrella.
- **1 MP costs ~3×, not 4×**: 201 s at 744×1340 vs ~70 s at 478×862. The lower cyan percentage at 1 MP
  is the larger canvas, not a weaker edit.
- **One anchor was enough every time** in these tests.
- **Two anchors are equivalent, not better**, on a shot where one edit is visible: 1 anchor 77 s, 2
  anchors 60 s (second run warm), both 124/124. Add a second only when the object needs it.

## Cost

`~1 min` per 5 s window at 0.41 MP on a 24 GB card, plus ~20 s to repaint each anchor with H3-Image.
At 1 MP the window is ~3.3 min. A 10 s shot is two windows, rendered separately.

## Gotchas

- **Not a mask.** The whole window is re-diffused: PSNR against the source is ~14 dB, Laplacian rises
  200.6 → 318.5, and small background details can drift. Review the comparison, not just the edit.
- **Output is 2 px smaller than the source** (478×862 from 480×864). `WN_RippleClip` trims to a content
  rect on the model's grid; do not assume identical geometry when compositing.
- **Fast motion, occlusion and large viewpoint changes are the failure modes.** Every tested source was
  a slow walk. Split or pick anchors with those in mind.
- **Anchors must match the clip's framing and aspect.** The node warns on an aspect mismatch and flags a
  wrong-frame anchor with `?`.
- **A submitted prompt that never lands in `/history` means a server restart, not a slow render.** One
  anchor job sat for an hour with an empty queue and no history entry; after rebooting ComfyUI it ran in
  20 s. If `wait` times out on an idle queue, check `/system_stats` and restart instead of resubmitting.
- **`/history` does not survive a restart.** Collect outputs as each job finishes; a reboot clears the
  first window's `prompt_id`.
- **The `WN_*` nodes need a restart after install.** Nothing else registers them.
- **`WN_RippleClip.video` is a filename**, not a link: the node reads from the target's `input/`.
- **Do not stack turbo/fastvideo adapters.** Pika Flex + Ripple, `lcm`, 6 steps, CFG 1 is the contract.

## Verify before production

```bash
python scripts/validate_workflow.py workflows/h3-ripple/api/ripple-one-anchor.api.json --url http://<host>:<port>
python scripts/validate_workflow.py workflows/h3-ripple/api/ripple-two-anchor.api.json --url http://<host>:<port>
comfy run --workflow workflows/h3-ripple/h3-ripple-simple.json --print-prompt --host <host> --port <port>
```

Check `/object_info/WN_RippleClip`, `/object_info/WN_RippleApply`, and `/object_info/WN_RippleOutput`.
Confirm the source is 24 fps and at least 124 frames, and that `megapixels` matches the canvas you want.
