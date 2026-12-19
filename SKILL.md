---
name: brand-ident-matchcut
description: >-
  End-to-end production workflow for Mercedes-style graphic match-cut Brand Ident films
  (品牌标识片 / 视觉同构短片) and 4.5s Logo Stinger intros using centered silhouette guides,
  Google Flow (gflow-cli) or Blender 3D hero reveals, beat-synced music, and Python/FFmpeg
  assembly. Use when the user asks to create a company or personal brand ident, logo reveal
  film, visual isomorphism (视觉同构) promo, or video intro stinger built around a letter or logo.
---

# Brand Ident Match-Cut Production Skill

Produce cinema-grade **Brand Ident** films (~25s full ident + ~4.5s standalone stinger/intro) built on **Graphic Match Cut (视觉同构匹配剪辑)**: multiple real-world environments naturally form the exact same centered letter/logo, guided by a continuous pure-white line that seamlessly reveals a photorealistic 3D hero logo on the musical climax.

## Phase 1: Creative Lock (Confirm Before Generating)

Establish these 4 decisions with the user before generating media:

1. **Identity & Separation**: Company Brand Ident vs Personal Brand Ident. Create a dedicated project folder; never reuse signature scenes across different brands.
2. **Exact Wordmark**: Confirm final typography verbatim (e.g., English-only vs bilingual; whether personal name appears).
3. **Logo / Letter Silhouette**: Lock the exact single-stroke or monogram geometry first (fillet smoothness, proportions, breathing gaps). If designing a new monogram, present 2–3 clean vector options before generating scenes.
4. **Hero Reveal Finish**: Confirm visual finish upfront — **3D modeling is optional, not mandatory**:
   - **Official Vector / Gradient Lockup (Recommended for clean tech/iconic marks & 4.5s stingers)**: Render the final brand mark directly from the **exact same vector Bezier geometry** as the drawn white outline (official gradient fill + subtle radial ambient glow + diagonal light sheen). Achieves **zero-pixel-shift morphing** (color fills straight inside the white outline) and crisp 60fps output in seconds with zero AI artifacts.
   - **Photoreal 3D Hero (Blender or Flow)**: Brushed titanium/lacquer metal in Blender, or photoreal natural sculpture (e.g., dark alpine granite snow + cold seawater) in Flow. Avoid fantasy/neon glow unless explicitly requested.

## Phase 2: Centered Silhouette Guide & Match-Cut Media

1. **Create the Master Guide (`1920x1080`)**:
   - Pure `#000000` black background + crisp `#FFFFFF` centered silhouette (`target_h ≈ 500–520px`, dead center `(960, 540)`).
   - Never overlay a wireframe on unrelated non-matching footage ("两层皮"). Use this exact guide as the visual reference for **every** scene AND the **3D Hero sculpture**.
2. **Enforce Unified Aerial/Medium Scale Across All 8 Shots**:
   - Order 8 scenes with a clear arc (e.g., wild nature → human architecture/order).
   - Keep all 8 scenes in a consistent medium-scale top-down/centered framing. Reject macro/close-up shots where the letter fills 90–100% of frame height (scale mismatch breaks match-cut continuity).
3. **Generate & Animate Media**:
   - Use Google Flow (`gflow-cli`) or Blender for the 3D hero. See [gflow-and-assembly.md](./references/gflow-and-assembly.md) for proxy setup, model flags, sequential locking, and 1080p upscaling rules.
   - Inspect generated stills (especially the 3D hero) in a compact contact sheet before animating.

## Phase 3: Music & Timeline Architecture

1. **Measure Exact Musical Onsets Programmatically**:
   - Never guess beat timestamps. Extract mono PCM via `ffmpeg` and inspect RMS/peak energy in Python to locate the exact climax boom (`T_BOOM`) and wordmark downbeat.
2. **Anti-Freeze Pacing Rule (Critical)**:
   - **Never leave a 3–4s static black screen** before the boom — it looks like the player froze/buffered.
   - Follow the proven **25s steady pacing structure** (adjusting cut points to `T_BOOM`):
     - **Main 8 shots (`0.00s → ~T_BOOM - 2.60s`)**: ~2.0–2.2s per shot so every aerial scene breathes naturally.
     - **Steady 8-shot quick sweep (`~1.80s`, `0.225s`/cut)**: Clean hard cuts across all 8 centered scenes to build momentum without strobing.
     - **Crisp black breath (`0.75s – 0.85s` ONLY)**: Smooth `0.28s` dissolve to pure black + `~0.52s` anticipation on the completed white outline.
     - **Boom Reveal (`T_BOOM`)**: `0.45s` smooth optical reveal of the 3D hero directly beneath the aligned white outline while the line softly fades out.
     - **Wordmark & Outro**: Fade wordmark in on the next major downbeat (`~T_BOOM + 1.2s`); fade cleanly to black over the final `1.2s`.

## Phase 4: Line-Drawing & Visual Hygiene Rules

1. **Zero Dizzy Motion**:
   - Do **not** add cut zoom-punches (`apply_beat_punch`) or exposure flashes on cuts or on the boom reveal. Keep framing rock-steady like Apple / Braun / Arc'teryx cinema.
2. **Pure White Line from Frame 1**:
   - Draw in crisp pure white `(255, 255, 255)` with subtle soft white glow from `0.00s` to the hero dissolve. Do not shift the line to cyan/blue unless the brand explicitly requests a colored glow.
   - Follow natural, anchored stroke order:
     - Asymmetric letters (e.g., `B`): left straight spine rises upward first, then upper & lower semi-circles sweep out **simultaneously** from anchored spine/waist points — never start a stroke floating detached in mid-air.
     - Symmetrical emblems/stars (e.g., 4-pointed star): draw all quadrants in **4-way mirror symmetry** simultaneously from cardinal apexes so arcs meet cleanly on the horizontal tips.
3. **Unified Coordinate Anchor & Full-Scale Stinger Parity (Mandatory Pre-Render Check)**:
   - Keep ONE fixed `(cx, cy, target_h)` for the white outline across the entire film.
   - If using a 3D hero video, adjust its framing (`scale`, `x_shift`, `y_shift` with soft black edge feathering) so its centerline lands **pixel-for-pixel** under the white outline. If using an **official vector/gradient lockup**, reuse the exact same Bezier curve parameters so the brand color fills straight inside the outline with zero pixel shift.
   - Keep the **4.5s standalone stinger** at the **exact same full scale and anchor** as the drawn outline in the 25s film (do not shrink the emblem into a small icon), with generous black margin above the wordmark (`y ≈ 920–935` on 1080p) and zero element overlap during entrance motion.
   - Before rendering video, generate and inspect a **9-panel static overlay contact sheet** (all 8 clips + hero with the white wireframe drawn on top) via `read_file`.

## Phase 5: Render, Visual QA & Delivery

1. Render both deliverables with `libx264` (`-preset slow -crf 16 -pix_fmt yuv420p -movflags +faststart`) + `aac 256k` (`loudnorm=I=-14:TP=-1.2:LRA=9`):
   - **Full Brand Ident (~25s, 1080p)**
   - **Standalone Stinger / Video Intro (~4.5s, 1080p or 4K)**
2. **Mandatory Post-Render Visual QA**:
   - Extract a single 8–12 frame contact sheet spanning start, stroke progression, quick sweep, black breath, boom morph, and final wordmark; inspect with `read_file` before delivering to the user.
   - Fix any overlap, detached stroke, misalignment, or dead pause before presenting final clickable links.
