# Pixel Pipeline, FFmpeg Encoding, and QC

## Native Resolution and Scaling

Render at an integer divisor of `1080x1920` (9:16 vertical):
- `270x480` scales **4x** cleanly to `1080x1920` (and **2x** to `540x960` for `--proof` renders).
- Never draw at 1080p and downsample, or use bilinear/bicubic upscaling. Always render crisp integer pixels in `uint8` RGB arrays (`(480, 270, 3)`) and scale with `flags=neighbor`.

## FFmpeg Command (`render.py`)

Pipe raw RGB24 video on `stdin` and read `work/mix.f32` (`48000` Hz stereo `f32le`) as the second input. Switch size, preset, and CRF for `--proof` vs final:

```python
small = "--proof" in sys.argv
size = "540:960" if small else "1080:1920"
preset = "ultrafast" if small else "veryfast"
crf = "17" if small else "14"
out = "work/review.mp4" if small else NAME

args = [
    ff, "-y", "-hide_banner", "-loglevel", "error",
    "-f", "rawvideo", "-pix_fmt", "rgb24", "-s", "270x480", "-framerate", "60", "-i", "-",
    "-f", "f32le", "-ar", "48000", "-ac", "2", "-i", "work/mix.f32",
    "-vf", f"scale={size}:flags=neighbor:out_color_matrix=bt709,format=yuv420p",
    "-color_primaries", "bt709", "-color_trc", "bt709", "-colorspace", "bt709",
    "-c:v", "libx264", "-preset", preset, "-crf", crf,
    "-threads", "5", "-g", "120",
    "-c:a", "aac", "-b:a", "288k", "-movflags", "+faststart",
    out,
]
```

Tagging `bt709` on both the `scale` filter (`out_color_matrix=bt709`) and the stream metadata prevents players from shifting pixel colors when converting RGB to YUV420p.

Render frames in parallel using `multiprocessing.Pool` in ordered batches (e.g., chunks of 120 frames via `pool.imap` with `chunksize=6`), writing `frame.tobytes()` directly to `p.stdin`.

## Automated QC (`qc.py`)

Run these checks on the final encoded MP4:

1. **Audio drift check**: Decode the MP4 audio back to 48 kHz `f32le` and run `scipy.signal.correlate(..., method="fft")` against `work/original.npy` at 8 checkpoints spread across the track (`x[k - 2000 : k + 50000, 0]` vs `y[k : k + 48000, 0]`). Assert `abs(r.argmax() - 2000) < 20` samples.
2. **Frame count check**: Decode the MP4 video stream at `270x480` (`flags=area`) and assert `decoded_frames == NFRAMES`.
3. **Hit-pad check**: On every scheduled hit frame `j`, inspect the mean pixel brightness of the left or right target pad bounding box (`arr[y0:y1, x0:x1].mean()`). Fail if any scheduled hit leaves its pad unlit.
4. **Contact sheets**: Export key stage stills (`Stages.png`) and hit-strip contact sheets (`t - 6`, `t`, and `t + 6` frames around key hits and drops). Inspect them at phone size to catch text clipping, hold labels hidden by trails, or dark sprites blending into asphalt.
