# Image → Video Resolutions Cheat Sheet (Fast Generation Best Practices)

Simple, practical rules for picking image and video sizes from start to finish — so your characters stay sharp and realistic, you never waste time upscaling images to 4K too early, and your RTX 3090 renders fast.

---

## Your Daily Best-Practice Defaults (Stick to These!)

### 16:9 Widescreen Videos (Movies / YouTube) — **Recommended Default**
1. **Character Reference (full body, FLUX / Qwen):** **`768 × 1344`** *(vertical portrait — sharp face & outfit)*
2. **Background (FLUX / Qwen):** **`1280 × 704`** *(or **`1344 × 768`** for 1:1 Pika H3 Flex reuse)*
3. **Merged Start / Mid / End Keyframes (FLUX.2 / Qwen-Image-Edit):** **`1280 × 704`** *(do NOT upscale to 4K!)*
4. **Type into LTX Director (`custom_width × custom_height`, `divisible_by = 64`):** **`1280 × 704`**
   - **`RUN STAGE 2? = ON`:** Automatically runs Stage 1 at `640×352` → Stage 2 at **`1280×704`**.
   - **`RUN STAGE 2? = OFF`:** Fast 1-stage draft at **`1280×704`** *(or `896×512` for rapid seed hunting)*.
5. **Final Video Upscale (only after your video is approved):** Run the finished MP4 through [`LTX/LTX-2.5_V2V_TiledFusion_4K_Upscale_GGUF.json`](LTX/LTX-2.5_V2V_TiledFusion_4K_Upscale_GGUF.json) (or SeedVR2) → **`2560×1408` (2K)** or **`3840×2160` (4K)**.

### 9:16 Vertical Videos (Shorts / Reels / TikTok)
- **Keyframe PNG:** **`704 × 1280`** *(or **`768 × 1344`** for LTX + Pika H3)*
- **Type into LTX Director:** **`704 × 1280`** *(2-stage runs `352×640` → `704×1280`)*
- **Final Video Upscale:** **`1408×2560` (2K)** or **`2160×3840` (4K Vertical)**

---

## Why Aspect Ratio Must Match (`1024×1024` Problem)

**Never drop a `1024×1024` (1:1 square) image into a `1280×704` (16:9 widescreen) video workflow:**
- **`stretch to fit`** → squishes/widens faces and bodies (looks fake).
- **`crop`** → cuts off the head and feet.
- **`pad`** → adds black/green bars that video models turn into glitches.

**Golden Rule:** Always output your merged Start / Mid / End keyframe images in the **exact same aspect ratio** as your final video (`16:9`, `9:16`, `3:2`, `4:3`, `1:1`, `21:9`).

---

## Table 1 — Image Sizes to Generate (FLUX / Qwen, Before Video)

Keep all intermediate images near **~1 MP** so merging is fast and ready for video with **zero image upscaling**.

| Format | Char Ref | Merged Keyframe PNG | Best For |
|---|---|---|---|
| **16:9 Fast** | `768×1344` | **`1280×704`** (`0.90 MP`) | **Daily default** — exact zero-resize match for LTX Director |
| **16:9 Universal** | `768×1344` | **`1344×768`** (`1.03 MP`) | Exact 1:1 match for FLUX, Qwen, Pika H3 & LTX Director |
| **9:16 Fast** | `704×1280` | **`704×1280`** (`0.90 MP`) | Fast Shorts / Reels — zero-resize for LTX Director |
| **9:16 Universal** | `768×1344` | **`768×1344`** (`1.03 MP`) | Exact 1:1 vertical match for FLUX, Qwen, Pika H3 & LTX |
| **3:2 Classic** | `768×1344` | **`1152×768`** (`0.88 MP`) | 35mm DSLR photography / film look |
| **4:3 Retro** | `768×1344` | **`1024×768`** (`0.79 MP`) | Vintage TV / classic academy framing |
| **4:5 Social** | `768×1344` | **`896×1152`** (`1.03 MP`) | Instagram / social portrait feed *(or `1024×1280`)* |
| **1:1 Square** | `1024×1024` | **`1024×1024`** (`1.05 MP`) | Only when your **final video is also 1:1 square** |
| **21:9 Cinema** | `768×1344` | **`1536×640`** (`0.98 MP`) | Ultrawide movie framing (~2.4:1) |

