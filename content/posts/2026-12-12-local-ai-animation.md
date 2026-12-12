---
title: "Building a Zero-Cost Local AI Reels Studio on a 6GB VRAM Laptop"
date: "2026-12-12"
categories: ["Artificial Intelligence", "Video Production", "Software Development"]
tags: ["Ollama", "Claude Code", "Remotion", "ComfyUI", "FFmpeg", "Windows"]
description: "A comprehensive guide to running an end-to-end vertical video studio locally on a mid-range laptop using Ollama, Remotion, ComfyUI, and FFmpeg."
---
# Building a Zero-Cost Local AI Reels Studio on a 6GB VRAM Laptop

Running autonomous AI coding agents and video pipelines usually comes with a catch: cloud API bills add up fast, or you hit rate limits right in the middle of tweaking an animation frame. Most people assume local AI video production requires a desktop workstation with an RTX 4090 and 64GB of system RAM. It does not. With careful memory partitioning and a disciplined workflow, a mid-range laptop, specifically an Intel Core i5-12450H, 16GB system RAM, and an NVIDIA RTX 3050 with 6GB VRAM, can run an end-to-end vertical video studio (1080x1920, 30 fps) entirely offline.

This guide documents the exact architecture, environment variables, complete source code, unified agent skills, and every troubleshooting fix needed to run both coded motion graphics reels (Remotion, NVENC, and Qwen 3.5 visual QA) and AI-generated animation reels (ComfyUI, Wan 2.1/2.2 GGUF, and FFmpeg) on 6GB of VRAM.

## 1. The Hardware Reality Check and Architecture

On an i5-12450H, 16GB RAM, and RTX 3050 (6GB VRAM) machine, your CPU has plenty of cores (8 cores, 12 threads) and NVIDIA's 7th-gen NVENC hardware encoder handles H.264 compression effortlessly. The real bottleneck is 6GB of video memory paired with 16GB of system RAM.

If an LLM spills out of that 6GB VRAM pool into system RAM, token generation drops from approximately 45 tokens per second down to a crawl. Worse, if you try to hold a local LLM and a video diffusion model in VRAM at the same time, Windows will crash the process or lock up your display driver.

To prevent this, the studio splits production into two lanes governed by strict memory rules:

- **Lane A: Motion Graphics and Kinetic Typography (Remotion, FFmpeg, and Qwen 3.5 QA)**
  - **How it works:** Claude Code writes React and TypeScript animation scenes, Remotion renders frames via headless Chromium, FFmpeg encodes via RTX 3050 NVENC and extracts 4 keyframe PNGs, and `qwen3.5:4b` visually inspects those PNGs for layout bugs.
  - **Why it fits:** `qwen3.5:4b` is natively multimodal (it shares weights and a CLIP vision projector without needing a separate vision tag) and takes approximately 3.3 GB of VRAM. Even with a 32K to 40K context window quantized to `q8_0`, it stays inside 6GB VRAM while Chromium renders on CPU and RAM.
- **Lane B: AI-Generated Character and Scene Animation (ComfyUI, Wan GGUF, and FFmpeg)**
  - **How it works:** Claude Code writes a 4-shot JSON storyboard (`shots.json`), explicitly unloads `qwen3.5:4b` from your RTX 3050 (`ollama stop qwen3.5:4b`), queues 4 vertical (480x832, 16 fps) clips to ComfyUI's local API, and stitches and upscales them to 1080x1920 at 30 fps with FFmpeg.
  - **Why it fits:** Mutual exclusion guarantees ComfyUI gets nearly the full 6GB VRAM pool, while a 32GB to 48GB Windows pagefile prevents RAM spikes during model loading.

## 2. Comparing Local Runtimes: Why Ollama Wins Here

Before wiring up Claude Code, you have three main local model runners on Windows: Ollama, LM Studio, and Jan.

| Capability | Ollama | LM Studio | Jan |
| --- | --- | --- | --- |
| **Claude Code Integration** | **Native.** Built-in `/v1/messages` endpoint and `ollama launch claude` CLI wrapper. | **Native.** Built-in `/v1/messages` on port `1234`, configured via env vars. | **Manual.** Primarily OpenAI-compatible (`/v1/chat/completions`); requires extra proxy configuration. |
| **Scripted VRAM Unloading** | **Instant.** `ollama stop <model>` or `keep_alive=0` frees VRAM inside Python scripts. | **Good.** Supports `lms unload --all` via CLI. | **GUI-heavy.** Less ergonomic for automated Python pipelines. |
| **Idle RAM Overhead** | **~50 to 150 MB.** Runs as a lean background service without an Electron UI. | **~400 to 700 MB.** Full Electron desktop app (though `lms` can run headless). | **~500 to 900 MB.** Heavy Electron desktop assistant. |
| **Multimodal Vision Scripting** | **Simple.** `ollama.chat(images=[...])` reads file paths directly. | **Visual.** Great drag-and-drop UI; standard API calls. | **Chat-focused.** Less streamlined for batch CLI QA. |

On a 16GB RAM laptop where VS Code, Chromium render workers, and a model share memory, saving approximately 600 MB of Electron overhead matters. Ollama runs headless in the background and exposes the exact Anthropic `/v1/messages` API that Claude Code expects. Keep LM Studio installed only if you want a visual GGUF browser for testing obscure Hugging Face quantizations.

## 3. System Prerequisites and Windows Memory Tuning

### A. Install Core Tools

Open PowerShell and install Ollama, Node.js (LTS), Python, FFmpeg, and the Claude Code CLI:

```powershell
winget install --id Ollama.Ollama -e
winget install --id OpenJS.NodeJS.LTS -e
winget install --id Gyan.FFmpeg -e

npm install -g @anthropic-ai/claude-code
pip install -U ollama requests
```

