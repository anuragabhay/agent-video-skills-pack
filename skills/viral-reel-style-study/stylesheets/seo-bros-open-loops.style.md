# Stylesheet: Minimalist Editorial Open-Loops Explainer

- **Slug:** `seo-bros-open-loops`
- **Reference Source:** `@seo.bros` (Seo Brothers) — https://www.instagram.com/reel/Dgv6I7KR4gw/
- **Format:** `1080x1920` (9:16), `30` fps, `~55` s
- **Best For:** Podcast-style breakdowns, retention/psychology explainers, storytelling hooks, creator education shorts

---

## 1. Narrative & Retention Mechanics

- **Hook Formula (0–3s):** Full-frame speaking head asks a bold "scientifically impossible to X" question to open a big curiosity gap immediately.
- **Loop / Retention Structure:** **Open & Close Loops** — answer each question with a concrete line that instantly creates the *next* unanswered question. Visually reinforced with a horizontal timeline of circles: open crimson arc (`?`) rotates/closes into a solid black ring while spawning the next open crimson arc.
- **Beat Cadence:** Very tight Q&A rhythm — `1.5–3.0s` per beat, alternating between the explainer voice (red hoodie) and the proxy viewer voice (blue shirt) asking the exact question the audience is thinking.
- **Pattern Interrupts:**
  - `0:02.5`: Hard layout switch from full-frame talking head into the minimalist `#EFEFEF` split-canvas explainer layout.
  - Every `2–4s`: Lower-stage vector icon swaps to match the exact concrete noun (`person`, `car`, `airplane`, `ring`, `hook`, `script phone wireframe`).
  - `0:51`: Hard return to full-frame talking head for the fourth-wall payoff ("if you stayed to the end, it worked on you too") + floating social profile CTA card.
- **Payoff / Loop-Back / CTA:** Self-referential proof ("it worked on you too") → clean floating `@handle` card (`followers · views · Follow` pill) near the top third.

| Timestamp | Beat Role | Spoken Structure | Visual / On-Screen Metaphor |
|---|---|---|---|
| `0.0–2.6s` | Hook | "How do you make a video that's scientifically impossible to scroll past?" | Full-frame speaker A, centered bold white captions with green keyword pop (`impossible`) |
| `2.6–5.0s` | Big Answer | "Open and close loops." / "What does that mean?" | Transition to `#EFEFEF` canvas, rounded video card top, `CLOSED` (black ring) vs `OPEN` (red broken ring + `?`) |
| `5.0–21.5s` | Concept Explanation | "Wait, what?" → answer → "Wait, what, again?" | Minimalist black stick-silhouette pair on hand-drawn baseline; `?`, `...`, `!`, shake lines, red ellipse |
| `21.5–24.0s` | Reset / Bridge | "I'm still kind of lost, can you give me an example?" | Full-frame speaker A with single floating crimson `?` above head |
| `24.0–45.5s` | 4-Line Example | Missing brother → car at airport → ticket to Vegas → marry a girl | Baseline icons morph/slide left-to-right: silhouette → car → plane → diamond ring, with red-to-black ring indicators |
| `45.5–51.5s` | Synthesis | "Every line answered something and gave you something to wonder about." | Red fishhook arc → phone wireframe card (`YOUR SHORT`, `LINE 1..5`, red `QUESTION` pills between lines) |
| `51.5–55.0s` | Meta Payoff + CTA | "If you stayed to the end, it worked on you too. Follow us..." | Full-frame speaker B + clean white profile follow card (`Follow` crimson pill) |

---

## 2. Layout & 9:16 Safe Zones

