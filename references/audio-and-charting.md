# Audio Analysis, Charting, and SFX Synthesis

## Decoding and Transient Extraction (`analysis.py`)

Decode the source track once with FFmpeg into raw 48 kHz stereo `f32le` and slice to `[START, START + LENGTH]`:

```python
x = np.frombuffer(
    sp.check_output([
        ff, "-loglevel", "error", "-i", mp3,
        "-ar", "48000", "-ac", "2", "-f", "f32le", "-"
    ]),
    "<f4",
).reshape(-1, 2)[round(START * 48000) : round((START + LENGTH) * 48000)]
```

Compute 5 ms hops (`240` samples at 48 kHz, `200` Hz analysis rate) with a `1920`-sample Hanning-windowed STFT:

1. **RMS**: Overall loudness per 5 ms hop.
2. **Bass**: Low-bin magnitude (`norm(s[:, 1:6])`).
3. **Vocal / Midrange flux**: Positive log-magnitude difference (`np.maximum(0, np.diff(np.log1p(s * 1.5), axis=0, prepend=0))`) summed across `6:100`.
4. **Treble flux**: Positive log-magnitude difference summed across `100:480`.
5. **Attack score**: Normalize each band by its 97th percentile, then blend:
   ```python
   score = (
       bands[:, 2] * 0.54
       + bands[:, 3] * 0.46
       + np.clip(np.roll(bands[:, 1], -4) - np.roll(bands[:, 1], 3), 0, 2) * 0.32
   )
   ```

Save `work/original.npy`, `work/flux.npy`, and `work/bands.csv`. Use `bands.csv` to verify drop timestamps and vocal entries before placing notes.

## Charting Rules (`chart.py` -> `beatmap.json`)

- **Author in musical time, snap to audio**: Write patterns in beats or sixteenth notes, then snap each hit within `+-60 ms` (`+-12` hops in `work/flux.npy`) to the local maximum of `score`. Keep major drops and vocal chops pinned to exact measured timestamps.
- **Lane balance (`L`, `R`, `LR`)**:
  - Alternate `L` and `R` on fast sixteenth-note runs so footwork reads naturally.
  - Reserve `LR` doubles for downbeats, snares, and drop impacts.
  - Avoid placing a single-foot hit adjacent to an `LR` double on the same foot when the gap is under `150 ms`.
- **Fake-outs and silences**: Clear notes during sudden instrumental dropouts, record `[t_freeze_start, t_freeze_end]` in `beatmap.json`, and resume on the exact return transient.
- **JSON schema**: Keep `beatmap.json` human-editable with `timestamp` (seconds), `duration` (seconds, `0` for taps, `> 0` for holds), `type`, and `lane` (`"L"`, `"R"`, `"LR"`). Derive frame indices at render time (`round(timestamp * 60)`).

## Arcade SFX Synthesis (`sound.py`)

Synthesize crisp, non-fatiguing arcade effects at `48000` Hz using pitch-swept sine + 2nd harmonic (`0.18 * sin(2 * a)`) + optional noise burst with an exponential decay (`exp(-5 * x / length)`):

- **Foot taps**: Pan `L` slightly left (`-0.23`) and `R` slightly right (`+0.23`). Pair a high transient (`~550 Hz` for `L`, `~728 Hz` for `R`, downward pitch slide) with a short low thump (`~213 Hz`).
- **Doubles (`LR`)**: Layer a bright high transient (`~1430 Hz` sliding down) centered at `pan = 0`.
- **Holds & Stage-ups**: Trigger short arpeggiated chimes (`ping` steps `65 ms` apart) on hold completion, every 25th step, and stage transitions.
- **Headroom**: Mix `sfx` with `work/original.npy` at fixed gain, then scale the combined mix by `0.89 / max(1, np.abs(mix).max())` before writing `work/mix.f32`.