### B. Increase Windows Virtual Memory

Video diffusion models and multi-worker Chromium renders briefly spike committed memory past 16GB. Configure a large pagefile on your NVMe SSD so Windows does not kill processes with Out-Of-Memory errors:

1. Press `Win + S`, type **View advanced system settings**, and open it.
2. Under **Performance**, click **Settings**, go to the **Advanced** tab, and click **Change** under Virtual memory.
3. Uncheck **Automatically manage paging file size for all drives**.
4. Select your NVMe SSD (`C:`), choose **Custom size**, and set:
   - **Initial size (MB):** `32768` (32 GB)
   - **Maximum size (MB):** `49152` (48 GB)
5. Click **Set**, then **OK**, and restart your PC when convenient.

### C. Configure Ollama Environment Variables for 6GB VRAM

Claude Code sends approximately 20,000 tokens of system instructions and tool schemas on every request. By default, Ollama uses a 4,096-token context window, which causes immediate HTTP 400 errors.

Run this PowerShell block as Administrator to enable Flash Attention, quantize the K/V cache to `q8_0` (halving context VRAM usage), set a 40,960-token context window, and restrict Ollama to 1 loaded model at a time:

```powershell
Stop-Process -Name "ollama*" -Force -ErrorAction SilentlyContinue
Start-Sleep -Seconds 2

[Environment]::SetEnvironmentVariable("OLLAMA_FLASH_ATTENTION", "1", "User")
[Environment]::SetEnvironmentVariable("OLLAMA_KV_CACHE_TYPE", "q8_0", "User")
[Environment]::SetEnvironmentVariable("OLLAMA_CONTEXT_LENGTH", "40960", "User")
[Environment]::SetEnvironmentVariable("OLLAMA_MAX_LOADED_MODELS", "1", "User")
[Environment]::SetEnvironmentVariable("CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC", "1", "User")

$env:OLLAMA_FLASH_ATTENTION = "1"
$env:OLLAMA_KV_CACHE_TYPE = "q8_0"
$env:OLLAMA_CONTEXT_LENGTH = "40960"
$env:OLLAMA_MAX_LOADED_MODELS = "1"
$env:CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC = "1"

Start-Process "ollama" -ArgumentList "serve" -WindowStyle Hidden
Start-Sleep -Seconds 3

ollama pull qwen3.5:4b
```

Verify that your RTX 3050 holds the entire model and 40K context without spilling to CPU:

```powershell
ollama run qwen3.5:4b "ok"
ollama ps
```

Check the output table:
- **CONTEXT** should read `40960`.
- **PROCESSOR** should read `100% GPU` (using approximately 5.1 to 5.4 GB of your 6GB VRAM). If Windows display overhead pushes a small percentage onto CPU, lower `OLLAMA_CONTEXT_LENGTH` to `36864` and restart Ollama.

## 4. Scaffold the Unified Workspace

Create a single project directory (`reels-studio`) that houses both your Remotion motion graphics setup and your ComfyUI orchestration scripts:

```powershell
npx create-video@latest --yes --blank --tailwind reels-studio
cd reels-studio

npm install @remotion/google-fonts

New-Item -ItemType Directory -Force -Path ".claude/skills/make-reel", "scripts", "workflows", "out" | Out-Null
```

## 5. Design System: 60-30-10 Color Rule and Font Pairings

Local 4B models produce dramatically better visual designs when given explicit, copy-pasteable design tokens rather than vague aesthetic instructions.

### A. The 60-30-10 Color Ratio

To prevent neon accents from overwhelming a vertical phone screen, enforce strict visual proportions:
- **60% Dominant (Canvas and Breathing Room):** Deep midnight slate (`#0B0F19`) with a subtle top radial glow (`#162033`). At least 60% of the 1080x1920 frame stays open dark space.
- **30% Secondary (Structure and Typography):** Crisp white headlines (`#F8FAFC`), muted slate kickers (`#94A3B8` / `#CBD5E1`), and dark slate containers (`#131B2E` with thin `border-white/15` borders).
- **10% Accent (Focal Callouts Only):**
  - **Vibrant Yellow (`#FACC15`):** Used exclusively for solid rectangular keyword highlight badges with dark `#0B0F19` text, and for overlapping script callouts.
  - **Bright Crimson (`#EF4444`):** Used exclusively for inline negative or action words inside white headlines and the circular `✕` icon inside alert pills.

### B. Editorial Font Pairings

Using `@remotion/google-fonts` guarantees fonts render identically inside headless Chromium during export without relying on local OS fonts:
1. **Hook Lockup (Condensed Display Sans and Flowing Script):** Heavy uppercase `Anton` overlapped by `Alex Brush` (`text-[#FACC15]`, rotated `-3deg`), grounded by a tracked uppercase `Outfit` subtitle kicker.
2. **Content and Outro (High-Contrast Editorial Serif and Clean Sans):** Bold `Playfair Display` headings paired with `Outfit` body text and pill labels. Two scripts or two serifs are never paired together.

## 6. Complete Source Code for All Studio Files

Run the PowerShell scripts below inside `reels-studio` to create every configuration file, Remotion template, FFmpeg encoder, ComfyUI runner, and vision QA script.

### File 1: `CLAUDE.md` (Master Rules and Guardrails)

This file automatically loads into Claude Code's system context whenever you work inside `reels-studio`. Notice the explicit ban on `Edit` and external skill folders, which is critical for keeping `qwen3.5:4b` fast and preventing context thrashing.

