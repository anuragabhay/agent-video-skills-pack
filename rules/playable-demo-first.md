# Video Production Permanent Guidelines (Questions & Frames)

## 1. Playable Demo First — Never Render Unapproved Drafts
- **NEVER render final MP4 videos on a first draft or revision** unless the user explicitly approves the playable demo and asks to render/export.
- Always present video work first as an **interactive playable HTML demo** served over LAN (`0.0.0.0:8090` via `_shared/serve_demos.mjs` with Range `206` MP3 support) so the user can inspect visuals, pacing, and audio live on both Antigravity's browser AND their phone (`http://<MAC_IP>:8090/<project>/`).
- Include a live **`Cut: IG Full` / `Cut: YT Shorts (Loop)`** toggle, **Safe Zones**, **Audio ON/Mute**, and a floating **`☀️ Lighting` Studio** panel (`Dir`, `Elev`, `Int`, `Temp` sliders + presets + **`💾 Save for Render`** saving to `lighting.json`).
- Only run full MP4 export (`export_mp4.mjs`) **after** the user explicitly approves the demo and requests final rendering.

## 2. Dual-Platform Modular Script Architecture (IG Reels + YT Shorts)
- Write every script for **mass relatability** (start with a universal everyday/consumer hook before niche details) in **one modular order**:
  1. **0–4s Hook** (urgent relatable everyday stake)
  2. **Context / Twist** (high-stakes curiosity hook BEFORE the steps/payoff)
  3. **Core Steps / Payoff** (fast, visual, zero filler banter)
  4. **Outro Disclaimer + Comment/Follow/Share CTA** (`T.YT_END` marks the exact start of the outro)
- Always say **"ye video"** (never `"ye reel"`) and natural Indian English terms (e.g. `"small businessman"`, never stiff textbook words).
- Support dual export from the same project:
  - **`--cut=ig`**: Full video with spoken Comment + Follow + Share CTA + animated tactile `💬 COMMENT / ➕ FOLLOW / ✈️ SHARE` visual CTA cards.
  - **`--cut=yt`**: Cleanly trimmed at `T.YT_END` for abrupt loop & high completion %, with a **silent visual pill** (`Subscribe for smart explainers 🔔`) popping in the last `~2.4s` (zero spoken outro!).

## 3. Natural Indian Voiceover & Exact Millisecond Sync
- Use **`gemini-3.8-flash-tts`** (`GEMINI_API_KEY` from `~/.zshrc`, voice `Puck`) in a **single API call** with **pure Devanagari script** (zero English style instructions in the text) for 100% natural Indian pronunciation and minimal quota usage.
- Always run **both `whisper-cli -ng` AND `ffmpeg silencedetect`** on `narration.wav` to lock `timeline.js`, `subtitles.js`, and 3D sub-beat transitions to exact millisecond speech boundaries (catches any Whisper drift).

## 4. Pure Three.js 10-Keyword Realism & Fresh-Agent Critique Loop
- **Characters:** Option B Cute Chibi 3D (`_shared/chibi_rig.js`) — grounded feet, natural breathing/blinking/expressions, no constant hopping or frantic waving, props held cleanly outside neck/chin. Only keep characters on screen in scenes where they belong.
- **10-Keyword Three.js Realism Stack (Zero Blender required):**
  1. **Dynamic GLSL Atmospheric SkyDome** (`uSunDir`, `uSunColor`, `uHorizonColor`, `uZenithColor`, `uTime`) with Rayleigh gradient, Mie sun glow, and procedural drifting clouds.
  2. **Multi-Octave fBM Sculpted Hills** with vertex-color valley-to-ridge shading.
  3. **Organic Branching Trees** (flared root trunks + primary limbs + `barkBumpTex`) + single `InstancedMesh` of noise-displaced multi-tone foliage clusters (no lollipop spheres).
  4. **Procedural Shape-Grammar Architecture & Vehicles** (recessed doorways, `2×2` mullions, shutters, brackets, slatted crates, spinning truck wheels, exhaust, taillights).
  5. **PBR Procedural `bumpMap` + `roughnessMap` Library** (slate pavers, plaster, asphalt tire tracks, wood slats, bark).
  6. **Translucent Frosted Lanterns + Real Local `PointLight`s + Additive Halo Sprites** (no fake transparent light cones!).
  7. **Grounded Ambient Occlusion (AO) Contact Shadow Discs** under every character, vehicle, tree, building plinth, and 3D prop + tight `2048px` soft shadows (`normalBias: 0.035`).
  8. **Deterministic Pure-Function-of-`t` Particle Systems** (subtle dust motes, tire dust puffs, payoff sparkles — never on serious summary/disclaimer frames).
  9. **Curated High-Contrast Palette & Subtle 3-Point + Scene-Adaptive Lighting** (avoid muddy yellow-on-yellow or cyan-on-cyan; keep `diffFillLight` ≤ `0.12` and `focusLight` off on sunlit foregrounds to prevent washout; use deep rich tones like `#b91c1c` / `#15803d` under ACESFilmic).
  10. **Split-Tone Cinematic Grade** (`contrast(1.13) saturate(1.42)` + subtle warm sun-kiss + cool indigo vignette).
- **Strict 1-Visual-Per-Spoken-Beat Storytelling:** Never crowd multiple concepts at once. Show one crisp 3D visual per spoken line (e.g., true single-color `0° → 90%` radial sweep pie, exact mathematical bar ratios like `2.5:1`, zero overlap with character heads or frame edges).
- **Fresh-Agent Critique Loop:** After v1 build, spawn a fresh independent `research` subagent to brutally audit all 10 realism keywords and rebuild the flagged flaws before presenting final preview.

## 5. Typography, Branding & HUD Defaults
- **Editorial Display Fonts:** `Unbounded` (ultra-bold headlines), `Instrument Serif` italic (accent sublines), `Bricolage Grotesque` (body & kinetic captions at `SUB_Y = 1390`, `1.55×` word spacing).
- **HUD:** `24px` full-width top-edge amber-gold progress bar (`y = 0`), transparent white *Questions and Frames* PNG logo (`_shared/logo_white.png`) top-right with dark drop shadow, pulsing top-left status badge, and sleek dark-glass `REFORM 0X / 0Y` segmented step cards.

## 6. Fast Metal GPU Render, Direct Google Drive Delivery & Disk Cleanup
- Render with **Apple Silicon hardware Metal GPU** (`--use-gl=angle --use-angle=metal`, NOT SwiftShader) in `export_mp4.mjs`, automatically applying the user's saved `lighting.json` and waiting for `document.fonts.ready`.
- Stage renders (`IG Full MP4`, `YT Shorts MP4`, and `1080×1920` high-CTR Cover PNG) in `/tmp/`, upload directly to Google Drive **`Questions and Frames / <Topic Name>`**, and **delete local `/tmp/` render files immediately after upload** so the MacBook's disk stays clean.
- Always provide ready-to-paste **YouTube Shorts metadata** (Title, Description, Tags, Pinned Comment) and **Instagram + Facebook Reels crosspost metadata** (neutral caption + hashtags + first comment).