- **Canvas:** `1080px × 1920px`
- **Safe Margins:** Top `140px`, Bottom `250px`, Left/Right `80px`
- **Split-Canvas Explainer Zones (`2.6–51.5s`):**
  - **Top Video Card (`y: 165–925px`, `w: 920px`, `h: 760px`):** Centered rounded rectangle (`border-radius: 32px`), subtle drop shadow, live talking-head footage cropped neatly inside.
  - **Caption Strip (`y: 980–1140px`):** Single-line centered bold sans-serif text directly underneath the video card, generous whitespace above and below.
  - **Diagram / Metaphor Stage (`y: 1180–1660px`):** Centered minimalist black/crimson SVG icon or animation resting on a thin horizontal hand-drawn ink baseline (`y ≈ 1580px`), small tracked uppercase micro-label below (`CLOSED`, `OPEN`, `2 DAYS`, `AIRPORT`, `VEGAS`, `THE GIRL`).

---

## 3. Color Palette & Surface Tokens

> Note: Approximate visual tokens sampled from the reel frames; refine with eyedropper when matching a specific campaign brand.

| Role | Hex / Value | Usage |
|---|---|---|
| Canvas Background | `#EFEFEF` | Soft warm-gray studio backdrop (subtle center vignette to `#E4E4E4`) |
| Card / CTA Surface | `#FFFFFF` | Floating follow card and phone wireframe fill |
| Primary Text | `#111111` | Captions on light canvas |
| Muted / Micro-Label | `#6E6E6E` | Tracked uppercase labels beneath diagram icons |
| Accent / Open Loop | `#B81D24` | Emphasis caption words, open-loop arcs, `?`, `QUESTION` pills, Follow button |
| Hook Full-Frame Accent | `#5CE05C` | Optional one-word pop on full-frame hook (contrasts against dark studio) |
| Neutral Ink | `#141414` | Vector silhouettes, icons, closed rings, baseline stroke |
| Card Shadow | `0 24px 60px rgba(0, 0, 0, 0.14)` | Soft elevation behind the top rounded video frame |

---

## 4. Typography & Caption System

- **Display / Caption Font:** `"Inter", "Helvetica Neue", system-ui, sans-serif`
- **Micro-label Font:** `"Inter", "Helvetica Neue", system-ui, sans-serif`
- **Split-Canvas Captions:** `68px`, weight `800` (ExtraBold), tracking `-0.025em`, `line-height: 1.08`, color `#111111`
- **Full-Frame Captions (Hook & Outro):** `64px`, weight `800`, color `#FFFFFF` with soft drop shadow (`0 4px 18px rgba(0,0,0,0.45)`)
- **Micro-Labels:** `22px`, weight `600`, uppercase, tracking `+0.12em`, color `#6E6E6E`
- **Words Per Cue:** `2–3 words` max, single line on split-canvas so the eye stays locked between the speaker and the diagram.
- **Casing:** Lowercase (matching casual spoken tone), with proper nouns capitalized (`Vegas`).
- **Highlight Rule:** Highlight **1 key curiosity/impact word** per phrase (~25–35% of cues) in crimson `#B81D24` (`loops`, `mean`, `what`, `answer`, `missing`, `airport`, `Vegas`, `girl`, `hooked`, `scroll`).

---

## 5. Motion & Animation Curves

- **Cut / Beat Tempo:** Every `1.5–3.0s` (synced strictly to spoken phrase boundaries).
- **Split-Canvas Entry:** Top video card scales/crops smoothly from full-bleed to rounded square (`0.32s`, `power3.out`).
- **Caption Cue Swap:** Crisp instant swap or subtle upward fade (`y: 12 → 0`, `opacity: 0 → 1`, `0.12s`, `power2.out`) — never slow bouncy word-by-word gimmicks.
- **Diagram Icons & Baseline:**
  - Icons slide horizontally along the baseline or pop in with `scale: 0.92 → 1` (`0.22s`, `back.out(1.4)`).
  - Open-loop arc uses SVG `strokeDashoffset` animation (`0.35s`, `power2.inOut`) transitioning from partial red arc (`#B81D24`) to closed black ring (`#141414`) while shifting left as the next red arc draws in on the right.
- **Full-Frame Cuts:** Hard cuts between speakers with micro punch-in (`1.0 → 1.04` over the beat) to maintain forward momentum.