---

## Table 2A — LTX Director Video Sizes (RTX 3090, 24 GB)

Every value below is divisible by **`64`** — enter it in **`custom_width × custom_height`** inside LTX Director (`divisible_by = 64`), and Stage 1 / Stage 2 switch automatically.

| Preset | Input PNG | Type in Director | Auto 2-Stage (ON) | 1-Stage Draft (OFF) |
|---|---|---|---|---|
| **16:9 Seed Draft** | `1280×704` | **`896×512`** | `448×256` → `896×512` | **`896×512`** *(fastest)* |
| **16:9 Fast** *(default)* | **`1280×704`** | **`1280×704`** | `640×352` → **`1280×704`** | `896×512` or `1280×704` |
| **16:9 Universal 1 MP** | **`1344×768`** | **`1344×768`** | `672×384` → **`1344×768`** | `896×512` or `1344×768` |
| **16:9 Wide HQ** | `1344×768` | **`1536×896`** | `768×448` → **`1536×896`** | `768×448` or `896×512` |
| **16:9 Full HD** | `1344×768` | **`1920×1088`** | `960×544` → **`1920×1088`** | Use 2-Stage ON only |
| **9:16 Fast** | **`704×1280`** | **`704×1280`** | `352×640` → **`704×1280`** | `512×896` or `704×1280` |
| **9:16 Universal 1 MP** | **`768×1344`** | **`768×1344`** | `384×672` → **`768×1344`** | `512×896` or `768×1344` |
| **9:16 HQ / FHD** | `768×1344` | **`896×1536`** | `448×768` → **`896×1536`** | *(FHD: `1088×1920` 2-stage)* |
| **3:2 Classic** | **`1152×768`** | **`1152×768`** | `576×384` → **`1152×768`** | `768×512` or `1152×768` |
| **4:3 Retro** | **`1024×768`** | **`1024×768`** | `512×384` → **`1024×768`** | `768×576` or `1024×768` |
| **4:5 Social** | **`896×1152`** | **`896×1152`** | `448×576` → **`896×1152`** | `576×704` *(or `1024×1280`)* |
| **1:1 Square** | **`1024×1024`** | **`1024×1024`** | `512×512` → **`1024×1024`** | `512×512` or `768×768` |
| **21:9 Cinema** | **`1536×640`** | **`1536×640`** | `768×320` → **`1536×640`** | `1024×448` *(HQ: `1920×832`)* |

---

## Table 2B — Other Video Models & Final 4K Upscale

| Format | Pika / MiniMax H3 | Wan 2.2 / Hunyuan 1.5 | Final Video Upscale |
|---|---|---|---|
| **16:9 Widescreen** | `960×544` (draft) / **`1344×768`** (max) | `832×480` (Wan) / `848×480` (HY) / `1280×720` (HQ) | **`2560×1408`** (2K) / **`3840×2160`** (4K) |
| **9:16 Vertical** | `544×960` (draft) / **`768×1344`** (max) | `480×832` (Wan) / `480×848` (HY) / `720×1280` (HQ) | **`1408×2560`** (2K) / **`2160×3840`** (4K) |
| **3:2 Classic** | `1152×768` | `768×512` / `960×640` | `2304×1536` / `3456×2304` |
| **4:3 Retro** | `1024×768` | `640×480` / `960×720` | `2048×1536` |
| **4:5 Social** | `896×1120` | `576×720` / `768×960` | `1728×2160` / `2160×2700` |
| **1:1 Square** | `704×704` (draft) / `1024×1024` (max) | `640×640` / `960×960` | `2048×2048` |
| **21:9 Cinema** | `1536×640` | `960×416` | **`3840×1600`** (4K Cinema) |

---

## What "Zero-Resize" Means (Why Matching Pixels Looks Sharper)

