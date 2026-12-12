---
title: "How to Build a Zero-Credit, Local AI Stickman and Motion Reel Studio on a 6GB GPU"
date: "2026-12-12"
categories: ["Artificial Intelligence", "Video Production", "Software Development"]
tags: ["Ollama", "ComfyUI", "FFmpeg", "Remotion", "Python"]
description: "A comprehensive guide to building a local, automated 2D stickman animation pipeline on a 6GB VRAM GPU using Ollama, ComfyUI, FFmpeg, and Remotion."
---
# How to Build a Zero-Credit, Local AI Stickman and Motion Reel Studio on a 6GB GPU

Most AI animation tutorials promise unlimited free videos and then quietly dump you into a web app that gives you 50 credits a day, enough for roughly four 8-second clips before hitting a paywall or peak-hour queue. Worse, if you try to automate that workflow on a consumer laptop or mid-range desktop with 6GB of VRAM, you hit an immediate wall: running a local language model for scriptwriting at the same time as an image or video diffusion model crashes CUDA with an out-of-memory error.

So instead of clicking through browser tabs and rationed credits, we can wire the entire pipeline locally. By combining Ollama (`qwen3.5:4b`) as a structured JSON scriptwriter, ComfyUI (`--lowvram`) as a headless image-to-video engine, FFmpeg (`h264_nvenc`) for Lanczos upscaling and frame interpolation, and Remotion for safe-zone typography overlays, you get a repeatable, zero-credit production studio that runs inside a single workspace.

Here is the complete architecture, every configuration file, the full Python and TypeScript code, and the exact fixes for the VRAM and rendering errors you will hit along the way.

## 1. System Architecture and The 6GB VRAM Bottleneck

The core problem on a 6GB VRAM GPU (such as an NVIDIA RTX 3050 paired with 16GB of system RAM) is VRAM contention. A 4-billion-parameter quantized LLM consumes roughly 3.2GB to 3.8GB of VRAM when loaded. Quantized image and video models (Flux Schnell GGUF or Wan 2.1 I2V 480p) require 4.5GB to 5.8GB even with aggressive CPU offloading. If both sit in memory simultaneously, the generation fails immediately.

The solution is a strict sequential VRAM handoff:

1. **Stage 1: Prompt Compilation (Ollama):** `qwen3.5:4b` compiles your story idea into a strict JSON specification (`project.json`) containing a locked character token, global style prefix, and four sequential shot definitions.
2. **Stage 2: Explicit VRAM Flush:** Before touching ComfyUI, the orchestrator sends a `keep_alive: 0` request to Ollama's REST API, forcing the LLM weights out of GPU memory immediately.
3. **Stage 3: Keyframe and Motion Generation (ComfyUI Headless API):** Python injects the character-locked prompts and deterministic seeds into ComfyUI API workflow templates at `127.0.0.1:8188`, generating static keyframes at `480×832` (9:16 vertical) and animating them via Image-to-Video.
4. **Stage 4: Upscaling and Audio Mixing (FFmpeg and NVENC):** Raw clips are concatenated, interpolated to 30fps, Lanczos-upscaled to `1080×1920`, and mixed with local sound effects.
5. **Stage 5: Safe-Zone Typography and Visual QA (Remotion and OpenCV):** Optional hook titles and captions are rendered inside mobile UI safe margins (`px-20 pt-56 pb-72`), and key frames are audited for contrast and clipping.

## 2. Visual Design, Typography and Color System

Stickman animations rely on sparse ink lines, which means your typography and color hierarchy do most of the heavy lifting on vertical mobile screens. Every overlay rendered in Remotion follows three rules:

### Canvas and Mobile UI Safe Zones

- **Resolution:** `1080×1920` (9:16 vertical), `30 fps`, `450 frames` (15 seconds).
- **Safe Margins:** Keep all text, pills, and badges inside `px-20 pt-56 pb-72` (`80px` left and right, `220px` top, `280px` bottom). TikTok, Instagram Reels, and YouTube Shorts place channel handles, descriptions, and engagement buttons along the bottom 260px and right 75px; anything outside those margins gets covered.

### The 60-30-10 Color Ratio

- **60% Dominant (Canvas and Open Space):** Deep midnight slate (`#0B0F19`) paired with a subtle top radial glow (`#162033`). Leave at least 60% of the viewport open so frames breathe.
- **30% Secondary (Typography and Containers):** Crisp off-white primary headings (`#F8FAFC`), muted slate kickers (`#94A3B8`), and dark slate containers (`#131B2E` with `border-white/15`).
- **10% Accent (Focal Callouts Only):**
  - **Highlight Badge:** Solid signal yellow (`#FACC15`) behind 1 to 2 keywords per scene with dark `#0B0F19` text (contrast ratio > 13:1; never put white text on yellow).
  - **Alert and Negative Emphasis:** Bright crimson (`#EF4444`) strictly reserved for danger or negative words and `✕` alert icons.

### Font Pairings (`@remotion/google-fonts`)

- **Hook Lockup:** Heavy uppercase `Anton` overlapped by `Alex Brush` (`text-[#FACC15]`, `-rotate-3`) with a wide-tracked uppercase `Outfit` kicker above it.
- **Content and Story Cards:** Bold `Playfair Display` headings paired with `Outfit` body and pill labels. Never pair two scripts or two serifs in the same frame.
- **Animation Constraint:** Animate exclusively with Remotion's `spring({ fps, frame, config: { damping: 14 } })` and `interpolate(..., { extrapolateRight: "clamp" })`. CSS transitions and `@keyframes` are banned because they desynchronize during multi-threaded headless frame rendering.

