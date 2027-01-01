# agent-video-skills-pack

A portable, open-source collection of **AI agent rules, skills, and reproducibility locks** for programmatic 3D/video engineering, visual style analysis, and playable-first prototyping—built to bootstrap agentic development environments across machines.

## Contents

- **`rules/playable-demo-first.md`** — Engineering rule enforcing interactive, browser-playable prototypes before full-resolution offline rendering.
- **`skills/`**
  - `threejs-chibi-realism/` — Stylized 3D character lighting, material, and staging guidelines for Three.js
  - `viral-reel-style-study/` — Structured methodology for analyzing pacing, hooks, and visual systems in short-form video
  - `rea-video/` — Shot-by-shot video reverse-engineering and production breakdown skill
  - `reverse-any-video/` — Frame-accurate reference video reconstruction workflow
- **`skills-lock.json`** — Lockfile pinning upstream HyperFrames skills (`heygen-com/hyperframes`) for reproducible installation.
- **`bundles/All_12_Workspace_Skills_Bundle.md`** — Consolidated reference bundle including the `late-matcha-chibi-3d` style sheet.

## Usage on a New Device

1. Copy `rules/` into your workspace `.agents/rules/`.
2. Copy the desired folders from `skills/` into `.agents/skills/` (or `~/.gemini/config/skills/`).
3. Restore pinned third-party skills using `skills-lock.json`.

## License

MIT (upstream HyperFrames skills referenced in `skills-lock.json` remain under their respective licenses).
