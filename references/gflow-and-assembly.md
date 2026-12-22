# Technical Reference: Google Flow (`gflow-cli`) & Assembly Patterns

## 1. Google Flow (`gflow-cli`) Operational Rules (Windows)

- **Proxy Environment Variables**: Whenever a local proxy is active (e.g., `http://127.0.0.1:7890`), set **all three** plus UTF-8 before calling `gflow`:
  ```powershell
  $env:HTTP_PROXY = "http://127.0.0.1:7890"
  $env:HTTPS_PROXY = "http://127.0.0.1:7890"
  $env:GFLOW_CLI_BROWSER_PROXY = "http://127.0.0.1:7890"
  $env:PYTHONUTF8 = "1"
  ```
- **Sequential Execution Only**: Never run two `gflow` commands in parallel on `profile_default` — the browser profile lock will fail the second call.
- **Model & Upscale Choices (Google AI Pro)**:
  - Stills: `nano2` (Nano Banana 2.1, 0 Flow credits on Pro). Pass the centered white-on-black guide image as reference.
  - Video animation: `--model omni-1.2-flash --duration 4 --resolution 720p --aspect 16:9` (or `--duration 5` for the 3D hero). Avoid retired `veo-fast`.
  - Upscale: Pro plan supports `--scale 1080p` (`4k` is Ultra-only). **Pass `--out <output_file.mp4>` (not `--out-dir`)** — check `gflow video upscale --help` if upgrading CLI versions.
- **Multi-Account & Idempotent Resume**:
  - Pass `--profile <name>` (or `gflow auth login --profile <name> --browser chrome` + `gflow auth use <name>`) when one account hits Flow credits limits.
  - Always reuse an existing `--project <PROJECT_ID>` instead of creating a scratch project per clip (avoids new-project button selector drift), and skip files that already exist on disk so interrupted batches resume cleanly.
- **Upload Consent**: If `UploadConsentRequiredError` occurs on a fresh account, ask the user to accept upload consent once in `flow.google.com`.

## 2. Audio Boom Onset Detection Snippet

Run this before setting `T_BOOM` in the assembly script:

```python
import subprocess, numpy as np

cmd = [
    "ffmpeg", "-v", "error", "-ss", "34.0", "-t", "22.0",
    "-i", "track.mp3", "-ac", "1", "-ar", "2000", "-f", "f32le", "-"
]
s = np.frombuffer(subprocess.Popen(cmd, stdout=subprocess.PIPE).stdout.read(), dtype=np.float32)
# 20ms peak bins around expected climax
for i in range(len(s) // 40):
    pk = float(np.max(np.abs(s[i*40:(i+1)*40])))
    t_rel = i * 0.02
    if 18.5 <= t_rel <= 21.0 and pk > 0.25:
        print(f"{t_rel:6.2f}s | pk={pk:.3f}")
```

## 3. Framing a 3D Hero Video to Match the Unified Wireframe

When the raw 1080p hero sculpture is taller/wider than the `~520px` match-cut guide:
1. Measure bright pixels (`lum > 75`) on frame 0 to find raw bounding box `(cx_raw, cy_raw, h_raw)`.
2. Compute `scale = target_h / h_raw`, `x_shift = round((960 - cx_raw) * scale)`, `y_shift = round((cy_target - cy_raw) * scale)`.
3. Apply a `48px` linear edge feather ramp on all 4 sides of the resized hero frame before pasting onto `#000000` black so no faint rectangle seam ever appears.
4. Render a 9-panel overlay contact sheet (8 real clips + framed 3D hero with the white wireframe drawn on top) and visually verify alignment before encoding the MP4.

## 4. 60fps Blend Loading & Sub-Pixel SDF Ring Snippets

Convert 24fps Flow clips to silky 60fps without 3:2 pulldown stutter or optical-flow warping:

```python
import subprocess, numpy as np

def load_frames_60fps(path, w=1920, h=1080, fps=60, max_frames=210):
    cmd = [
        "ffmpeg", "-v", "error", "-i", path,
        "-vf", f"minterpolate=fps={fps}:mi_mode=blend,scale={w}:{h}:force_original_aspect_ratio=increase,crop={w}:{h}",
        "-f", "rawvideo", "-pix_fmt", "rgb24", "-",
    ]
    proc = subprocess.Popen(cmd, stdout=subprocess.PIPE)
    frames, fb = [], w * h * 3
    while len(frames) < max_frames:
        raw = proc.stdout.read(fb)
        if len(raw) < fb:
            break
        frames.append(np.frombuffer(raw, dtype=np.uint8).reshape((h, w, 3)).copy())
    proc.stdout.close()
    proc.wait()
    return frames
```

Draw crack-free sub-pixel anti-aliased circular arcs (replacing `PIL.ImageDraw.line` rings):

```python
import math, numpy as np

def smoothstep(e0, e1, x):
    t = np.clip((x - e0) / (e1 - e0), 0.0, 1.0)
    return t * t * (3.0 - 2.0 * t)

def sdf_arc_alpha(p_dx, p_dy, p_r, radius, half_w, start_deg, span_deg):
    if abs(span_deg) < 0.3:
        return np.zeros_like(p_r, dtype=np.float32)
    if abs(span_deg) >= 359.8:
        return smoothstep(half_w + 0.85, half_w - 0.85, np.abs(p_r - radius))
    ang = np.degrees(np.arctan2(p_dy, p_dx))
    rel = (ang - start_deg) % 360.0
    d_ring = np.where(rel <= span_deg, np.abs(p_r - radius), 1e6)
    a0, a1 = math.radians(start_deg), math.radians(start_deg + span_deg)
    d_cap0 = np.hypot(p_dx - radius * math.cos(a0), p_dy - radius * math.sin(a0))
    d_cap1 = np.hypot(p_dx - radius * math.cos(a1), p_dy - radius * math.sin(a1))
    d = np.minimum(d_ring, np.minimum(d_cap0, d_cap1))
    return smoothstep(half_w + 0.85, half_w - 0.85, d)
```

For **dual-ring T2 crests** (e.g., university seals), allocate `~13.9s` slow outer circle (empty inside, 5 shots × `2.8s`) → `~2.45s` graceful inner circle sweep → `~4.5s` crisp internal icon/arc-text reveals → `0.66s` black breath → boom reveal (~`29s` total).

## 5. Recommended Project Folder Layout

```text
<Brand_Ident_Project>/
├── 01_brand_and_guide/        # Vector monogram, transparent PNGs, 1920x1080 white-on-black guide
├── 02_ai_media/               # 8 centered match-cut clips + 3D hero stills/videos (1080p upscaled)
├── 03_scripts/                # Python/FFmpeg assembly script & alignment QA helper
├── 04_audio/                  # Music track & 4.5s stinger SFX
└── 05_renders/                # Final 25s Brand Ident (1080p) & 4.5s Logo Stinger
```