```powershell
@'
# Reels Studio Master Rules (RTX 3050 6GB VRAM + 16GB RAM + i5-12450H)

## Strict Local Context and Tool Guardrails
- NEVER use `Edit` on `.tsx` or `.py` files; always overwrite the full file via `Write`.
- NEVER read `package-lock.json`, `node_modules/`, or `.agents/`.
- NEVER invoke `/remotion-markup` or external skills (they overflow the 40K local context window).
- NEVER run Ollama inference and ComfyUI generation simultaneously; always unload `qwen3.5:4b` before queuing ComfyUI.

## 60-30-10 Color System
- **60% Dominant (Canvas):** Deep midnight slate (`bg-[#0B0F19]`) with subtle radial depth (`bg-[radial-gradient(circle_at_top,#162033_0%,#0B0F19_65%)]`). Keep at least 60% of the frame open dark space.
- **30% Secondary (Typography and Containers):** Crisp white headlines (`text-[#F8FAFC]`), muted slate kickers (`text-[#94A3B8]`), and dark slate cards/pills (`bg-[#131B2E]` with `border-white/15`).
- **10% Accent (Focal Callouts Only):**
  - *Highlight Badge:* Solid yellow rectangular badge (`bg-[#FACC15] text-[#0B0F19] px-5 py-1 mx-2 rounded-xl font-extrabold uppercase`) behind 1 to 2 keywords per scene.
  - *Alert and Negative Emphasis:* Bright red (`text-[#EF4444]`) for inline negative/action words and the `✕` circle badge (`bg-[#EF4444] text-white`).

## Font-Pairing System (@remotion/google-fonts)
- **Format and Safe Margins:** 1080x1920 (9:16), 30fps, 450 frames (15s), `px-20 pt-56 pb-72`.
- **Hook Lockup (Condensed Sans and Script):** `Anton` (uppercase heavy display) overlapped by `Alex Brush` (`text-[#FACC15]`, `-rotate-3`) and `Outfit` uppercase kicker.
- **Content Cards (Editorial Serif and Clean Sans):** `Playfair Display` (`font-black` headings) paired with `Outfit` (body and pill labels). Never pair two scripts or two serifs.
- **Animation:** Only `spring({ fps, frame, config: { damping: 14 } })` and `interpolate(..., { extrapolateRight: "clamp" })`. Zero CSS transitions or `@keyframes`.
'@ | Set-Content -Path "CLAUDE.md" -Encoding UTF8
```

### File 2: `.claude/skills/make-reel/SKILL.md` (Unified Slash Command)

This single skill handles both `--mode motion` (default) and `--mode ai` so you only need one command in Claude Code:

```powershell
@'
---
name: make-reel
description: Build, render, post-process, and visually QA a 1080x1920 vertical reel (supports both Remotion motion graphics and ComfyUI AI video).
argument-hint: [--mode motion|ai] [topic or script]
---
Create a 1080x1920, 30fps vertical reel for: $ARGUMENTS

Determine mode (default to `motion` unless `--mode ai` or "AI video / ComfyUI" is requested):

### Mode A: Motion Graphics (motion - Default)
1. Overwrite `src/MainReel.tsx` using `Write` (never `Edit`), applying `CLAUDE.md` 60-30-10 colors (`#0B0F19` bg, `#F8FAFC`/`#131B2E` secondary, `#FACC15`/`#EF4444` 10% accents) and font pairings (`Anton` and `Alex Brush` hook, `Playfair Display` and `Outfit` content) within `px-20 pt-56 pb-72`.
2. Ensure `MainReel` (1080x1920, 30fps, 450 frames) is registered in `src/Root.tsx`.
3. Run: `npx remotion render MainReel out/reel.mp4 --concurrency=3`
4. Run: `node scripts/postprocess.mjs out/reel.mp4`
5. Run: `python scripts/qa_check.py`

### Mode B: AI-Generated Animation (ai)
1. Write `shots.json` with 4 vertical shot prompts (detailed visual action, camera motion, consistent style, zero text in prompts).
2. Run: `python scripts/render_clips.py` (unloads `qwen3.5:4b` from RTX 3050 VRAM and queues 480x832 clips to ComfyUI at `127.0.0.1:8188`).
3. Run: `python scripts/assemble_reel.py` (stitches, interpolates to 30fps, Lanczos upscales to 1080x1920 via NVENC, and extracts QA frames).
4. Run: `python scripts/qa_check.py`

### Final Verification (Both Modes)
- If `python scripts/qa_check.py` reports `[FAIL]` on any frame, adjust layout/prompts and re-run once.
- Report the final MP4 path (`out/reel-final.mp4` or `out/ai-reel-final.mp4`) and QA summary.
'@ | Set-Content -Path ".claude/skills/make-reel/SKILL.md" -Encoding UTF8
```

### File 3: `src/Root.tsx` and `src/MainReel.tsx` (Remotion Base Template)

Register the 1080x1920 composition and drop in the complete 60-30-10 starter reel:

```powershell
@'
import "./index.css";
import React from "react";
import { Composition } from "remotion";
import { MainReel } from "./MainReel";

export const RemotionRoot: React.FC = () => {
  return (
    <Composition
      id="MainReel"
      component={MainReel}
      durationInFrames={450}
      fps={30}
      width={1080}
      height={1920}
    />
  );
};
'@ | Set-Content -Path "src/Root.tsx" -Encoding UTF8
```

```powershell
@'
import React from "react";
import {
  AbsoluteFill,
  Sequence,
  interpolate,
  spring,
  useCurrentFrame,
  useVideoConfig,
} from "remotion";
import { loadFont as loadAnton } from "@remotion/google-fonts/Anton";
import { loadFont as loadScript } from "@remotion/google-fonts/AlexBrush";
import { loadFont as loadSerif } from "@remotion/google-fonts/PlayfairDisplay";
import { loadFont as loadSans } from "@remotion/google-fonts/Outfit";

const { fontFamily: condensedFont } = loadAnton();
const { fontFamily: scriptFont } = loadScript();
const { fontFamily: serifFont } = loadSerif("normal", { weights: ["700", "900"] });
const { fontFamily: sansFont } = loadSans("normal", { weights: ["500", "700", "800"] });

const HighlightBox: React.FC<{ children: React.ReactNode }> = ({ children }) => (
  <span
    style={{ fontFamily: sansFont }}
    className="inline-block bg-[#FACC15] text-[#0B0F19] px-5 py-1 mx-2 rounded-xl font-extrabold uppercase tracking-wide shadow-[0_6px_20px_rgba(250,204,21,0.28)]"
  >
    {children}
  </span>
);

const AlertPill: React.FC<{ text: string; delay: number }> = ({ text, delay }) => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();
  const localFrame = Math.max(0, frame - delay);

  const scale = spring({
    fps,
    frame: localFrame,
    config: { damping: 14, stiffness: 140 },
  });
  const opacity = interpolate(localFrame, [0, 12], [0, 1], {
    extrapolateRight: "clamp",
  });

  return (
    <div
      style={{ transform: `scale(${scale})`, opacity, fontFamily: sansFont }}
      className="flex items-center gap-5 bg-[#131B2E]/90 border border-white/15 rounded-full px-7 py-5 shadow-xl"
    >
      <span className="w-11 h-11 shrink-0 rounded-full bg-[#EF4444] text-white font-extrabold flex items-center justify-center text-xl">
        ✕
      </span>
      <span className="text-3xl font-bold text-[#F8FAFC] leading-snug">
        {text}
      </span>
    </div>
  );
};

