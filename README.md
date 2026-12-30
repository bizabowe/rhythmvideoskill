# pixel-rhythm-video

Agent skill for building frame-rendered, audio-synced pixel-art rhythm game videos (`9:16` vertical Shorts / arcade foot challenges) using Python (`numpy`, `Pillow`, `scipy`, `imageio-ffmpeg`) and FFmpeg.

## Contents

- `SKILL.md` — Core workflow, canonical `270×480` 9:16 screen layout, clock separation, and QC gates.
- `references/audio-and-charting.md` — 48 kHz `f32le` decoding, 5 ms STFT flux/attack extraction, beatmap charting, and stereo-panned SFX synthesis.
- `references/pixel-pipeline-and-ffmpeg.md` — `270×480` → `1080×1920` 4× nearest-neighbor scaling, `bt709` color tagging, `--proof` renders, and `qc.py` checks.
- `references/rhythm-game-feel.md` — Approach vs. scenery clock separation, fake-out freezes, 3D-extruded note/hold rendering, foot jump physics, and combo-driven escalation.

## Install

Copy or symlink this folder into your agent's skills directory:

- **Antigravity / Gemini:** `~/.gemini/config/skills/pixel-rhythm-video`
- **Codex:** `~/.codex/skills/pixel-rhythm-video`
- **Project-local:** `.agents/skills/pixel-rhythm-video`
