<p align="center">
  <a href="https://comfie.st">
    <img src="assets/logo.png" alt="Comfiest — a sleeping cat on a cozy purple armchair" width="480">
  </a>
</p>

<h1 align="center">Comfiest</h1>

<p align="center">
  <strong>com·fi·est</strong> <em>adjective</em><br>
  <em>informal</em> : the superlative form of <strong>comfy</strong> —<br>
  the most comfortable, cozy, or providing the greatest degree of physical ease and relaxation.<br>
  <strong>comfy</strong> <em>noun</em> : ComfyUI
</p>

<p align="center">
  <strong>A local-first, open-weights video production suite for ComfyUI — driven by your agent.</strong>
</p>

<p align="center">
  <a href="https://comfie.st"><img src="assets/icon.png" alt="" width="20" height="20" align="absmiddle"> <strong>Comfie.st</strong></a> · built by <a href="https://byMAR.CO">byMAR.CO</a>
</p>

<p align="center">
  <a href="https://comfie.st">Website</a> ·
  <a href="#start-here-point-your-agent-at-the-repo">Start here</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#workflow-catalog">Workflows</a> ·
  <a href="#requirements">Requirements</a> ·
  <a href="#contributing">Contributing</a>
</p>

<p align="center">
  <a href="https://youtu.be/MOtF6weKl6c">
    <img src="assets/video-thumb.jpg" alt="Watch the video: Comfiest" width="640">
  </a>
</p>

---

## New in Comfiest

