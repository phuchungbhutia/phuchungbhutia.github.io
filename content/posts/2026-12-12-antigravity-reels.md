---
title: "Building a Zero-Cost, Open-Source Antigravity Reels Pipeline"
date: "2026-12-12"
categories: ["Video Production", "Software Development", "Automation"]
tags: ["Python", "OpenCV", "FFmpeg", "Blender", "Antigravity IDE"]
description: "A comprehensive guide to automating 60fps vertical video production using Python, OpenCV, FFmpeg, and headless Blender without proprietary software."
---
# Building a Zero-Cost, Open-Source Antigravity Reels Pipeline

Short-form vertical video rewards visual momentum. Every two or three seconds, something has to shift, such as a sudden burst of speed, a camera push, or a subject floating free of the ground while particles drift upward through a neon cyan and magenta grade. Most creators build that look manually inside heavy commercial editors, dragging keyframes around until late at night.

You do not need paid subscriptions or proprietary plugins to pull it off. By combining Python, OpenCV, FFmpeg, and Advanced SubStation Alpha typography, and orchestrating the whole build inside Antigravity IDE, you can transform a folder of raw camera clips into a batch-rendered, 60fps vertical video pipeline.

Here is the complete blueprint, from directory architecture and full production code to editorial font pairings, local large language model setup, and troubleshooting common edge cases.

## 1. The Folder Architecture

Before writing a single line of code, lock down your directory hygiene. Treating source folders as strictly read-only prevents a bad script run from overwriting irreplaceable camera footage.

Create a root project directory (`antigravity_studio/`) with four top-level folders and a dedicated `fonts/` subdirectory:

```text
antigravity_studio/
├── raw/                     # [READ-ONLY] Unedited camera clips (.mp4, .mov, .mkv, .avi, .webm)
├── assets/                  # [READ-ONLY] Supporting media and audio
│   ├── fonts/               # Open-source .ttf or .otf font files for editorial pairings
│   ├── object_01.png        # Transparent RGBA cutouts (up to 3 foreground layers)
│   └── synth_beat.mp3       # Copyright-free background music (.mp3, .wav, .ogg, .m4a)
├── work/                    # [SCRATCHPAD] Per-clip intermediate renders and .ass subtitle files
├── output/                  # [FINAL] Exported 1080x1920 60fps H.264 MP4 reels
└── antigravity_pipeline.py  # Master batch automation script
```

### Sourcing Free Media and Fonts

If your `raw/` or `assets/` folders are empty, grab copyright-free assets from:
- **Stock Video and Cutout Plates:** Pexels, Pixabay, Unsplash
- **Music and Transition Sound Effects:** Mixkit, Freesound
- **Open-Source Fonts:** Google Fonts, Fontshare

Even if you leave `raw/` and `assets/` completely empty on your first run, the pipeline includes procedural fallbacks. It generates an animated sci-fi backdrop, a neon geometric wireframe sprite, and a synthesized 55Hz sub-bass pulse so you can verify your setup immediately.

## 2. Installing the Open-Source Toolchain

You need Python 3.10 or higher, FFmpeg (compiled with `libx264` and `libass` support), OpenCV, and NumPy.

### Step 1: Install FFmpeg

Verify whether FFmpeg is already installed and includes the `subtitles` filter:

```bash
ffmpeg -version
ffmpeg -filters | grep subtitles
```

If it is missing:
- **Linux (Ubuntu, Debian, Linux Mint):**
```bash
sudo apt update && sudo apt install -y ffmpeg python3-pip
```
- **macOS (Homebrew):**
```bash
brew install ffmpeg
```
- **Windows (PowerShell):**
```powershell
winget install Gyan.FFmpeg
```
Restart your terminal after installation so Windows refreshes your `PATH`.

### Step 2: Install Python Dependencies

Inside your `antigravity_studio/` directory, create a virtual environment and install the imaging libraries:

```bash
python -m venv .venv
source .venv/bin/activate
# On Windows PowerShell: .venv\Scripts\Activate.ps1
pip install opencv-python numpy
```

## 3. Editorial Typography and Font Pairing Rules

Plain system fonts kill the production value of an otherwise slick motion edit. High-contrast editorial typography relies on pairing two contrasting structural categories while avoiding muddy, redundant combinations:

- **Serif and Sans-Serif:** Pair a high-contrast editorial serif (Playfair Display or Cinzel) with a wide-tracked geometric sans-serif (Outfit).
- **Serif and Script:** Anchor a bold classic serif (Libre Baskerville or Playfair Display) with a flowing calligraphic script (Great Vibes or Alex Brush).
- **Sans-Serif and Sans-Serif:** Contrast a heavy, condensed headline sans (Montserrat ExtraBold or Inter Black) against a clean, airy sub-label (Plus Jakarta Sans or Outfit).
- **Sans-Serif and Script:** Overlap a tall, bold uppercase sans (Anton or Bebas Neue) with a loose signature script (Sacramento or Caveat) across the lower baseline.
- **What to Avoid:** Never pair two competing scripts or two similar serifs, as both fight for visual hierarchy.

