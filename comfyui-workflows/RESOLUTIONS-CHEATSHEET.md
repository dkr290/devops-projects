# Image → Video Resolutions Cheat Sheet (Fast Generation Best Practices)

Simple, practical rules for picking image and video sizes from start to finish — so your characters stay sharp and realistic, you never waste time upscaling images to 4K too early, and your RTX 3090 renders fast.

---

## Your Daily Best-Practice Defaults (Stick to These!)

If you just want **one fast, proven recipe** to follow every time without thinking:

### For 16:9 Widescreen Videos (Movies / YouTube) — **Recommended Default**
1. **Generate your Character Reference (full body, FLUX / Qwen):** **`768 × 1344`** *(vertical 9:16 portrait — sharp face & outfit)*
2. **Generate your Background (FLUX / Qwen):** **`1280 × 704`** *(or `1344 × 768`)*
3. **Merge Character + Background into Start / Mid / End Keyframe Images (FLUX.2 / Qwen-Image-Edit):** **`1280 × 704`** *(exact match — do NOT upscale to 4K!)*
4. **Type into LTX Director (`custom_width × custom_height`, `divisible_by = 64`):** **`1280 × 704`**
   - With **`RUN STAGE 2? = ON`**, LTX Director automatically runs Stage 1 at `640×352` and Stage 2 back up to **`1280×704`**.
   - With **`RUN STAGE 2? = OFF`** (fast seed tests), Stage 1 runs directly at **`1280×704`** (or drop to `896×512` for super-fast drafts).
5. **Final Video Upscale (only after your video is finished & approved):** Run the finished MP4 through [`LTX/LTX-2.5_V2V_TiledFusion_4K_Upscale_GGUF.json`](LTX/LTX-2.5_V2V_TiledFusion_4K_Upscale_GGUF.json) (or SeedVR2) → **`2560×1408` (2K)** or **`3840×2160` (4K)**.

### For 9:16 Vertical Videos (Shorts / Reels / TikTok)
- **Keyframe Image Size:** **`704 × 1280`** *(or `768 × 1344`)*
- **Type into LTX Director:** **`704 × 1280`** *(2-stage automatically runs `352×640` → `704×1280`)*
- **Final Video Upscale:** **`1408×2560`** or **`2160×3840` (4K Vertical)**

---

## Why Aspect Ratio Must Match (`1024×1024` Problem)

**Never drop a `1024×1024` (1:1 square) image into a `1280×704` (16:9 widescreen) video workflow:**
- **`stretch to fit`** → squishes/widens faces and bodies so people look fake/unnatural.
- **`crop`** → cuts off the top of the head and feet.
- **`pad`** → adds black or green sidebars that video models turn into glitches.

**Golden Rule:** Whatever shape your final video will be (`16:9`, `9:16`, `1:1`, etc.), **always output your merged Start / Mid / End keyframe images in that exact same shape first.**

---

## Table 1 — Image Sizes to Generate (Before Video)

Use this table when generating pictures in **FLUX / FLUX.2 / Qwen-Image-Edit** so they are fast (~1 MP) and ready to drop straight into video with **zero image upscaling**.

| Final Video Shape | 1. Character Ref Photo (FLUX / Qwen) | 2. Background Photo (FLUX / Qwen) | 3. Merged Keyframe Image (Start / Mid / End) | Notes |
|---|---|---|---|---|
| **16:9 Widescreen — Fast** *(daily default)* | `768 × 1344` | `1280 × 704` *(or `1344 × 768`)* | **`1280 × 704`** *(or `1344 × 768`)* | Best speed & exact 1:1 match for LTX Director (`1280×704`) and Pika H3 (`1344×768`) |
| **16:9 Widescreen — Higher Res** | `768 × 1344` | `1344 × 768` | **`1344 × 768`** *(no upscale needed)* | Use when rendering LTX at `1536×896` or `1920×1088` |
| **9:16 Vertical (Shorts / Reels)** | `704 × 1280` *(or `768 × 1344`)* | `704 × 1280` *(or `768 × 1344`)* | **`704 × 1280`** *(or `768 × 1344`)* | Exact 1:1 match for vertical LTX Director (`704×1280`) |
| **4:5 Social Portrait** | `768 × 1344` | `896 × 1152` | **`896 × 1152`** *(or `1024 × 1280`)* | Matches Instagram / social 4:5 portrait framing |
| **1:1 Square** | `1024 × 1024` | `1024 × 1024` | **`1024 × 1024`** | Only use `1024×1024` keyframes when your **final video is also 1:1 square** |
| **21:9 CinemaScope (Ultrawide)** | `768 × 1344` | `1536 × 640` | **`1536 × 640`** | Cinematic widescreen movie framing (~2.4:1) |