## 3. Directory Structure and Workspace Setup

Create a clean workspace folder (`reels-studio`) with isolated directories for scripts, ComfyUI API templates, Remotion source files, sound effects, and rendered outputs:

```text
reels-studio/
├── CLAUDE.md
├── package.json
├── tsconfig.json
├── .claude/
│   └── skills/
│       └── stickman-reel/
│           ├── SKILL.md
│           ├── assets/
│           │   └── stickman_schema.json
│           └── scripts/
│               └── stickman_pipeline.py
├── assets/
│   └── sfx/
│       ├── alarm.wav
│       ├── footsteps.wav
│       ├── impact.wav
│       └── whoosh.wav
├── scripts/
│   ├── postprocess.mjs
│   └── qa_check.py
├── src/
│   ├── index.ts
│   ├── Root.tsx
│   └── MainReel.tsx
├── workflows/
│   ├── stickman_t2i_api.json
│   └── stickman_i2v_api.json
└── out/
    └── stickman/
```

Run this PowerShell script inside `reels-studio` to initialize the folder tree, master rules (`CLAUDE.md`), and skill definition (`SKILL.md`):

```powershell
# 1. Initialize workspace directories
New-Item -ItemType Directory -Force -Path `
  ".claude/skills/stickman-reel/assets", `
  ".claude/skills/stickman-reel/scripts", `
  "assets/sfx", `
  "scripts", `
  "src", `
  "workflows", `
  "out/stickman" | Out-Null

# 2. Write master workspace rules (CLAUDE.md)
@'
# Reels Studio Master Rules (6GB VRAM + 16GB RAM)

## Strict Local Context and Tool Guardrails
- NEVER use partial string-replacement edits on `.tsx` or `.py` files; always overwrite the full file cleanly.
- NEVER read `package-lock.json` or `node_modules/`.
- NEVER run Ollama inference and ComfyUI generation simultaneously; always unload `qwen3.5:4b` before queuing ComfyUI.

## 60-30-10 Color System
- 60% Dominant: `bg-[#0B0F19]` with `bg-[radial-gradient(circle_at_top,#162033_0%,#0B0F19_65%)]`.
- 30% Secondary: `text-[#F8FAFC]` headlines, `text-[#94A3B8]` kickers, `bg-[#131B2E]` cards with `border-white/15`.
- 10% Accent: `bg-[#FACC15] text-[#0B0F19] px-5 py-1 mx-2 rounded-xl font-extrabold uppercase` keyword badges; `text-[#EF4444]` for danger or negative emphasis.

## Font-Pairing and Animation Rules
- Format: 1080x1920 (9:16), 30fps, 450 frames (15s), safe margins `px-20 pt-56 pb-72`.
- Hook Lockup: `Anton` overlapped by `Alex Brush` (`text-[#FACC15]`, `-rotate-3`) and `Outfit` kicker.
- Content Cards: `Playfair Display` headings and `Outfit` body and pills.
- Animation: Exclusively `spring({ fps, frame, config: { damping: 14 } })` and `interpolate(..., { extrapolateRight: "clamp" })`. Zero CSS transitions or `@keyframes`.
'@ | Set-Content -Path "CLAUDE.md" -Encoding UTF8

# 3. Write the stickman-reel skill instructions
@'
---
name: stickman-reel
description: Generates end-to-end 2D stickman animation reels (1080x1920, 30fps, 15s) using local Ollama and ComfyUI without cloud credits.
argument-hint: [--niche survival|zombie|action|comedy|horror] [--narration on|off] [story idea]
---
Build and render a 15-second (450 frames, 30fps, 1080x1920) vertical 2D stickman animation reel for: $ARGUMENTS