Download `.ttf` files for Playfair Display, Great Vibes, Montserrat, and Outfit from Google Fonts and drop them into `./assets/fonts/`. FFmpeg's `subtitles` filter accepts a `fontsdir` parameter, letting you load those custom fonts directly without installing them system-wide.

## 4. The Complete Production Code

This script implements a five-stage batch pipeline:
1. **Smart 9:16 Auto-Reframe (OpenCV):** Uses background subtraction and spatial image moments with exponential moving average smoothing to track moving subjects in landscape footage and crop smoothly to 1080x1920.
2. **Speed-Ramping and Neon Grade (FFmpeg):** Splits the clip into four tempo segments and grades shadows toward deep teal, midtones toward electric purple, and highlights toward neon pink.
3. **Zero-Gravity VFX Compositing (OpenCV and NumPy):** Launches transparent sprites upward with cubic ease-out physics, sustains them with sinusoidal bobbing and rotation, spawns glowing upward-drifting light particles, and draws a futuristic telemetry HUD border.
4. **Editorial Kinetic Typography (.ass):** Generates an Advanced SubStation Alpha subtitle file pairing Great Vibes script with Playfair Display serif and Montserrat and Outfit sans-serif blocks.
5. **Batch Orchestration and Audio Mix:** Loops through every video in `raw/`, skips clips that already have a valid output, cycles through music tracks, and exports a CRF 18 H.264 MP4.

Save the following code as `antigravity_pipeline.py`:

```python
import argparse
import math
import subprocess
from pathlib import Path
import cv2
import numpy as np

WIDTH, HEIGHT = 1080, 1920
FPS = 60
DURATION = 15.0
TOTAL_FRAMES = int(FPS * DURATION)
VIDEO_EXTS = (".mp4", ".mov", ".mkv", ".avi", ".webm")

DIRS = {
    "raw": Path("./raw"),
    "assets": Path("./assets"),
    "fonts": Path("./assets/fonts"),
    "work": Path("./work"),
    "output": Path("./output"),
}

for d in DIRS.values():
    d.mkdir(parents=True, exist_ok=True)

def run_ffmpeg(cmd: list[str], desc: str) -> None:
    print(f"  [FFmpeg] {desc}...")
    result = subprocess.run(cmd, capture_output=True, text=True)
    if result.returncode != 0:
        raise RuntimeError(f"FFmpeg failed during '{desc}':\n{result.stderr[-800:]}")

def find_all_media(folder: Path, extensions: tuple[str, ...]) -> list[Path]:
    return [
        f for f in sorted(folder.iterdir())
        if f.is_file() and f.suffix.lower() in extensions
    ]

def auto_reframe_to_vertical(video_path: Path, out_path: Path) -> None:
    cap = cv2.VideoCapture(str(video_path))
    if not cap.isOpened():
        raise RuntimeError(f"Could not open raw video: {video_path}")

    src_w = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH))
    src_h = int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT))
    src_fps = cap.get(cv2.CAP_PROP_FPS) or FPS

    target_aspect = WIDTH / HEIGHT
    if (src_w / src_h) > target_aspect:
        crop_h = src_h
        crop_w = int(src_h * target_aspect)
    else:
        crop_w = src_w
        crop_h = int(src_w / target_aspect)

    writer = cv2.VideoWriter(
        str(out_path), cv2.VideoWriter_fourcc(*"mp4v"), src_fps, (WIDTH, HEIGHT)
    )

    bg_sub = cv2.createBackgroundSubtractorMOG2(history=60, varThreshold=25, detectShadows=False)
    smooth_cx = src_w / 2.0

    while True:
        ret, frame = cap.read()
        if not ret:
            break

        fg_mask = bg_sub.apply(frame)
        fg_mask = cv2.medianBlur(fg_mask, 5)
        moments = cv2.moments(fg_mask)
        if moments["m00"] > 5000:
            target_cx = moments["m10"] / moments["m00"]
        else:
            target_cx = src_w / 2.0

        smooth_cx = 0.90 * smooth_cx + 0.10 * target_cx
        x1 = int(np.clip(smooth_cx - crop_w / 2, 0, src_w - crop_w))
        y1 = int((src_h - crop_h) / 2)

        cropped = frame[y1 : y1 + crop_h, x1 : x1 + crop_w]
        resized = cv2.resize(cropped, (WIDTH, HEIGHT), interpolation=cv2.INTER_LANCZOS4)
        writer.write(resized)

    cap.release()
    writer.release()

def generate_fallback_plate(out_path: Path) -> None:
    print("  [OpenCV] No raw videos found. Generating procedural sci-fi backdrop...")
    writer = cv2.VideoWriter(str(out_path), cv2.VideoWriter_fourcc(*"mp4v"), FPS, (WIDTH, HEIGHT))
    y_grid, x_grid = np.mgrid[0:HEIGHT, 0:WIDTH]
    for f in range(TOTAL_FRAMES):
        t = f / FPS
        pulse = 0.5 + 0.5 * math.sin(t * 2.0)
        b = np.clip(45 + 35 * (1 - y_grid / HEIGHT) + 20 * pulse, 0, 255).astype(np.uint8)
        g = np.clip(25 + 30 * (x_grid / WIDTH), 0, 255).astype(np.uint8)
        r = np.clip(35 + 45 * (y_grid / HEIGHT) * pulse, 0, 255).astype(np.uint8)
        frame = cv2.merge([b, g, r])
        writer.write(frame)
    writer.release()

def build_ramped_base(reframed_path: Path, out_path: Path) -> None:
    filter_complex = (
        "[0:v]loop=loop=-1:size=900:start=0,setpts=N/(60*TB),split=4[v1][v2][v3][v4];"
        "[v1]trim=start=0:end=4,setpts=0.5*(PTS-STARTPTS)[s1];"
        "[v2]trim=start=4:end=6.5,setpts=2.0*(PTS-STARTPTS)[s2];"
        "[v3]trim=start=6.5:end=12.5,setpts=0.666*(PTS-STARTPTS)[s3];"
        "[v4]trim=start=12.5:end=14.5,setpts=2.0*(PTS-STARTPTS)[s4];"
        "[s1][s2][s3][s4]concat=n=4:v=1:a=0,fps=60,trim=duration=15,"
        "colorbalance=rs=-0.12:gs=0.06:bs=0.18:rm=0.08:gm=-0.08:bm=0.16:rh=0.22:gh=-0.06:bh=0.14,"
        "eq=contrast=1.12:saturation=1.28[outv]"
    )
    run_ffmpeg(
        [
            "ffmpeg", "-y", "-i", str(reframed_path),
            "-filter_complex", filter_complex,
            "-map", "[outv]", "-c:v", "libx264", "-crf", "16", "-pix_fmt", "yuv420p",
            str(out_path),
        ],
        "Applying antigravity speed-ramping and neon sci-fi grade",
    )

def load_floating_assets(assets_dir: Path) -> list[np.ndarray]:
    pngs = find_all_media(assets_dir, (".png",))
    loaded = []
    for p in pngs[:3]:
        img = cv2.imread(str(p), cv2.IMREAD_UNCHANGED)
        if img is not None and len(img.shape) == 3 and img.shape[2] == 4:
            scale = 420 / max(img.shape[0], img.shape[1])
            new_w, new_h = int(img.shape[1] * scale), int(img.shape[0] * scale)
            loaded.append(cv2.resize(img, (new_w, new_h), interpolation=cv2.INTER_AREA))

    if not loaded:
        size = 380
        canvas = np.zeros((size, size, 4), dtype=np.uint8)
        pts = np.array([[190, 20], [350, 190], [190, 360], [30, 190]], np.int32)
        cv2.polylines(canvas, [pts], True, (255, 0, 180, 255), 6, cv2.LINE_AA)
        inner = np.array([[190, 75], [295, 190], [190, 305], [85, 190]], np.int32)
        cv2.polylines(canvas, [inner], True, (255, 240, 0, 230), 3, cv2.LINE_AA)
        loaded.append(canvas)

    return loaded

def alpha_blend_rotated(bg: np.ndarray, fg_rgba: np.ndarray, cx: int, cy: int, angle: float, scale: float) -> None:
    h, w = fg_rgba.shape[:2]
    M = cv2.getRotationMatrix2D((w / 2, h / 2), angle, scale)
    transformed = cv2.warpAffine(fg_rgba, M, (w, h), flags=cv2.INTER_LINEAR, borderMode=cv2.BORDER_CONSTANT)

    x1, y1 = int(cx - w / 2), int(cy - h / 2)
    x2, y2 = x1 + w, y1 + h

    bx1, by1 = max(0, x1), max(0, y1)
    bx2, by2 = min(WIDTH, x2), min(HEIGHT, y2)
    if bx1 >= bx2 or by1 >= by2:
        return

    fx1, fy1 = bx1 - x1, by1 - y1
    fx2, fy2 = fx1 + (bx2 - bx1), fy1 + (by2 - by1)

    alpha = transformed[fy1:fy2, fx1:fx2, 3:4].astype(np.float32) / 255.0
    fg_rgb = transformed[fy1:fy2, fx1:fx2, :3].astype(np.float32)
    bg_roi = bg[by1:by2, bx1:bx2].astype(np.float32)

    bg[by1:by2, bx1:bx2] = (fg_rgb * alpha + bg_roi * (1.0 - alpha)).astype(np.uint8)

def composite_antigravity_vfx(base_video: Path, out_path: Path, sprites: list[np.ndarray], seed: int = 42) -> None:
    print("  [OpenCV] Compositing zero-gravity levitation, light particles and HUD...")
    cap = cv2.VideoCapture(str(base_video))
    writer = cv2.VideoWriter(str(out_path), cv2.VideoWriter_fourcc(*"mp4v"), FPS, (WIDTH, HEIGHT))

    rng = np.random.default_rng(seed)
    particles = np.column_stack([
        rng.uniform(0, WIDTH, 65),
        rng.uniform(0, HEIGHT, 65),
        rng.uniform(-1.8, -0.4, 65),
        rng.uniform(1.5, 4.5, 65),
        rng.integers(0, 2, 65),
    ])

    for f in range(TOTAL_FRAMES):
        ret, frame = cap.read()
        if not ret:
            break
        t = f / FPS

        zoom = 1.0 + 0.08 * (t / DURATION)
        zh, zw = int(HEIGHT / zoom), int(WIDTH / zoom)
        zy, zx = (HEIGHT - zh) // 2, (WIDTH - zw) // 2
        frame = cv2.resize(frame[zy : zy + zh, zx : zx + zw], (WIDTH, HEIGHT))

        particles[:, 1] += particles[:, 2] * (1.5 if t < 2.0 else 0.8)
        particles[:, 0] += np.sin(t * 2.0 + particles[:, 1] * 0.01) * 0.6
        particles[particles[:, 1] < 0, 1] = HEIGHT

        particle_layer = np.zeros_like(frame)
        for px, py, _, rad, col_idx in particles:
            color = (255, 240, 0) if col_idx == 0 else (180, 0, 255)
            cv2.circle(particle_layer, (int(px), int(py)), int(rad), color, -1, cv2.LINE_AA)
        glow = cv2.GaussianBlur(particle_layer, (15, 15), 0)
        frame = cv2.addWeighted(frame, 1.0, glow, 0.85, 0)

        for idx, sprite in enumerate(sprites):
            phase = idx * 1.4
            if t < 2.0:
                progress = t / 2.0
                ease = 1 - pow(1 - progress, 3)
                base_y = int(HEIGHT * 0.85 - (HEIGHT * (0.35 + idx * 0.08)) * ease)
            else:
                base_y = int(HEIGHT * (0.50 - idx * 0.08))

            bob_y = int(math.sin(t * 2.2 + phase) * 28)
            sway_x = int(math.cos(t * 1.5 + phase) * 35)
            angle = math.sin(t * 1.3 + phase) * 14.0
            scale = 1.0 + 0.06 * math.sin(t * 2.0 + phase)

            cx = (WIDTH // 2) + (idx - len(sprites) // 2) * 140 + sway_x
            cy = base_y + bob_y
            alpha_blend_rotated(frame, sprite, cx, cy, angle, scale)

        hud_color = (240, 230, 40)
        cv2.rectangle(frame, (48, 80), (WIDTH - 48, HEIGHT - 120), hud_color, 1, cv2.LINE_AA)
        cv2.line(frame, (48, 140), (140, 140), hud_color, 2)
        cv2.putText(frame, f"ZERO-G // ALT:{int(120 + t * 42)}M", (65, 125), cv2.FONT_HERSHEY_SIMPLEX, 0.55, hud_color, 1, cv2.LINE_AA)

        writer.write(frame)

    cap.release()
    writer.release()

def generate_kinetic_captions(ass_path: Path) -> None:
    ass_content = """[Script Info]
Title: Antigravity Editorial Typography
ScriptType: v4.00+
PlayResX: 1080
PlayResY: 1920

[V4+ Styles]
Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, OutlineColour, BackColour, Bold, Italic, Underline, StrikeOut, ScaleX, ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, MarginR, MarginV, Encoding
Style: PrimarySerif,Playfair Display,108,&H00FFFFFF,&H0000FFFF,&H001A0B2E,&H80000000,-1,0,0,0,100,100,2,0,1,3,2,5,60,60,200,1
Style: AccentScript,Great Vibes,128,&H00FF66FF,&H00FFF000,&H001A0B2E,&H80000000,0,0,0,0,100,100,0,0,1,3,2,5,60,60,200,1
Style: BoldSans,Montserrat,82,&H00FFFFFF,&H0000FFFF,&H007B2CBF,&H80000000,-1,0,0,0,100,100,6,0,1,3,1,2,60,60,310,1
Style: SubSans,Outfit,38,&H00FFF000,&H00FFFFFF,&H001A0B2E,&H80000000,0,0,0,0,105,100,14,0,1,2,0,2,60,60,255,1

[Events]
Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text
Dialogue: 1,0:00:00.20,0:00:02.00,AccentScript,,0,0,0,,{\\pos(420,860)\\fscx40\\fscy40\\t(0,220,\\fscx105\\fscy105)\\t(220,350,\\fscx100\\fscy100)}Defy
Dialogue: 0,0:00:00.25,0:00:02.00,PrimarySerif,,0,0,0,,{\\pos(640,940)\\fad(120,100)}GRAVITY
Dialogue: 0,0:00:02.40,0:00:06.20,BoldSans,,0,0,0,,{\\fad(150,150)\\move(540,1600,540,1530)}WEIGHTLESS
Dialogue: 1,0:00:02.55,0:00:06.20,SubSans,,0,0,0,,{\\fad(150,150)\\move(540,1655,540,1585)}ZERO-G MOTION SYSTEM
Dialogue: 0,0:00:06.60,0:00:10.80,BoldSans,,0,0,0,,{\\fad(150,150)\\pos(540,1520)}PURE FLOW
Dialogue: 1,0:00:06.80,0:00:10.80,AccentScript,,0,0,0,,{\\fad(180,150)\\pos(560,1585)\\fs96}defying physics
Dialogue: 1,0:00:11.10,0:00:14.90,AccentScript,,0,0,0,,{\\pos(540,860)\\fad(200,200)\\t(0,300,\\fscx108\\fscy108)}Follow
Dialogue: 0,0:00:11.25,0:00:14.90,PrimarySerif,,0,0,0,,{\\pos(540,965)\\fs76\\fsp10\\fad(200,200)}FOR MORE
"""
    ass_path.write_text(ass_content, encoding="utf-8")

def render_final_output(vfx_video: Path, ass_path: Path, music_file: Path | None, final_out: Path) -> None:
    ass_escaped = str(ass_path.as_posix()).replace(":", "\\:")
    fonts_escaped = str(DIRS["fonts"].as_posix()).replace(":", "\\:")
    subtitle_filter = f"subtitles='{ass_escaped}':fontsdir='{fonts_escaped}'"

    if music_file:
        cmd = [
            "ffmpeg", "-y", "-i", str(vfx_video), "-stream_loop", "-1", "-i", str(music_file),
            "-vf", subtitle_filter,
            "-filter_complex", "[1:a]afade=t=in:st=0:d=0.5,afade=t=out:st=13.5:d=1.5,volume=0.85[outa]",
            "-map", "0:v", "-map", "[outa]", "-t", str(DURATION),
            "-c:v", "libx264", "-crf", "18", "-preset", "slow", "-pix_fmt", "yuv420p", "-r", str(FPS),
            "-c:a", "aac", "-b:a", "320k", str(final_out),
        ]
    else:
        cmd = [
            "ffmpeg", "-y", "-i", str(vfx_video),
            "-f", "lavfi", "-i", f"aevalsrc=0.18*sin(2*PI*55*t)*sin(2*PI*2*t):d={DURATION}",
            "-vf", subtitle_filter, "-map", "0:v", "-map", "1:a", "-t", str(DURATION),
            "-c:v", "libx264", "-crf", "18", "-preset", "slow", "-pix_fmt", "yuv420p", "-r", str(FPS),
            "-c:a", "aac", "-b:a", "320k", str(final_out),
        ]

    run_ffmpeg(cmd, f"Exporting {final_out.name}")

def process_single_clip(raw_video: Path | None, clip_stem: str, sprites: list[np.ndarray], ass_path: Path, music_file: Path | None, batch_index: int, final_output: Path, clean_work: bool = False) -> Path:
    step1_reframed = DIRS["work"] / f"{clip_stem}_01_reframed_9x16.mp4"
    step2_ramped = DIRS["work"] / f"{clip_stem}_02_ramped_graded.mp4"
    step3_vfx = DIRS["work"] / f"{clip_stem}_03_antigravity_vfx.mp4"

    if raw_video is not None:
        print(f"  [OpenCV] Auto-reframing {raw_video.name} to 1080x1920...")
        auto_reframe_to_vertical(raw_video, step1_reframed)
    else:
        generate_fallback_plate(step1_reframed)

    build_ramped_base(step1_reframed, step2_ramped)
    composite_antigravity_vfx(step2_ramped, step3_vfx, sprites, seed=42 + batch_index)
    render_final_output(step3_vfx, ass_path, music_file, final_output)

    if clean_work:
        for tmp in (step1_reframed, step2_ramped, step3_vfx):
            tmp.unlink(missing_ok=True)

    return final_output

def parse_args() -> argparse.Namespace:
    parser = argparse.ArgumentParser(description="Batch-render 1080x1920 antigravity reels from ./raw/ into ./output/.")
    parser.add_argument("-f", "--force", action="store_true", help="Re-render videos even if they already exist in ./output/.")
    parser.add_argument("--clean", action="store_true", help="Delete intermediate files in ./work/ after each successful export.")
    return parser.parse_args()

def main() -> None:
    args = parse_args()

    raw_videos = find_all_media(DIRS["raw"], VIDEO_EXTS)
    music_tracks = find_all_media(DIRS["assets"], (".mp3", ".wav", ".ogg", ".m4a"))
    sprites = load_floating_assets(DIRS["assets"])

    shared_captions = DIRS["work"] / "shared_captions.ass"
    generate_kinetic_captions(shared_captions)

    if not raw_videos:
        demo_out = DIRS["output"] / "demo_reel_antigravity.mp4"
        if demo_out.exists() and demo_out.stat().st_size > 0 and not args.force:
            print(f"[Skip] {demo_out.name} already exists in ./output/. Pass --force to overwrite.")
            return
        print("[Batch] No videos in ./raw/ — generating 1 demo reel from fallback plate.")
        music = music_tracks[0] if music_tracks else None
        out = process_single_clip(None, "demo_reel", sprites, shared_captions, music, 0, demo_out, args.clean)
        print(f"\nDone! Exported: {out.resolve()}")
        return

    total = len(raw_videos)
    mode_label = "FORCE OVERWRITE" if args.force else "SKIP EXISTING"
    print(f"[Batch] Found {total} video(s) in ./raw/ ({mode_label}).\n")

    completed, skipped, failed = [], [], []

    for idx, video_path in enumerate(raw_videos, start=1):
        expected_out = DIRS["output"] / f"{video_path.stem}_antigravity.mp4"

        if expected_out.exists() and expected_out.stat().st_size > 0 and not args.force:
            print(f"[{idx}/{total}] Skipping {video_path.name} -> {expected_out.name} already exists.")
            skipped.append(expected_out.name)
            continue

        print(f"[{idx}/{total}] Processing: {video_path.name}")
        music = music_tracks[(idx - 1) % len(music_tracks)] if music_tracks else None
        try:
            out_file = process_single_clip(
                raw_video=video_path, clip_stem=video_path.stem, sprites=sprites,
                ass_path=shared_captions, music_file=music, batch_index=idx,
                final_output=expected_out, clean_work=args.clean,
            )
            completed.append(out_file)
            print(f"  -> Saved: {out_file}\n")
        except Exception as err:
            failed.append((video_path.name, str(err)))
            print(f"  [ERROR] Skipped {video_path.name}: {err}\n")

    print("=" * 45)
    print(f"Batch summary: {len(completed)} rendered | {len(skipped)} skipped | {len(failed)} failed.")
    if failed:
        print("Failed files:")
        for name, reason in failed:
            print(f"  - {name}: {reason}")

if __name__ == "__main__":
    main()
```