---

## Table 2 — Video Sizes to Enter in Each ComfyUI Workflow

Use this table when setting the resolution inside your video workflow on the **RTX 3090 (24 GB)**.

| Video Shape & Quality Tier | Type Into LTX Director (`custom_width × custom_height`) | What LTX Director Runs Automatically (`RUN STAGE 2?` ON / OFF) | MiniMax H3 / Pika H3 Flex | Wan 2.2 / Hunyuan 1.5 | Final Video Upscale (After Rendering) |
|---|---|---|---|---|---|
| **16:9 Fast** *(recommended)* | **`1280 × 704`** | **ON:** `640×352` → `1280×704`<br>**OFF:** `1280×704` *(or `896×512` draft)* | `960×544` (draft)<br>**`1344×768`** (final) | `832×480` (Wan)<br>`848×480` (Hunyuan) | **`2560 × 1408`** (2K)<br>**`3840 × 2160`** (4K) |
| **16:9 HQ Direct** | **`1536 × 896`** | **ON:** `768×448` → `1536×896`<br>**OFF:** `768×448` or `896×512` | `1344×768` *(max)* | `1280×720` (base) | `3840 × 2160` (4K) |
| **16:9 Full HD (Hero Shots)** | **`1920 × 1088`** | **ON:** `960×544` → `1920×1088`<br>**OFF:** Avoid 1-stage @ 1080p | `1344×768` *(max)* | `1280×720` | `3840 × 2160` (4K) |
| **9:16 Vertical — Fast** | **`704 × 1280`** | **ON:** `352×640` → `704×1280`<br>**OFF:** `512×896` or `704×1280` | `544×960` (draft)<br>**`768×1344`** (final) | `480×832` (Wan)<br>`480×848` (Hunyuan) | **`1408 × 2560`** (2K)<br>**`2160 × 3840`** (4K) |
| **9:16 Vertical — HQ** | **`896 × 1536`** *(or `1088×1920`)* | **ON:** `448×768` → `896×1536`<br>**OFF:** `448×768` or `512×896` | `768×1344` *(max)* | `720×1280` | `2160 × 3840` (4K) |
| **4:5 Social Portrait** | **`896 × 1152`** *(or `1024×1280`)* | **ON:** `448×576` → `896×1152`<br>**OFF:** `576×704` or `768×960` | `896×1120` | `576×720` (fast)<br>`768×960` (HQ) | `1728 × 2160` / `2160 × 2700` |
| **1:1 Square** | **`1024 × 1024`** | **ON:** `512×512` → `1024×1024`<br>**OFF:** `512×512` or `768×768` | `704×704` (draft)<br>`1024×1024` (final) | `640×640` (fast)<br>`960×960` (HQ) | `2048 × 2048` |
| **21:9 CinemaScope** | **`1536 × 640`** *(or `1920×832`)* | **ON:** `768×320` → `1536×640`<br>**OFF:** `1024×448` | `1536×640` | `960×416` | `3840 × 1600` (4K Cinema) |

> **Remember for LTX Director:** You ONLY set the **final size** (`custom_width × custom_height`) inside the LTX Director node and keep `divisible_by = 64`. Stage 1 (`0.5×`) and Stage 2 (`×2`) switch automatically when you flip `RUN STAGE 2?` ON or OFF.

---

## What "Zero-Resize" Means (And Why It Gives Better Quality)