export const MainReel: React.FC = () => {
  const frame = useCurrentFrame();
  const { fps } = useVideoConfig();

  const hookScale = spring({ fps, frame, config: { damping: 14 } });
  const scriptSlide = interpolate(frame, [10, 30], [28, 0], {
    extrapolateLeft: "clamp",
    extrapolateRight: "clamp",
  });
  const ctaOpacity = interpolate(frame, [345, 370], [0, 1], {
    extrapolateLeft: "clamp",
    extrapolateRight: "clamp",
  });

  return (
    <AbsoluteFill
      style={{ fontFamily: sansFont }}
      className="bg-[#0B0F19] bg-[radial-gradient(circle_at_top,#162033_0%,#0B0F19_65%)] text-[#F8FAFC] px-20 pt-56 pb-72 flex flex-col justify-between"
    >
      <Sequence from={0} durationInFrames={115}>
        <div style={{ transform: `scale(${hookScale})` }} className="flex flex-col justify-center h-full gap-6">
          <div className="mb-1">
            <HighlightBox>Dikkat</HighlightBox>
          </div>
          <div className="relative">
            <h1 style={{ fontFamily: condensedFont }} className="text-[116px] uppercase leading-[0.95] tracking-tight text-[#F8FAFC]">
              STOP WASTING <span className="text-[#EF4444]">&amp; CRAMPING</span> YOUR WORKFLOW
            </h1>
            <div
              style={{ fontFamily: scriptFont, transform: `translateY(${scriptSlide}px) rotate(-3deg)` }}
              className="text-[92px] text-[#FACC15] leading-none -mt-5 ml-3 drop-shadow-[0_6px_16px_rgba(0,0,0,0.9)]"
            >
              Automate with Python
            </div>
          </div>
          <p className="text-2xl font-bold uppercase tracking-[0.25em] text-[#94A3B8] mt-6">
            A GUIDE TO SAVING 5 HOURS | PART 1
          </p>
        </div>
      </Sequence>

      <Sequence from={115} durationInFrames={230}>
        <div className="flex flex-col justify-center gap-7 h-full">
          <div className="text-center mb-2">
            <h2 style={{ fontFamily: serifFont }} className="text-7xl font-black tracking-tight text-[#F8FAFC]">
              3 DAILY <span className="text-[#EF4444]">TRAPS</span>
            </h2>
            <p className="text-2xl font-bold uppercase tracking-[0.3em] text-[#CBD5E1] mt-3">
              FIXED IN ONE SCRIPT
            </p>
          </div>
          <AlertPill text="Renaming 500+ files manually" delay={120} />
          <AlertPill text="Splitting and merging PDFs by hand" delay={150} />
          <AlertPill text="Cleaning messy Excel sheets daily" delay={180} />
          <div className="mt-3 bg-[#131B2E] border border-white/15 rounded-3xl p-8 text-center">
            <h3 style={{ fontFamily: serifFont }} className="text-5xl font-bold text-[#F8FAFC]">
              Zero-Click <HighlightBox>Batching</HighlightBox>
            </h3>
            <p className="text-2xl uppercase tracking-[0.22em] text-[#94A3B8] mt-4">
              PATHLIB • PYMUPDF • PANDAS
            </p>
          </div>
        </div>
      </Sequence>

      <Sequence from={345} durationInFrames={105}>
        <div style={{ opacity: ctaOpacity }} className="flex flex-col justify-center items-center text-center h-full gap-6">
          <h2 style={{ fontFamily: serifFont }} className="text-7xl font-black leading-tight text-[#F8FAFC]">
            Work <HighlightBox>Smarter</HighlightBox>
          </h2>
          <div style={{ fontFamily: scriptFont }} className="text-[86px] text-[#FACC15] leading-none -mt-1">
            Save and Automate Today
          </div>
          <p className="text-2xl font-bold uppercase tracking-[0.25em] text-[#94A3B8] mt-6">
            FOLLOW FOR MORE PYTHON REELS
          </p>
        </div>
      </Sequence>
    </AbsoluteFill>
  );
};
'@ | Set-Content -Path "src/MainReel.tsx" -Encoding UTF8
```

### File 4: `scripts/postprocess.mjs` (NVENC Encoding, Loudness, and Keyframe Extraction)

Uses your RTX 3050's hardware NVENC encoder (`h264_nvenc`), normalizes audio to -14 LUFS (standard for Instagram Reels and YouTube Shorts), and extracts 4 evenly spaced PNG frames for visual inspection:

```powershell
@'
import { execSync } from "node:child_process";
import fs from "node:fs";
import path from "node:path";

