# Late Matcha × Chibi 3D Style Sheet

Reusable production stylesheet for *Questions & Frames* vertical `1080x1920 @ 30fps` Three.js Shorts combining **Late Matcha Studios sunlit world realism & continuous camera motion** with **Option B Cute Chibi / Nendoroid 3D characters**.

## 1. Narrative & Retention Mechanics
- **Hook (0.0–2.5s):** Urgent, relatable Indian daily-life or wallet/freedom stake (*"Sirf 9 din bache hain!"* / *"GST officer direct arrest nahi kar sakta!"*). Zero slow logos or abstract intros.
- **2-Character Micro-Conflict:** Recurring curious kid protagonist (**Chintu**) gets caught in a relatable problem and reacts emotionally (`sweating`, `shocked`, `laughing`), while a smart buddy (**Golu**) or authority figure (**Officer**) drives the reveal.
- **Pattern Interrupt Cadence:** Instant facial expression swap, 3D prop gag, or crisp 2D stamp every **1.5–2.5 seconds**.
- **Complete Payoff + Share/Comment CTA:** Never withhold the core answer for "Part 2". Deliver the full actionable answer inside the reel, then close with a high-share family CTA or relatable question.

## 2. Layout & 9:16 Safe Zones (`1080 × 1920`)
- **Top Safe Margin:** `0–130 px` clear of Shorts/Reels UI. Place status pill (`31 DEC DEADLINE` / `LOK SABHA BILLS`) around `y = 148`.
- **Primary Visual Window:** `y = 220–1220 px` holds character faces, 3D props, and world storytelling cleanly unobstructed.
- **Caption Band:** `SUB_Y = 1360 px` — sits below character torsos/faces and comfortably above the bottom `380 px` Reels/Shorts caption & button stack.
- **Right Rail Clearance:** Keep callout cards & stamps inside `x = 80..950 px` (left-balanced margin for right-side like/comment icons).

## 3. Color Palette & Surface Tokens (Warm Sunlit Daylight)
- **Sky Top:** `#4A90D9` · **Sky Horizon Haze:** `#DCEEFF` · **Warm Sun:** `#FFF1C9`
- **Indian Plaster / Sandstone:** `#E9C9A1` / `#D9A773` · **Teal Accent Trim:** `#0D9488`
- **Lush Grass:** `#5AA048` · **Warm Wood:** `#A97142` · **Asphalt Road:** `#3E434C`
- **Chintu Signature Hoodie:** `#FACC15` (with `#EF4444` chunky sneakers)
- **Golu Signature Jacket:** `#0D9488` (with `#1F2937` round glasses)
- **Caption Highlight:** `#FACC15` · **Caption Fill:** `#FFFFFF` · **Caption Stroke:** `#0F172A`

## 4. Typography & Caption System
- **Font Stack:** `"Avenir Next", "SF Pro Display", "Helvetica Neue", sans-serif`
- **Chunk Mode:** 1–2 crisp Hinglish words per beat (or punchy key phrase), `800` weight, `76 px` base size (`maxWidth = 880 px`), thick `14 px` `#0F172A` rounded stroke + soft drop shadow.
- **Keyword Rule:** Highlight numbers, ₹ amounts, dates, action verbs, and core nouns in `#FACC15` with `1.08×` pop scale.

## 5. Motion & Animation Curves
- **Continuous Grounded Camera:** Build ONE connected sunlit 3D world (street + doorway + interior, or shopfront + highway + distant skyline). Move the camera smoothly along continuous arcs with `easeInOutCubic` — **no dark-void teleport cuts**.
- **Chibi Squash & Stretch:** Subtle idle breathing (`±2.2%`), bouncy hop-walk (`9.5 rad/s`), shock jumps, auto-blink every `~3.2 s`, and quantized lip-flap synced to active speaking phrases.
- **Card / Stamp Entrances:** `easeOutBack` pop over `0.18 s`, hold cleanly `1.5–2.2 s`.

## 6. Audio, SFX & Multi-Voice Edge-TTS Mapping
- **Narrator / Golu:** `hi-IN-MadhurNeural`, rate `+10%`, pitch `+0Hz`.
- **Chintu (Cute Kid):** `hi-IN-SwaraNeural`, rate `+12%`, pitch `+12Hz`.
- **Mix Levels:** Voice `1.0`, Warm acoustic/marimba BGM bed `0.08–0.10`, Comic/UI SFX `0.18–0.38`, master limiter `0.92`.

## 7. HyperFrames / Three.js CSS & JS Tokens
```css
:root {
  --canvas-w: 1080px;
  --canvas-h: 1920px;
  --sky-top: #4A90D9;
  --sky-horizon: #DCEEFF;
  --sun-key: #FFF1C9;
  --chintu-yellow: #FACC15;
  --golu-teal: #0D9488;
  --caption-y: 1360px;
  --caption-stroke: #0F172A;
  --badge-bg: rgba(15, 23, 42, 0.88);
  --danger-red: #EF4444;
  --safe-green: #22C55E;
}
```
- Reusable rig: `questions-and-frames/_shared/chibi_rig.js` (`APP.createChibi`, `APP.animateChibi`).
