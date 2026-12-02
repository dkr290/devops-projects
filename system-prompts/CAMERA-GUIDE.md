# Camera Angles, Framing, Movements & Lenses Guide (LTX Director & AI Video)

Complete cinematography reference for **LTX Director**, **LTX-2.5**, **Pika / MiniMax H3**, **Wan 2.2**, **FLUX**, and **Qwen-Image** — written with exact prompt phrasing and **LTX-2.5 I2V / keyframe safety notes** so you get cinematic camera work without warping or scene flashes.

---

## 1. Shot Sizes / Framing

| Shot Size | Prompt Phrase | Best Use |
|---|---|---|
| **Extreme Wide / Establishing** | `extreme wide establishing shot` | Open a location, scale, isolation, travel |
| **Wide / Full Body** | `wide full-body shot` | Walking, dancing, entering a room, full action |
| **Three-Quarter / Cowboy** | `three-quarter shot from mid-thigh up` | Confident stance, approaching, holding props |
| **Medium Wide** | `medium wide shot from the knees up` | Walk-and-talk, two people moving in a space |
| **Medium Shot (MS)** | `medium shot from the waist up` | **Most versatile daily default** — dialogue + posture |
| **Medium Close-Up (MCU)** | `medium close-up from the chest up` | **Best for talking & lip-sync** — crisp face + gestures |
| **Close-Up (CU)** | `close-up on her/his face` | Strong emotion, micro-expressions, whispered lines |
| **Extreme Close-Up (ECU)** | `extreme close-up on the eyes` / `lips` | Tension, realization, dramatic pause, eye flicker |
| **Insert / Detail Shot** | `tight insert shot of hands pouring coffee` | Props & hand beats (keys, phone, ring, mug) |
| **Two-Shot** | `medium two-shot of both characters` | Conversations, chemistry, confrontation |
| **Over-the-Shoulder (OTS)** | `over-the-shoulder shot past A's shoulder onto B` | Classic cinema dialogue & reaction cuts |
| **Point-of-View (POV)** | `first-person POV shot looking at...` | Immersion, opening doors, looking at hands/objects |

> **LTX-2.5 Face-Clarity Tip:** At `1280×704`, **MS**, **MCU**, and **CU** give plenty of latent blocks for razor-sharp faces. On **Wide / Establishing** shots where faces are tiny, keep facial identity clean in the source PNG and let `LTX-2.5_V2V_TiledFusion_4K_Upscale_GGUF.json` restore fine eye detail afterward.

---

## 2. Camera Angles & Heights