---

## 6. Audio, SFX & Edge-TTS Mapping

- **Target Speaking Rate:** `160–175 WPM` (conversational, zero dead air between lines).
- **Pause Rhythm:** Trim silence between Q&A turns down to `80–160ms`; allow one short `250ms` beat before punchline/reveal words.
- **Suggested Edge-TTS Settings (for dual-voice or narrator-only remakes):**
  - Explainer voice: `en-US-AndrewMultilingualNeural` (rate `+10%`, pitch `+0Hz`)
  - Proxy-viewer / question voice: `en-US-BrianNeural` (rate `+12%`, pitch `+2Hz`)
- **Music Bed:** Minimal, tense cinematic/lo-fi pulse at `-24 dB` to `-28 dB` under speech so curiosity feels unresolved.
- **SFX Cues:**

| Trigger | SFX Type | Relative Level |
|---|---|---|
| Full-frame → split-canvas switch | Clean soft whoosh | `-14 dB` |
| New icon / metaphor pops onto baseline | Crisp minimal tick / pop | `-16 dB` |
| Open loop (`?` / red arc appears) | Subtle high ping / riser | `-14 dB` |
| Ring closes / question answered | Soft muted thud | `-15 dB` |
| Floating follow card outro | Gentle UI chime | `-16 dB` |

---

## 7. HyperFrames CSS/GSAP Integration

```css
:root {
  /* Canvas & surfaces */
  --canvas-bg: #efefef;
  --canvas-vignette: radial-gradient(circle at 50% 45%, #f5f5f5 0%, #e4e4e4 100%);
  --surface-bg: #ffffff;
  --surface-radius: 32px;
  --surface-shadow: 0 24px 60px rgba(0, 0, 0, 0.14);

  /* Ink & accents */
  --ink-primary: #111111;
  --ink-on-video: #ffffff;
  --ink-muted: #6e6e6e;
  --ink-neutral: #141414;
  --accent-primary: #b81d24;
  --accent-hook-pop: #5ce05c;

  /* Typography */
  --font-display: "Inter", "Helvetica Neue", system-ui, -apple-system, sans-serif;
  --font-label: "Inter", "Helvetica Neue", system-ui, -apple-system, sans-serif;
  --caption-size: 68px;
  --caption-weight: 800;
  --caption-tracking: -0.025em;
  --label-size: 22px;
  --label-tracking: 0.12em;

  /* Safe-zone layout (1080x1920) */
  --safe-top: 140px;
  --safe-bottom: 250px;
  --safe-x: 80px;
  --video-card-y: 165px;
  --video-card-h: 760px;
  --caption-y: 980px;
  --stage-baseline-y: 1580px;

  /* Motion timings */
  --dur-cue: 0.12s;
  --dur-icon: 0.22s;
  --dur-card: 0.32s;
  --dur-loop-ring: 0.35s;
}
```

### GSAP Choreography Rules
- **Caption cue swap:** Key each 2–3 word cue directly from `whisper-cli` word timestamps (`data-start` / `data-duration`). Fade/lift with `gsap.fromTo(cue, { y: 12, opacity: 0 }, { y: 0, opacity: 1, duration: 0.12, ease: "power2.out" })`.
- **Highlight word emphasis:** Wrap designated curiosity/impact words in `<span class="hl">`; apply `color: var(--accent-primary)` and an optional micro pop (`scale: 1.06 → 1`, `duration: 0.15`).
- **Open/close loop ring mechanic:** Use an SVG `<circle>` whose `stroke-dashoffset` sweeps from `25%` open (crimson `#B81D24`) to `0%` closed (ink `#141414`) as the next open ring enters on the right (`duration: 0.35, ease: "power2.inOut"`).
- **Stage icon handoff:** Slide the outgoing icon left (`x: -140, opacity: 0, duration: 0.2`) and slide the incoming concrete metaphor in from the right (`x: 140 → 0, opacity: 1, duration: 0.24, ease: "power3.out"`).