### Running the Pipeline

- **Standard batch run (skips already-exported videos):**
```bash
python antigravity_pipeline.py
```
- **Force overwrite and auto-clean scratch files:**
```bash
python antigravity_pipeline.py --force --clean
```

## 5. Orchestrating and Extending the Pipeline in Antigravity IDE

Instead of manually editing Python functions every time you want a new visual variation, you can open `antigravity_studio/` inside Antigravity IDE and delegate modifications to autonomous agents.

### Workspace Setup and Rules

1. Open the folder via **File > Open Folder > antigravity_studio**.
2. Create `.antigravity/rules.md` in your project root so every spawned agent respects your pipeline invariants:
```markdown
# Project Rules
- Never modify, move, or delete files inside `./raw/` or `./assets/`.
- All intermediate files must live in `./work/` and use `<clip_stem>_` prefixes.
- Final exports must be 1080x1920, 60fps, H.264 (`yuv420p`), AAC 320k in `./output/`.
- Use only free, open-source Python libraries and CLI tools (OpenCV, NumPy, FFmpeg, Blender).
- Pair contrasting font families (Serif and Script or Sans and Script); never pair Script and Script.
```

### Planning Mode versus Fast Mode

- Use **Planning Mode** when asking the Agent Manager to build major upgrades (for example: "Add a Blender headless step that renders true 3D perspective rotation on `./assets/*.png` into `./work/` before Stage 3"). Review the generated Implementation Plan artifact and add inline comments before letting the agent touch your script.
- Use **Fast Mode** for targeted tweaks (such as adjusting color balance curves or changing caption coordinates).