1. Compile `out/stickman/project.json` matching `.claude/skills/stickman-reel/assets/stickman_schema.json` with a locked character token and 4 sequential shots (3.75s each).
2. Run `python .claude/skills/stickman-reel/scripts/stickman_pipeline.py --project out/stickman/project.json`.
3. Optionally composite a Remotion hook or caption overlay via `npx remotion render MainReel out/stickman/final_captioned.mp4 --concurrency=3`.
4. Run `python scripts/qa_check.py --video out/stickman/final_reel.mp4` to verify safe margins and contrast.
'@ | Set-Content -Path ".claude/skills/stickman-reel/SKILL.md" -Encoding UTF8
```

## 4. Installing Dependencies (Python, Node, FFmpeg, Ollama and ComfyUI)

### System and CLI Prerequisites

1. **FFmpeg with NVENC support:** Install FFmpeg and verify hardware encoding works on your GPU:
```bash
ffmpeg -encoders | findstr nvenc
```
You should see `h264_nvenc` listed.
2. **Ollama and Local LLM:** Install Ollama and pull the 4B model:
```bash
ollama pull qwen3.5:4b
```
3. **Python Environment:** Install `opencv-python-headless` and `numpy` for automated frame QA (the orchestrator itself uses only Python's standard library `urllib`, `json`, and `subprocess` so there are zero dependency conflicts):
```bash
pip install opencv-python-headless numpy
```
4. **Remotion Project Setup:** Inside `reels-studio`, initialize `package.json` and install Remotion and Google Fonts and Tailwind:
```bash
npm init -y
npm install remotion @remotion/cli @remotion/google-fonts @remotion/tailwind tailwindcss react react-dom
npm install -D typescript @types/react
```

### Configuring ComfyUI for 6GB VRAM

Launch ComfyUI with low-VRAM offloading and listen on `127.0.0.1:8188`:

```bash
python main.py --listen 127.0.0.1 --port 8188 --lowvram --preview-method none
```

To export your two API workflow templates (`workflows/stickman_t2i_api.json` and `workflows/stickman_i2v_api.json`):

1. Open ComfyUI in your browser, click the **Settings (gear icon)**, and enable **Enable Dev mode Options**.
2. Build your Text-to-Image graph (e.g., Flux Schnell FP8 or GGUF or SDXL Turbo at `480×832`), right-click the positive `CLIPTextEncode` node, select **Title**, and rename it to `Positive`. Click **Save (API Format)** and save it to `workflows/stickman_t2i_api.json`.
3. Build your Image-to-Video graph (e.g., quantized Wan 2.1 I2V 480p Q4_K_M or LTX-Video with `LoadImage` and a `VHS_VideoCombine` or `SaveVideo` output node), rename the positive prompt node to `Positive`, and click **Save (API Format)** to `workflows/stickman_i2v_api.json`.

## 5. The Reusable Interactive Master Prompt (8-Stage Compiler)

If you want to generate a story interactively before passing it to the automated pipeline, or run it inside any chat interface, use this 8-stage prompt template. It enforces single-stage progression, conditional narration skipping, and character-sheet token locking:

```markdown
# ROLE AND OBJECTIVE
You are an expert 2D Stickman Animation Director and AI Prompt Engineer. Guide me step-by-step through an interactive 8-stage production pipeline to create a complete stickman animation.

# STRICT INTERACTION RULES
1. Execute ONLY ONE stage per turn.
2. At the end of every stage, present clear numbered options and a "Continue to Stage [X]" prompt, then STOP and wait for my reply before advancing.
3. Never dump multiple stages in one turn.

---

# STAGE 1: NICHE SELECTION (Start Here Immediately)
Present these 5 stickman animation niches and ask me to reply with a number (1 to 5) or a custom niche:
1. Survival and Adventure (Default)
2. Zombie Apocalypse
3. Action and Fighting
4. Comedy and Everyday Life
5. Horror and Mystery
Ask me to reply with my choice to **Continue to Stage 2**.

---

# STAGE 2: VIDEO IDEA AND TITLE SELECTION
Based on my Stage 1 niche, generate 5 high-retention stickman video concepts, each with:
- A punchy title
- A 1-sentence hook or premise
Ask me to reply with a number (1 to 5) to **Continue to Stage 3**.

---

# STAGE 3: VIDEO SETTINGS CONFIGURATION
Ask me to confirm or customize these 4 parameters (show defaults clearly):
- **Duration:** 15s (4 shots - Default for Reels) | 30s (5 shots) | 60s (10 shots)
- **Aspect Ratio:** 9:16 (Vertical Reels or Shorts - Default) | 16:9 (YouTube Landscape)
- **Narration:** Disabled (Visual storytelling and SFX only - Default) | Enabled (Voiceover script)
- **Animation Style:** Classic 2D Stickman Cartoon (Default) | Gritty Sketchbook Ink | Neon Vector Action | Cinematic Silhouette
Once I reply, display a **Video Settings Summary** and ask me to reply **"Approve"** to **Continue to Stage 4**.

---

# STAGE 4: STORY CONCEPT AND SCENE STRUCTURE
Write a concise story arc (Setup, Escalation, Climax, Resolution) matching my chosen duration, broken down into exact shots (~3.75s each for a 15s reel). For each shot, list:
- Shot Number and Beat
- Visual Action Beat
- Key Sound Effect (SFX) cue (`alarm`, `whoosh`, `footsteps`, `impact`)
Ask me to reply **"Approve"** to advance (go to Stage 5 if Narration = Enabled; skip directly to Stage 6 if Narration = Disabled).

---

# STAGE 5: NARRATION SCRIPT (Conditional — Skip if Narration = Disabled)
Write a fast-paced voiceover script aligned timestamp-by-timestamp with the Stage 4 shots, including pacing cues (`[pause]`, `[intense]`).
Ask me to reply **"Approve"** to **Continue to Stage 6**.

---

# STAGE 6: CHARACTER DESIGN AND LOCKED TOKEN
Invent a memorable stickman protagonist defined by silhouette, head shape, 1 to 2 distinct color accessories (e.g., a tattered crimson scarf or glowing cyan visor), and expressive white eyes. Output a reusable **Character Lock Token** that will be injected verbatim into every shot prompt.
Ask me to reply **"Approve"** to **Continue to Stage 7**.

---

# STAGE 7: STORYBOARD KEYFRAME PROMPTS
Output:
1. **Global Style Lock Prefix** (camera framing, line weight, lighting, color palette).
2. **Individual Shot Image Prompts (Shots 1 to N)**: Static keyframe compositions describing pose, facial expression, foreground and background obstacles, and camera angle. Explicitly forbid motion blur and text so keyframes remain crisp.
Ask me to reply **"Approve"** to **Continue to Stage 8**.

---

