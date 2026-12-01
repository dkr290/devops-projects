# Image → Video Resolutions Cheat Sheet (Fast Generation Best Practices)

Simple, practical rules for picking image and video sizes from start to finish — so your characters stay sharp and realistic, you never waste time upscaling images to 4K too early, and your RTX 3090 renders fast.

---

## Your Daily Best-Practice Defaults (Stick to These!)

If you just want **one fast, proven recipe** to follow every time without thinking:

### For 16:9 Widescreen Videos (Movies / YouTube) — **Recommended Default**
1. **Generate your Character Reference (full body, FLUX / Qwen):** **`768 × 1344`** *(vertical 9:16 portrait — sharp face & outfit)*
2. **Generate your Background (FLUX / Qwen):** **`1280 × 704`** *(or **`1344 × 768`** if you also want 1:1 Pika H3 Flex compatibility)*
3. **Merge Character + Background into Start / Mid / End Keyframe Images (FLUX.2 / Qwen-Image-Edit):** **`1280 × 704`** *(exact match — do NOT upscale to 4K!)*
4. **Type into LTX Director (`custom_width × custom_height`, `divisible_by = 64`):** **`1280 × 704`**
   - With **`RUN STAGE 2? = ON`**, LTX Director automatically runs Stage 1 at `640×352` and Stage 2 back up to **`1280×704`**.
   - With **`RUN STAGE 2? = OFF`** (fast seed tests), Stage 1 runs directly at **`1280×704`** (or drop to `896×512` for super-fast drafts).
5. **Final Video Upscale (only after your video is finished & approved):** Run the finished MP4 through [`LTX/LTX-2.5_V2V_TiledFusion_4K_Upscale_GGUF.json`](LTX/LTX-2.5_V2V_TiledFusion_4K_Upscale_GGUF.json) (or SeedVR2) → **`2560×1408` (2K)** or **`3840×2160` (4K)**.

### For 9:16 Vertical Videos (Shorts / Reels / TikTok)
- **Keyframe Image Size:** **`704 × 1280`** *(or **`768 × 1344`** for universal LTX + Pika H3)*
- **Type into LTX Director:** **`704 × 1280`** *(2-stage automatically runs `352×640` → `704×1280`)*
- **Final Video Upscale:** **`1408×2560` (2K)** or **`2160×3840` (4K Vertical)**

---

## Why Aspect Ratio Must Match (`1024×1024` Problem)

**Never drop a `1024×1024` (1:1 square) image into a `1280×704` (16:9 widescreen) video workflow:**
- **`stretch to fit`** → squishes/widens faces and bodies so people look fake/unnatural.
- **`crop`** → cuts off the top of the head and feet.
- **`pad`** → adds black or green sidebars that video models turn into glitches.

**Golden Rule:** Whatever shape your final video will be (`16:9`, `9:16`, `3:2`, `4:3`, `1:1`, `21:9`), **always output your merged Start / Mid / End keyframe images in that exact same shape first.**

---

## Table 1 — Image Sizes to Generate (Before Video)

Use this table when generating pictures in **FLUX / FLUX.2 / Qwen-Image-Edit** so they stay fast (~1 MP) and drop straight into video with **zero image upscaling**.