### Connecting Local Ollama and External Models

By default, the IDE routes through cloud models. To run a local model like `qwen3.5:4b` inside the environment:

1. **Start Ollama with a 32K Context Window:**
```bash
# Linux / macOS
OLLAMA_CONTEXT_LENGTH=32768 ollama serve

# Windows PowerShell
$env:OLLAMA_CONTEXT_LENGTH="32768"; ollama serve
```
2. **Extension Route (Recommended for Update Stability):**
Install an extension like Continue, Cline, or Roo Code. Set the Provider to `Ollama` (or `OpenAI Compatible`), Base URL to `http://localhost:11434/v1`, API Key to `ollama`, and Model ID to `qwen3.5:4b`.

## 6. Reusable Generic Reels Prompt Template

When starting a brand-new reel series or handing a task to an agent, copy and fill in the bracketed fields below:

```text
ROLE AND OBJECTIVE:
Act as a senior short-form video director, motion designer, and post-production engineer. Build an automated editing workflow to generate a high-retention [DURATION, e.g., 15-second] vertical video (1080x1920, 60fps, 9:16) optimized for Instagram Reels and YouTube Shorts.

PROJECT DIRECTORY AND HYGIENE:
- ./raw/ [READ-ONLY]: Unedited source footage. Never overwrite originals.
- ./assets/ [READ-ONLY]: Transparent PNG cutouts, ./assets/fonts/ (.ttf/.otf), music, and SFX. Suggest copyright-free Pexels, Pixabay, Mixkit, or Freesound queries if assets are missing.
- ./work/ [SCRATCHPAD]: Per-clip prefixed intermediate renders and .ass subtitle files.
- ./output/ [FINAL]: Export final H.264 MP4 (CRF 18, yuv420p, AAC 320k) to ./output/[PROJECT_NAME]_1080x1920.mp4.

CREATIVE AND VISUAL DIRECTION:
- Topic / Niche: [e.g., Mountain Trekking / Tech Showcase / Local Food / Productivity]
- Visual Style and Mood: [e.g., Antigravity Sci-Fi / Warm Golden-Hour / Clean Minimalist]
- Color Palette: [e.g., Deep Teal Shadows, Purple Midtones, Neon Pink Highlights]
- Typography Pairing: [e.g., Playfair Display Bold and Great Vibes Script / Montserrat and Outfit]

MOTION AND TIMELINE RULES:
1. Auto-reframe landscape ./raw/ clips to 9:16 with smooth subject tracking.
2. Trigger visual pattern interrupts, speed-ramps, or zoom shifts every 2 to 3 seconds.
3. Keep all kinetic typography inside the vertical safe zone (avoiding top and bottom UI bars).
4. Structure: [0:00 to 0:02] Visual and Text Hook -> [0:02 to 80%] Beat-synced core sequence -> [80% to 100%] Clear CTA.
```