| Angle | Prompt Phrase | Visual Effect & I2V Note |
|---|---|---|
| **Eye-Level** | `eye-level camera` | Natural, relatable; safest default for any I2V still |
| **Low-Angle** | `low-angle shot looking slightly upward` | Heroic, imposing; best when keyframe is also low-angle |
| **High-Angle** | `high-angle shot looking down` | Vulnerable, observational; reveals floor/tabletop |
| **Overhead / Top-Down** | `top-down overhead shot looking straight down` | Graphic layout, tabletop details; match keyframe or cut |
| **Worm's-Eye / Ground** | `ground-level worm's-eye view looking upward` | Dramatic scale, footsteps passing lens, tall buildings |
| **Shoulder-Level** | `shoulder-level framing` | Intimate documentary feel; pairs with subtle handheld |
| **Waist / Hip-Level** | `waist-level shot` | Dynamic action, foreground props & walking |
| **Dutch / Canted Angle** | `subtle Dutch angle with slight tilted horizon` | Unease, tension; keep tilt subtle so geometry holds |
| **Side Profile** | `side-profile shot` | Contemplative, silhouettes, lateral tracking shots |
| **Three-Quarter Front** | `three-quarter front angle` | Most flattering face angle for portraits & dialogue |
| **Rear Follow** | `rear over-the-back follow shot` | Mystery, entering a space; pairs with forward push |

---

## 3. Camera Movements (With LTX-2.5 Safety Rating)

| Movement | Prompt Phrase | LTX-2.5 I2V / Director Rating |
|---|---|---|
| **Static / Locked-Off** | `static locked-off tripod camera` | **Safest** — zero camera warp, sharpest faces |
| **Subtle Handheld** | `subtle natural handheld camera breathing` | **Very Safe** — organic live-action realism |
| **Slow Push-In / Dolly-In** | `slow, steady camera push-in toward subject` | **Very Safe** — rising intimacy & focus |
| **Slow Pull-Back / Dolly-Out** | `slow, smooth dolly pull-back revealing room` | **Safe** — keep pull gentle so new edges stay clean |
| **Lateral Tracking** | `smooth lateral tracking gliding beside subject` | **Safe** — avoid fast pans across fine fences/bricks |
| **Slow Pan (Left / Right)** | `gentle slow pan right following her gaze` | **Safe (slow)** — fast pans cause blur/ghosting |
| **Slow Tilt (Up / Down)** | `slow tilt up from boots to face` | **Safe** — great between low and high keyframes |
| **Partial Arc / Orbit** | `slow 45-degree smooth arc around subject` | **Moderate** — stick to 30°–90° in 5–8 s (no 360°) |
| **Crane / Jib Rise** | `slow crane rise pulling up and back` | **Moderate** — best in 8–10 s or with matching end frame |
| **Rack Focus** | `shallow focus racking from foreground to eyes` | **Safe** — cinematic attention shift, zero warp |
| **Steadicam Lead** | `smooth steadicam leading ahead as he walks` | **Safe** — natural walk-and-talk momentum |
| **Whip Pan / Crash Zoom** | `fast whip pan cut to...` / `abrupt crash zoom` | **Hard Cut Only** — use only at segment cut (`epsilon = 0.001`) |

---

## 4. Lens Feel & Depth of Field

Add **at most one** lens/focus cue in the **Global Prompt** so the whole clip shares the same optical look:

| Lens / Optical Look | Prompt Phrase | Effect |
|---|---|---|
| **Wide Cinema (24mm–28mm)** | `24mm wide cinematic lens, deep spatial presence` | Dramatic spaces, architecture, close dynamic energy |
| **Natural Documentary (35mm)** | `35mm film lens, natural perspective, gentle depth of field` | **Best all-around cinematic movie look** |
| **Standard Human Eye (50mm)** | `50mm lens, natural proportions, soft background blur` | Clean, realistic, zero distortion on faces |
| **Portrait Telephoto (85mm)** | `85mm portrait lens, creamy shallow depth of field` | **Best for talking MCU/CU** — flattering face, soft bokeh |
| **Long Telephoto (135mm)** | `135mm telephoto lens, compressed background, strong bokeh` | Dreamy isolation, voyeuristic/cinematic distance |
| **Anamorphic Cinema** | `anamorphic widescreen lens, oval bokeh, subtle horizontal flare` | High-budget theatrical sci-fi / night-city look |
| **Macro** | `macro lens, razor-thin focus plane` | Insects, rain droplets, eyes, jewelry, textures |
| **Deep Focus** | `deep focus keeping both foreground and background sharp` | Classic cinema staging where background action matters |

---

## 5. LTX Director Multi-Segment Camera Continuity Rules

### Pattern A — One Continuous Shot (`epsilon = 0.35–0.6`, smooth anti-flash)
Lock the **lens + camera style** in the **Global Prompt**, and keep **one continuous camera trajectory** flowing across segments:
- **Segment 1 (0–3 s):** `Medium wide shot; slow steady push-in as she steps toward the balcony railing.`
- **Segment 2 (3–6 s):** `Continuing the slow push-in into a medium close-up as she turns toward the camera and speaks.`
- **Segment 3 (6–8 s):** `The push-in gently settles to a calm, near-static hold on her smiling expression.`

### Pattern B — Multi-Shot Edited Scene (`epsilon = 0.001`, intentional hard cuts)
Contrast shot size + angle across cuts (never cut between two nearly identical framings — that looks like a glitch/jump-cut):
- **Segment 1 (0–3 s):** `Wide eye-level establishing shot of the rainy café; static tripod camera as she looks up.`
- **Segment 2 (3–6 s):** `Cut to an over-the-shoulder medium close-up past his blurred shoulder onto her face as she speaks; subtle handheld breathing.`
- **Segment 3 (6–8 s):** `Cut to a tight insert close-up of her hand sliding the envelope across the wooden table.`

---

## 6. Quick Copy-Paste Scene Combos

- **Intimate Dialogue (Best Lip-Sync):** `85mm portrait lens, eye-level medium close-up, subtle natural handheld breathing, shallow depth of field`
- **Cinematic Hero Reveal:** `35mm lens, low-angle three-quarter shot transitioning via slow smooth push-in to a medium close-up`
- **Walk-and-Talk:** `35mm lens, shoulder-level medium shot, smooth steadicam leading backward as the subject walks steadily forward`
- **Atmospheric Opener → Character:** `24mm wide establishing shot gliding smoothly forward, then cutting to an eye-level medium close-up`
- **Tension / Thriller Beat:** `50mm lens, static locked-off close-up with a subtle Dutch angle and slow rack focus from foreground shadow to her eyes`
- **Quiet Emotional Ending:** `50mm lens, slow smooth dolly pull-back from a medium close-up into a wide shot as the subject stays still`
