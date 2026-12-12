---
title: "Never Hit a Rate Limit Again: Chaining Google Antigravity, FreeLLMAPI, LiteLLM, and Ollama for Zero-Downtime AI Coding"
date: "2026-12-12"
categories: ["Software Development", "Artificial Intelligence"]
tags: ["FreeLLMAPI", "LiteLLM", "Ollama", "Google Antigravity"]
description: "A comprehensive guide to building a four-tier local failover cascade for zero-downtime AI coding using FreeLLMAPI, LiteLLM, and Ollama."
---
# Never Hit a Rate Limit Again: Chaining Google Antigravity, FreeLLMAPI, LiteLLM, and Ollama for Zero-Downtime AI Coding

If you use agentic coding environments like Google Antigravity or Claude Code, you already know the most frustrating bottleneck in modern AI development: token and request exhaustion. You are mid-refactor, the agent has five files open in context, and suddenly everything grinds to a halt with a quota warning or an HTTP 429 Too Many Requests wall.

The fix is not buying five different $20 per month subscriptions. It is building a four-tier local failover cascade on your own machine:

1. **Tier 1: Native Cloud Quota:** Burn through Google Antigravity's built-in weekly Gemini allocation first.
2. **Tier 2: FreeLLMAPI:** When native tokens run out, flip a single switch to route requests through FreeLLMAPI, which aggregates free-tier APIs (Kilo Gateway, Google AI Studio, Groq, Cerebras, OpenRouter, Cloudflare Workers AI) with automatic rate-limit failover.
3. **Tier 3: LiteLLM Proxy:** When every free cloud provider is cooling down, FreeLLMAPI hands off the request to your local LiteLLM proxy, which rotates across multi-key pools with strict cooldown timers.
4. **Tier 4: Local Ollama:** If your internet drops or every cloud API hits a hard daily wall, LiteLLM falls back to a local model running on your GPU via Ollama, keeping your coding session alive offline.

This guide walks through the entire architecture from scratch, complete with production-ready YAML configs, automated background startup scripts for Windows and Linux, `.env` key importers, CLI switcher functions, and troubleshooting fixes for every common error.

## Architecture Overview: How the 4-Tier Cascade Works

Before touching configuration files, understand how requests flow through the ports on `127.0.0.1` so there are zero port collisions:

```text
┌──────────────────────────────────────────────────────────────────────┐
│                   Google Antigravity or Claude Code                  │
└──────────────────────────────────┬───────────────────────────────────┘
                                   │
           ┌───────────────────────┴───────────────────────┐
           ▼ (gateway.enabled: false)                      ▼ (gateway.enabled: true)
┌─────────────────────┐                         ┌──────────────────────┐
│  Tier 1: Built-in   │                         │  Tier 2: FreeLLMAPI  │
│  Google Auth Quota  │                         │  127.0.0.1:31415     │
│  (Native Gemini)    │                         │  (or :3001 Docker)   │
└─────────────────────┘                         └──────────┬───────────┘
                                                           │ (On 429 or Exhausted)
                                                           ▼
                                                ┌──────────────────────┐
                                                │  Tier 3: LiteLLM     │
                                                │  127.0.0.1:4000      │
                                                │  (Multi-Key Pool)    │
                                                └──────────┬───────────┘
                                                           │ (On Cooldown or Offline)
                                                           ▼
                                                ┌──────────────────────┐
                                                │  Tier 4: Ollama      │
                                                │  127.0.0.1:11434     │
                                                │  (Local GPU Fallback)│
                                                └──────────────────────┘
```

### Why Use Both FreeLLMAPI and LiteLLM?

They solve two completely different problems:

- **FreeLLMAPI** is built specifically for solo developers squeezing maximum daily tokens out of free tiers. It maintains a built-in catalog of 80+ providers, knows which free models exist, tracks per-minute and daily caps automatically, and gives you a visual dashboard.
- **LiteLLM** has zero awareness of free-tier provider quirks, so configuring 20 free models manually in YAML is tedious. However, LiteLLM excels at deterministic routing: exact retry counts, multi-key round-robin pooling for the same provider, strict 60-second cooldown timers, and seamless translation from OpenAI tool-calling schemas to local Ollama models.

