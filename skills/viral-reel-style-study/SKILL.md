---
name: viral-reel-style-study
description: >-
  Analyze viral Instagram Reels, TikToks, or YouTube Shorts to extract reusable
  visual, pacing, caption, retention, and audio stylesheets for HyperFrames
  (HTML/CSS/GSAP), Edge-TTS, and Whisper workflows. Activate when the user asks
  to study or break down a reel's style, save/update a style sheet, or apply a
  saved stylesheet to generate a new short-form video.
---

# Viral Reel Style Study

Turn any viral short-form video into a reusable, code-ready stylesheet that plugs straight into **HyperFrames** + **Edge-TTS** + **Whisper (`whisper-cli`)**.

## Tooling Defaults

- **Video download:** `yt-dlp`
- **Audio extraction & keyframes:** `ffmpeg`
- **Word-level transcription / alignment:** `whisper-cli` with `/Users/anuragabhay/Developer/.agents/models/ggml-base.bin`
- **Narration synthesis:** `edge-tts`
- **Video animation & render:** `hyperframes` (see the `hyperframes` skill)
- **Stylesheet template:** [stylesheet-template.md](./resources/stylesheet-template.md)
- **Saved stylesheets:** `./stylesheets/*.style.md` (plus optional `.tokens.css`)

## Workflow A: Study a Viral Reel & Save a Stylesheet

1. **Download the reel and metadata** into a scratch directory (never directly into a project root unless asked):
   ```sh
   yt-dlp -f "best[ext=mp4]/best" --write-info-json \
     -o "<scratch>/reel.%(ext)s" "<reel-url>"
   ```

2. **Extract 16 kHz mono WAV and get word-level timestamps** with `whisper-cli`:
   ```sh
   ffmpeg -y -i "<scratch>/reel.mp4" -vn -ac 1 -ar 16000 -c:a pcm_s16le "<scratch>/audio.wav"
   whisper-cli -m /Users/anuragabhay/Developer/.agents/models/ggml-base.bin \
     -f "<scratch>/audio.wav" -ml 1 -oj -of "<scratch>/transcript"
   ```
   *(For multilingual / Hinglish reels, pass `-l auto` or `-l hi`/`-l en` as needed.)*

3. **Inspect the video, audio, and keyframes**:
   - Inspect `<scratch>/reel.mp4` directly with `read_file` to capture narrative arc, spoken cadence, captions, visual transitions, and SFX cues.
   - Extract representative keyframes for exact hex color sampling and layout proportions:
     ```sh
     ffmpeg -y -i "<scratch>/reel.mp4" -vf "fps=0.5" "<scratch>/frame_%03d.png"
     ```
   - Read key frames with `read_file` (or sample pixel colors with Python/Pillow if installed) to record exact background, card, text, and accent hex values.

4. **Complete the 7-part style breakdown** using [stylesheet-template.md](./resources/stylesheet-template.md):
   1. **Narrative & Retention Mechanics** (hook formula, curiosity loops, pattern interrupts, beat cadence, CTA)
   2. **Layout & 9:16 Safe Zones** (canvas size, vertical split ratios, margins, Instagram/TikTok/Shorts UI clearance)
   3. **Color Palette & Surface Tokens** (canvas, cards, primary text, highlight/accent colors, borders, shadows)
   4. **Typography & Caption System** (font stack, size, weight, words per cue, casing, highlight rule, placement)
   5. **Motion & Animation Curves** (transition types, GSAP easing, entrance/exit durations, micro-motion, cut frequency)
   6. **Audio, SFX & Edge-TTS Mapping** (WPM pace, pause rhythm, suggested Edge-TTS voice/rate/pitch, music bed & SFX cues)
   7. **HyperFrames CSS/GSAP Integration** (`:root` custom properties + starter GSAP choreography rules)

5. **Save the learned stylesheet** to:
   - `./stylesheets/<style-slug>.style.md` (required)
   - `./stylesheets/<style-slug>.tokens.css` (optional, when creating a reusable drop-in stylesheet file)

6. **Validate** that the saved stylesheet includes exact hex colors, measurable safe zones/durations, and a valid `:root` CSS block with zero unresolved placeholders.

## Workflow B: Apply a Saved Stylesheet to a New Video

1. **Load the chosen stylesheet** from `./stylesheets/<style-slug>.style.md` (for example, [seo-bros-open-loops.style.md](./stylesheets/seo-bros-open-loops.style.md)).
2. **Draft the script** following Section 1 (hook, open/close loop beats, target WPM, and CTA).
3. **Generate narration with Edge-TTS**:
   ```sh
   edge-tts --voice "<voice>" --rate="<rate>" --text "<script>" \
     --write-media assets/narration.mp3 --write-subtitles assets/narration.vtt
   ```
4. **Convert to WAV and align word timestamps with `whisper-cli`**:
   ```sh
   ffmpeg -y -i assets/narration.mp3 -ac 1 -ar 16000 -c:a pcm_s16le assets/narration.wav
   whisper-cli -m /Users/anuragabhay/Developer/.agents/models/ggml-base.bin \
     -f assets/narration.wav -ml 1 -oj -of timeline/words
   ```
5. **Build the HyperFrames composition** (`hyperframes init <project>`):
   - Inject the stylesheet's `:root` CSS tokens and typography/caption rules.
   - Sync captions, accent highlights, and visual beat icons directly to `timeline/words.json`.
   - Apply the stylesheet's GSAP easing and duration rules across scenes.
6. **Lint, snapshot, and render** via the HyperFrames CLI (`hyperframes lint`, `hyperframes snapshot --at <sec>`, and render to MP4).