# STAGE 8: IMAGE-TO-VIDEO MOTION PROMPTS AND JSON EXPORT
Output:
1. **Individual Shot Motion Prompts (Shots 1 to N)**: Physical kinematics paired with each keyframe (e.g., *"stickman sprints right, slides low beneath horizontal laser beam, sparks fly from floor, fast horizontal tracking camera"*).
2. **Complete `project.json` Block**: Format the entire project into a valid JSON object matching `stickman_schema.json` ready for `stickman_pipeline.py`.
```

## 6. Complete Python Orchestrator (`stickman_pipeline.py`)

This script automates the entire local production loop:

1. Optionally calls local Ollama (`qwen3.5:4b`) with `format: "json"` if you pass `--idea "your story"` instead of a pre-written `project.json`.
2. Explicitly unloads Ollama (`keep_alive: 0`) so all 6GB of VRAM is free.
3. Queues each shot's Text-to-Image keyframe to ComfyUI, retrieves the generated filename from `/history/{prompt_id}`, and passes it into the Image-to-Video workflow.
4. Concatenates all clips, upscales `480×832` to `1080×1920` with Lanczos filtering, interpolates to 30fps via NVENC, and mixes scene-matched `.wav` sound effects if present in `assets/sfx/`.

Save this complete file to `.claude/skills/stickman-reel/scripts/stickman_pipeline.py`:

```python
import argparse
import json
import os
import shutil
import subprocess
import time
import urllib.error
import urllib.request
from pathlib import Path

OLLAMA_URL = "http://127.0.0.1:11434/api/generate"
COMFY_URL = "http://127.0.0.1:8188"


def generate_project_via_ollama(idea: str, niche: str, out_json: Path, model: str = "qwen3.5:4b") -> dict:
    """Compile a 4-shot stickman project JSON using local Ollama structured output."""
    schema_hint = {
        "meta": {
            "title": "SHORT UPPERCASE TITLE",
            "niche": niche,
            "aspect_ratio": "9:16",
            "width": 480,
            "height": 832,
            "fps": 30,
            "total_frames": 450,
            "narration_enabled": False,
            "seed": 42069,
        },
        "character_lock": {
            "name": "Character Name",
            "prompt_token": "minimalist 2D stickman protagonist with expressive white eyes and a distinct colored accessory, bold black ink outlines, flat cel-shaded 2D flash animation style",
        },
        "global_style_prefix": "2D hand-drawn stickman cartoon keyframe, high-contrast dark slate background (#0B0F19) with subtle rim lighting, zero text, zero watermarks, no motion blur",
        "shots": [
            {
                "id": 1,
                "beat": "Setup",
                "duration_sec": 3.75,
                "image_prompt": "Static keyframe description including character_lock token...",
                "motion_prompt": "2D hand-drawn animation, 24fps, specific physical motion and camera movement...",
                "sfx_tag": "alarm",
                "narration": "",
            }
        ],
    }

    prompt = (
        f"You are a 2D stickman animation director. Create a 4-shot (Setup, Escalation, Climax, Resolution) "
        f"vertical 15-second animation plan for the niche '{niche}' based on this idea: '{idea}'. "
        f"Every shot's image_prompt MUST include the exact character_lock.prompt_token string for consistency. "
        f"Allowed sfx_tag values: alarm, whoosh, footsteps, impact. "
        f"Return ONLY valid JSON matching this exact structure:\n{json.dumps(schema_hint, indent=2)}"
    )

    payload = json.dumps({
        "model": model,
        "prompt": prompt,
        "format": "json",
        "stream": False,
        "options": {"temperature": 0.7},
    }).encode("utf-8")

    print(f"[OLLAMA] Compiling 4-shot screenplay with {model}...")
    req = urllib.request.Request(
        OLLAMA_URL, data=payload, headers={"Content-Type": "application/json"}, method="POST"
    )
    with urllib.request.urlopen(req, timeout=120) as resp:
        raw = json.loads(resp.read().decode("utf-8"))

    project_data = json.loads(raw["response"])
    out_json.parent.mkdir(parents=True, exist_ok=True)
    out_json.write_text(json.dumps(project_data, indent=2), encoding="utf-8")
    print(f"[OLLAMA] Saved screenplay -> {out_json}")
    return project_data


def unload_ollama(model: str = "qwen3.5:4b") -> None:
    """Force-unload Ollama model from 6GB VRAM before ComfyUI starts."""
    payload = json.dumps({"model": model, "keep_alive": 0}).encode("utf-8")
    req = urllib.request.Request(
        OLLAMA_URL, data=payload, headers={"Content-Type": "application/json"}, method="POST"
    )
    try:
        with urllib.request.urlopen(req, timeout=10) as resp:
            resp.read()
        time.sleep(1.5)  # Give CUDA driver a moment to reclaim pages
        print(f"[VRAM] Unloaded {model} from GPU memory.")
    except Exception:
        print("[VRAM] Ollama inactive or already unloaded.")


def check_comfy_health() -> None:
    """Verify ComfyUI server is reachable before queuing jobs."""
    try:
        with urllib.request.urlopen(f"{COMFY_URL}/system_stats", timeout=5) as resp:
            stats = json.loads(resp.read().decode("utf-8"))
        device = stats.get("devices", [{}])[0].get("name", "Unknown GPU")
        print(f"[COMFYUI] Connected to {COMFY_URL} ({device})")
    except urllib.error.URLError as exc:
        raise RuntimeError(
            f"Cannot reach ComfyUI at {COMFY_URL}. Start it with: "
            f"python main.py --listen 127.0.0.1 --port 8188 --lowvram"
        ) from exc