Putting FreeLLMAPI in front of LiteLLM gives you the best of both worlds: effortless free-tier harvesting first, deterministic multi-key and local Ollama safety net second.

## Step 1: Set Up Tier 4 (Local Ollama Fallback)

Start from the bottom of the stack so every upper layer has a working target to validate against.

1. **Install Ollama** from ollama.com and verify the daemon is listening on port `11434`.
2. **Pull a coding-capable local model** that fits comfortably inside your VRAM (a 7B or 8B quantized model fits inside 6 GB to 8 GB VRAM with room for context):
```bash
ollama pull qwen2.5-coder:7b
```
3. **Verify Ollama's local API:**
```bash
curl http://127.0.0.1:11434/api/tags
```
You should see a JSON list containing `qwen2.5-coder:7b`.

## Step 2: Set Up Tier 3 (LiteLLM Multi-Key and Ollama Router)

LiteLLM will sit on `http://127.0.0.1:4000`, manage multiple API keys per provider, cool down rate-limited keys automatically, and drop down to Ollama when cloud endpoints fail.

### 2.1 Install LiteLLM Proxy

```bash
pip install 'litellm[proxy]'
```

### 2.2 Create Your .env File

Create a dedicated directory (e.g., `C:\AI-Gateway` on Windows or `~/ai-gateway` on Linux) and save a `.env` file containing all your API keys. Notice you can stack multiple keys per provider:

```env
# --- Gemini Keys (Google AI Studio) ---
GEMINI_API_KEY_1="AIzaSyYourFirstGeminiKey"
GEMINI_API_KEY_2="AIzaSyYourSecondGeminiKey"

# --- Groq Keys ---
GROQ_API_KEY_1="gsk_YourFirstGroqKey"
GROQ_API_KEY_2="gsk_YourSecondGroqKey"

# --- OpenRouter Key ---
OPENROUTER_API_KEY="sk-or-v1-YourOpenRouterKey"

# --- Local Proxy Master Key ---
LITELLM_MASTER_KEY="sk-local-litellm"
```
Keep quotes consistent and avoid spaces around the `=` sign.

### 2.3 Create litellm_config.yaml

Save the following configuration in the same folder as your `.env` file. Every deployment shares the same `model_name: coding-agent` and uses `order` and `enable_pre_call_checks: true` to enforce strict tier priority:

```yaml
model_list:
  # --- Priority 1: Gemini Pool (Exhaust all Gemini keys first) ---
  - model_name: coding-agent
    litellm_params:
      model: gemini/gemini-2.5-pro
      api_key: os.environ/GEMINI_API_KEY_1
      order: 1

  - model_name: coding-agent
    litellm_params:
      model: gemini/gemini-2.5-pro
      api_key: os.environ/GEMINI_API_KEY_2
      order: 1

  # --- Priority 2: Groq Pool (Fast LPU backup) ---
  - model_name: coding-agent
    litellm_params:
      model: groq/llama-3.3-70b-versatile
      api_key: os.environ/GROQ_API_KEY_1
      order: 2

  - model_name: coding-agent
    litellm_params:
      model: groq/llama-3.3-70b-versatile
      api_key: os.environ/GROQ_API_KEY_2
      order: 2

  # --- Priority 3: OpenRouter Free Catch-All ---
  - model_name: coding-agent
    litellm_params:
      model: openrouter/qwen/qwen3-coder:free
      api_key: os.environ/OPENROUTER_API_KEY
      order: 3

  # --- Priority 4: Offline Local Fallback (Ollama) ---
  - model_name: coding-agent
    litellm_params:
      model: ollama_chat/qwen2.5-coder:7b
      api_base: http://127.0.0.1:11434
      order: 4

router_settings:
  routing_strategy: simple-shuffle   # Balances RPM across keys within the same 'order' tier
  enable_pre_call_checks: true       # Mandatory for 'order' priority to work
  num_retries: 5                     # Must be >= total keys minus 1 so retries span all tiers
  timeout: 45                        # Fail over if a cloud model stalls past 45 seconds
  allowed_fails: 1                   # Immediately cool down a key on its first 429 error
  cooldown_time: 60                  # Skip failed key for 60 seconds

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
```
**Why `ollama_chat/` matters:** Always use the `ollama_chat/` prefix instead of `ollama/`. Agentic editors send structured JSON tool or function-calling definitions; `ollama_chat/` routes through Ollama's `/api/chat` endpoint so tool calls work reliably instead of spitting raw JSON into chat text.