## 7. Troubleshooting Common Errors

Even clean pipelines hit snags across different operating systems and codecs. Here is how to resolve the most frequent issues:

- **`No such filter: 'subtitles'` in FFmpeg:** Your FFmpeg binary was compiled without `libass`. On Linux, install the full package (`sudo apt install ffmpeg libass-dev`); on Windows, install `Gyan.FFmpeg` (full build) rather than an essentials-only zip.
- **Custom fonts look like plain Arial in the final video:** Fontconfig matches the internal Font Family Name metadata inside the `.ttf` file, not the filename on disk. For example, `PlayfairDisplay-Bold.ttf` registers internally as `Playfair Display`. Verify the exact family name with `fc-scan ./assets/fonts/YourFont.ttf | grep fullname` (Linux or macOS) or double-click the `.ttf` file on Windows to read the title bar name, and match that string in the `Style:` line of your `.ass` script.
- **Windows path escaping errors inside FFmpeg's `subtitles` filter:** FFmpeg's filtergraph parser treats colons and backslashes as option delimiters. The script above converts paths with `.as_posix()` and escapes drive colons. Keep your project in a simple folder path without single quotes or square brackets in the directory name.
- **Source video is shorter than 15 seconds or crashes during `trim`:** Stage 2 includes `loop=loop=-1:size=900:start=0`, which loops clips up to 900 frames (15 seconds at 60fps). If your raw clip is longer than 900 frames at 60fps (or recorded at 120fps), increase `size=3600` in the `loop` filter so FFmpeg buffers the entire source clip cleanly before trimming.
- **OpenCV `cv2.VideoWriter` produces an empty or unreadable file:** Make sure the dimensions passed to `cv2.VideoWriter(..., (WIDTH, HEIGHT))` match the exact `(width, height)` shape of your NumPy frames (`frame.shape[1], frame.shape[0]`). Reversing `(HEIGHT, WIDTH)` causes OpenCV to silently drop every frame without raising a Python exception.
- **Transparent `.png` overlays show a black box instead of transparency:** Your PNG was saved as 3-channel RGB instead of 4-channel RGBA. Open the image in GIMP or Krita, select **Layer > Transparency > Add Alpha Channel**, erase the background, and re-export as an 8-bit RGBA `.png`.
- **Batch script skips a broken zero-byte file or refuses to re-render after edits:** The script checks `expected_out.stat().st_size > 0` so empty failed renders are automatically re-processed. If you tweaked your captions or color grade and want to overwrite existing valid outputs, run `python antigravity_pipeline.py --force`.