Inside LTX Director's code, if your input picture's size is **different** from `custom_width × custom_height`, Director resizes your picture using basic `bilinear` scaling (no anti-aliasing), which can slightly soften or add edge shimmer to fine hair and faces.

If your **picture file size** and your **LTX Director target size** are the **exact same pixels**, LTX Director **skips resizing completely** — your exact pixels go straight into the VAE:

| Your Picture File Size (PNG) | Type Into LTX Director | Result |
|---|---|---|
| **`1280 × 704`** | **`1280 × 704`** | **Zero resize** — sharpest 16:9 fast workflow (best default!) |
| **`704 × 1280`** | **`704 × 1280`** | **Zero resize** — sharpest 9:16 vertical workflow |
| **`1024 × 1024`** | **`1024 × 1024`** | **Zero resize** — sharpest 1:1 square workflow |
| **`1536 × 640`** | **`1536 × 640`** | **Zero resize** — sharpest 21:9 ultrawide workflow |

*(Using `1344×768` pictures into `1280×704` or `1536×896` is also totally fine because the resize ratio is tiny ~1.05×–1.14×. What hurts is feeding huge **4K** stills or wrong aspect ratios like **`1024×1024`** into **`1280×704`**.)*

---

## 6 Simple Best Practices for Fast, Sharp AI Video Generation

1. **Generate merged keyframes at `1280×704` (16:9) or `704×1280` (9:16)** — never upscale stills to 4K before video I2V.
2. **Make sure the face is clean & recognizable *at `1280×704`*:** If a distant face in your source picture looks mushy out of FLUX/Qwen, fix/inpaint the face first and save cleanly at `1280×704` — a recognizable face going in means a recognizable face coming out.
3. **Keep every keyframe in a clip the exact same size & aspect ratio** (e.g., Start, Mid, and End all `1280×704`).
4. **Hunt for good seeds fast in 1-stage:** Flip `RUN STAGE 2? = OFF` (and optionally `896×512`) to test 2–3 seeds in seconds, then lock the winning seed and flip `RUN STAGE 2? = ON` at `1280×704` for the final render.
5. **Keep clips to 8–10 seconds on RTX 3090:** For 30 s–60 s+ movies, chain 8–10 s slices using `last_frame` PNG or LTX Director's sliding window (see [`LTX/LTX-DIRECTOR-GUIDE.md`](LTX/LTX-DIRECTOR-GUIDE.md)).
6. **Upscale the *video* last, not the input images:** Once your `1280×704` video looks great, run it through [`LTX/LTX-2.5_V2V_TiledFusion_4K_Upscale_GGUF.json`](LTX/LTX-2.5_V2V_TiledFusion_4K_Upscale_GGUF.json) (or SeedVR2) to restore crisp 2K/4K face and texture detail.

---

## Divisibility Rules & Fixing Existing Images

### Exact Multiples Required by Each Model
- **LTX-2.5 Director / 2-Stage:** Width & height must be divisible by **`64`** (so half-res Stage 1 stays divisible by `32`).
- **LTX-2.5 1-Stage / DFR / MiniMax H3 / Pika H3 Flex:** Divisible by **`32`**.
- **Wan 2.2 / HunyuanVideo 1.5 / FLUX.2 / Qwen-Image:** Divisible by **`16`** *(use **`64`** anyway so the same stills work everywhere)*.

### Already Have a Picture You Love in the Wrong Size?
- **Existing `1024×1024` (square) picture → want `16:9` (`1280×704`) video:** Do **not** stretch it. Run it through **Qwen-Image-Edit** or **FLUX.2 I2I** at **`1280×704`** and prompt to extend the background left/right into a `16:9` widescreen shot while keeping the exact same person, face, outfit, and lighting.
- **Existing 4K (`3840×2160`) picture in `16:9`:** Run it through [`Image/Image_Downscale_Prep_For_FluxQwen.json`](Image/Image_Downscale_Prep_For_FluxQwen.json) (`USE EXACT WIDTH/HEIGHT? = ON` → **`1280×704`**, `area` resampling). Takes <1 second, keeps 100% of your exact character, and looks supersampled & clean.