### 2.4 Test LiteLLM Manually

Run LiteLLM from the folder containing `.env` and `litellm_config.yaml`:

```bash
litellm --config litellm_config.yaml --port 4000
```

Verify that all keys loaded and inspect the live response headers:

```bash
curl -s -i http://127.0.0.1:4000/v1/chat/completions \
  -H "Authorization: Bearer sk-local-litellm" \
  -H "Content-Type: application/json" \
  -d '{"model":"coding-agent","messages":[{"role":"user","content":"Reply with OK"}]}' \
  | grep -E "x-litellm-|\"model\""
```
Look for `x-litellm-model-id` (the deployment hash of the key that served the request) and `"model"` in the JSON payload.

## Step 3: Set Up Tier 2 (FreeLLMAPI and Linking LiteLLM)

You can run FreeLLMAPI either as a Desktop App (default port `31415`) or via Docker Compose (default port `3001`).

### Option A: Windows 11 Desktop Installer (Port 31415)

1. Download the latest `FreeLLMAPI-Setup-(version).exe` from the FreeLLMAPI GitHub Releases or the Microsoft Store.
2. If Windows SmartScreen appears, click **More info** then **Run anyway**.
3. Launch FreeLLMAPI from the Start Menu. Click the system tray icon then **Open Dashboard** (opens `http://127.0.0.1:31415`) and copy your unified `freellmapi-...` API key.

### Option B: Docker Compose for Linux, WSL, or Server (Port 3001)

```bash
git clone https://github.com/tashfeenahmed/freellmapi.git
cd freellmapi
ENCRYPTION_KEY="$(openssl rand -hex 32)"
printf "ENCRYPTION_KEY=%s\nPORT=3001\n" "$ENCRYPTION_KEY" > .env
docker compose up -d
```
In `docker-compose.yml`, ensure `restart: unless-stopped` is set so Docker starts it automatically on boot.

### Critical Dashboard Tweaks Before First Run

Open the FreeLLMAPI dashboard and apply these four settings immediately:

1. **Add Zero-Key Kilo Gateway:** Go to **Keys / Providers** and enable **Kilo Gateway**. It requires no signup or API key and typically provides around 200 requests per hour per connection.
2. **Add Your Free Cloud Keys:** Add keys for **Google AI Studio** (~20 requests/day per Gemini Flash model), **Cloudflare Workers AI** (10,000 Neurons/day shared), **Groq**, **Cerebras**, and **OpenRouter**.
3. **Disable Dots3:** Go to **Models**, search for `dots`, toggle **Dots3** OFF, and click **Save changes**. In real-world agent testing, `Dots3` repeatedly stalls multi-step tool builds.
4. **Register LiteLLM as Your Final Custom Fallback:**
   - Go to **Keys** then **Add Custom Provider (OpenAI-Compatible)**.
   - **Base URL:** `http://127.0.0.1:4000/v1`
   - **API Key:** `sk-local-litellm`
   - **Model ID:** `coding-agent`
   - Go to **Fallback** (or **Routing**), keep your routing strategy on **Balanced** (or **Priority** if you want Gemini strictly first), and place your `coding-agent` custom LiteLLM model at the very bottom of your `coding` chain. Now, when FreeLLMAPI exhausts every free cloud quota, it automatically forwards requests to LiteLLM then Ollama.

