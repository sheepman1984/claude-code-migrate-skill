# migrate-claude-env

One-click migration of your entire Claude Code environment to a new machine. No manual commands, no re-downloads — just discover, package, and go.

> *[中文说明](README.zh-CN.md)*

## Why This Exists

Switching computers or reinstalling your OS means losing all your Claude Code skills, npm packages, and configuration. Existing tools each solve one piece:

| Tool | Scope | Gap |
|------|-------|-----|
| `claude-config-backup` | Backs up config only | No installer script |
| `cc-migrate-session` | Session history only | Ignores skills and environment |
| `overskill` | Skills management only | No npm packages or config |
| **migrate-claude-env** | **Full environment** | Dynamic discovery + one-click installer |

## How It Works

This skill teaches Claude Code to:

1. **Discover** — Detect what's actually on your machine (skills count, npm packages, config files). No hardcoded assumptions.
2. **Ask** — Present what it found and let you choose the scope: everything / skills only / config only / custom.
3. **Package** — Zip up only what you selected. 5 skills or 200 — the package matches your reality.
4. **Generate** — Produce a platform-specific installer script that includes only the steps relevant to your export.

## Quick Start

Install the skill:

```bash
mkdir -p ~/.claude/skills/migrate-claude-env
cp SKILL.md ~/.claude/skills/migrate-claude-env/
```

Restart Claude Code, then say:

```
Export my Claude Code environment — I want to move it to a new computer
```

or

```
Package my skills and config for a colleague
```

Claude Code will load this skill, scan your environment, report what it found, and ask what you want to include before generating the package.

## What Gets Exported

| Item | Details |
|------|---------|
| Skills | All directories under `~/.claude/skills/` — count and size depend on your setup |
| npm packages | Exact version numbers (e.g., `@anthropic-ai/claude-code@2.1.141`) for reproducible installs |
| Config files | `settings.json`, `keybindings.json` (if they exist) |
| Credentials | **Never included** — `credentials.json` contains API keys, re-login on new machine |

## Supported Platforms

The installer is generated for your target OS:

- **Windows** — PowerShell script (right-click → Run)
- **macOS / Linux** — Bash script

## Example Output

```
Export complete. 3 files on your Desktop (total 4.2MB):

  claude-code-skills-pack.tar.gz  (4.1MB, 47 skills)
  install-claude-code.ps1         (3KB, Windows installer)
  settings.json                   (2KB)
```

Copy all 3 files to the new machine, run the installer, restart terminal, done.

## License

MIT
