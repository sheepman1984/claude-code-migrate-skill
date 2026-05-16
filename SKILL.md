---
name: migrate-claude-env
description: Export the user's Claude Code environment into a portable installer for migration to another machine. Trigger when user says "migrate / export / backup my Claude Code", "copy to new computer", "package my setup for a colleague", "换电脑 / 迁移环境 / 打包 / 备份 / 给同事装一套", or similar.
---

# Migrate Claude Code Environment

This skill teaches you (Claude Code) how to dynamically discover a user's actual environment and package it into a portable, one-click installer tailored to what exists — not a one-size-fits-all template.

## Core Principles

- **Discover, don't assume.** Every user has a different set of skills, npm packages, and configs. Detect what's actually there first.
- **Report before acting.** Show the user what you found and let them confirm the scope before you package anything.
- **Adapt the installer to the content.** A user with 5 skills gets a lightweight script. A user with 200 skills gets a different one. The installer reflects reality.

---

## Phase 1 — Discover & Confirm

### 1.1 Discovery

Run these detection commands and report results to the user:

```bash
# How many skills exist and total size
echo "=== Skills ===" && ls ~/.claude/skills/ 2>/dev/null && echo "Count: $(ls ~/.claude/skills/ 2>/dev/null | wc -l)" && echo "Size: $(du -sh ~/.claude/skills/ 2>/dev/null | cut -f1)"

# What npm global packages are Claude-related
echo "=== Claude-related npm packages ===" && npm list -g --depth=0 2>/dev/null | grep -iE "claude|ccsc|cc-|codex|agent" || echo "(none)"

# Which config files exist and their sizes
echo "=== Config files ===" && ls -lh ~/.claude/settings.json ~/.claude/keybindings.json ~/.claude/credentials.json 2>/dev/null || echo "(none)"

# OS and shell info
echo "=== System ===" && uname -s 2>/dev/null || echo "Windows" && echo "Node: $(node --version)" && echo "npm: $(npm --version)"
```

### 1.2 Report & Scope Selection

Present the user with a summary like:

```
I found in your environment:

  Skills:      47 skills, 12MB total
  npm packages: @anthropic-ai/claude-code, @terranc/ccsc, cc-switch-config  
  Config:      settings.json (2KB), keybindings.json (512B)
  No credentials.json found (will be skipped)

What would you like to export?
  1. Everything (skills + packages + config)
  2. Skills only
  3. Config only  
  4. Skills + config (skip npm packages)
  5. Custom — let me pick
```

Let the user choose. Do not assume "everything."

Also ask:
- "What OS is the target machine?" (Windows / macOS / Linux)
- "Where should I save the export package?" (default: Desktop on current machine)

---

## Phase 2 — Package

Based on the user's scope choice, generate the export files.

### 2.1 Package Skills (if included)

```bash
# Archive the skills directory. Package size depends on actual content.
cd ~/.claude
# Prefer tar.gz for smaller size. On Windows without tar, use zip.
tar -czf <chosen-output-dir>/claude-code-skills-pack.tar.gz skills/ 2>/dev/null || \
  zip -r <chosen-output-dir>/claude-code-skills-pack.zip skills/
```

### 2.2 Export npm Packages with Versions (if included)

Do NOT grep generically. Use the actual list from discovery:

```bash
npm list -g --depth=0 2>/dev/null | grep -oE "[@a-z][^ ]*@[0-9][^ ]*" | grep -viE "npm@|corepack@" > <chosen-output-dir>/claude-npm-packages.txt
```

This captures exact versions (e.g., `@anthropic-ai/claude-code@2.1.141`), enabling reproducible installs on the target machine.

### 2.3 Copy Config Files (if included)

```bash
# Only copy files that actually exist. Skip credentials.json (contains API keys).
for f in settings.json keybindings.json; do
  [ -f ~/.claude/$f ] && cp ~/.claude/$f <chosen-output-dir>/
done
```

### 2.4 Generate the Installer Script

Generate a platform-specific installer script based on:
- What was actually included (skills or not, packages or not, config or not)
- The target OS the user specified

Do NOT hardcode steps 1-5. Only include steps whose corresponding files exist.

**For Windows (PowerShell):**

