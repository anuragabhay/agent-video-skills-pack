# Stylesheet: <Style Name>

- **Slug:** `<style-slug>`
- **Reference Source:** `<creator handle / URL / reel ID>`
- **Format:** `1080x1920` (9:16), `<fps>` fps, `<duration>` s
- **Best For:** `<content niche / format>`

---

## 1. Narrative & Retention Mechanics

- **Hook Formula (0–3s):** `<exact opening structure>`
- **Loop / Retention Structure:** `<e.g., open-close loops, numbered countdown, before/after reveal>`
- **Beat Cadence:** `<avg seconds per beat / sentence>`
- **Pattern Interrupts:** `<visual reset, zoom, icon swap, sound hit frequency>`
- **Payoff / Loop-Back / CTA:** `<ending structure>`

| Timestamp | Beat Role | Spoken Structure | Visual / On-Screen Metaphor |
|---|---|---|---|
| `0.0–3.0s` | Hook | `<pattern>` | `<visual>` |
| `3.0–...` | Beat 1 | `<pattern>` | `<visual>` |

---

## 2. Layout & 9:16 Safe Zones

- **Canvas:** `1080px × 1920px`
- **Safe Margins:** Top `<px>` (status/search bar), Bottom `<px>` (caption/audio chrome), Right `<px>` (like/comment rail), Left `<px>`
- **Grid / Split Zones:**
  - Top zone (`y: <start>–<end>px`): `<content>`
  - Center zone (`y: <start>–<end>px`): `<content>`
  - Lower zone (`y: <start>–<end>px`): `<content>`

---

## 3. Color Palette & Surface Tokens

| Role | Hex / Value | Usage |
|---|---|---|
| Canvas Background | `#XXXXXX` | Full-frame backdrop |
| Surface / Card | `#XXXXXX` | Elevated frames or panels |
| Primary Text | `#XXXXXX` | Default captions and headings |
| Muted / Label Text | `#XXXXXX` | Micro-labels, subtitles |
| Accent / Highlight | `#XXXXXX` | Emphasis words, active icons, arrows |
| Neutral Ink | `#XXXXXX` | Vector icons, dividers, closed states |
| Hairline / Shadow | `rgba(...)` | Subtle elevation and separation |

---

## 4. Typography & Caption System

- **Display / Caption Font:** `<font family, fallback>`
- **Micro-label Font:** `<font family, fallback>`
- **Caption Size / Weight / Tracking:** `<px> / <weight> / <letter-spacing>`
- **Words Per Cue:** `<min–max words>`
- **Casing:** `<sentence | lowercase | UPPERCASE | Title Case>`
- **Highlight Rule:** `<which words get accent color / pill / scale pop>`
- **Anchor Position:** `<e.g., center-y 62%, centered>`

---

## 5. Motion & Animation Curves

- **Cut / Beat Tempo:** `<seconds per visual swap>`
- **Entrance:** `<transform + opacity + duration + GSAP ease>`
- **Emphasis / Pulse:** `<highlight word pop, shake, ring draw>`
- **Exit:** `<duration + GSAP ease>`
- **Camera / Framing Motion:** `<static | subtle push-in 1.0→1.05 | hard cut>`

---

## 6. Audio, SFX & Edge-TTS Mapping

- **Target Speaking Rate:** `<WPM>`
- **Pause Rhythm:** `<micro-pause duration between beats>`
- **Suggested Edge-TTS Settings:**
  - Voice: `<e.g., en-US-AndrewMultilingualNeural>`
  - Rate: `<e.g., +8%>`
  - Pitch: `<e.g., +0Hz>`
- **Music Bed:** `<genre, energy, ducking level in dB>`
- **SFX Cues:**

| Trigger | SFX Type | Relative Level |
|---|---|---|
| Beat / Icon swap | `<soft pop / click>` | `-14 dB` |
| Open loop / question | `<subtle whoosh / chime>` | `-12 dB` |
| Reveal / answer | `<crisp thud / snap>` | `-10 dB` |

---

## 7. HyperFrames CSS/GSAP Integration

```css
:root {
  /* Canvas & surfaces */
  --canvas-bg: #XXXXXX;
  --surface-bg: #XXXXXX;
  --surface-radius: 28px;
  --surface-shadow: 0 20px 50px rgba(0, 0, 0, 0.12);

  /* Ink & accents */
  --ink-primary: #XXXXXX;
  --ink-muted: #XXXXXX;
  --ink-neutral: #XXXXXX;
  --accent-primary: #XXXXXX;

  /* Typography */
  --font-display: "Inter", system-ui, -apple-system, sans-serif;
  --font-label: "Inter", system-ui, -apple-system, sans-serif;
  --caption-size: 64px;
  --caption-weight: 800;
  --label-size: 22px;

  /* Safe-zone layout (1080x1920) */
  --safe-top: 150px;
  --safe-bottom: 240px;
  --safe-x: 72px;

  /* Motion timings */
  --dur-fast: 0.18s;
  --dur-med: 0.35s;
}
```

### GSAP Choreography Rules
- **Caption cue swap:** `<rule>`
- **Highlight word emphasis:** `<rule>`
- **Visual metaphor icon transition:** `<rule>`