| Final Video Shape            | 1. Character Ref Photo      | 2. Background Photo         | 3. Merged Keyframe Image (Start / Mid / End) | Megapixels | Best For                                                      |
|------------------------------|-----------------------------|-----------------------------|----------------------------------------------|------------|---------------------------------------------------------------|
| **16:9 Widescreen — Fast**   | `768 × 1344`                | `1280 × 704`                | **`1280 × 704`**                             | `0.90 MP`  | **Daily default** — fastest zero-resize match for LTX Director |
| **16:9 Widescreen — Universal** | `768 × 1344`             | `1344 × 768`                | **`1344 × 768`**                             | `1.03 MP`  | **1:1 match** for FLUX, Qwen, Pika H3 Flex & LTX Director     |
| **9:16 Vertical — Fast**     | `704 × 1280`                | `704 × 1280`                | **`704 × 1280`**                             | `0.90 MP`  | Fast Shorts / Reels — zero-resize match for LTX Director      |
| **9:16 Vertical — Universal**| `768 × 1344`                | `768 × 1344`                | **`768 × 1344`**                             | `1.03 MP`  | **1:1 match** for FLUX, Qwen, Pika H3 Flex & LTX Director     |
| **3:2 Classic Photo / Film** | `768 × 1344`                | `1152 × 768`                | **`1152 × 768`**                             | `0.88 MP`  | Classic 35mm photography & DSLR look                          |
| **4:3 Classic / Retro**      | `768 × 1344`                | `1024 × 768`                | **`1024 × 768`**                             | `0.79 MP`  | Vintage TV, retro film & classic academy framing              |
| **4:5 Social Portrait**      | `768 × 1344`                | `896 × 1152`                | **`896 × 1152`** *(or `1024 × 1280`)*        | `1.03 MP`  | Instagram / social feed vertical portraits                    |
| **1:1 Square**               | `1024 × 1024`               | `1024 × 1024`               | **`1024 × 1024`**                            | `1.05 MP`  | Only when your **final video is also 1:1 square**             |
| **21:9 CinemaScope**         | `768 × 1344`                | `1536 × 640`                | **`1536 × 640`**                             | `0.98 MP`  | Cinematic ultrawide (~2.4:1 movie theater framing)            |

---

## Table 2 — Video Sizes to Enter in Each ComfyUI Workflow (RTX 3090, 24 GB)

Every **LTX Director** value below is an exact multiple of **`64`** — type it into `custom_width` / `custom_height` (with `divisible_by = 64`) and Stage 1 / Stage 2 scale automatically.

| Video Shape & Quality Tier        | Input Image (PNG)  | Type in LTX Director (`W × H`) | LTX 2-Stage ON (Auto S1 → Final) | LTX 1-Stage OFF (Fast Draft) | Pika / MiniMax H3              | Wan 2.2 / Hunyuan 1.5           | Final Video Upscale (After Render)   |
|-----------------------------------|--------------------|--------------------------------|----------------------------------|------------------------------|--------------------------------|---------------------------------|--------------------------------------|
| **16:9 Ultra-Fast Seed Draft**    | `1280 × 704`       | **`896 × 512`**                | `448×256` → `896×512`            | **`896 × 512`**              | `864 × 480` (4-step Turbo)     | `832×480` / `848×480`           | Test seeds only — re-render higher   |
| **16:9 Fast** *(daily default)*   | **`1280 × 704`**   | **`1280 × 704`**               | `640×352` → **`1280×704`**       | `1280×704` or `896×512`      | `960×544` (draft)              | `832×480` / `848×480`           | **`2560×1408`** (2K) / **`3840×2160`** (4K) |
| **16:9 Universal 1 MP**           | **`1344 × 768`**   | **`1344 × 768`**               | `672×384` → **`1344×768`**       | `896×512` or `1344×768`      | **`1344 × 768`** *(native max)*| `1280 × 720` (HQ base)          | `2688×1536` (2K) / **`3840×2160`** (4K) |
| **16:9 Wide HQ Direct**           | `1344 × 768`       | **`1536 × 896`**               | `768×448` → **`1536×896`**       | `768×448` or `896×512`       | `1344 × 768` *(max)*           | `1280 × 720`                    | **`3840 × 2160`** (4K)               |
| **16:9 Full HD (Hero Shots)**     | `1344 × 768`       | **`1920 × 1088`**              | `960×544` → **`1920×1088`**      | Avoid 1-stage on 3090        | `1344 × 768` *(max)*           | `1280 × 720`                    | **`3840 × 2160`** (4K)               |
| **9:16 Vertical — Fast**          | **`704 × 1280`**   | **`704 × 1280`**               | `352×640` → **`704×1280`**       | `512×896` or `704×1280`      | `544×960` (draft)              | `480×832` / `480×848`           | **`1408×2560`** (2K) / **`2160×3840`** (4K) |
| **9:16 Vertical — Universal 1 MP**| **`768 × 1344`**   | **`768 × 1344`**               | `384×672` → **`768×1344`**       | `512×896` or `768×1344`      | **`768 × 1344`** *(native max)*| `720 × 1280` (HQ base)          | **`2160 × 3840`** (4K Vertical)      |
| **9:16 Vertical — HQ / Full HD**  | `768 × 1344`       | **`896 × 1536`** / `1088×1920` | `448×768` → **`896×1536`**       | `448×768` or `512×896`       | `768 × 1344` *(max)*           | `720 × 1280`                    | **`2160 × 3840`** (4K Vertical)      |
| **3:2 Classic Photo / Film**      | **`1152 × 768`**   | **`1152 × 768`**               | `576×384` → **`1152×768`**       | `768×512` or `1152×768`      | `1152 × 768`                   | `768 × 512` / `960 × 640`       | `2304 × 1536` / `3456 × 2304`        |
| **4:3 Classic / Retro**           | **`1024 × 768`**   | **`1024 × 768`**               | `512×384` → **`1024×768`**       | `768×576` or `1024×768`      | `1024 × 768`                   | `640 × 480` / `960 × 720`       | `2048 × 1536`                        |
| **4:5 Social Portrait**           | **`896 × 1152`**   | **`896 × 1152`** / `1024×1280` | `448×576` → **`896×1152`**       | `576×704` or `768×960`       | `896 × 1120`                   | `576×720` / `768×960`           | `1728 × 2160` / `2160 × 2700`        |
| **1:1 Square**                    | **`1024 × 1024`**  | **`1024 × 1024`**              | `512×512` → **`1024×1024`**      | `512×512` or `768×768`       | `704×704` / **`1024×1024`**    | `640×640` / `960×960`           | `2048 × 2048`                        |
| **21:9 CinemaScope**              | **`1536 × 640`**   | **`1536 × 640`** / `1920×832`  | `768×320` → **`1536×640`**       | `1024 × 448`                 | `1536 × 640`                   | `960 × 416`                     | **`3840 × 1600`** (4K Cinema)        |

