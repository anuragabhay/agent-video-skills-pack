---
name: threejs-chibi-realism
description: Production-grade pure Three.js 3D animated explainer skill for Questions & Frames (zero Blender required). Use when creating or upgrading Chibi 3D short-form videos with all 10 Three.js realism keywords, GLSL atmospheric SkyDome, organic branching trees, PBR bump/roughness maps, Live Lighting Studio, editorial typography, exact silencedetect sync, and Apple Silicon Metal GPU dual-cut MP4 export.
---

# Three.js Chibi 3D Realism Skill (Questions & Frames)

Reusable technical blueprint distilled from our verified production workflow (`gst-reforms-2026-3d` + `aadhaar-email-free-3d`).

## 1. Shared Reusable Building Blocks
- **Chibi 3D Character Rig:** `/Users/anuragabhay/Developer/questions-and-frames/_shared/chibi_rig.js` (Option B Nendoroid proportions, 512×512 dynamic CanvasTexture face with 10 expressions, auto-blink, speech lip-flap, grounded feet).
- **Transparent Brand Logo:** `/Users/anuragabhay/Developer/questions-and-frames/_shared/logo_white.png`.
- **LAN Playable Demo Server:** `/Users/anuragabhay/Developer/questions-and-frames/_shared/serve_demos.mjs` (`0.0.0.0:8090`, Range `206` MP3 support + `POST /api/save-lighting` endpoint).

## 2. The 10 Three.js Realism Keywords (Exact Implementation Patterns)
1. **Dynamic GLSL Atmospheric SkyDome:** Replace static sky textures with a `THREE.ShaderMaterial` sphere using `uSunDir`, `uSunColor`, `uHorizonColor`, `uZenithColor`, and `uTime` (Rayleigh zenith-to-horizon gradient + Mie sun scatter/disc + 4-octave fBM procedural cloud bands).
2. **Multi-Octave fBM Sculpted Hills:** Displace horizon hemispheres with 3-octave trig fBM + vertex colors (`cLow: 0x28592b` → `cHigh: 0x65a33c`) so hills have valley-to-ridge depth.
3. **Organic Branching Trees + Single `InstancedMesh` Foliage:** Never use 3-sphere lollipop trees. Build flared root trunks + 4 angled primary limbs (`barkBumpTex`), and render all tree canopies in one `THREE.InstancedMesh` of noise-displaced `IcosahedronGeometry(1, 1)` clusters with per-instance 3-tier color (`0x235c28` inner, `0x3f8f33` mid, `0x7cc443` sunlit crown).
4. **Procedural Shape-Grammar Architecture & Vehicles:** Add recessed doorways, `2×2` window mullions + sills + open shutters, angled awning brackets + valance, slatted wooden crates, arched building bays + pillar capitals, spinning spoke wheels (`wheel.rotation.z = -x / radius`), mirrors, exhaust stacks, and taillights.
5. **Procedural PBR `bumpMap` + `roughnessMap` Library:** Cache `THREE.LinearEncoding` canvas bump maps for stone pavers (`tileBumpTex`), stucco plaster (`plasterBumpTex`), asphalt with smooth worn tire tracks (`roadRoughBumpTex`), slatted wood (`woodSlatBumpTex`), and tree bark (`barkBumpTex`).
6. **Translucent Frosted Lanterns + Real Local `PointLight`s + Halo Sprites:** Build hanging fixtures (cord + brass cap + glowing filament + frosted translucent glass sphere) paired with 2 local warm `PointLight`s (`0xff9e3d`) and lightweight additive `THREE.Sprite` radial glow halos (`glowSpriteTex`). **NEVER** use fake transparent cylinder/cone light rays.
7. **Grounded Ambient Occlusion (AO) Contact Shadows:** Place radial dark `aoShadowTex` discs (`depthWrite: false`) underneath every character, vehicle undercarriage, tree trunk, building plinth, counter, crate, and 3D prop. Set `sunLight.shadow.normalBias = 0.035`, `shadow.radius = 3.2`, tight `±20` shadow frustum.
8. **Deterministic Pure-Function-of-`t` Particle Systems:** All particles must compute positions purely from `t` (no `dt` state) so scrubbing and headless MP4 export match 100%: subtle golden dust motes (`size: 0.14`, `opacity: 0.42`), rear tire dust puffs, and payoff sparkles (never on serious disclaimer/summary frames).
9. **High-Contrast Palette & Subtle 3-Point + Scene-Adaptive Lighting:**
   - Avoid muddy yellow-on-yellow or cyan-on-cyan. Pair deep royal indigo (`#1e1b4b`), crimson (`#b91c1c`), forest emerald (`#15803d`), and dark slate pavers (`#334155`) so Chintu's yellow hoodie and captions pop.
   - Keep `hemiLight` low (`0.22`), `diffFillLight` whisper-soft (`0.08–0.12`), `rimLight` subtle (`0.38`), and `focusLight` OFF (`0.0`) on sunlit foregrounds (enable gentle `0.45–0.78` lift ONLY on distant/hero props like elevated scrolls or moving vehicles) to prevent ACESFilmic color washout.
10. **Split-Tone Cinematic Grade:** Composite WebGL canvas onto 2D stage with `contrast(1.13) saturate(1.42)`, subtle top-left warm sun-kiss (`screen`), and cool-indigo edge vignette.

## 3. Live Interactive `☀️ Lighting` Studio Panel
- Floating glass drawer (`position: fixed; bottom: 102px; z-index: 25`, auto-hidden in `body.export-mode`) with sliders for **Dir (`0–360°`)**, **Elev (`8–75°`)**, **Int (`0.5–2.4`)**, **Temp (`2600–6800K` via Tanner Kelvin-to-RGB)** + 4 presets (`Golden Hour`, `Crisp Noon`, `Warm Sunset`, `Lantern Dusk`) + **`💾 Save for Render`** (`POST /api/save-lighting` → `<project>/lighting.json`).
- Auto-load `lighting.json` on page startup AND inside `export_mp4.mjs`.

## 4. Editorial Typography, Storytelling & Exact Sync
- Load Google Fonts: **`Unbounded`** (ultra-bold display headers), **`Instrument Serif`** italic (accent sublines with `•` separator), and **`Bricolage Grotesque`** (captions at `SUB_Y = 1390`, `1.55×` word spacing).
- **1 Visual Per Spoken Beat:** Never stack unrelated visuals simultaneously. Use true single-color `0° → X%` radial sweep pie charts on dynamic CanvasTexture, exact mathematical bar height ratios (e.g., `2.5 : 1`), and tactile `💬 COMMENT / ➕ FOLLOW / ✈️ SHARE` CTA cards on IG Full + silent `Subscribe for smart explainers 🔔` visual pill on YT Cut.
- **Voiceover & Sync:** Single-call pure Devanagari `gemini-3.8-flash-tts` (`GEMINI_API_KEY`, voice `Puck`) → align with **both `whisper-cli -ng` AND `ffmpeg silencedetect`** to eliminate any Whisper drift.

## 5. Fresh-Agent Critique Loop & Metal GPU Export
- After v1 build, spawn a fresh `research` subagent to brutally audit all 10 keywords and fix the top flaws before user sign-off.
- After explicit user approval, render both `--cut=ig` and `--cut=yt` + `1080×1920` Cover PNG using **hardware Metal GPU** (`--use-gl=angle --use-angle=metal`, NOT SwiftShader) staged in `/tmp/`, upload directly to Google Drive `Questions and Frames / <Topic>`, and delete `/tmp/` files immediately.