## 8. Taking It Further: True 3D Levitation with Headless Blender and Beat-Synced Cuts

Once the Python, OpenCV, and FFmpeg pipeline is humming, two upgrades push the antigravity aesthetic from clean 2.5D motion graphics into true studio-grade 3D visual effects without leaving your terminal or spending money.

### Upgrade A: Headless Blender 3D Sprite Renderer

2D affine rotation tilts an image flat against the screen. If you want true 3D perspective tilt, rim lighting, and volumetric light particles rendered onto transparent frames, call Blender headlessly from Python before Stage 3.

Save this helper script as `blender_levitate.py`:

```python
import math
import sys
from pathlib import Path
import bpy

argv = sys.argv[sys.argv.index("--") + 1 :]
png_path = Path(argv[0])
out_dir = Path(argv[1])
total_frames = int(argv[2])

bpy.ops.wm.read_factory_settings(use_empty=True)
scene = bpy.context.scene
scene.render.engine = "BLENDER_EEVEE_NEXT"
scene.render.resolution_x = 1080
scene.render.resolution_y = 1920
scene.render.fps = 60
scene.render.film_transparent = True
scene.render.image_settings.file_format = "PNG"
scene.render.image_settings.color_mode = "RGBA"
scene.frame_start = 1
scene.frame_end = total_frames

cam_data = bpy.data.cameras.new("MainCam")
cam_obj = bpy.data.objects.new("MainCam", cam_data)
scene.collection.objects.link(cam_obj)
scene.camera = cam_obj
cam_obj.location = (0.0, -4.5, 0.0)
cam_obj.rotation_euler = (math.radians(90), 0.0, 0.0)

for name, loc, color in [
    ("CyanRim", (-2.5, -2.0, 2.0), (0.0, 0.94, 1.0)),
    ("PinkRim", (2.5, -2.0, -1.5), (1.0, 0.0, 0.5)),
]:
    light_data = bpy.data.lights.new(name=name, type="AREA")
    light_data.energy = 350.0
    light_data.color = color
    light_obj = bpy.data.objects.new(name=name, object_data=light_data)
    scene.collection.objects.link(light_obj)
    light_obj.location = loc
    light_obj.rotation_euler = (math.radians(65), 0.0, math.radians(-35 if loc[0] < 0 else 35))

img = bpy.data.images.load(str(png_path.resolve()))
aspect = img.size[0] / max(1, img.size[1])

bpy.ops.mesh.primitive_plane_add(size=2.0, location=(0.0, 0.0, 0.0))
plane = bpy.context.active_object
plane.scale = (aspect, 1.0, 1.0)
plane.rotation_euler = (math.radians(90), 0.0, 0.0)

mat = bpy.data.materials.new(name="SpriteMat")
mat.use_nodes = True
bsdf = mat.node_tree.nodes.get("Principled BSDF")
tex_node = mat.node_tree.nodes.new("ShaderNodeTexImage")
tex_node.image = img
mat.node_tree.links.new(tex_node.outputs["Color"], bsdf.inputs["Base Color"])
mat.node_tree.links.new(tex_node.outputs["Alpha"], bsdf.inputs["Alpha"])
plane.data.materials.append(mat)

for f in range(1, total_frames + 1):
    t = (f - 1) / 60.0
    scene.frame_set(f)
    launch = min(1.0, t / 2.0)
    ease = 1.0 - pow(1.0 - launch, 3)
    plane.location.z = (-1.8 + 1.8 * ease) + 0.22 * math.sin(t * 2.2)
    plane.location.x = 0.25 * math.cos(t * 1.4)
    plane.rotation_euler.z = math.radians(18.0 * math.sin(t * 1.3))
    plane.rotation_euler.x = math.radians(90.0 + 10.0 * math.cos(t * 1.7))
    plane.keyframe_insert(data_path="location", frame=f)
    plane.keyframe_insert(data_path="rotation_euler", frame=f)

out_dir.mkdir(parents=True, exist_ok=True)
scene.render.filepath = str((out_dir / "frame_").resolve())
bpy.ops.render.render(animation=True)
```

