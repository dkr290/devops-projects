# LTX Director Complete Production Guide (LTX-2.5 GGUF on RTX 3090)

Dedicated handbook for **[`LTX-2.5_I2V_LTXDirector_OptionalTwoStage_GGUF.json`](LTX-2.5_I2V_LTXDirector_OptionalTwoStage_GGUF.json)** — covering fast `1280×704` rendering, anti-flash tuning, optional LoRAs, and **sliding-window / chaining workflows for 30 s, 60 s, and multi-minute AI movies** on a 24 GB RTX 3090.

---

## 1. Setup & Workflow Overview

This workflow mirrors [WhatDreamsCost's official LTX Director v2](https://github.com/WhatDreamsCost/WhatDreamsCost-ComfyUI) node graph, adapted for **LTX-2.5 GGUF + Gemma 4 int8** with RTX 3090 optimizations:

- **Required custom nodes (keep updated):**
  - [`WhatDreamsCost-ComfyUI`](https://github.com/WhatDreamsCost/WhatDreamsCost-ComfyUI) **v2.0.4+** *(adds model caching, 1.5–3× faster single-segment runs, SageAttention masking fixes, IC-LoRA / Ingredients track, timeline save/load)*
  - [`ComfyUI-GGUF`](https://github.com/city96/ComfyUI-GGUF)
  - Latest ComfyUI + [`ComfyUI-LTXVideo`](https://github.com/Lightricks/ComfyUI-LTXVideo)
- **Do NOT install competing Director forks alongside it** (e.g., `CGlide/LTX-2.5-Director`): they register the exact same node names and conflict in `custom_nodes/`. Official `WhatDreamsCost-ComfyUI` v2.0.4+ is faster, better maintained, and supports model caching + Retake + Ingredients.
- **Built-in workflow defaults:**
  - Resolution: **`1280×704`** (`divisible_by = 64` → Stage 1 runs `640×352`, Stage 2 refines ×2 to `1280×704`)
  - Toggle: **`RUN STAGE 2?`** (`ON` = 2-stage 8+3 steps, `OFF` = fast 1-stage 8 steps at `1.0×`)
  - Samplers: **`euler`** in both Stage 1 and Stage 2 (cleanest, least flicker)
  - Prompt Relay transition softness: **`epsilon = 0.4`**
  - Tiled VAE decode: **`VAEDecodeTiled`** (`tile_size = 512`, `overlap = 64`, `temporal_size = 64`, **`temporal_overlap = 16`**)
  - Optional LoRAs: **2 bypassed `LoraLoaderModelOnly` slots** in Group 1 (`Ctrl+B` to enable)
  - Continuation helper: auto-saves **`video/LTX25_Director_last_frame_*.png`** on every run

---

## 2. Input Image Rules (Why NOT to Feed 4K Stills)

Do **not** upscale images to 4K before dropping them into LTX Director for `1280×704` video:

- Inside `ltx_director.py`, every image on the timeline is immediately resized down to `custom_width × custom_height` (`1280×704`) using PyTorch **`bilinear` without anti-aliasing**, and then resized down again to `640×352` for Stage 1.
- Downscaling >3× (`3840×2160` → `1280×704`) with non-antialiased bilinear adds **aliasing/shimmering** on fine hair, eyelashes, and fabric, while wasting RAM and load time.
- **Best input size for `1280×704` video:**
  - **`1280×704` exact** *(skips Director's resize completely — fastest and sharpest)*, or
  - **`1344×768`** *(native ~1 MP FLUX.2 / Qwen-Image-Edit still)*.
- If you already have 4K stills you love, run them through [`../Image/Image_Downscale_Prep_For_FluxQwen.json`](../Image/Image_Downscale_Prep_For_FluxQwen.json) (`USE EXACT WIDTH/HEIGHT? = ON` → `1280×704`, `area` resampling) first, render fast at `1280×704`, and upscale the finished video afterward.
- For all aspect ratios (`16:9`, `9:16`, `4:5`, `1:1`, `21:9`) and why never to mix `1024×1024` stills with `16:9` video, see [`../RESOLUTIONS-CHEATSHEET.md`](../RESOLUTIONS-CHEATSHEET.md).

---

## 3. Resolution & Single-Pass Duration Limits (RTX 3090, 24 GB)

LTX-2.5 requires **`8n + 1`** frames at **24 fps** and dimensions divisible by **`64`** in LTX Director.

### Resolution Presets (`custom_width × custom_height` inside LTX Director)

> Always enter the **FINAL target size** in `custom_width` / `custom_height` inside **LTX Director** (keep `divisible_by = 64`). Everything else scales automatically when you flip `RUN STAGE 2?`.

| Preset | Input PNG | Type in Director | Auto 2-Stage (ON) | 1-Stage Draft / Notes |
|---|---|---|---|---|
| **16:9 Fast (Default)** | **`1280×704`** *(or `1344×768`)* | **`1280×704`** | `640×352` → **`1280×704`** | `896×512` draft; **best movie default**, upscale to 4K later |
| **16:9 Universal 1 MP** | **`1344×768`** | **`1344×768`** | `672×384` → **`1344×768`** | Zero-resize match for FLUX, Qwen, Pika H3 & LTX |
| **16:9 Wide HQ** | `1344×768` | **`1536×896`** | `768×448` → **`1536×896`** | `768×448` draft; sharper direct renders on 3090 |
| **16:9 Full HD** | `1344×768` *(or `1920×1088`)* | **`1920×1088`** | `960×544` → **`1920×1088`** | 2-Stage ON only; slower, best for 5–8 s hero shots |
| **9:16 Vertical (Fast)** | **`704×1280`** *(or `768×1344`)* | **`704×1280`** | `352×640` → **`704×1280`** | `512×896` draft; fast Shorts / Reels |
| **9:16 Vertical (HQ)** | `768×1344` | **`896×1536`** | `448×768` → **`896×1536`** | `448×768` draft; sharper direct vertical renders |
| **1:1 Square** | **`1024×1024`** | **`1024×1024`** | `512×512` → **`1024×1024`** | `512×512` or `768×768` draft |
| **21:9 CinemaScope** | **`1536×640`** | **`1536×640`** | `768×320` → **`1536×640`** | `1024×448` draft; ultrawide (~2.4:1) |

### Single-Pass Duration Limits (`Q6_K` @ `1280×704` 2-Stage)

| Clip Length | Frames (`8n+1`) | Ideal Images | RTX 3090 Verdict |
|---|---:|---|---|
| **5–6 s** | 121–145 | 1–2 images | Very fast & rock-solid |
| **8 s** | 193 | **2–3 images** | **Sweet spot** — best motion, audio, and speed |
| **10 s** | 241 | **3–4 images** | Comfortable max at `1280×704` 2-stage with `Q6_K` |
| **12–15 s** | 289–361 | 4–5 images | Tight — needs `UD-Q4_K_XL` or lower res (`960×544`) |
| **30 s (1 pass)** | 721 | — | **Avoid 1 pass** (~13× heavier than 8 s → OOM/drift). Use Section 5! |

---

## 4. Complete Anti-Flash & Transition Tuning Reference

If you see flashes, brightness pops, temporal seams, or abrupt snaps between scenes/keyframes, check and tune these parameters in order:

| Parameter & Location | Default | What to Tweak & Why |
|---|---|---|
| **`epsilon`** (`LTXDirector`) | **`0.4`** | Prompt Relay softness. **`0.35–0.65`** = smooth continuous scenes without boundary flashes; **`0.001`** = hard jump-cuts only. |
| **Keyframe `guide_strength`** (timeline block) | `1.0` (UI) | Keep **Start = `0.85–1.0`**, lower **Middle / End to `0.6–0.8`** so LTX eases in instead of snapping hard for 2–4 frames. |
| **Keyframe Spacing & End Pin** (timeline) | — | Keep **≥ 1.5–2.5 s** (`36–60` f) between images (8-frame VAE stride). Always right-click last image → **Pin as End Frame**. |
| **Samplers** (`KSamplerSelect`, Nodes 16 & 25) | **`euler`** (both) | Deterministic **`euler`** = least flicker. Avoid `euler_ancestral` on multi-segment timelines; optionally test `res_2s` or `euler_cfg_pp`. |
| **Stage 1 Denoise / Sigmas** (`ManualSigmas`, Node 17) | `1.0 → 0.0` (8 steps) | Keep Stage 1 full denoise (`1.0`). Flip **`RUN STAGE 2? = OFF`** first to verify whether a flash starts in Stage 1 or Stage 2. |
| **Stage 2 Refine Sigmas** (`ManualSigmas`, Node 26) | `0.909375, 0.725, 0.421875, 0.0` | If Stage 1 is clean but Stage 2 flashes/shifts color, try gentler sigmas: **`0.725, 0.421875, 0.2, 0.0`** or **`0.55, 0.35, 0.15, 0.0`**, or `BasicScheduler` (`linear_quadratic`, `4` steps, `denoise = 0.42`). |
| **`VAEDecodeTiled` `temporal_overlap`** (Node 32) | `tile=512, overlap=64, t_size=64, t_overlap=16` | Raising **`temporal_overlap` `8` → `16`** hides decode seams around frame 64/128. Also try **`temporal_size = 96, temporal_overlap = 16`** on 24 GB. If OOM, lower `tile_size` (`512 → 384 → 256`). |
| **`img_compression`** (`LTXDirector`) | **`18`** | Keep **`12–25`** (`12–18` for small faces). Setting `0` on sharp AI stills often makes anchor frames flash brighter. |
| **`image_attention_strength`** (`LTXDirectorGuide`) | `1.0` | Applies only when an **IC-LoRA** is selected in `ic_lora_name`. Lower to `0.6–0.85` if IC-LoRA and keyframes fight. |
| **`use_tiled_encode`** (`LTXDirectorGuide`) | `false` | Set **`true`** (`tile=256, overlap=64`) if encoding multiple keyframes or video clips spikes VRAM. |
| **`LTXDirectorCropGuides`** (Nodes 20 & 29) | Active | **Never bypass or remove** — skipping it causes severe end-of-clip flashes and color drift. |
| **Prompt Continuity** (Global + Segments) | — | Keep persistent look in **Global Prompt** and timed actions/dialogue in **Segment Prompts** (see Section 7). |

---

## 5. Making 30 s, 60 s & Multi-Minute AI Movies (Sliding & Chaining Tricks)

Because single-pass generation tops out at **8–10 s** on a 24 GB RTX 3090, the fastest and highest-quality way to produce **30 s, 60 s, or 3-minute AI movies** is building clips in **8–10 s blocks** using LTX Director's built-in **sliding window**, **`last_frame` chaining**, and **1-second video overlap**.

### Trick A — Sliding Window (`start_second` / `end_second`) on ONE Master Timeline
Best when you have a **full 30–60 s audio/music/dialogue track** and **4–10+ keyframes** and want everything timed to the exact beat.

1. Drop **all your keyframes** onto the main timeline at their real movie timestamps (e.g., `0s`, `7.5s`, `15s`, `22.5s`, `30s` for a 5-image / 30 s movie).
2. Drop your **full 30 s or 60 s master audio track** onto the audio track and enable `use_custom_audio = true` (`inpaint_audio = true` to fill silent gaps with ambience, or `false` to lock the full track).
3. Write your **Global Prompt** once (locks lighting, style, character, and color grade across the whole movie) and write each **Segment Prompt** on its block.
4. **Save the timeline JSON** inside LTX Director so you never lose your layout!
5. Now **slide the render window (`start_second` → `end_second`)** in **8–10 s slices** (keeping `duration_seconds = 8` or `10`):
   - **Slice 1:** `start_second = 0` → `end_second = 10` → Queue (renders `0–10 s` + saves `last_frame_00001.png`)
   - **Slice 2:** `start_second = 10` → `end_second = 20` → Queue (auto-slices images, prompts, and audio for `10–20 s`!)
   - **Slice 3:** `start_second = 20` → `end_second = 30` → Queue
   - *(Repeat for `30→40`, `40→50`, `50→60`, etc. for 60 s+ movies!)*
6. **Seamless Anchor Tip for Sliding Slices:** If Slice 1 ends on a generated frame (no planned keyframe exactly at `10.0 s`), drop `LTX25_Director_last_frame_00001.png` onto the timeline at **`10.0 s`** (strength `0.9`) right before queuing Slice 2 so Slice 2 picks up from the exact pixel state where Slice 1 ended.

### Trick B — 1-Second Video-Overlap Slide (Zero-Pause Motion Carry-Over)
When chaining with a single `last_frame` PNG, fast camera pans or running/dancing motion can occasionally "restart" slightly at the join. Use **1-second video carry-over** to keep real velocity:

1. Render **Clip 1 (`0–8 s` or `0–10 s`)**.
2. Start **Clip 2** (e.g., `7–15 s` or `9–19 s`):
   - Drag the rendered **Clip 1 MP4** directly onto the **start (`0 s`)** of Clip 2's main timeline track and trim it to keep only its **last 1.0 second (24 frames)** (so LTX sees both position *and* real motion velocity!).
   - Place your next target keyframe(s) after that 1 s lead-in (e.g., Mid @ `4.5 s`, End @ `8 s` pinned).
   - Queue Clip 2.
3. In **DaVinci Resolve**, trim the **1.0 s overlap** off the front of Clip 2 (or crossfade 2–4 frames) — the motion flows straight across the join with zero pause!

### Trick C — Simple `last_frame` PNG Chain (Fastest for 4–5 Images → 30–32 s)
Great for clean storyboards where each image is a distinct beat (~7–10 s per transition):

- **5 Images → 32 s (`4 × 8 s` clips):**
  - Clip 1 (`0–8 s`): `Img 1` @ `0s` (`0.95`) → `Img 2` @ `8s` (Pin End, `0.75`)
  - Clip 2 (`8–16 s`): `last_frame_1.png` (or `Img 2`) @ `0s` (`0.95`) → `Img 3` @ `8s` (Pin End, `0.75`)
  - Clip 3 (`16–24 s`): `last_frame_2.png` (or `Img 3`) @ `0s` (`0.95`) → `Img 4` @ `8s` (Pin End, `0.75`)
  - Clip 4 (`24–32 s`): `last_frame_3.png` (or `Img 4`) @ `0s` (`0.95`) → `Img 5` @ `8s` (Pin End, `0.75`)
- **4 Images → 30 s (`3 × 10 s` clips):** `Img 1 → Img 2`, `Img 2 → Img 3`, `Img 3 → Img 4` (with optional `last_frame` handoff if End strength < `1.0`).

### Fast AI-Movie Production Routine (2–3× Faster Iteration)
1. **Draft pass (find winning seeds fast):** Set **`RUN STAGE 2? = OFF`**, drop `custom_width / height` to **`896×512`** (or `768×448`), `Stage 1 seed = randomize`, and render 1–3 quick takes of each 8–10 s slice to lock pacing, camera move, and lip-sync.
2. **Final pass (`1280×704`):** Lock each slice's winning Stage 1 seed (`fixed`), set `custom_width = 1280`, `custom_height = 704`, flip **`RUN STAGE 2? = ON`**, and render the keepers.
3. **Re-roll only bad slices:** Because every 8–10 s slice is independent, if seconds `12–14` have a weird hand or flash, you only re-render Slice 2 (or use **Retake Mode** on just those 2 seconds) instead of regenerating the entire 30–60 s movie.
4. **Assemble & master audio in DaVinci Resolve:** Line up all slices on your Resolve timeline, trim 1–3 frames (or the 1 s overlap) at joins, lay your **original clean WAV dialogue / ACE-Step music** underneath (muting or lightly blending the VAE-decoded track), and apply light color matching.
5. **Upscale to 1080p / 4K last:** Only upscale the final approved clips (or assembled movie) using [`LTX-2.5_V2V_TiledFusion_4K_Upscale_GGUF.json`](LTX-2.5_V2V_TiledFusion_4K_Upscale_GGUF.json), SeedVR2, or DaVinci Resolve Super Scale.

---

## 6. Using Optional LoRAs vs. IC-LoRAs

- **Standard Style / Character / Motion LoRAs (Group 1):**
  - Select `Optional LoRA 1` or `Optional LoRA 2` (`LoraLoaderModelOnly`, bypassed by default), press **`Ctrl+B`** to enable, pick your `.safetensors` file in `ComfyUI/models/loras/`, and set strength (`0.5–1.0`).
  - Wired **before** `LTXDirector` so both Stage 1 and Stage 2 receive the LoRA cleanly while keeping model caching intact.
- **IC-LoRAs (LTX Ingredients / Motion Control LoRAs):**
  - Keep Group 1's LoRA slots bypassed. Instead, choose the IC-LoRA inside **`ic_lora_name`** on **both** `LTXDirectorGuide` nodes (Stage 1 & Stage 2), then drag reference sheets or motion videos onto the Director's **IC-LoRA track**.

---

## 7. Companion AI System Prompts (LM Studio)

Use one of the two dedicated system prompts in `system-prompts/` to generate copy-paste-ready **Global Prompt + Segment Prompts** (and multi-clip 30 s / 60 s shot plans):

| Model You Are Running | System Prompt to Load in LM Studio | Format |
|---|---|---|
| **Standard LTX-2.5 / LTX-2.3** | [`../../system-prompts/LTX-Director-Prompts/SYSTEM_PROMPT.md`](../../system-prompts/LTX-Director-Prompts/SYSTEM_PROMPT.md) | Natural prose Global + Segment Prompts + Director Settings |
| **Baked IC-LoRA LTX-2.5** *(e.g. `ltx25_uncensored_v1.1` with speech/sound tags)* | [`../../system-prompts/LTX-Director-IC-LoRA-Prompts/SYSTEM_PROMPT.md`](../../system-prompts/LTX-Director-IC-LoRA-Prompts/SYSTEM_PROMPT.md) | Structured `[VISUAL]:` / `[SPEECH]:` / `[SOUNDS]:` + `[laughs]`/`[sighs]` + `Unscored` |

> **Camera Angles & Movements Reference:** See [`../../system-prompts/CAMERA-GUIDE.md`](../../system-prompts/CAMERA-GUIDE.md) for all shot sizes, camera angles, LTX-safe movements, lenses, and multi-segment continuity combos.

**Example request for planning a 30 s multi-clip movie in LM Studio:**
> *"Plan a 30-second video split into three 10-second LTX Director clips (continuous lighting and color grade across all three clips) using 4 keyframes: Img 1 entering the rain-lit alley, Img 2 stopping under a neon sign, Img 3 turning toward a doorway, Img 4 stepping inside. Give me one shared Global Prompt plus Segment Prompts for Clip 1 (0–10s), Clip 2 (10–20s), and Clip 3 (20–30s). Unscored, natural rain ambience."*