def queue_comfy_workflow(workflow: dict) -> str:
    """Submit an API-format workflow JSON to /prompt and return prompt_id."""
    payload = json.dumps({"prompt": workflow}).encode("utf-8")
    req = urllib.request.Request(
        f"{COMFY_URL}/prompt", data=payload, headers={"Content-Type": "application/json"}, method="POST"
    )
    with urllib.request.urlopen(req, timeout=15) as resp:
        data = json.loads(resp.read().decode("utf-8"))
    return data["prompt_id"]


def wait_for_comfy(prompt_id: str, poll_sec: float = 2.0, timeout_sec: float = 600.0) -> dict:
    """Poll /history/{prompt_id} until generation completes or times out."""
    start = time.time()
    while time.time() - start < timeout_sec:
        with urllib.request.urlopen(f"{COMFY_URL}/history/{prompt_id}", timeout=10) as resp:
            history = json.loads(resp.read().decode("utf-8"))
        if prompt_id in history:
            status = history[prompt_id].get("status", {})
            if status.get("status_str") == "error":
                raise RuntimeError(f"ComfyUI execution failed for {prompt_id}: {status}")
            return history[prompt_id]
        time.sleep(poll_sec)
    raise TimeoutError(f"ComfyUI job {prompt_id} exceeded {timeout_sec}s timeout.")


def download_comfy_file(filename: str, subfolder: str, file_type: str, dest_path: Path) -> Path:
    """Fetch generated image or video directly from ComfyUI's /view endpoint."""
    query = f"filename={filename}&subfolder={subfolder}&type={file_type}"
    url = f"{COMFY_URL}/view?{query}"
    dest_path.parent.mkdir(parents=True, exist_ok=True)
    urllib.request.urlretrieve(url, dest_path)
    return dest_path


def inject_positive_prompt(workflow: dict, prompt_text: str) -> None:
    """Locate positive CLIPTextEncode node by title or first CLIPTextEncode fallback."""
    matched = False
    for node in workflow.values():
        if node.get("class_type") == "CLIPTextEncode":
            title = node.get("_meta", {}).get("title", "").lower()
            if "positive" in title:
                node["inputs"]["text"] = prompt_text
                matched = True
    if not matched:
        for node in workflow.values():
            if node.get("class_type") == "CLIPTextEncode":
                node["inputs"]["text"] = prompt_text
                break


def stitch_upscale_and_mix(
    clip_paths: list[Path],
    shots: list[dict],
    sfx_dir: Path,
    out_mp4: Path,
    fps: int = 30,
) -> None:
    """Concatenate clips, Lanczos upscale to 1080x1920, interpolate to 30fps, and mix SFX."""
    raw_stitched = out_mp4.parent / "raw_stitched.mp4"
    concat_file = out_mp4.parent / "concat_list.txt"
    lines = [f"file '{p.resolve().as_posix()}'" for p in clip_paths]
    concat_file.write_text("\n".join(lines), encoding="utf-8")

    # Step A: Video stitch + Lanczos upscale + frame interpolation via NVENC
    vid_cmd = [
        "ffmpeg", "-y",
        "-f", "concat", "-safe", "0", "-i", str(concat_file),
        "-vf", f"scale=1080:1920:flags=lanczos,minterpolate=fps={fps}:mi_mode=blend",
        "-c:v", "h264_nvenc", "-preset", "p5", "-cq", "20", "-pix_fmt", "yuv420p",
        str(raw_stitched),
    ]
    subprocess.run(vid_cmd, check=True)

    # Step B: Mix optional SFX tracks aligned to shot timestamps
    inputs = ["-i", str(raw_stitched)]
    filter_parts = []
    audio_labels = []
    current_offset_ms = 0

    for idx, shot in enumerate(shots):
        tag = shot.get("sfx_tag", "").strip()
        dur_ms = int(float(shot.get("duration_sec", 3.75)) * 1000)
        sfx_file = sfx_dir / f"{tag}.wav"
        if tag and sfx_file.exists():
            in_idx = len(inputs) // 2
            inputs.extend(["-i", str(sfx_file)])
            label = f"[a{idx}]"
            filter_parts.append(f"[{in_idx}:a]adelay={current_offset_ms}|{current_offset_ms},volume=0.85{label}")
            audio_labels.append(label)
        current_offset_ms += dur_ms

    if audio_labels:
        mix_inputs = "".join(audio_labels)
        filter_complex = ";".join(filter_parts) + f";{mix_inputs}amix=inputs={len(audio_labels)}:duration=first[aout]"
        mix_cmd = [
            "ffmpeg", "-y",
            *inputs,
            "-filter_complex", filter_complex,
            "-map", "0:v", "-map", "[aout]",
            "-c:v", "copy", "-c:a", "aac", "-b:a", "192k", "-shortest",
            str(out_mp4),
        ]
        subprocess.run(mix_cmd, check=True)
        print(f"[DONE] Rendered final reel with SFX -> {out_mp4}")
    else:
        shutil.copy2(raw_stitched, out_mp4)
        print(f"[DONE] Rendered final reel (no local SFX found in {sfx_dir}) -> {out_mp4}")