Invoke it headlessly from your terminal to render 900 transparent 3D frames into `./work/blender_pass/`:

```bash
blender -b -P blender_levitate.py -- ./assets/object_01.png ./work/blender_pass 900
```

Then composite that transparent PNG sequence directly over your speed-ramped base video with a single FFmpeg `overlay` command:

```bash
ffmpeg -y -i ./work/clip_02_ramped_graded.mp4 -framerate 60 -i ./work/blender_pass/frame_%04d.png \
  -filter_complex "[0:v][1:v]overlay=0:0:shortest=1[outv]" \
  -map "[outv]" -c:v libx264 -crf 16 -pix_fmt yuv420p ./work/clip_03_3d_composited.mp4
```

### Upgrade B: Beat-Synced Speed-Ramps and Sidechain Ducking

Hardcoding speed-ramp cuts at 2.0s, 7.0s, and 11.0s works well for standard 120 BPM electronic tracks. If your music has an irregular tempo or heavy bass drops, you can extract exact beat timestamps first using `librosa`:

```python
import librosa

def get_beat_timestamps(audio_path: str, max_duration: float = 15.0) -> list[float]:
    y, sr = librosa.load(audio_path, sr=22050, duration=max_duration)
    _, beat_frames = librosa.beat.beat_track(y=y, sr=sr)
    beats = librosa.frames_to_time(beat_frames, sr=sr).tolist()
    anchors = []
    for target in (2.0, 6.5, 11.0):
        closest = min(beats, key=lambda b: abs(b - target), default=target)
        anchors.append(round(closest, 3))
    return anchors
```

If you also drop transition sound effects into `./assets/sfx/`, you can mix and duck the background music automatically in Stage 5 using FFmpeg's `sidechaincompress` filter:

```bash
ffmpeg -y -i ./work/clip_03_antigravity_vfx.mp4 \
  -stream_loop -1 -i ./assets/synth_beat.mp3 \
  -i ./assets/sfx/whoosh_drop.wav \
  -filter_complex "\
    [2:a]adelay=1800|1800,asplit=2[sfx_sc][sfx_mix]; \
    [1:a][sfx_sc]sidechaincompress=threshold=0.02:ratio=6:attack=15:release=250[ducked_music]; \
    [ducked_music][sfx_mix]amix=inputs=2:duration=first:dropout_transition=0,afade=t=in:st=0:d=0.4,afade=t=out:st=13.5:d=1.5[outa]" \
  -map 0:v -map "[outa]" -t 15 -c:v copy -c:a aac -b:a 320k ./output/final_with_sfx.mp4
```

## 9. Pre-Flight Checklist Before Every Batch Run

Before kicking off a large overnight batch in `./raw/`:

1. **Check Aspect Ratio and Orientation:** Confirm raw files in `./raw/` are readable by `ffprobe` and do not contain variable frame rates from phone screen recorders; if a phone recording drifts out of sync, pass `-vsync cfr -r 60` in Stage 2.
2. **Verify Alpha Channels on Cutouts:** Ensure every `.png` in `./assets/` is 4-channel RGBA.
3. **Audit Font Names:** Confirm the `Fontname` in your `.ass` file matches the internal family metadata of the `.ttf` files inside `./assets/fonts/`, not the filename.
4. **Dry-Run One Clip First:** Put a single short test clip in `./raw/`, run `python antigravity_pipeline.py`, inspect the output in `./output/`, and then drop the rest of your footage into `./raw/`. The script will skip the test clip automatically and process only the new files.

## References
FFmpeg Official Website
https://ffmpeg.org/

OpenCV Python Documentation
https://docs.opencv.org/4.x/d6/d00/tutorial_py_root.html

Antigravity IDE
https://antigravity.google/
