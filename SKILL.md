---
name: pixel-rhythm-video
description: >-
  Build frame-rendered, audio-synced pixel-art rhythm game videos for vertical Shorts or arcade challenges.
  Use when the user asks to create a pixel-art rhythm video, foot/beat challenge, or audio-reactive arcade animation synced to an MP3 or WAV track.
---

# Pixel Rhythm Video

Build a linear, frame-rendered rhythm game video that looks and sounds like an arcade cabinet port at phone scale. The renderer draws a deterministic performance rather than reading live controller input, so every frame, note, and sound effect is reproducible.

## Stack and Layout

Keep the pipeline in Python (`numpy`, `Pillow`, `scipy`, `imageio-ffmpeg`) so frame generation, audio DSP, and FFmpeg encoding live in one reproducible build:

```text
project/
├── episode.py      # Song path, start/end timestamps, FPS (60), output filename
├── analysis.py     # Decode audio to 48 kHz f32le, extract 5 ms energy/flux bands
├── chart.py        # Musical-notation score snapped to transients -> beatmap.json
├── pixel.py        # Fixed palette, bitmap font, drawing primitives, sprites
├── cast.py         # Feet, expressions, wardrobe, mascot, and crowd animations
├── town.py         # Street props, landmarks, parallax scenery
├── world.py        # Stage themes and combo-driven transformations
├── engine.py       # Projection math, clocks, hit detection, particles, HUD
├── sound.py        # Synthesized arcade SFX mixed with source audio
├── render.py       # Pipe 270x480 RGB24 frames + f32le audio to FFmpeg (4x neighbor)
└── qc.py           # Decode MP4 to verify sample offset, frame count, and pad hits
```

## Canonical 9:16 Screen Zones (`270x480`)

Lay out the `270x480` canvas into five fixed vertical bands so notes, feet, and HUD never collide:

1. **Header (`y: 0..105`)**: Centered bold pixel song title flanked by tiny spectrum bars, artist subtitle, full-width song progress bar with stage milestone icons, and a stage/fever row (`STAGE` badge left, meter center, `x1`..`x16` multiplier right). Show upcoming stage countdowns (e.g., `"NEXT ZONE IN 3"`) directly below the meter.
2. **Horizon & Scenery (`y: 105..193`)**: Sky, distant skyline, and a central mascot or landmark at the road vanishing point (`y ≈ 193`). Anchor buildings, kerbs, lamp posts, and cheering crowd NPCs strictly to the outer road edges.
3. **Perspective Road & Landing Pads (`y: 193..325`)**: Two-lane road widening toward the camera, with center dashes scrolling *toward* the viewer. Fix the Left and Right landing pads near `y ≈ 303` (`~70 px` wide per lane, `vvv` chevrons inside) so they never shift when the road bends.
4. **Mascot Feet & Step Counter (`y: 330..455`)**: Two large expressive pixel feet (`LEFT` / `RIGHT` labels below) with the live `STEPS` counter centered between them. Float combo popups (`x24 FEVER COMBO`) over the lower road rather than crowding the header.
5. **End Card (`final 2–3 s`)**: Overlay a high-contrast retro dialog box or trophy celebration showing total steps, rank tiers (`0 MISSES = S`), and a replay/comment prompt.

## Workflow

### 1. Lock the Audio First
Decode the exact song slice to 48 kHz stereo `f32le` (`work/original.npy`). Never retime, pitch-shift, or rearrange the music. Compute 5 ms spectral flux, bass, and vocal/treble attack bands (`work/bands.csv`) so chart notes snap to real transients. See [audio-and-charting.md](./references/audio-and-charting.md).

### 2. Author the Beatmap
Write the chart in musical subdivisions (eighth or sixteenth notes) and nudge hits to the nearest transient peak in `work/flux.npy`.
- Store `timestamp` (seconds from video start), `duration`, `type` (`tap`, `double`, `hold`, or optional bonus `collectible`), and `lane` (`L`, `R`, or `LR`) in `beatmap.json`.
- Treat `timestamp` as the source of truth over cached frame numbers.
- Check playability: alternate `L`/`R` on fast runs, avoid single-foot repeats within `150 ms` of an `LR` double, and leave silence breaks clear.

### 3. Design for Phone-Scale Pixel Art
Draw onto `270x480` (`uint8` RGB) and scale 4x to `1080x1920` with nearest-neighbor sampling (`flags=neighbor`).
- Use a fixed palette, a crisp bitmap font with `1 px` drop shadow, and a `1 px` dark outline on every character, toe, and note so edges stay visible against dark asphalt.
- Assign distinct high-contrast colors to each lane (e.g., pink for left, cyan for right).
- Draw `"HOLD"` labels *after* the hold trail so the ribbon never covers its own text.

### 4. Separate the Clocks
Never tie scenery scrolling directly to note travel:
- **Approach clock**: Drives note projection backward from each hit frame (`travel(f) = f - frozen_frames`). Freeze this clock during musical fake-outs so notes hold in mid-air during silence without creeping forward.
- **Scenery clock**: Integrates camera speed independently (e.g., `2.5x` cruise surging to `3.5x` on drops) to drive road dashes, curves, and parallax props. Camera speed changes must never shift a hit frame.

### 5. Escalate the World
Pace visual changes so something new happens every few seconds. Tie stage transformations, foot expressions/accessories, crowd density, and HUD fever states to combo milestones and musical sections. See [rhythm-game-feel.md](./references/rhythm-game-feel.md).

### 6. Synthesize SFX and Render
Generate stereo-panned arcade hit sounds, hold chimes, and stage-up cues in `sound.py` and mix them with `work/original.npy` into `work/mix.f32`, peak-normalized to `0.89` for AAC headroom. Pipe raw `270x480` RGB24 frames and `48000` Hz `f32le` audio to FFmpeg using `flags=neighbor` and `bt709` color tags. Always support a `--proof` flag (`540x960`, `ultrafast`) for fast review renders before the `1080x1920` final encode. See [pixel-pipeline-and-ffmpeg.md](./references/pixel-pipeline-and-ffmpeg.md).

### 7. Verify with Automated QC
Run `qc.py` against the encoded MP4 before calling the render done:
- **Audio sync**: Cross-correlate decoded MP4 audio against `work/original.npy` at 8 timestamps across the track. Assert sample offset `< 20` samples.
- **Frame count**: Assert exact `round(length * 60)` decoded frames.
- **Hit illumination**: Sample the `L` and `R` target pad regions on every scheduled hit frame and fail if any pad stays unlit.
- **Visual proof**: Export stage stills and hit-strip contact sheets (`t - 6`, `t`, `t + 6` frames) and inspect them at phone size.