### Bulk-Import Your .env Keys into FreeLLMAPI (PowerShell)

Instead of manually copy-pasting keys into the browser UI, save this script as `import-env-keys.ps1` and run it once (adjust `$FreeLLMUrl` to `http://127.0.0.1:3001` if using Docker):

```powershell
#Requires -Version 5.1
param(
    [string]$EnvFilePath       = "C:\AI-Gateway\.env",
    [string]$FreeLLMUrl        = "http://127.0.0.1:31415",
    [string]$DashboardPassword = ""
)

$ErrorActionPreference = "Stop"

$EnvVars = @{}
Get-Content $EnvFilePath | ForEach-Object {
    $line = $_.Trim()
    if ($line -and -not $line.StartsWith("#") -and $line.Contains("=")) {
        $parts = $line.Split("=", 2)
        $EnvVars[$parts[0].Trim()] = $parts[1].Trim().Trim('"').Trim("'")
    }
}

$headers = @{ "Content-Type" = "application/json" }

# Desktop app auto-authenticates locally; Docker/server installs require login
if ($DashboardPassword) {
    $loginResp = Invoke-RestMethod -Uri "$FreeLLMUrl/api/auth/login" `
        -Method Post -ContentType "application/json" `
        -Body (@{ password = $DashboardPassword } | ConvertTo-Json)
    $headers["Authorization"] = "Bearer $($loginResp.token)"
}

$keyMappings = @(
    @{ EnvName = "GEMINI_API_KEY_1";   Platform = "google";     Label = "Gemini Key 1" }
    @{ EnvName = "GEMINI_API_KEY_2";   Platform = "google";     Label = "Gemini Key 2" }
    @{ EnvName = "GROQ_API_KEY_1";     Platform = "groq";       Label = "Groq Key 1" }
    @{ EnvName = "OPENROUTER_API_KEY"; Platform = "openrouter"; Label = "OpenRouter" }
)

foreach ($item in $keyMappings) {
    $apiKey = $EnvVars[$item.EnvName]
    if ([string]::IsNullOrWhiteSpace($apiKey)) { continue }

    $payload = @{
        platform = $item.Platform
        apiKey   = $apiKey
        label    = $item.Label
    } | ConvertTo-Json

    try {
        $null = Invoke-RestMethod -Uri "$FreeLLMUrl/api/keys" -Method Post -Headers $headers -Body $payload
        Write-Host "[OK]   Imported $($item.EnvName) -> $($item.Platform)" -ForegroundColor Green
    } catch {
        Write-Host "[ERR]  Failed $($item.EnvName): $($_.Exception.Message)" -ForegroundColor Red
    }
}
```

## Step 4: Connect Google Antigravity (and Claude Code)

### 4.1 Configure Google Antigravity Gateway

Antigravity reads its custom proxy configuration from `~/.antigravity/settings.json` (`%USERPROFILE%\.antigravity\settings.json` on Windows).

1. **While using your native Google account quota (Tier 1):** Keep `"enabled": false` with your FreeLLMAPI gateway pre-configured underneath:
```json
{
  "gateway": {
    "enabled": false,
    "url": "http://127.0.0.1:31415",
    "apiKey": "freellmapi-YOUR_UNIFIED_KEY",
    "wireProtocol": "openai"
  },
  "models": {
    "defaultModelId": "auto:coding",
    "list": [
      { "modelId": "auto:coding" },
      { "modelId": "auto" }
    ]
  }
}
```
- **Critical URL rule:** Do not append `/v1` or `/chat/completions` to `gateway.url`. Setting `"wireProtocol": "openai"` tells Antigravity to append `/v1/chat/completions` automatically.
- **Port check:** Use `31415` for the Windows Desktop App, or `3001` for Docker.
2. **When your native Antigravity quota expires:** Change `"enabled": false` to `"enabled": true`, restart Antigravity, and select `auto:coding` in the model picker.