const inputFile = process.argv[2];
if (!inputFile) {
  console.error("Usage: node scripts/postprocess.mjs out/reel.mp4");
  process.exit(1);
}

const parsed = path.parse(inputFile);
const finalFile = path.join(parsed.dir, `${parsed.name}-final.mp4`);
const qaDir = path.join(parsed.dir, "qa_frames");
fs.rmSync(qaDir, { recursive: true, force: true });
fs.mkdirSync(qaDir, { recursive: true });

execSync(
  `ffmpeg -y -i "${inputFile}" -c:v h264_nvenc -preset p4 -cq 21 -pix_fmt yuv420p -af loudnorm=I=-14:TP=-1.5:LRA=11 -c:a aac -b:a 192k -movflags +faststart "${finalFile}"`,
  { stdio: "inherit" }
);

execSync(
  `ffmpeg -y -i "${finalFile}" -vf "fps=1/3,scale=540:-1" -frames:v 4 "${path.join(qaDir, "frame_%02d.png")}"`,
  { stdio: "inherit" }
);

console.log(`Final reel ready: ${finalFile}`);
'@ | Set-Content -Path "scripts/postprocess.mjs" -Encoding UTF8
```

### File 5: `scripts/qa_check.py` (Automated Local Vision QA with `qwen3.5:4b`)

Sends each extracted frame to `qwen3.5:4b` with `think=False` so it evaluates layout defects in approximately 1 to 2 seconds per frame without generating slow internal reasoning chains:

```powershell
@'
from pathlib import Path
from ollama import chat

QA_DIR = Path("out/qa_frames")
MODEL = "qwen3.5:4b"
PROMPT = (
    "Inspect this 9:16 vertical video frame for layout defects. "
    "Check for cut-off text, overlapping elements, unreadable contrast, or elements outside safe margins. "
    "Reply on the first line with strictly PASS or FAIL, followed by one short sentence explaining why."
)

def main() -> None:
    frames = sorted(QA_DIR.glob("*.png"))
    if not frames:
        print(f"No PNG frames found in {QA_DIR}")
        return
    failures = 0
    for frame in frames:
        res = chat(
            model=MODEL,
            messages=[{"role": "user", "content": PROMPT, "images": [str(frame)]}],
            think=False,
            options={"temperature": 0.1},
        )
        verdict = res.message.content.strip()
        is_fail = verdict.upper().startswith("FAIL")
        if is_fail:
            failures += 1
        print(f"{'[FAIL]' if is_fail else '[PASS]'} {frame.name}: {verdict}")
    print(f"Summary: {len(frames) - failures}/{len(frames)} passed, {failures} failed.")

if __name__ == "__main__":
    main()
'@ | Set-Content -Path "scripts/qa_check.py" -Encoding UTF8
```

### File 6 and 7: `scripts/render_clips.py` and `scripts/assemble_reel.py` (ComfyUI AI Video Pipeline)

If you want AI-generated character or scenery reels (`--mode ai`), install ComfyUI in `C:\AI\ComfyUI` with ComfyUI-GGUF, place Wan 2.1 1.3B (or Wan 2.2 Q4_K GGUF) and `umt5-xxl-encoder-Q3_K_M.gguf` and `wan_2.1_vae.safetensors` in your models folders, export a 480x832 (49-frame, 16 fps) API workflow to `workflows/wan_vertical_api.json`, and create these two orchestration scripts:

```powershell
@'
import json
import subprocess
import time
import urllib.request
from pathlib import Path

COMFY_URL = "http://127.0.0.1:8188"
WORKFLOW_TEMPLATE = Path("workflows/wan_vertical_api.json")
SHOTS_FILE = Path("shots.json")

def free_ollama_vram():
    subprocess.run(["ollama", "stop", "qwen3.5:4b"], check=False)
    time.sleep(2)

def queue_prompt(workflow: dict) -> str:
    data = json.dumps({"prompt": workflow}).encode("utf-8")
    req = urllib.request.Request(f"{COMFY_URL}/prompt", data=data, headers={"Content-Type": "application/json"})
    with urllib.request.urlopen(req) as resp:
        return json.loads(resp.read())["prompt_id"]

def wait_for_completion(prompt_id: str):
    while True:
        with urllib.request.urlopen(f"{COMFY_URL}/history/{prompt_id}") as resp:
            history = json.loads(resp.read())
            if prompt_id in history:
                return history[prompt_id]
        time.sleep(5)