> **NEW — MiniMax H3 just leveled up.** Comfiest ships the latest H3 innovations as runnable graphs and
> agent skills, not just links:
>
> - **Pika H3 Turbo LoRAs** — the official [Pika H3 Flex adapters](https://huggingface.co/Comfy-Org/MiniMax-H3/tree/main/loras)
>   from [Pika-Labs/Pika-H3-Flex](https://huggingface.co/Pika-Labs/Pika-H3-Flex) at the 6-step LCM
>   contract, 24 fps, with text, first/last-frame, and reference modes.
>   [Pika T2V](workflows/minimaxh3/api/pika-h3-t2v.api.json)
> - **Upscale refiner LoRA** — the [Regenerate-2K refiner LoRA](https://huggingface.co/Kijai/MiniMax-H3-experimental/blob/main/loras/minimax_h3_open_regenerate_2k_refiner_rank_16_bf16.safetensors)
>   plus latent 2× upscale for 2560×1440 finals. [Upscale workflows](workflows/minimaxh3/api/)
> - **Fidelity 2K refiner** — a 0.2 GB rank-21 [Open-H3-Regenerate-2K-IC LoRA](https://huggingface.co/Kijai/MiniMax-H3-experimental/blob/main/loras/minimax_h3_open_regenerate_2k_ic_lora_avg_rank_21_bf16.safetensors)
>   plus LMS Sharp, with no HyperFlow and no patching. It holds 32.4 dB PSNR to a Pika draft and keeps
>   the draft audio bit-aligned. [IC upscale](workflows/minimaxh3/api/upscale-minimax-2k-ic.api.json)
> - **16 MP native image model** — MiniMax-H3-Image: 33.1B, 6-step CFG 1, 4–16 MP natively, exact
>   multi-line text, and 1/2/4-reference edit graphs (up to 16 supported). [H3-Image T2I](workflows/h3-image/h3-image-t2i-16mp.api.json),
>   [edit](workflows/h3-image/h3-image-edit.api.json), [2-ref](workflows/h3-image/h3-image-edit-2ref.api.json),
>   [4-ref](workflows/h3-image/h3-image-edit-4ref.api.json)
> - **Streaming 4× video upscale** — ReCaVSR: one-step diffusion VSR on Wan2.2, 16.9 MP on 24 GB, with
>   source audio and frame rate preserved. [ReCaVSR X4](workflows/recavsr/api/video-upscale-recavsr-x4.api.json)
> - **Recast or edit any clip** — Viggle Remake: a two-LoRA H3 pair for character swaps, object removal
>   and weather/setting changes, driven by painted frames; source motion, camera and soundtrack are kept.
>   [Swap](workflows/viggle-remake/api/viggle-remake-swap.api.json),
>   [edit](workflows/viggle-remake/api/viggle-remake-edit.api.json)
> - **Carry one edited frame through a shot** — H3 Ripple: repaint a single frame and the LoRA propagates
>   that change across all 124 frames, before and after the anchor, keeping motion and soundtrack.
>   [Ripple](workflows/h3-ripple/api/ripple-one-anchor.api.json)
> - **Looping videos** — seamless 154-frame H3 loops with synchronized audio and a ×2 seam check,
>   built on the [MiniMax H3 base](https://huggingface.co/Comfy-Org/MiniMax-H3).
>   [Perfect loop](workflows/minimaxh3/api/perfect-loop-minimax-h3.api.json)
>
> These are brand-new innovations in the MiniMax H3 ecosystem, and Comfiest supports all eight.

> **NEW — Ideogram 4.6 joins the image lineup.** Ideogram's open-weights image model, native
> ComfyUI 0.48: in-image text that spells correctly, a magic-prompt rewriter that turns a brief
> into the caption 4.6 was trained on, and single-change edits whose snapback pass restores every
> pixel you did not ask to touch. 12 steps at CFG 1, no custom node packs.
> [T2I](workflows/ideogram46/api/ideogram46-t2i.api.json) ·
> [edit](workflows/ideogram46/api/ideogram46-edit.api.json)

Comfiest packages the parts of an AI production pipeline that normally live in someone's head:
model routing, workflow templates, hardware limits, submission loops, output provenance, and the
small traps that waste a render. Point a coding agent at this repository and it can set up the MCP
bridge, pick the right model for a shot, run it, and collect the result.

Built for the [Comfy Org Open Source Higgsfield](https://comfy.org/open-source-higgsfield) challenge.

| Create | Models and capabilities |
| --- | --- |
| **Images from text** | Krea 2 Turbo, Flux.2 Klein 9B, MOSS-Image, MiniMax-H3-Image, P-H3-Image, Ideogram 4.6 |
| **Image edits** | Krea 2 Edit, Flux.2 Klein 9B reference edit (1–4 references), MiniMax-H3-Image (1/2/4-ref graphs; up to 16 supported), P-H3-Image (up to 9 references), Ideogram 4.6 snapback edit |
| **Speech** | Fish Audio Drama 3 — single/dual speaker, voice clone |
| **Music** | YuE2 3B, MiniMax Music 3 |
| **Video from text or references** | MiniMax H3 — Pika H3 Flex 6-step default, fastvideo variants, 1–2 pictures, video/audio references, forced lip-sync, character swap |
| **Video recast / edit** | Viggle Remake — H3 LoRA pair for character swaps, object removal, and setting/weather changes |
| **Edit one part of a shot** | H3 Ripple — repaint 1–2 frames; the LoRA carries it across the whole shot |
| **Video with joint audio** | LTX-2.5 22B distilled — text, identity reference, or first frame |
| **Video upscale / restoration** | RelayVSR X2 — one-step pixel-space 2×; ReCaVSR X4 — one-step streaming 4× with audio passthrough |
| **2K upscale / refine** | MiniMax H3 refiner — latent-space t2v/v2v upscale to 2560×1440, with 2-step re-synthesis or 3-step IC fidelity |
| **Seamless loops** | MiniMax H3 Perfect Loop — text-to-looping-video with synchronized audio |
| **Mattes / segmentation** | SAM3 — text-prompted image/video luma mattes, native ComfyUI nodes |

**No partner nodes. No API keys. No credits.** Everything runs on your own ComfyUI with open weights.

---

## Start here: point your agent at the repo

The primary interface is an agent. Open this repository in Claude Code, OpenCode, Codex, Cursor, or
any client with MCP support, and say:

> **“Set up Comfiest for my ComfyUI server, then run the fox demo and show me the output.”**

The agent should:

1. Read [`README.md`](README.md), [`COMFY-SETUP.md`](COMFY-SETUP.md), and [`skills/SKILL.md`](skills/SKILL.md).
2. If ComfyUI is not installed, follow [`COMFY-SETUP.md`](COMFY-SETUP.md) to install ComfyUI, the node packs, and the models.
3. Install/register the `comfy-*` MCP server for your ComfyUI host using [`MCP-SETUP.md`](MCP-SETUP.md).
4. Confirm the target with `server_info()` and `/system_stats`.
5. Pick a workflow from the routing table and submit it with `run_workflow`.
6. Collect the output into `work/outputs/<project>/<date>/<prompt_id>/` and verify its size.

### Add the skills to your agent

If your agent supports skills:

- Copy `skills/SKILL.md` to `<client-skills>/comfiest/SKILL.md` for the umbrella rules and routing.
- Copy `skills/minimaxh3/`, `skills/minimaxh3-pika/`, `skills/minimaxh3-character-replace/`,
  `skills/minimaxh3-upscale/`, `skills/minimaxh3-perfect-loop/`, `skills/ltx2-5/`, `skills/relayvsr/`,
  `skills/ph3-image/`, `skills/h3-image/`, `skills/ideogram46/`, `skills/recavsr/`, `skills/viggle-remake/`,
  `skills/h3-ripple/`, `skills/sam3/`, `skills/prompt-writing/`,
  `skills/workflow-development/`, and `skills/fish-audio-drama3/` as sibling skill directories if your
  client discovers each skill separately. `skills/prompt-writing/` contains nine family skills; copy
  its child directories individually if your client requires a flat layout.

The umbrella carries the hard rules and routing; the subskills carry family and recipe detail.

## What your agent gets

- **Routing that respects hardware.** Krea/Flux/MOSS/H3-Image/Ideogram 4.6 for images, YuE2/Music 3 for songs,
  Drama 3 for speech, MiniMax H3/Pika for video, 2K refine, 4× upscale, recast/edit, anchor-edit
  propagation, and seamless loops.
  Heavy models are called out before they blow up a 24 GB card.
- **Workflow templates that actually run.** UI files for ComfyUI, pre-slimmed `api/*.api.json`
  mirrors for MCP execution, and conversion notes for the frontend-only nodes that break API runs.
- **A development loop for new workflows.** Scratch copies, UI-to-API conversion, target preflight,
  submit/poll/collect, run-log entries, and a promotion checklist in
  [`skills/workflow-development/SKILL.md`](skills/workflow-development/SKILL.md).
- **A native matte primitive.** SAM3 image/video segmentation with open-vocabulary prompts, coverage
  checks, and alpha-WebM compositing — no character-replacement graph required.
- **A second video family.** LTX-2.5 22B distilled generates video and audio in one pass from text,
  an identity reference, or a first frame.
- **Prompt-writing skills for every family.** Krea, Flux, MOSS, H3-Image, Ideogram 4.6, LTX, YuE2, Music 3, and
  Drama 3 prompts get the model-specific structure instead of a one-line caption.
- **A submission loop that survives real life.** `wait: false` + `/history` polling, direct output
  URL fallback when local job state lags, one-job-per-target discipline.
- **Provenance by default.** Every file lands under a `prompt_id` folder with a run-log entry; vision
  QA is allowed only on your own outputs.
- **A writable workspace.** `work/` is the only place agents create files; the shipped workflows stay
  intact.

## Quick start

### 1. Set up ComfyUI

Install ComfyUI 0.45 or newer with the node packs and models listed in
[`skills/SKILL.md`](skills/SKILL.md#target-requirements). A 24 GB-class GPU is the baseline. Drama 3
loads 38.6 GB of experts into system RAM; use a high-RAM host.

For a complete, copy-pasteable install — ComfyUI, all 18 custom-node packs, every model, and the
TensorRT depth engine — follow [`COMFY-SETUP.md`](COMFY-SETUP.md). It includes two scripts:

```bash
python scripts/install_nodes.py --comfyui "$COMFYUI"
python scripts/download_models.py --comfyui "$COMFYUI"
```

### 2. Connect the MCP bridge

Comfiest talks to ComfyUI through [`comfy-mcp`](https://github.com/Comfy-Org/comfy-mcp), a thin stdio
server around `comfy-cli`.

```bash
# macOS / Linux
python -m venv ~/venvs/comfiest
~/venvs/comfiest/bin/pip install comfy-cli comfy-mcp
```

```powershell
# Windows PowerShell
python -m venv $env:USERPROFILE\venvs\comfiest
& "$env:USERPROFILE\venvs\comfiest\Scripts\pip" install comfy-cli comfy-mcp
```

Then register one server per ComfyUI target. Full instructions, environment variables, and client
snippets for OpenCode, Claude Code/Desktop, Codex, Cursor, Hermes, and a generic stdio client are in
[`MCP-SETUP.md`](MCP-SETUP.md).

### 3. Run your first workflow

Ask the agent for the fox demo, or submit directly:

```js
const run = await tools["comfy-<host>-<port>"].run_workflow({
  workflow_path: "<repo>/workflows/text2image-krea.json",
  wait: false
});
await tools["comfy-<host>-<port>"].job({ action: "wait", prompt_id: run.prompt_id });
await tools["comfy-<host>-<port>"].fetch_outputs({
  prompt_id: run.prompt_id,
  out_dir: "<repo>/work/outputs/fox-demo/<date>/" + run.prompt_id
});
```

Replace `<repo>` with the absolute path to this repository on the MCP host, and `<host>`/`<port>` with
one of your registered servers.

## Demo inputs

The demo prompts are self-contained, but the reference-driven workflows expect files on the ComfyUI
host:

| Workflow | Expected input | How to supply it |
| --- | --- | --- |
| Krea / Flux edit | `example.png` | Stage in `work/uploads/<project>/`, upload with `upload_file`. The Klein 2/3/4-ref graphs need every `LoadImage` slot set; all defaults are `example.png`. |
| Drama 3 clone variants | `example.wav` | Upload clean single-speaker clips and replace the transcript placeholders to match. |
| MiniMax H3 reference variants | `example.png`, `example.mp4`, `example.wav` | Upload the slots the variant uses; every image slot uses the same placeholder. |
| LTX-2.5 ref2v / i2v | `example.png` | Upload a subject image for ref2v, or a first frame for i2v; replace the file in `work/uploads/<project>/`. |
| RelayVSR | `example.mp4` | Upload the source clip; output is 2× its size and keeps its audio. |
| ReCaVSR | `example.mp4` | Upload the source clip; output is 4× its size and keeps its audio and frame rate. |
| Viggle Remake | `example.mp4` + `example.png` | Upload a 24 fps source clip and one painted reference frame; both modes default to `example.*`. |
| H3 Ripple | `example.mp4` + `example.png` | Upload a 24 fps source clip and the repainted marker frame; set the marker to the frame you painted. |
| IC 2K refiner | `example.mp4` | Upload a Pika H3 Flex 1344×768 draft; the graph refines it to 2K and muxes its audio. |
| H3-Image edit | `example.png` | Upload the source picture and each reference; every image slot defaults to `example.png`. |
| P-H3-Image edit | `example.png` | Upload the subject plus 3–4 references; every image slot defaults to `example.png`. |
| Ideogram 4.6 edit | `example.png` | Upload the picture to edit; the output canvas follows its size (snapback restores untouched pixels). |

> **Voice-clone inputs:** The transcripts in the TTS templates are placeholders (“The quick brown
> fox…”). A clone only works when the transcript matches the clip word for word, so replace both.

## Workflow catalog

| Task | Model | Workflow | Notes |
| --- | --- | --- | --- |
| Photoreal text → image | Krea 2 Turbo | [Text to image](workflows/text2image-krea.json) | 1024×1280, 14 steps, no LoRA |
| Identity-preserving edit | Krea 2 Edit | [Image edit](workflows/image2image-krea-edit.json) | reference image + instruction |
| Stylized text → image | Flux.2 Klein 9B | [Text to image](workflows/text2image-fluxklein.json) | 4-step RES4LYF |
| Reference edit | Flux.2 Klein 9B | [1 ref](workflows/image2image-fluxklein.json), [2 ref](workflows/image2image-fluxklein-2ref.json), [3 ref](workflows/image2image-fluxklein-3ref.json), [4 ref](workflows/image2image-fluxklein-4ref.json) | ordered reference list; reference 1 sets the canvas |
| Fast photoreal still / keyframe | MOSS-Image | [Text to image](workflows/text2image-moss.json) | 8-step DMD; 1776×1184; optional prompt upsampler |
| Multi-reference image edit | P-H3-Image | [4 ref](workflows/ph3-image/ph3-image-edit-4img.api.json), [5 ref](workflows/ph3-image/ph3-image-edit-5img.api.json), [T2I](workflows/ph3-image/ph3-image-t2i.json) | w4a8; up to 9 refs; 4 MP |
| 16 MP text → image | MiniMax-H3-Image | [4 MP](workflows/h3-image/h3-image-t2i-4mp.api.json), [16 MP](workflows/h3-image/h3-image-t2i-16mp.api.json) | 6-step CFG 1; 4096² native; exact multi-line text |
| H3-Image reference edit | MiniMax-H3-Image | [1 ref](workflows/h3-image/h3-image-edit.api.json), [2 ref](workflows/h3-image/h3-image-edit-2ref.api.json), [4 ref](workflows/h3-image/h3-image-edit-4ref.api.json) | object replacement; identity + garment + prop + setting; local attribute changes |
| Typography-first text → image | Ideogram 4.6 | [Text to image](workflows/ideogram46/api/ideogram46-t2i.api.json) | 12-step CFG 1; exact multi-line text; optional magic-prompt rewriter |
| Single-change image edit | Ideogram 4.6 | [Reference edit](workflows/ideogram46/api/ideogram46-edit.api.json) | snapback restores untouched pixels; canvas follows the reference |
| Song from style + lyrics | YuE2 3B | [Style + lyrics](workflows/text2music-yue2.json) | 120 s, vocals |
| Song from caption + lyrics | MiniMax Music 3 | [Caption + lyrics](workflows/text2music-minimaxmusic3.json) | tiled audio decode |
| Speech / voice clone | Fish Audio Drama 3 | [Speech workflows](workflows/fishdrama3/) | 4 variants, 1–2 speakers |
| Video + audio | MiniMax H3 / Pika H3 Flex | [Pika T2V](workflows/minimaxh3/api/pika-h3-t2v.api.json), [FL2VA](workflows/minimaxh3/api/pika-h3-fl2va.api.json), [Ref2VA](workflows/minimaxh3/api/pika-h3-ref2va.api.json) | Pika 6-step default; 14 fastvideo variants + 3 char-replace graphs |
| 2K upscale / refine | MiniMax H3 + refiner | [Upscale workflows](workflows/minimaxh3/api/) | t2v/v2v; 2560×1440; 5 s and 8 s; [IC fidelity pass](workflows/minimaxh3/api/upscale-minimax-2k-ic.api.json) |
| Seamless video loop | MiniMax H3 Perfect Loop | [Perfect loop workflow](workflows/minimaxh3/api/perfect-loop-minimax-h3.api.json) | 154 f / 6.42 s; audio; ×2 seam check |
| Image or video matte | SAM3 | [SAM3 workflows](workflows/sam3/api/) | text-prompted luma matte; image + video + tracker |
| Video with joint audio | LTX-2.5 22B distilled | [LTX workflows](workflows/ltx/api/) | t2v / ref2v / i2v; 512×960; 8.04 s |
| Video 2× upscale | RelayVSR X2 | [RelayVSR workflow](workflows/relayvsr/api/video-upscale-relayvsr-x2.api.json) | pixel-space 2×; audio passthrough; 24/48 fps sources |
| Video 4× upscale | ReCaVSR X4 | [ReCaVSR workflow](workflows/recavsr/api/video-upscale-recavsr-x4.api.json) | one-step streaming; 16.9 MP on 24 GB; audio + fps preserved |
| Video recast / edit | Viggle Remake | [Swap](workflows/viggle-remake/api/viggle-remake-swap.api.json), [edit](workflows/viggle-remake/api/viggle-remake-edit.api.json) | H3 LoRA pair; 1 painted ref; 480p; audio carried |
| Carry one edit through a shot | H3 Ripple | [1 anchor](workflows/h3-ripple/api/ripple-one-anchor.api.json), [2 anchors](workflows/h3-ripple/api/ripple-two-anchor.api.json), [UI](workflows/h3-ripple/h3-ripple-simple.json) | repaint 1–2 frames; 124/124 frames; 480p; audio carried |

MiniMax H3 is the video workhorse: text-to-video, 1–2 picture references, video/audio references,
forced-audio lip-sync, and character replacement. See
[`skills/minimaxh3/SKILL.md`](skills/minimaxh3/SKILL.md) for the variant matrix and
[`minimaxh3-character-replace`](skills/minimaxh3-character-replace/SKILL.md) for the swap pipeline,
[`minimaxh3-upscale`](skills/minimaxh3-upscale/SKILL.md) for 2K t2v/v2v refine, and
[`minimaxh3-perfect-loop`](skills/minimaxh3-perfect-loop/SKILL.md) for seamless 154-frame loops.

Before filling any prompt field, use the matching prompt writer from
[`skills/prompt-writing/`](skills/prompt-writing/README.md). They cover Krea, Flux, MOSS, Ideogram 4.6, LTX, YuE2,
Music 3, and Drama 3; the index maps each to its workflow.

## Repository layout

```text
.
├── README.md                # this file
├── LICENSE                  # MIT (repository); model weights keep their upstream licenses
├── COMFY-SETUP.md           # install ComfyUI, nodes, models, TensorRT engine
├── MCP-SETUP.md             # install, register, verify comfy-mcp
├── assets/
│   ├── icon.png             # site icon (cat mark, used in the header link)
│   └── logo.png             # project logo
├── skills/
│   ├── SKILL.md             # umbrella: rules, routing, operating loop
│   ├── minimaxh3/SKILL.md   # fastvideo variant matrix and execution notes
│   ├── minimaxh3-pika/SKILL.md  # Pika H3 Flex 6-step default
│   ├── minimaxh3-character-replace/SKILL.md
│   ├── minimaxh3-upscale/SKILL.md
│   ├── minimaxh3-perfect-loop/SKILL.md
│   ├── ltx2-5/SKILL.md                # LTX-2.5 video + joint audio
│   ├── relayvsr/SKILL.md              # RelayVSR X2 video upscale
│   ├── recavsr/SKILL.md               # ReCaVSR X4 streaming video upscale
│   ├── viggle-remake/SKILL.md         # Viggle Remake H3 recast/edit LoRAs
│   ├── h3-ripple/SKILL.md             # H3 Ripple anchor-edit propagation
│   ├── ph3-image/SKILL.md             # P-H3-Image multi-ref edit + T2I
│   ├── h3-image/SKILL.md              # MiniMax-H3-Image 4–16 MP T2I + edit
│   ├── ideogram46/SKILL.md            # Ideogram 4.6 T2I + snapback edit
│   ├── sam3/SKILL.md                  # native masking family
│   ├── prompt-writing/                # nine family prompt writers + README index
│   ├── workflow-development/SKILL.md   # edit -> validate -> run -> promote
│   └── fish-audio-drama3/SKILL.md
├── scripts/
│   ├── install_nodes.py     # clone/update custom nodes, pip requirements
│   ├── download_models.py   # Hugging Face downloads into ComfyUI folders
│   ├── validate_workflow.py # graph integrity (static) + live-target checks
│   ├── wait_job.py          # poll /history when the MCP wait fails
│   ├── fetch_output.py      # download outputs when fetch_outputs fails
│   └── comfy_api.py         # shared /history lookup with the ?max_items fallback
├── workflows/               # 85 workflow templates
│   ├── *.json
│   ├── fishdrama3/          # TTS base + variants
│   ├── h3-image/            # MiniMax-H3-Image T2I and edit
│   ├── ideogram46/          # Ideogram 4.6 T2I and snapback edit (UI + api/)
│   ├── ltx/                 # LTX-2.5 t2v/ref2v/i2v graphs
│   ├── ph3-image/           # P-H3-Image T2I and multi-ref edits
│   ├── recavsr/             # ReCaVSR X4 streaming video upscale
│   ├── relayvsr/            # RelayVSR X2 video upscale
│   ├── sam3/                # native image/video matte graphs
│   ├── viggle-remake/       # Viggle Remake swap/edit graphs
│   ├── h3-ripple/           # H3 Ripple anchor-edit graphs
│   └── minimaxh3/           # H3 base, UI variants, api/ mirrors
└── work/                    # writable agent workspace (not required to run)
    ├── inbox/  scratch/  uploads/  outputs/
    ├── analysis/  post/  exports/  logs/
    └── README.md
```

## Design principles

1. **Open weights only.** Every workflow is a local ComfyUI graph. No partner/cloud nodes, no API
   keys, no credits.
2. **Agent-native.** The skill is written for a machine reader: explicit rules, exact filenames, node
   IDs, known failure modes, and a provenance contract.
3. **Templates, not lock-in.** Copy a workflow to `work/scratch/`, change it, run it. The shipped
   graphs are a starting point.
4. **One job per target.** Parallel work only across different ComfyUI hosts.
5. **Provenance over vibes.** A `prompt_id`, a run-log row, and a non-zero file size prove a run
   happened. Vision is QA, not verification.
6. **Stable save prefixes.** Never rewrite a workflow's save prefix; identify and collect runs by
   `prompt_id`. The shared ComfyUI `output/` tree is not a place to invent folder names.

## Public-release sanitization

This repository is the sanitized public edition of a working production suite:

- Non-functional LoRAs (character, style, anatomy, adult-oriented) were removed. The surviving LoRAs
  are functional: MiniMax H3 turbo adapters (v1.2 and 4–8 step), Pika H3 Flex fl2va/ref2va, the 2K
  re-synthesis refiner, the rank-21 IC fidelity adapter, the LMS sharpener, the Viggle Remake
  swap/edit adapters, the H3 Ripple adapter, the LTX Best-FaceID identity LoRA, and the MOSS-Image DMD
  sampler.
- Every baked-in prompt was replaced with a neutral demo prompt (fox-themed for t2v). Reference
  image, video, and audio names were genericized to `example.*`.
- UI workflows were conversion-validated against a live ComfyUI target. Seven API graphs have since
  been executed end-to-end on 2026-11-10 — see the release-status note in
  [`skills/SKILL.md`](skills/SKILL.md#workflows) — but the rest have not. Run one job before relying on
  a template in production.

Add your own LoRAs and prompts in `work/scratch/`. If a look needs a custom LoRA, document it in your
fork rather than editing the shipped template.

## Requirements

- ComfyUI 0.45+ and frontend 1.57.1+ (Ideogram 4.6 needs 0.48+).
- `comfy-cli` + `comfy-mcp` (Python 3.12 tested).
- Node packs: the full set is installed by [`COMFY-SETUP.md`](COMFY-SETUP.md) — rgthree, RES4LYF,
  WAS, Easy-Use, various, KJNodes, VideoHelperSuite, Drama3, krea2edit, Conditioning Rebalance,
  PlagueKind, Context-Loop, BFSNodes, RelayVSR, ReCaVSR, Viggle Remake, WepeNerd (H3 Ripple),
  Fill-Nodes, Spectrum, Impact Pack, and Depth-Anything-TensorRT.
  Optional: Frame-Interpolation (the H3 graphs use Fill-Nodes `FL_RIFE`), the latent upscaler, and
  ComfyUI-GGUF (legacy GGUF graphs only).
- Models: Krea 2 Turbo/Edit, Flux.2 Klein 9B + Qwen3-8B fp8mixed, MOSS-Image, MiniMax-H3-Image w4a8 +
  image VAE (16 MP), P-H3-Image w4a8, Ideogram 4.6 int8 + Qwen3-VL-8B int8 + magic-prompt LoRA (gated
  repo) + the shared flux2-vae,
  YuE2 3B, MiniMax Music 3, Fish Audio Drama 3, MiniMax H3 fastvideo stack + Pika H3 Flex adapters +
  2K re-synthesis refiner/upscaler + rank-21 IC fidelity LoRA and the loop Turbo adapter, LTX-2.5 22B
  distilled + Gemma 4 12B + Best-FaceID identity LoRA, RelayVSR X2, ReCaVSR X4, Viggle Remake swap/edit
  LoRAs, the H3 Ripple LoRA, SAM3 segmentation. Exact filenames live in the workflow sections of
  [`skills/SKILL.md`](skills/SKILL.md); verify each host with `/object_info/<LoaderClass>` option
  lists. `/models/<folder>` can return an empty body even when the model is installed.
  The full download list, Hugging Face locations, and folder layout are in
  [`COMFY-SETUP.md`](COMFY-SETUP.md).
- GPU: 24 GB-class for video and Drama 3; 128 GB+ system RAM recommended for Drama 3.

Model weights are not distributed here. Download them from their upstream publishers and follow their
licenses.

## Contributing

Issues and PRs are welcome, especially new workflows, node-pack compatibility fixes, and agent
ergonomics.

- Keep workflows runnable: include both the UI file and, where useful, an API mirror under
  `workflows/<family>/api/`.
- Update `skills/SKILL.md` and the family README with inputs, settings, save prefix, and known traps.
- Run `comfy run --workflow <file> --print-prompt --host <host> --port <port>` before submitting.
- Never change a workflow's save prefix (`filename_prefix`) — retrieval is by `prompt_id`.
- Never commit `work/` contents, model weights, generated outputs, or credentials.

## License

Repository code and documentation: [MIT](LICENSE).

Workflow JSON is provided under the same MIT terms. Model weights, LoRAs, and node packs remain under
their own upstream licenses — check each model card before commercial use. “Comfiest” is not
affiliated with Comfy Org, Krea, Black Forest Labs, MiniMax, Fish Audio, or YuE2.

## Acknowledgments

ComfyUI and `comfy-mcp` by Comfy Org; Krea 2, Flux.2 Klein, YuE2, MiniMax H3/Music 3, and Fish Audio
Drama 3 by their respective teams; rgthree, RES4LYF, KJNodes, VideoHelperSuite, Frame Interpolation,
and the other node-pack authors who make these graphs possible.