### 4.2 Bonus: Connect Claude Code CLI to the Same Stack

If you also run Anthropic's Claude Code CLI on Windows 11 alongside Antigravity, you can wire it into the exact same FreeLLMAPI to LiteLLM to Ollama cascade in one command:

1. Verify Node.js (v20 to v24) and Claude Code are installed:
```powershell
node --version
npx --version
claude --version
```
If PowerShell blocks `npx` with "running scripts is disabled", run `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser` once.
2. Link Claude Code to FreeLLMAPI:
```powershell
npx freellmapi setup-claude --url http://127.0.0.1:31415
```
Copy your key from the FreeLLMAPI tray icon, paste it into the hidden prompt with `Ctrl + V` then `Enter`, and launch `claude`. To revert Claude Code back to an Anthropic subscription later, open `%USERPROFILE%\.claude\settings.json` and delete the `"env"` block.

## Step 5: Automate Startup on Boot (Zero Manual Terminals)

Neither FreeLLMAPI's Windows installer nor LiteLLM starts automatically after a reboot. Use the automation scripts below so both run invisibly in the background whenever you log in.

### 5.1 Windows 11 Automated Background Setup

This PowerShell script reads `C:\AI-Gateway\.env`, generates hidden VBScript wrappers (so no black terminal windows pop up), and registers self-healing Windows Scheduled Tasks for both LiteLLM and FreeLLMAPI:

```powershell
#Requires -Version 5.1
param(
    [string]$EnvFilePath = "C:\AI-Gateway\.env",
    [string]$InstallDir  = "C:\AI-Gateway",
    [ValidateSet("DesktopApp", "Docker")]
    [string]$FreeLLMMode = "DesktopApp",
    [string]$DesktopExe  = "$env:LOCALAPPDATA\Programs\FreeLLMAPI\FreeLLMAPI.exe",
    [string]$FreeLLMDir  = "C:\Projects\freellmapi",
    [int]$LiteLLMPort    = 4000
)

$ErrorActionPreference = "Stop"
New-Item -ItemType Directory -Path $InstallDir -Force | Out-Null

$LiteLLMConfig = Join-Path $InstallDir "litellm_config.yaml"
$LiteLLMExe    = (Get-Command litellm -ErrorAction Stop).Source

# 1. Generate LiteLLM PowerShell Runner + Hidden VBS Wrapper
$LiteLLMRunner = Join-Path $InstallDir "run-litellm.ps1"
@"
Get-Content '$EnvFilePath' | ForEach-Object {
    `$line = `$_.Trim()
    if (`$line -and -not `$line.StartsWith('#') -and `$line.Contains('=')) {
        `$p = `$line.Split('=', 2)
        [Environment]::SetEnvironmentVariable(`$p[0].Trim(), `$p[1].Trim().Trim('"').Trim("'"), 'Process')
    }
}
Set-Location '$InstallDir'
& '$LiteLLMExe' --config '$LiteLLMConfig' --port $LiteLLMPort *>> '$InstallDir\litellm.log'
"@ | Set-Content -Path $LiteLLMRunner -Encoding UTF8

$LiteLLMVbs = Join-Path $InstallDir "launch-litellm-hidden.vbs"
@"
Set WshShell = CreateObject("WScript.Shell")
WshShell.Run "powershell.exe -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File ""$LiteLLMRunner""", 0, False
"@ | Set-Content -Path $LiteLLMVbs -Encoding ASCII

# 2. Generate FreeLLMAPI PowerShell Runner + Hidden VBS Wrapper
$FreeLLMRunner = Join-Path $InstallDir "run-freellmapi.ps1"
if ($FreeLLMMode -eq "DesktopApp") {
    "Start-Process -FilePath '$DesktopExe' -ArgumentList '--hidden'" | Set-Content -Path $FreeLLMRunner -Encoding UTF8
} else {
    "Set-Location '$FreeLLMDir'; docker compose up -d *>> '$InstallDir\freellmapi.log'" | Set-Content -Path $FreeLLMRunner -Encoding UTF8
}