def main():
    if not WORKFLOW_TEMPLATE.exists():
        raise FileNotFoundError("Export your ComfyUI API workflow to workflows/wan_vertical_api.json first.")
    shots = json.loads(SHOTS_FILE.read_text(encoding="utf-8"))
    base_wf = json.loads(WORKFLOW_TEMPLATE.read_text(encoding="utf-8"))

    print("Unloading Ollama to free RTX 3050 6GB VRAM...")
    free_ollama_vram()

    for idx, shot in enumerate(shots, start=1):
        wf = json.loads(json.dumps(base_wf))
        for node_id, node in wf.items():
            if node.get("class_type") == "CLIPTextEncode" and "negative" not in str(node.get("_meta", {}).get("title", "")).lower():
                node["inputs"]["text"] = shot["prompt"]
            if "seed" in node.get("inputs", {}):
                node["inputs"]["seed"] = 1000 + idx * 77
        print(f"Queuing Shot {idx}/{len(shots)}: {shot['prompt'][:60]}...")
        pid = queue_prompt(wf)
        wait_for_completion(pid)
        print(f"Shot {idx} finished.")

if __name__ == "__main__":
    main()
'@ | Set-Content -Path "scripts/render_clips.py" -Encoding UTF8
```

```powershell
@'
import subprocess
from pathlib import Path

COMFY_OUT = Path("C:/AI/ComfyUI/output")
OUT_DIR = Path("out")
QA_DIR = OUT_DIR / "qa_frames"
OUT_DIR.mkdir(exist_ok=True)
QA_DIR.mkdir(exist_ok=True)

def main():
    clips = sorted(COMFY_OUT.glob("*.mp4"), key=lambda p: p.stat().st_mtime)[-4:]
    if not clips:
        raise FileNotFoundError(f"No MP4 clips found in {COMFY_OUT}")

    concat_list = OUT_DIR / "clips.txt"
    concat_list.write_text("\n".join(f"file '{c.resolve().as_posix()}'" for c in clips), encoding="utf-8")

    final_mp4 = OUT_DIR / "ai-reel-final.mp4"
    cmd = [
        "ffmpeg", "-y", "-f", "concat", "-safe", "0", "-i", str(concat_list),
        "-vf", "minterpolate=fps=30:mi_mode=blend,scale=1080:1920:flags=lanczos,unsharp=5:5:0.8:3:3:0.4",
        "-c:v", "h264_nvenc", "-preset", "p4", "-cq", "20", "-pix_fmt", "yuv420p",
        "-movflags", "+faststart", str(final_mp4)
    ]
    subprocess.run(cmd, check=True)

    subprocess.run([
        "ffmpeg", "-y", "-i", str(final_mp4),
        "-vf", "fps=1/3,scale=540:-1", "-frames:v", "4",
        str(QA_DIR / "frame_%02d.png")
    ], check=True)
    print(f"Assembled final 1080x1920 reel: {final_mp4}")

if __name__ == "__main__":
    main()