---

## What "Zero-Resize" Means (And Why It Gives Better Quality)

Inside LTX Director's code, if your input picture's size is **different** from `custom_width × custom_height`, Director resizes your picture using basic `bilinear` scaling (no anti-aliasing), which can slightly soften or add edge shimmer to fine hair and faces.

If your **picture file size** and your **LTX Director target size** are the **exact same pixels**, LTX Director **skips resizing completely** — your exact pixels go straight into the VAE:

| Your Picture File Size (PNG) | Type Into LTX Director | Result                                                                   |
|------------------------------|------------------------|--------------------------------------------------------------------------|
| **`1280 × 704`**             | **`1280 × 704`**       | **Zero resize** — sharpest 16:9 fast workflow (**best daily default!**)  |
| **`1344 × 768`**             | **`1344 × 768`**       | **Zero resize** — universal 1 MP match for LTX Director **and** Pika H3  |
| **`704 × 1280`**             | **`704 × 1280`**       | **Zero resize** — sharpest 9:16 vertical fast workflow                   |
| **`768 × 1344`**             | **`768 × 1344`**       | **Zero resize** — universal vertical 1 MP match for LTX **and** Pika H3  |
| **`1152 × 768`**             | **`1152 × 768`**       | **Zero resize** — classic 3:2 photo/film workflow                        |
| **`1024 × 768`**             | **`1024 × 768`**       | **Zero resize** — classic 4:3 retro workflow                             |
| **`1024 × 1024`**            | **`1024 × 1024`**      | **Zero resize** — sharpest 1:1 square workflow                           |
| **`1536 × 640`**             | **`1536 × 640`**       | **Zero resize** — sharpest 21:9 CinemaScope workflow                     |

*(Using `1344×768` pictures into `1280×704` or `1536×896` is also totally fine because the resize ratio is tiny ~1.05×–1.14×. What hurts is feeding huge **4K** stills or wrong aspect ratios like **`1024×1024`** into **`1280×704`**.)*

---

## 6 Simple Best Practices for Fast, Sharp AI Video Generation

1. **Generate merged keyframes at `1280×704` (16:9) or `704×1280` (9:16)** — never upscale stills to 4K before video I2V. *(Pick `1344×768` / `768×1344` if you also reuse the exact same stills in Pika H3 Flex.)*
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