$FreeLLMVbs = Join-Path $InstallDir "launch-freellmapi-hidden.vbs"
@"
Set WshShell = CreateObject("WScript.Shell")
WshShell.Run "powershell.exe -NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -File ""$FreeLLMRunner""", 0, False
"@ | Set-Content -Path $FreeLLMVbs -Encoding ASCII

# 3. Register Self-Healing Scheduled Tasks
function Register-GatewayTask {
    param([string]$Name, [string]$VbsPath, [string]$Desc)
    Unregister-ScheduledTask -TaskName $Name -Confirm:$false -ErrorAction SilentlyContinue
    $action   = New-ScheduledTaskAction -Execute "wscript.exe" -Argument "`"$VbsPath`""
    $trigger  = New-ScheduledTaskTrigger -AtLogOn -User $env:USERNAME
    $settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries `
        -ExecutionTimeLimit (New-TimeSpan -Days 0) -RestartCount 3 -RestartInterval (New-TimeSpan -Minutes 1)
    Register-ScheduledTask -TaskName $Name -Action $action -Trigger $trigger -Settings $settings -Description $Desc -Force | Out-Null
    Start-ScheduledTask -TaskName $Name
    Write-Host "[OK] Registered and started $Name" -ForegroundColor Green
}

Register-GatewayTask -Name "LiteLLM-Proxy" -VbsPath $LiteLLMVbs -Desc "LiteLLM fallback proxy"
Register-GatewayTask -Name "FreeLLMAPI-Router" -VbsPath $FreeLLMVbs -Desc "FreeLLMAPI local router"
```

### 5.2 Linux systemd User Service (For Linux, Mint, or Ubuntu)

Create `~/.config/systemd/user/litellm.service`:

```ini
[Unit]
Description=LiteLLM Fallback Proxy
After=network.target

[Service]
Type=simple
WorkingDirectory=%h/ai-gateway
EnvironmentFile=%h/ai-gateway/.env
ExecStart=%h/.local/bin/litellm --config litellm_config.yaml --port 4000
Restart=always
RestartSec=5