```powershell
$ErrorActionPreference = "Stop"
$ScriptDir = Split-Path -Parent $MyInvocation.MyCommand.Path
$SkillsDir = "$env:USERPROFILE\.claude\skills"

Write-Host "=== Claude Code Environment Installer ===" -ForegroundColor Cyan
Write-Host "Generated for: <describe what this package contains>" -ForegroundColor Gray

# Check Node.js
try { node --version 2>$null } catch {
    Write-Host "Node.js not found. Installing via winget..." -ForegroundColor Yellow
    winget install OpenJS.NodeJS.LTS --accept-agreements
    $env:Path = [Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [Environment]::GetEnvironmentVariable("Path","User")
}

# Install npm packages (only if packages file exists and is non-empty)
$PkgFile = Join-Path $ScriptDir "claude-npm-packages.txt"
if ((Test-Path $PkgFile) -and ((Get-Content $PkgFile | Where-Object { $_.Trim() }).Count -gt 0)) {
    Write-Host "Installing npm packages..." -ForegroundColor Yellow
    Get-Content $PkgFile | Where-Object { $_.Trim() } | ForEach-Object { npm install -g $_.Trim() }
} else {
    Write-Host "No npm packages to install (package list empty or missing)." -ForegroundColor Gray
}

# Extract skills (only if archive exists and is non-empty)
$Archive = Join-Path $ScriptDir "claude-code-skills-pack.tar.gz"
$ArchiveZip = Join-Path $ScriptDir "claude-code-skills-pack.zip"
if (Test-Path $Archive) {
    Write-Host "Installing skills..." -ForegroundColor Yellow
    if (Test-Path $SkillsDir) {
        Write-Host "  Existing skills found at $SkillsDir. Merging (existing files preserved unless overwritten)." -ForegroundColor Gray
    } else {
        New-Item -ItemType Directory -Force $SkillsDir | Out-Null
    }
    tar -xzf $Archive -C $SkillsDir
    Write-Host "  Skills installed: $((Get-ChildItem -Directory $SkillsDir).Count)" -ForegroundColor Green
} elseif (Test-Path $ArchiveZip) {
    Write-Host "Installing skills..." -ForegroundColor Yellow
    if (-not (Test-Path $SkillsDir)) { New-Item -ItemType Directory -Force $SkillsDir | Out-Null }
    Expand-Archive -Path $ArchiveZip -DestinationPath $SkillsDir -Force
    Write-Host "  Skills installed: $((Get-ChildItem -Directory $SkillsDir).Count)" -ForegroundColor Green
} else {
    Write-Host "No skills package found — skipping." -ForegroundColor Gray
}

# Restore config (merge, don't overwrite blindly)
$ConfigFiles = @("settings.json", "keybindings.json")
foreach ($f in $ConfigFiles) {
    $src = Join-Path $ScriptDir $f
    $dst = Join-Path "$env:USERPROFILE\.claude" $f
    if (Test-Path $src) {
        if (Test-Path $dst) {
            Write-Host "  Config $f already exists on target. Skipping (preserve existing)." -ForegroundColor Yellow
        } else {
            Copy-Item $src $dst -Force
            Write-Host "  Restored config: $f" -ForegroundColor Green
        }
    }
}

Write-Host ""
Write-Host "Installation complete." -ForegroundColor Green
Write-Host "Restart your terminal and run: claude" -ForegroundColor Cyan
```

Adapt the same logic for macOS/Linux in Bash, detecting which files exist and only processing what's present.

### 2.5 Final Summary

Tell the user exactly what files were created and their sizes, e.g.:

```
Export complete. 3 files on your Desktop (total 4.2MB):

  claude-code-skills-pack.tar.gz  (4.1MB, 47 skills)
  install-claude-code.ps1         (3KB, Windows installer)
  settings.json                   (2KB)

Credential files were excluded. npm packages were not included per your choice.
```

---

## Phase 3 — Import (Target Machine)

1. Copy ALL files from the export folder to the target machine (same folder together)
2. **Windows**: Right-click `install-claude-code.ps1` -> "Run with PowerShell"
3. **macOS/Linux**: `cd <folder> && bash install-claude-code.sh`
4. If Windows blocks script execution: `powershell -ExecutionPolicy Bypass -File install-claude-code.ps1`
5. Restart terminal, run `claude`, verify with: `ls ~/.claude/skills/ | wc -l`

---

## Anti-Patterns (Do NOT Do)

- Do NOT assume a fixed number of skills or package size
- Do NOT include credentials.json in the export (contains API keys)
- Do NOT overwrite existing config on the target machine without warning
- Do NOT generate an installer with steps for things that weren't exported
- Do NOT assume the user has tar/unzip/rsync — fall back to what the OS provides