'@ | Set-Content -Path "scripts/assemble_reel.py" -Encoding UTF8
```

## 7. Daily Production Workflow

### Running a Motion Graphics Reel

1. **Launch Claude Code CLI** inside `reels-studio` (CLI uses approximately 6,000 to 8,000 fewer context tokens than the Claude Desktop GUI, leaving maximum headroom for your 40K window):
```powershell
cd reels-studio
$env:ANTHROPIC_BASE_URL = "http://localhost:11434"
$env:ANTHROPIC_AUTH_TOKEN = "ollama"
$env:ANTHROPIC_API_KEY = ""
$env:ANTHROPIC_MODEL = "qwen3.5:4b"
$env:CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC = "1"
claude
```
2. **Toggle auto-accept edits:** Press `Shift+Tab` inside Claude Code.
3. **Run your `/make-reel` prompt:**
```text
/make-reel Create a 15-second (450 frames, 1080x1920, 30fps) motion graphics reel on "3 Focus Habits That Double Output". Use 60-30-10 colors (#0B0F19 canvas, #F8FAFC/#131B2E secondary, #FACC15 badge and #EF4444 red emphasis), Anton and Alex Brush for the hook, Playfair Display and Outfit for 3 X-pill alerts, and render and QA check.
```
4. **Reset context:** Once `out/reel-final.mp4` passes `qa_check.py`, type `/clear` before starting your next reel.

### Running an AI-Generated Animation Reel

1. Start ComfyUI in a separate terminal with low-VRAM flags:
```powershell
python main.py --lowvram --preview-method none
```
2. In Claude Code CLI, invoke the AI mode:
```text
/make-reel --mode ai Rain-soaked cyberpunk Tokyo alley at night, neon puddles reflecting signs, lone traveler walking past a glowing ramen stall, Studio Ghibli meets Blade Runner anime aesthetic
```

## 8. Comprehensive Troubleshooting Guide

| Symptom or Error | Root Cause | Exact Fix |
| --- | --- | --- |
| `ollama : The term 'ollama' is not recognized` | PowerShell was opened before Ollama updated the Windows User `PATH`. | Close PowerShell completely and open a new window, or run `$env:Path += ";$env:LOCALAPPDATA\Programs\Ollama"`. |
| `API Error: 400 the prompt is longer than the context length` | Ollama's background tray process started before `OLLAMA_CONTEXT_LENGTH=40960` was set, defaulting to `4096`. | Run `Stop-Process -Name "ollama*" -Force`, confirm `OLLAMA_CONTEXT_LENGTH=40960` is set, and restart `ollama serve`. Verify via `ollama ps`. |
| `Autocompact is thrashing` or `Couldn't edit file` | Small 4B models fail line-matching diffs with the `Edit` tool or overflow context when reading `.agents/skills` or `package-lock.json`. | Keep `CLAUDE.md` rules banning `Edit` (always overwrite full files with `Write`), delete `.agents/`, and run `/clear` between reels. |
| Slow token generation (<10 tok/s) | Model and KV cache exceeded 6GB VRAM and spilled into system RAM, or an 8B model was loaded instead of `qwen3.5:4b`. | Run `ollama ps`. Ensure `qwen3.5:4b` is active and **PROCESSOR** reads `100% GPU`. If split with CPU, drop `OLLAMA_CONTEXT_LENGTH` to `36864`. |
| ComfyUI crashes with `CUDA out of memory` or system freeze | `qwen3.5:4b` was still occupying approximately 5.2 GB VRAM when ComfyUI started, or Windows pagefile is too small. | Run `ollama stop qwen3.5:4b` before starting ComfyUI, launch ComfyUI with `--lowvram --preview-method none`, and set Windows Virtual Memory to 32GB to 48GB on your SSD. |
| Remotion render stalls or lags system | Too many Chromium worker tabs spawned simultaneously on 16GB RAM. | Always pass `--concurrency=3` (or `--concurrency=2` if VS Code or Chrome are open) to `npx remotion render`. |
| FFmpeg `h264_nvenc` fails | Outdated NVIDIA Game Ready or Studio driver on the RTX 3050. | Update your NVIDIA RTX 3050 driver, or swap `-c:v h264_nvenc -preset p4 -cq 21` back to CPU `-c:v libx264 -preset medium -crf 20` in `postprocess.mjs`. |
| `qa_check.py` takes 30+ seconds per frame | Qwen 3.5's internal reasoning mode is active by default. | Ensure `think=False` is passed inside `ollama.chat(...)` in `scripts/qa_check.py` so each frame evaluates in approximately 1 to 2 seconds. |

## 9. Adding Voiceover, Background Music, and Burned-In Captions

Silent motion graphics or AI clips rarely hold viewer retention on Instagram Reels or YouTube Shorts. To keep everything local on your RTX 3050 6GB and 16GB RAM setup without paying for ElevenLabs or cloud transcription APIs, wire up local voice generation, Whisper word-level timestamps, and FFmpeg audio ducking.

### A. Local Text-to-Speech (TTS) with Kokoro or Piper

For crisp narration without eating VRAM before a render, use Piper TTS (runs almost instantaneously on your i5-12450H CPU using approximately 150 MB RAM) or Kokoro-82M (approximately 350 MB):

```powershell
pip install piper-tts
```

Generate a narration WAV file directly into Remotion's `public/` folder before rendering:

```powershell
New-Item -ItemType Directory -Force -Path "models/tts" | Out-Null
Invoke-WebRequest -Uri "https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/lessac/medium/en_US-lessac-medium.onnx" -OutFile "models/tts/voice.onnx"
Invoke-WebRequest -Uri "https://huggingface.co/rhasspy/piper-voices/resolve/main/en/en_US/lessac/medium/en_US-lessac-medium.onnx.json" -OutFile "models/tts/voice.onnx.json"

"Stop wasting and cramping your workflow. Here are three Python scripts that replace hours of repetitive clicking." | piper --model models/tts/voice.onnx --output_file public/voiceover.wav
```

### B. Embedding Audio and Auto-Ducking Background Music in Remotion

Place a royalty-free background track in `public/bg-music.mp3` and drop Remotion's `<Audio>` components into `src/MainReel.tsx` so music automatically lowers under your voiceover:

```tsx
import { Audio, staticFile, interpolate, useCurrentFrame } from "remotion";

const frame = useCurrentFrame();
const musicVolume = interpolate(frame, [0, 335, 355, 450], [0.12, 0.12, 0.35, 0.05], {
  extrapolateLeft: "clamp",
  extrapolateRight: "clamp",
});

<Audio src={staticFile("voiceover.wav")} volume={1.0} />
<Audio src={staticFile("bg-music.mp3")} volume={musicVolume} loop />
```

### C. Local Word-Level Captions (`faster-whisper`)

For AI-generated ComfyUI reels (`--mode ai`) where text is not rendered inside React, generate an `.srt` file locally on your RTX 3050 using `faster-whisper` (`small.en` uses approximately 1 GB VRAM) and burn styled captions into the final video with FFmpeg:

```powershell
pip install faster-whisper
```

Create `scripts/burn_captions.py`:

```python
import subprocess
from pathlib import Path
from faster_whisper import WhisperModel

AUDIO_FILE = Path("public/voiceover.wav")
VIDEO_IN = Path("out/ai-reel-final.mp4")
SRT_OUT = Path("out/captions.srt")
VIDEO_OUT = Path("out/ai-reel-captioned.mp4")

def format_ts(seconds: float) -> str:
    hrs = int(seconds // 3600)
    mins = int((seconds % 3600) // 60)
    secs = int(seconds % 60)
    ms = int(round((seconds - int(seconds)) * 1000))
    return f"{hrs:02}:{mins:02}:{secs:02},{ms:03}"

def main():
    model = WhisperModel("small.en", device="cpu", compute_type="int8")
    segments, _ = model.transcribe(str(AUDIO_FILE), word_timestamps=True)

    lines = []
    idx = 1
    for seg in segments:
        words = seg.words or []
        for i in range(0, len(words), 3):
            chunk = words[i : i + 3]
            text = " ".join(w.word.strip() for w in chunk).upper()
            lines.append(f"{idx}\n{format_ts(chunk[0].start)} --> {format_ts(chunk[-1].end)}\n{text}\n")
            idx += 1

    SRT_OUT.write_text("\n".join(lines), encoding="utf-8")

    style = (
        "FontName=Anton,FontSize=22,PrimaryColour=&H0015CCFA,OutlineColour=&H00190F0B,"
        "BorderStyle=1,Outline=3,Shadow=2,Alignment=2,MarginV=320"
    )
    subprocess.run([
        "ffmpeg", "-y", "-i", str(VIDEO_IN), "-i", str(AUDIO_FILE),
        "-vf", f"subtitles={SRT_OUT.as_posix()}:force_style='{style}'",
        "-c:v", "h264_nvenc", "-preset", "p4", "-cq", "20",
        "-c:a", "aac", "-b:a", "192k", "-shortest", str(VIDEO_OUT)
    ], check=True)
    print(f"Captioned reel saved to {VIDEO_OUT}")

if __name__ == "__main__":
    main()
```
*(Note: In ASS subtitle hex colors, `&H0015CCFA` is BGR for `#FACC15` vibrant yellow, and `&H00190F0B` is BGR for `#0B0F19` deep slate outline, keeping your 60-30-10 palette intact even in burned-in captions.)*

## 10. Hybrid Workflow: Combining AI Clips and Remotion Motion Overlays

Once both pipelines work independently, you can combine them into a hybrid reel where ComfyUI generates atmospheric 9:16 background video loops (480x832 upscaled to 1080x1920) and Remotion layers crisp Anton and Alex Brush typography, Dikkat highlight badges, and `✕` alert pills directly on top, eliminating AI text garbling completely.

1. **Generate 3 background clips in ComfyUI** (`public/bg1.mp4`, `public/bg2.mp4`, `public/bg3.mp4`) using `--mode ai`.
2. **Layer Remotion typography on top** using `<OffthreadVideo>` in `src/MainReel.tsx`:

```tsx
import { OffthreadVideo, staticFile, AbsoluteFill, Sequence } from "remotion";

<AbsoluteFill>
  <OffthreadVideo
    src={staticFile("bg1.mp4")}
    className="w-full h-full object-cover opacity-45"
  />
  <div className="absolute inset-0 bg-gradient-to-b from-[#0B0F19]/85 via-[#0B0F19]/50 to-[#0B0F19]/90" />
</AbsoluteFill>
```

Setting `opacity-45` on the AI video layer with a `#0B0F19` gradient scrim preserves your 60% dominant dark canvas while giving the reel custom animated motion behind your kinetic typography.

## 11. Reusable Prompt Library for Fast Reel Generation

Keep these tested prompt templates handy so you can generate new reels in a single `/make-reel` command without hitting context limits.

### Template 1: Problem and Solution Tech Reel (Motion Graphics)

```text
/make-reel Create a 15-second (450 frames, 1080x1920, 30fps) motion graphics reel on "Why Your Local AI Is Slow (And How to Fix It)".
- Scene 1 (0-115f): Yellow "DIKKAT" badge, Anton uppercase headline "YOUR GPU IS CHOKING AND SPILLING" ("AND SPILLING" in red #EF4444), overlapped by Alex Brush yellow script "Fix VRAM Limits", Outfit uppercase kicker.
- Scene 2 (115-345f): Playfair Display serif title "3 VRAM MISTAKES" ("MISTAKES" in red), 3 Outfit alert pills with red X icons ("Default 4K context overflow", "Unquantized FP16 KV cache", "Running two models at once"), bottom #131B2E card with yellow "Q8_0 + FLASH" badge.
- Scene 3 (345-450f): Playfair Display "Run 100%" and yellow "ON GPU" badge, Alex Brush yellow script "Zero Cloud Costs".
Keep strict 60-30-10 colors and px-20 pt-56 pb-72 margins. Overwrite src/MainReel.tsx via Write, render with --concurrency=3, run postprocess.mjs and qa_check.py.
```

### Template 2: Myth and Fact Educational Reel (Motion Graphics)

```text
/make-reel Create a 15-second (450 frames, 1080x1920, 30fps) motion graphics reel on "3 Productivity Myths Wasting Your Mornings".
- Scene 1 (0-115f): Yellow "STOP" badge, Anton headline "MORNING ROUTINES THAT DRAIN AND DISTRACT" ("AND DISTRACT" in red), Alex Brush yellow script "Do This Instead".
- Scene 2 (115-345f): Playfair Display serif header "3 FAKE HABITS" ("FAKE" in red), 3 red X alert pills ("Checking email in bed", "2-hour rigid checklists", "Multitasking 5 tabs at once"), bottom dark slate card with yellow "DEEP WORK" badge.
- Scene 3 (345-450f): Playfair Display "Protect Your" and yellow "FOCUS" badge, Alex Brush script "Save For Tomorrow".
Follow CLAUDE.md rules, overwrite src/MainReel.tsx, render, post-process, and run qa_check.py.
```

### Template 3: Atmospheric Visual Story (ComfyUI AI Video)

```text
/make-reel --mode ai A lone Himalayan trekker standing on a misty mountain ridge at sunrise, golden light breaking through clouds, prayer flags fluttering in slow motion, cinematic anime style, smooth drone push-in, 4 cohesive shots
```

## 12. Maintenance and Backup Checklist

- **Clean old renders weekly:** Remotion renders and extracted PNGs accumulate quickly. Clear `out/` (`Remove-Item out/* -Recurse -Force`) whenever you finish exporting a batch.
- **Keep Ollama and Remotion updated independently:** Only update `@remotion/cli` and `@remotion/google-fonts` between projects, never mid-reel, and avoid re-running `npx remotion skills add` so `.agents/` does not re-introduce large markdown files into Claude Code's context window.
- **One-command pre-flight check:** Before starting a batch session, run:
```powershell
ollama ps; nvidia-smi --query-gpu=name,memory.free,memory.used --format=csv
```
Confirm your NVIDIA GeForce RTX 3050 Laptop GPU shows at least 5,200+ MiB free VRAM before loading `qwen3.5:4b` or starting ComfyUI.

## References
Ollama Official Documentation
https://ollama.com/

Remotion Official Documentation
https://www.remotion.dev/

ComfyUI GitHub Repository
https://github.com/comfyanonymous/ComfyUI