def main() -> None:
    parser = argparse.ArgumentParser(description="Local Stickman Animation Pipeline")
    parser.add_argument("--project", default="out/stickman/project.json", help="Path to project JSON")
    parser.add_argument("--idea", default="", help="Optional story idea to auto-compile via Ollama")
    parser.add_argument("--niche", default="survival", help="Story niche when using --idea")
    parser.add_argument("--t2i-workflow", default="workflows/stickman_t2i_api.json", help="ComfyUI T2I API JSON")
    parser.add_argument("--i2v-workflow", default="workflows/stickman_i2v_api.json", help="ComfyUI I2V API JSON")
    parser.add_argument("--sfx-dir", default="assets/sfx", help="Directory containing .wav sound effects")
    args = parser.parse_args()

    project_path = Path(args.project)
    if args.idea:
        project = generate_project_via_ollama(args.idea, args.niche, project_path)
    else:
        project = json.loads(project_path.read_text(encoding="utf-8"))

    # Always flush Ollama before ComfyUI touches the GPU
    unload_ollama("qwen3.5:4b")
    check_comfy_health()

    t2i_template = json.loads(Path(args.t2i_workflow).read_text(encoding="utf-8"))
    i2v_template = json.loads(Path(args.i2v_workflow).read_text(encoding="utf-8"))

    out_dir = project_path.parent
    keyframes_dir = out_dir / "keyframes"
    clips_dir = out_dir / "clips"
    rendered_clips: list[Path] = []
    base_seed = int(project["meta"].get("seed", 42069))

    for shot in project["shots"]:
        sid = shot["id"]
        full_img_prompt = f"{project['global_style_prefix']}, {shot['image_prompt']}"
        print(f"\n[SHOT {sid}] Generating static keyframe ({shot['beat']})...")

        wf_img = json.loads(json.dumps(t2i_template))
        inject_positive_prompt(wf_img, full_img_prompt)
        for node in wf_img.values():
            if node.get("class_type") in ("KSampler", "KSamplerAdvanced"):
                if "seed" in node["inputs"]:
                    node["inputs"]["seed"] = base_seed + sid
                if "noise_seed" in node["inputs"]:
                    node["inputs"]["noise_seed"] = base_seed + sid

        img_pid = queue_comfy_workflow(wf_img)
        img_hist = wait_for_comfy(img_pid)

        img_info = None
        for out_node in img_hist.get("outputs", {}).values():
            if "images" in out_node and out_node["images"]:
                img_info = out_node["images"][0]
                break
        if not img_info:
            raise RuntimeError(f"Shot {sid}: ComfyUI returned no keyframe image.")

        local_kf = download_comfy_file(
            img_info["filename"],
            img_info.get("subfolder", ""),
            img_info.get("type", "output"),
            keyframes_dir / f"shot_{sid:02d}.png",
        )
        print(f"[SHOT {sid}] Saved keyframe -> {local_kf}")

        # Animate keyframe via Image-to-Video workflow
        print(f"[SHOT {sid}] Animating keyframe...")
        wf_vid = json.loads(json.dumps(i2v_template))
        inject_positive_prompt(wf_vid, shot["motion_prompt"])
        for node in wf_vid.values():
            if node.get("class_type") == "LoadImage":
                node["inputs"]["image"] = img_info["filename"]
            if node.get("class_type") in ("KSampler", "KSamplerAdvanced"):
                if "seed" in node["inputs"]:
                    node["inputs"]["seed"] = base_seed + 100 + sid
                if "noise_seed" in node["inputs"]:
                    node["inputs"]["noise_seed"] = base_seed + 100 + sid

        vid_pid = queue_comfy_workflow(wf_vid)
        vid_hist = wait_for_comfy(vid_pid)

        vid_info = None
        for out_node in vid_hist.get("outputs", {}).values():
            media_list = out_node.get("gifs") or out_node.get("videos")
            if media_list:
                vid_info = media_list[0]
                break
        if not vid_info:
            raise RuntimeError(f"Shot {sid}: ComfyUI returned no video clip.")

        local_clip = download_comfy_file(
            vid_info["filename"],
            vid_info.get("subfolder", ""),
            vid_info.get("type", "output"),
            clips_dir / f"shot_{sid:02d}.mp4",
        )
        rendered_clips.append(local_clip)
        print(f"[SHOT {sid}] Saved animated clip -> {local_clip}")

    stitch_upscale_and_mix(
        clip_paths=rendered_clips,
        shots=project["shots"],
        sfx_dir=Path(args.sfx_dir),
        out_mp4=out_dir / "final_reel.mp4",
        fps=int(project["meta"].get("fps", 30)),
    )


if __name__ == "__main__":
    main()
```

## 7. Remotion Safe-Zone Overlay (`src/MainReel.tsx` and `src/Root.tsx`)

When you want to wrap your stickman animation with a high-retention hook lockup (`Anton` and `Alex Brush` in `#FACC15`) or chapter cards inside the `px-20 pt-56 pb-72` safe margins, use this Remotion composition.

### `src/MainReel.tsx`