If your input picture size is **different** from LTX Director's `custom_width × custom_height`, Director resizes it using basic non-antialiased `bilinear` scaling, which can soften or shimmer fine hair and eyes. When both match **exact pixels**, LTX Director **skips resizing completely**:

| Input PNG Size | Type in LTX Director | Result |
|---|---|---|
| **`1280×704`** | **`1280×704`** | **Zero resize** — sharpest 16:9 fast default |
| **`1344×768`** | **`1344×768`** | **Zero resize** — universal 1 MP match for LTX & Pika H3 |
| **`704×1280`** | **`704×1280`** | **Zero resize** — sharpest 9:16 vertical fast workflow |
| **`768×1344`** | **`768×1344`** | **Zero resize** — universal vertical match for LTX & Pika H3 |
| **`1152×768`** | **`1152×768`** | **Zero resize** — classic 3:2 photo/film workflow |
| **`1024×768`** | **`1024×768`** | **Zero resize** — classic 4:3 retro workflow |
| **`1024×1024`** | **`1024×1024`** | **Zero resize** — sharpest 1:1 square workflow |
| **`1536×640`** | **`1536×640`** | **Zero resize** — sharpest 21:9 CinemaScope workflow |

*(Feeding `1344×768` into `1280×704` or `1536×896` is also totally fine — tiny ~1.05×–1.14× scale. Avoid feeding **4K** stills or wrong shapes like **`1024×1024`** into **`1280×704`**.)*

---

## 6 Simple Best Practices for Fast, Sharp AI Video Generation

1. **Generate merged keyframes at `1280×704` (16:9) or `704×1280` (9:16)** — never upscale stills to 4K before video I2V. *(Pick `1344×768` / `768×1344` if you also reuse the exact same stills in Pika H3 Flex.)*
2. **Make sure the face is clean & recognizable *at `1280×704`*:** If a distant face looks mushy out of FLUX/Qwen, fix/inpaint the face first and save cleanly at `1280×704`.
3. **Keep every keyframe in a clip the exact same size & aspect ratio** (Start, Mid, and End all `1280×704`).
4. **Hunt for good seeds fast in 1-stage:** Flip `RUN STAGE 2? = OFF` (optionally `896×512`) to test 2–3 seeds in seconds, then lock the winning seed and flip `RUN STAGE 2? = ON` at `1280×704`.
5. **Keep clips to 8–10 seconds on RTX 3090:** For 30 s–60 s+ movies, chain 8–10 s slices using `last_frame` PNG or LTX Director's sliding window (see [`LTX/LTX-DIRECTOR-GUIDE.md`](LTX/LTX-DIRECTOR-GUIDE.md)).
6. **Upscale the *video* last, not the input images:** Run approved `1280×704` clips through [`LTX/LTX-2.5_V2V_TiledFusion_4K_Upscale_GGUF.json`](LTX/LTX-2.5_V2V_TiledFusion_4K_Upscale_GGUF.json) (or SeedVR2) for crisp 2K/4K face & texture detail.

---

## Divisibility Rules & Fixing Existing Images

- **LTX-2.5 Director / 2-Stage:** Divisible by **`64`** *(keeps half-res Stage 1 divisible by `32`)*.
- **LTX-2.5 1-Stage / DFR / MiniMax H3 / Pika H3 Flex:** Divisible by **`32`**.
- **Wan 2.2 / Hunyuan 1.5 / FLUX.2 / Qwen-Image:** Divisible by **`16`** *(use **`64`** so stills work everywhere)*.
- **Existing `1024×1024` still → `16:9` (`1280×704`) video:** Don't stretch — run it through **Qwen-Image-Edit** or **FLUX.2 I2I** at **`1280×704`** to extend the background horizontally while keeping the exact same person, face, outfit, and lighting.
- **Existing 4K (`3840×2160`) still in `16:9`:** Run it through [`Image/Image_Downscale_Prep_For_FluxQwen.json`](Image/Image_Downscale_Prep_For_FluxQwen.json) (`USE EXACT WIDTH/HEIGHT? = ON` → **`1280×704`**, `area` resampling).
