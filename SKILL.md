---
name: migrate-claude-env
description: Export the user's full Claude Code environment (skills, config, npm packages) into a portable package with one-click installer for migration to a new machine. Trigger when user says "migrate / export / backup my Claude Code", "copy to new computer", "换电脑 / 迁移环境 / 打包 / 备份", or similar.
---

# Migrate Claude Code Environment

Guide the user through a two-phase process: **Export** (on the old machine) → **Import** (on the new machine).

## Phase 1 — Export (Current Machine)

### 1.1 Detect what to export

Run these commands to inventory the environment:

```bash
# Skills
ls ~/.claude/skills/ 2>/dev/null && echo "--- Skill count ---" && ls ~/.claude/skills/ | wc -l

# npm global packages
npm list -g --depth=0 2>/dev/null

# Claude Code version
claude --version 2>/dev/null

# Config files
ls -la ~/.claude/settings.json 2>/dev/null
ls -la ~/.claude/credentials.json 2>/dev/null
ls -la ~/.claude/keybindings.json 2>/dev/null
```

### 1.2 Package skills

```bash
# On any platform - create skills archive
cd ~/.claude
tar -czf ~/Desktop/claude-code-skills-pack.tar.gz skills/

# On Windows without tar: use PowerShell
# Compress-Archive -Path ~/.claude/skills -DestinationPath ~/Desktop/claude-code-skills-pack.zip
```

### 1.3 Export npm package list

```bash
npm list -g --depth=0 2>/dev/null | grep -E "@|cc-|claude" | sed 's/^[^a-zA-Z]*//' > ~/Desktop/claude-npm-packages.txt
```

### 1.4 Generate the installer script

Create a file called `install-claude-code.ps1` (Windows) or `install-claude-code.sh` (macOS/Linux) in the same output directory.

#### For Windows (PowerShell):

```powershell
# ---- Claude Code Environment Installer ----
$ErrorActionPreference = "Stop"
$ArchiveFile = Join-Path $PSScriptRoot "claude-code-skills-pack.tar.gz"
$SkillsDir = "$env:USERPROFILE\.claude\skills"

Write-Host "=== Claude Code Environment Installer ===" -ForegroundColor Cyan

# 1. Check Node.js
try { node --version } catch {
    Write-Host "Installing Node.js..." -ForegroundColor Yellow
    winget install OpenJS.NodeJS.LTS --accept-agreements
    $env:Path = [Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [Environment]::GetEnvironmentVariable("Path","User")
}

# 2. Configure npm mirror (for China users)
npm config set registry https://registry.npmmirror.com

# 3. Install npm packages
Write-Host "Installing npm packages..." -ForegroundColor Yellow
$packages = Get-Content (Join-Path $PSScriptRoot "claude-npm-packages.txt")
foreach ($pkg in $packages) {
    if ($pkg.Trim()) {
        npm install -g $pkg.Trim()
    }
}

# 4. Extract skills
Write-Host "Installing skills..." -ForegroundColor Yellow
if (Test-Path $SkillsDir) { Remove-Item -Recurse -Force $SkillsDir }
New-Item -ItemType Directory -Force $SkillsDir | Out-Null
tar -xzf $ArchiveFile -C $SkillsDir

# 5. Restore config files
$configFiles = @("settings.json", "keybindings.json")
foreach ($f in $configFiles) {
    $src = Join-Path $PSScriptRoot $f
    if (Test-Path $src) { Copy-Item $src "$env:USERPROFILE\.claude\" -Force }
}

Write-Host "Done! Restart terminal and run: claude" -ForegroundColor Green
pause
```

#### For macOS/Linux (Bash):

```bash
#!/bin/bash
set -e
SKILLS_DIR="$HOME/.claude/skills"
SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"

echo "=== Claude Code Environment Installer ==="

# 1. Check Node.js
command -v node || { echo "Install Node.js: https://nodejs.org"; exit 1; }

# 2. Install npm packages
if [ -f "$SCRIPT_DIR/claude-npm-packages.txt" ]; then
    xargs -a "$SCRIPT_DIR/claude-npm-packages.txt" -I {} npm install -g {}
fi

# 3. Extract skills
rm -rf "$SKILLS_DIR"
mkdir -p "$SKILLS_DIR"
cd "$SKILLS_DIR"
if [ -f "$SCRIPT_DIR/claude-code-skills-pack.tar.gz" ]; then
    tar -xzf "$SCRIPT_DIR/claude-code-skills-pack.tar.gz"
elif [ -f "$SCRIPT_DIR/claude-code-skills-pack.zip" ]; then
    unzip -o "$SCRIPT_DIR/claude-code-skills-pack.zip"
fi

# 4. Restore config
for f in settings.json keybindings.json; do
    [ -f "$SCRIPT_DIR/$f" ] && cp "$SCRIPT_DIR/$f" "$HOME/.claude/"
done

echo "Done! Restart terminal and run: claude"
```

### 1.5 Final output bundle

After generation, confirm this file list with the user:

```
Your migration package is ready on the Desktop:

claude-code-skills-pack.tar.gz  — Skills archive
claude-npm-packages.txt         — Package list
install-claude-code.ps1 (or .sh) — Installer
settings.json                   — Config (if exists)
keybindings.json                — Key shortcuts (if exists)
```

If config files contain API keys or tokens, **warn the user**: "The credentials.json file contains API keys and has NOT been included. You'll need to re-login on the new machine."

---

## Phase 2 — Import (New Machine)

Tell the user:

1. Copy the entire folder (all 5 files) to the new machine
2. **Windows**: Right-click `install-claude-code.ps1` → "Run with PowerShell"
3. **macOS**: Open Terminal, `cd ~/Desktop/migration && bash install-claude-code.sh`
4. If prompted about execution policy on Windows, tell them to run:
   ```powershell
   powershell -ExecutionPolicy Bypass -File install-claude-code.ps1
   ```
5. After completion, restart terminal and type `claude`

---

## Platform Detection

When generating the script, ask the user what OS the **target machine** runs. If they don't know, generate both Windows and macOS/Linux versions.

---

## Post-Migration Verification

After import, suggest the user run these checks:

```bash
claude --version              # Claude Code installed?
ls ~/.claude/skills/ | wc -l  # Skills count matches?
/find-skills                  # List skills in Claude Code
```