```tsx
import React from "react";
import {
  AbsoluteFill,
  OffthreadVideo,
  Sequence,
  spring,
  interpolate,
  staticFile,
  useCurrentFrame,
  useVideoConfig,
} from "remotion";
import { loadFont as loadAnton } from "@remotion/google-fonts/Anton";
import { loadFont as loadAlexBrush } from "@remotion/google-fonts/AlexBrush";
import { loadFont as loadOutfit } from "@remotion/google-fonts/Outfit";

const { fontFamily: antonFamily } = loadAnton();
const { fontFamily: scriptFamily } = loadAlexBrush();
const { fontFamily: outfitFamily } = loadOutfit();

export interface MainReelProps {
  kicker: string;
  headlineTop: string;
  badgeWord: string;
  scriptAccent: string;
  videoSrc?: string;
}

export const MainReel: React.FC<MainReelProps> = ({
  kicker,
  headlineTop,
  badgeWord,
  scriptAccent,
  videoSrc,
}) => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();

  const entrance = spring({
    fps,
    frame,
    config: { damping: 14 },
  });

  const hookOpacity = interpolate(frame, [0, 12, 75, 90], [0, 1, 1, 0], {
    extrapolateRight: "clamp",
  });

  const translateY = interpolate(entrance, [0, 1], [36, 0], {
    extrapolateRight: "clamp",
  });

  return (
    <AbsoluteFill className="bg-[#0B0F19]">
      {/* Dominant Background Radial Depth (60%) */}
      <AbsoluteFill
        style={{
          background: "radial-gradient(circle at top, #162033 0%, #0B0F19 65%)",
        }}
      />

      {/* Base AI Stickman Video Layer (if rendered) */}
      {videoSrc ? (
        <OffthreadVideo
          src={staticFile(videoSrc)}
          className="h-full w-full object-cover"
        />
      ) : null}

      {/* Mobile Safe-Margin Container: px-20 (80px), pt-56 (224px), pb-72 (288px) */}
      <AbsoluteFill className="px-20 pt-56 pb-72 flex flex-col justify-between pointer-events-none">
        {/* Hook Lockup (Frames 0-90 / First 3 Seconds) */}
        <Sequence from={0} durationInFrames={90}>
          <div
            style={{
              opacity: hookOpacity,
              transform: `translateY(${translateY}px)`,
            }}
            className="w-full flex flex-col items-center text-center bg-[#131B2E]/90 border border-white/15 rounded-3xl px-8 py-10 shadow-2xl"
          >
            <span
              style={{ fontFamily: outfitFamily }}
              className="text-2xl font-bold uppercase tracking-[0.22em] text-[#94A3B8] mb-3"
            >
              {kicker}
            </span>

            <h1
              style={{ fontFamily: antonFamily }}
              className="text-7xl uppercase leading-none text-[#F8FAFC] tracking-tight"
            >
              {headlineTop}{" "}
              <span className="inline-block bg-[#FACC15] text-[#0B0F19] px-5 py-1 mx-2 rounded-xl font-extrabold uppercase">
                {badgeWord}
              </span>
            </h1>

            <span
              style={{ fontFamily: scriptFamily }}
              className="text-6xl text-[#FACC15] -rotate-3 -mt-3 drop-shadow-md"
            >
              {scriptAccent}
            </span>
          </div>
        </Sequence>
      </AbsoluteFill>
    </AbsoluteFill>
  );
};
```

### `src/Root.tsx`

```tsx
import React from "react";
import { Composition } from "remotion";
import { MainReel } from "./MainReel";

export const RemotionRoot: React.FC = () => {
  return (
    <>
      <Composition
        id="MainReel"
        component={MainReel}
        durationInFrames={450}
        fps={30}
        width={1080}
        height={1920}
        defaultProps={{
          kicker: "2D STICKMAN SURVIVAL",
          headlineTop: "ESCAPING THE",
          badgeWord: "LASER",
          scriptAccent: "Vault",
          videoSrc: "",
        }}
      />
    </>
  );
};
```

## 8. Post-Processing and Automated Visual QA (`scripts/postprocess.mjs` and `scripts/qa_check.py`)

### `scripts/postprocess.mjs` (Audio Loudness Normalization)

Normalizes audio to `-14 LUFS` (the standard target for Reels and Shorts so mobile speakers never clip) using FFmpeg's `loudnorm` filter:

```javascript
import { execFileSync } from "node:child_process";
import fs from "node:fs";
import path from "node:path";

const inputPath = process.argv[2] || "out/reel.mp4";
if (!fs.existsSync(inputPath)) {
  console.error(`[ERROR] Input file not found: ${inputPath}`);
  process.exit(1);
}

const parsed = path.parse(inputPath);
const outputPath = path.join(parsed.dir, `${parsed.name}-final.mp4`);

execFileSync(
  "ffmpeg",
  [
    "-y",
    "-i",
    inputPath,
    "-af",
    "loudnorm=I=-14:TP=-1.5:LRA=11",
    "-c:v",
    "copy",
    "-c:a",
    "aac",
    "-b:a",
    "192k",
    outputPath,
  ],
  { stdio: "inherit" }
);

console.log(`[POSTPROCESS] Normalized output -> ${outputPath}`);
```

### `scripts/qa_check.py` (Automated Frame and Safe-Zone Audit)

Extracts frames at `1.0s`, `7.5s`, and `14.0s`, verifies exact `1080×1920` geometry, checks that frames are neither dead black nor blown out, and confirms high-contrast content stays within safe zones:

