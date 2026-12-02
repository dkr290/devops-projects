# Camera Angles, Framing, Movements & Lenses Guide (LTX Director & AI Video)

Complete cinematography reference for **LTX Director**, **LTX-2.5**, **Pika / MiniMax H3**, **Wan 2.2**, **FLUX**, and **Qwen-Image** — written with exact prompt phrasing and **LTX-2.5 I2V / keyframe safety notes** so you get cinematic camera work without warping or scene flashes.

---

## 1. Shot Sizes / Framing (How Close the Subject Is)

| Shot Size | Prompt Phrase | What It Shows | Best Use Case |
|---|---|---|---|
| **Extreme Wide / Establishing** | `extreme wide establishing shot` | Vast environment; subject is small in frame | Opening a location, scale, isolation, travel |
| **Wide / Full Shot** | `wide full-body shot` | Entire character head-to-toe + surroundings | Walking, dancing, entering a room, action choreography |
| **Cowboy / Three-Quarter** | `three-quarter shot framed from mid-thigh up` | Head to mid-thigh | Confident stance, approaching, drawing/holding an object |
| **Medium Wide** | `medium wide shot framed from the knees up` | Knees up + clear environmental context | Walk-and-talk, two characters interacting in a space |
| **Medium Shot (MS)** | `medium shot framed from the waist up` | Waist up | **Most versatile daily default** — dialogue + body language |
| **Medium Close-Up (MCU)** | `medium close-up framed from the chest up` | Chest/shoulders up | **Best for talking & lip-sync** — sharp face + hand gestures |
| **Close-Up (CU)** | `close-up on her/his face` | Head and shoulders | Strong emotion, subtle micro-expressions, whispered lines |
| **Extreme Close-Up (ECU)** | `extreme close-up on the eyes` / `lips` | Single facial feature or tiny detail | Tension, realization, dramatic pause, eye flicker |
| **Insert / Detail Shot** | `tight insert shot of hands pouring coffee` | Specific prop or hand action | Storytelling beats (keys, phone, weapon, ring, mug) |
| **Two-Shot** | `medium two-shot of both characters` | Two people together in one frame | Conversations, chemistry, confrontation |
| **Over-the-Shoulder (OTS)** | `over-the-shoulder shot past Character A's foreground shoulder onto Character B` | Speaker framed past listener's blurred shoulder | Classic cinema dialogue & reaction shots |
| **Point-of-View (POV)** | `first-person POV shot looking down at...` | Directly through the character's eyes | Immersion, opening doors, looking at hands/objects |

> **LTX-2.5 Face-Clarity Tip:** At `1280×704`, **Medium Shot**, **Medium Close-Up**, and **Close-Up** give plenty of latent blocks for razor-sharp faces. On **Wide / Establishing** shots where faces are tiny, keep facial identity clean in the source PNG and let `LTX-2.5_V2V_TiledFusion_4K_Upscale_GGUF.json` restore fine eye detail afterward.

---

## 2. Camera Angles & Heights (Vertical / Tilt Perspective)

| Angle | Prompt Phrase | Emotional / Visual Effect | I2V Keyframe Note |
|---|---|---|---|
| **Eye-Level** | `eye-level camera` | Neutral, natural, relatable, human perspective | Safest default for almost any I2V still |
| **Low-Angle** | `low-angle shot looking slightly upward` | Heroic, powerful, imposing, tall silhouette | Generate the keyframe at low angle first for best geometry |
| **High-Angle** | `high-angle shot looking down` | Vulnerable, small, observational, reveals floor/table | Works best when the input image is already high-angle |
| **Overhead / Bird's-Eye / Top-Down** | `top-down overhead shot looking straight down` | Graphic layout, tabletop details, dramatic reveal | Use only if the keyframe matches (or after a hard cut) |
| **Worm's-Eye / Ground-Level** | `ground-level worm's-eye view looking steeply upward` | Extreme scale, footsteps passing lens, dramatic architecture | Great for dramatic T2V cuts or matching ground-level stills |
| **Shoulder-Level** | `shoulder-level framing` | Intimate documentary feel, natural walk-and-talk | Pairs great with subtle handheld movement |
| **Hip / Waist-Level** | `waist-level shot` | Dynamic action, hands/props in foreground | Good for walking/action tracking shots |
| **Dutch / Canted Angle** | `subtle Dutch angle with a slight tilted horizon` | Unease, tension, disorientation, stylized action | Keep tilt subtle (`slight`) so backgrounds stay realistic |
| **Profile / Side View** | `side-profile shot` | Contemplative, walking across frame, silhouettes | Great for lateral tracking shots |
| **Three-Quarter Front** | `three-quarter front angle` | Most flattering angle for faces & dialogue | Best default for character portraits & talking shots |
| **Rear / Follow Shot** | `rear over-the-back follow shot` | Mystery, entering a new world, walking down a corridor | Pairs cleanly with a forward tracking push |

---

## 3. Camera Movements (With LTX-2.5 / LTX Director Safety Rating)

| Movement | Prompt Phrase | Motion Feel | LTX-2.5 I2V / Director Rating |
|---|---|---|---|
| **Static / Locked-Off** | `static locked-off tripod camera` | Calm, cinematic stability; subject carries all motion | **Best / Safest** — zero camera warp, sharpest faces |
| **Subtle Handheld** | `subtle natural handheld camera breathing` | Organic, live-action realism without chaos | **Very Safe** — great default for dialogue & realism |
| **Slow Push-In / Dolly-In** | `slow, steady camera push-in toward the subject` | Rising intimacy, tension, emotional focus | **Very Safe** — one of LTX-2.5's strongest moves |
| **Slow Pull-Back / Dolly-Out** | `slow, smooth dolly pull-back revealing the room` | Isolation, reveal of environment, ending a scene | **Safe** — keep pull speed gentle so new edges stay coherent |
| **Lateral Truck / Tracking** | `smooth lateral tracking shot gliding beside the subject` | Following a walk, cinematic parallax | **Safe** — avoid fast panning across fine brick/fence textures |
| **Slow Pan (Left / Right)** | `gentle slow pan to the right following her gaze` | Looking around a space, revealing a second character | **Safe (slow only)** — fast pans cause blur/ghosting |
| **Slow Tilt (Up / Down)** | `slow vertical tilt up from her boots to her face` | Character reveal, looking up at a building/sky | **Safe** — works great between low and high keyframes |
| **Gentle Arc / Partial Orbit** | `slow 45-degree smooth arc around the subject` | Hero reveal, dynamic dialogue energy | **Moderate** — stick to 30°–90° in 5–8 s; avoid full 360° spins |
| **Crane / Jib Rise or Drop** | `smooth slow crane rise pulling slightly up and back` | Grand finale, transitioning from subject to skyline | **Moderate** — best in 8–10 s clips or with matching end frame |
| **Rack Focus / Focus Pull** | `shallow focus gently racking from foreground mug to her eyes` | Directs viewer attention cleanly without moving camera | **Safe** — subtle and very cinematic |
| **Follow / Steadicam Lead** | `smooth steadicam leading ahead as he walks toward camera` | Walk-and-talk momentum, polished film look | **Safe** — keep walking speed natural |
| **Whip Pan / Snap Zoom** | `fast whip pan cut to...` / `abrupt crash zoom` | Stylized comedy/action transition | **Hard Cut Only** — only use at a segment cut (`epsilon = 0.001`) |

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