[Install]
WantedBy=default.target
```

Enable it immediately:

```bash
systemctl --user daemon-reload
systemctl --user enable --now litellm
```

## Step 6: One-Command CLI Switcher and Health Monitor

Add these two functions (`agy-switch` and `agy-status`) to your PowerShell `$PROFILE` (`notepad $PROFILE`) so you can toggle Antigravity between native Google quota and FreeLLMAPI in one second, complete with automatic health checks and Antigravity restart.

```powershell
function Switch-Antigravity {
    [CmdletBinding()]
    param(
        [ValidateSet("Toggle", "FreeLLM", "Default")]
        [string]$Mode = "Toggle",
        [string]$FreeLLMUrl = "http://127.0.0.1:31415",
        [string]$FreeLLMKey = "freellmapi-YOUR_UNIFIED_KEY",
        [string]$DefaultModel = "auto:coding",
        [switch]$NoRestart
    )

    $agyDir = Join-Path $env:USERPROFILE ".antigravity"
    $settingsPath = Join-Path $agyDir "settings.json"
    if (-not (Test-Path $agyDir)) { New-Item -ItemType Directory -Path $agyDir -Force | Out-Null }

    $config = if (Test-Path $settingsPath) { Get-Content $settingsPath -Raw | ConvertFrom-Json } else { [PSCustomObject]@{} }

    if (-not $config.gateway) {
        $config | Add-Member -MemberType NoteProperty -Name "gateway" -Value ([PSCustomObject]@{
            enabled = $false; url = $FreeLLMUrl; apiKey = $FreeLLMKey; wireProtocol = "openai"
        })
    }
    if (-not $config.models) {
        $config | Add-Member -MemberType NoteProperty -Name "models" -Value ([PSCustomObject]@{
            defaultModelId = $DefaultModel
            list = @([PSCustomObject]@{ modelId = $DefaultModel }, [PSCustomObject]@{ modelId = "auto" })
        })
    }

    $enableGateway = switch ($Mode) {
        "FreeLLM" { $true }
        "Default" { $false }
        "Toggle"  { -not [bool]$config.gateway.enabled }
    }

    if ($enableGateway) {
        try {
            $null = Invoke-WebRequest -Uri "$($config.gateway.url)/v1/models" `
                -Headers @{ Authorization = "Bearer $($config.gateway.apiKey)" } -TimeoutSec 2 -UseBasicParsing
        } catch {
            Write-Warning "FreeLLMAPI is offline at $($config.gateway.url). Start it before switching."
            return
        }
    }

    $config.gateway.enabled = $enableGateway
    $jsonOut = $config | ConvertTo-Json -Depth 10
    [System.IO.File]::WriteAllText($settingsPath, $jsonOut, [System.Text.UTF8Encoding]::new($false))

    if ($enableGateway) {
        Write-Host "[ON]  Antigravity -> FreeLLMAPI ($($config.gateway.url) | $($config.models.defaultModelId))" -ForegroundColor Green
    } else {
        Write-Host "[OFF] Antigravity -> Built-in Google Quota (Default)" -ForegroundColor Cyan
    }

    if (-not $NoRestart) {
        $procs = Get-Process -Name "*antigravity*" -ErrorAction SilentlyContinue
        if ($procs) {
            $exe = ($procs | Where-Object { $_.Path } | Select-Object -First 1).Path
            $procs | Stop-Process -Force
            Start-Sleep -Milliseconds 800
            if ($exe -and (Test-Path $exe)) { Start-Process -FilePath $exe }
        }
    }
}

function Get-AntigravityStatus {
    param(
        [string]$FreeLLMUrl = "http://127.0.0.1:31415",
        [string]$FreeLLMKey = "freellmapi-YOUR_UNIFIED_KEY",
        [string]$LiteLLMUrl = "http://127.0.0.1:4000",
        [string]$LiteLLMKey = "sk-local-litellm",
        [string]$OllamaUrl  = "http://127.0.0.1:11434"
    )

    $settingsPath = Join-Path $env:USERPROFILE ".antigravity\settings.json"
    $enabled = $false
    $model = "Built-in Gemini (Default)"

    if (Test-Path $settingsPath) {
        $cfg = Get-Content $settingsPath -Raw | ConvertFrom-Json
        if ($cfg.gateway -and $cfg.gateway.enabled -eq $true) {
            $enabled = $true
            if ($cfg.gateway.url)    { $FreeLLMUrl = $cfg.gateway.url.TrimEnd('/') }
            if ($cfg.gateway.apiKey) { $FreeLLMKey = $cfg.gateway.apiKey }
            if ($cfg.models.defaultModelId) { $model = $cfg.models.defaultModelId }
        }
    }

    Write-Host "`n=== Active Routing Mode ===" -ForegroundColor White
    if ($enabled) {
        Write-Host "[ACTIVE] FreeLLMAPI -> $FreeLLMUrl (Model: $model)" -ForegroundColor Green
    } else {
        Write-Host "[ACTIVE] Native Google Antigravity Quota" -ForegroundColor Cyan
    }

    Write-Host "`n=== Local Stack Health ===" -ForegroundColor White
    $checks = @(
        @{ Name = "Tier 2 | FreeLLMAPI"; Url = "$FreeLLMUrl/v1/models"; Key = $FreeLLMKey }
        @{ Name = "Tier 3 | LiteLLM";    Url = "$LiteLLMUrl/v1/models"; Key = $LiteLLMKey }
        @{ Name = "Tier 4 | Ollama";     Url = "$OllamaUrl/api/tags";   Key = "" }
    )
    foreach ($c in $checks) {
        try {
            $h = if ($c.Key) { @{ Authorization = "Bearer $($c.Key)" } } else { @{} }
            $r = Invoke-WebRequest -Uri $c.Url -Headers $h -TimeoutSec 2 -UseBasicParsing
            if ($r.StatusCode -eq 200) { Write-Host "[OK]   $($c.Name) -> $($c.Url)" -ForegroundColor Green }
        } catch {
            Write-Host "[DOWN] $($c.Name) -> $($c.Url)" -ForegroundColor Red
        }
    }
    Write-Host ""
}

Set-Alias -Name agy-switch -Value Switch-Antigravity
Set-Alias -Name agy-status -Value Get-AntigravityStatus
```

## Troubleshooting Guide: Every Common Failure and Fix

| Symptom or Error | Root Cause | Exact Fix |
| --- | --- | --- |
| `HTTP 429: All models exhausted` immediately on large prompts | Older proxy builds reserved the full `max_tokens` ceiling upfront, or every free model hit its per-minute request cap. | Update FreeLLMAPI to the latest release, stack multiple keys per provider, and ensure LiteLLM is registered at the bottom of your fallback chain so requests drop to Ollama instead of failing. |
| Antigravity fails to connect or returns `404 Not Found` | `/v1` or `/chat/completions` was included in `gateway.url`, resulting in `/v1/v1/chat/completions`. | Set `"url": "http://127.0.0.1:31415"` (no `/v1`) and keep `"wireProtocol": "openai"`. |
| Connection refused on `127.0.0.1:3001` | You installed the Windows Desktop App (which listens on `31415`) instead of Docker (which listens on `3001`). | Update `gateway.url` and your PowerShell functions to `http://127.0.0.1:31415`. |
| Agent hangs indefinitely mid-build | The `Dots3` model in FreeLLMAPI's default catalog frequently stalls during agentic tool loops. | Open FreeLLMAPI **Models**, search `dots`, toggle **Dots3** OFF, and click **Save changes**. |
| LiteLLM fails on first `429` without trying backup keys | `num_retries` is lower than your total number of configured keys, or `enable_pre_call_checks` is missing. | Set `enable_pre_call_checks: true` and `num_retries` to at least `(total_keys - 1)` inside `router_settings`. |
| Agent writes raw JSON tool calls into chat instead of editing files | A weak fallback model lacks function-calling support, or Ollama was configured with `ollama/` instead of `ollama_chat/`. | Restrict your `auto:coding` chain to strong tool-calling models (Gemini, Qwen 3 Coder, Llama 3.3 70B, DeepSeek V3 or R1) and use `ollama_chat/` in `litellm_config.yaml`. |
| Antigravity ignores `settings.json` changes | Windows PowerShell `Out-File -Encoding UTF8` writes a UTF-8 Byte Order Mark (BOM) that breaks strict JSON parsers, or Antigravity was not restarted. | Write `settings.json` using `[System.Text.UTF8Encoding]::new($false)` (included in `Switch-Antigravity` above) and restart Antigravity completely. |
| Requests run out long before monthly token limits | Free providers enforce strict Requests Per Minute (RPM) and Requests Per Day (RPD) caps. | Reference specific files (`@filename`) instead of whole directories, start fresh conversations (`/clear`) between tasks so giant histories are not resent every turn, and disable unused MCP servers. |

## Privacy and Security Best Practices

- **Never route confidential code through free tiers:** Many free-tier endpoints (including free tiers on OpenRouter, Google AI Studio, and experimental gateways) may log prompts and code snippets for model evaluation or training. Use your native authenticated account or local Ollama (Tier 4) when working on proprietary repositories, credentials, or sensitive documents.
- **Keep `master_key` local:** Never bind LiteLLM or FreeLLMAPI to `0.0.0.0` on an untrusted network without strong authentication. Keep both bound to `127.0.0.1` so only processes on your own machine can reach your API keys.

## References
FreeLLMAPI and Claude Code Free Setup on Windows 11
https://www.youtube.com/watch?v=WAfQJVI9_Ug