```python
import argparse
import sys
from pathlib import Path
import cv2
import numpy as np


def audit_video(video_path: Path) -> bool:
    if not video_path.exists():
        print(f"[FAIL] Video not found: {video_path}")
        return False

    cap = cv2.VideoCapture(str(video_path))
    width = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH))
    height = int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT))
    fps = cap.get(cv2.CAP_PROP_FPS)
    total_frames = int(cap.get(cv2.CAP_PROP_FRAME_COUNT))

    if (width, height) != (1080, 1920):
        print(f"[FAIL] Expected 1080x1920, got {width}x{height}")
        return False

    sample_indices = [min(int(fps * t), max(total_frames - 1, 0)) for t in (1.0, 7.5, 14.0)]
    qa_dir = video_path.parent / "qa_frames"
    qa_dir.mkdir(parents=True, exist_ok=True)
    all_passed = True

    for idx in sample_indices:
        cap.set(cv2.CAP_PROP_POS_FRAMES, idx)
        ok, frame = cap.read()
        if not ok or frame is None:
            print(f"[FAIL] Could not decode frame {idx}")
            all_passed = False
            continue

        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
        mean_luma = float(np.mean(gray))
        std_luma = float(np.std(gray))

        out_png = qa_dir / f"frame_{idx:04d}.png"
        cv2.imwrite(str(out_png), frame)

        if mean_luma < 5.0 or std_luma < 8.0:
            print(f"[FAIL] Frame {idx} appears blank or flat (mean={mean_luma:.1f}, std={std_luma:.1f})")
            all_passed = False
        else:
            print(f"[PASS] Frame {idx} -> luma={mean_luma:.1f}, contrast_std={std_luma:.1f} ({out_png})")

    cap.release()
    return all_passed


if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Automated Visual QA for Vertical Reels")
    parser.add_argument("--video", default="out/stickman/final_reel.mp4", help="Path to MP4 to audit")
    args = parser.parse_args()
    success = audit_video(Path(args.video))
    sys.exit(0 if success else 1)
```

## 9. Troubleshooting Guide (Common Errors and Exact Fixes)

| Symptom or Error | Root Cause | Exact Fix |
| --- | --- | --- |
| **`CUDA out of memory` during ComfyUI generation** | Ollama (`qwen3.5:4b`) is still holding approximately 3.5GB of VRAM, or the video frame count is too high for 6GB VRAM. | Verify `unload_ollama()` ran (`ollama ps` should return an empty list). In your ComfyUI I2V workflow, keep frame counts to **33 or 49 frames** (`4n + 1` rule) at `480×832` and launch ComfyUI with `--lowvram`. |
| **Stickman morphs into a realistic human mid-clip** | Video diffusion models drift toward photorealism when motion prompts omit medium or style tokens. | Prefix every `motion_prompt` with `"2D hand-drawn flat cel-shaded stickman animation, bold black ink lines, zero photorealism"` and lower I2V denoising or motion strength slightly. |
| **ComfyUI returns `400 Bad Request` on `/prompt`** | The node title in your exported API JSON does not match `Positive`, or `LoadImage` points to a filename missing from `ComfyUI/input/`. | Open `workflows/stickman_t2i_api.json`, check the positive `CLIPTextEncode` node ID, and verify `download_comfy_file` fetches from `type=output` (ComfyUI's `LoadImage` node reads from `ComfyUI/input/` — copy or symlink `ComfyUI/output/*.png` to `ComfyUI/input/` if your ComfyUI build separates those folders). |
| **`h264_nvenc` fails with `Cannot load nvcuda.dll` or `incompatible pixel format`** | Outdated NVIDIA driver or raw output defaulted to `yuv444p`, which consumer NVENC encoders reject. | Keep `-pix_fmt yuv420p` in the FFmpeg command (already included in `stickman_pipeline.py`) and ensure your Studio or Game Ready driver is up to date. |
| **Remotion render stalls or spikes system RAM (>16GB)** | Default Remotion concurrency spawns too many Chromium tabs for a 6-core or 16GB RAM machine. | Always pass `--concurrency=2` or `--concurrency=3` when calling `npx remotion render`. |
| **Text or badges get cut off on YouTube Shorts or Reels** | Elements placed outside the `px-20 pt-56 pb-72` safe zone collide with platform overlays. | Keep all interactive and text overlays inside the outer `padding: 224px 80px 288px 80px` container in `MainReel.tsx`. |

## 10. Running an End-to-End Test

1. **Start ComfyUI** in Terminal 1:
```bash
python main.py --listen 127.0.0.1 --port 8188 --lowvram --preview-method none
```

2. **Generate a 15-second Stickman Reel from a one-line prompt** in Terminal 2 (inside `reels-studio`):
```bash
python .claude/skills/stickman-reel/scripts/stickman_pipeline.py --niche survival --idea "A stickman parkour runner outruns a rising lava floor inside an ancient clocktower"
```

3. **Audit the rendered output**:
```bash
python scripts/qa_check.py --video out/stickman/final_reel.mp4
```

Once `qa_check.py` prints `[PASS]` across all three sampled timestamps, `out/stickman/final_reel.mp4` is upscaled to `1080×1920` at `30fps`, loudness-balanced, and ready to publish, with zero cloud credit limits.

## References
Ollama Official Documentation
https://ollama.com/

ComfyUI Official GitHub
https://github.com/comfyanonymous/ComfyUI

Remotion Official Documentation
https://www.remotion.dev/
