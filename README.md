# migrate-claude-env

换电脑或重装系统时，无需手动一条条敲命令。这个 skill 自动探索你当前的 Claude Code 环境，按实际情况打包，生成对应平台的安装脚本。新电脑上拷过去运行即可。

## 与市面类似工具的区别

| 工具 | 范围 | 特点 |
|------|------|------|
| `claude-config-backup` | 仅备份配置 | 不会生成安装脚本 |
| `cc-migrate-session` | 仅迁移会话历史 | 不管 skills 和环境 |
| `overskill` | 仅管理 skills | 不同步 npm 包和配置 |
| **migrate-claude-env** | 完整环境 | 按实际环境动态打包，生成一键安装器 |

## 工作方式

这个 skill 教 Claude Code 如何：
1. **先探索** — 检测你实际装了多少 skills、哪些 npm 包、有什么配置文件
2. **请你确认** — 列出发现的内容，让你选：全部导出 / 只要 skills / 只要配置 / 自定义
3. **按需打包** — 你只有 5 个 skills 就打包 5 个，有 200 个就打包 200 个
4. **生成安装脚本** — 根据打包内容动态生成，不会包含你没选的步骤

## 安装此 Skill

```bash
mkdir -p ~/.claude/skills/migrate-claude-env
cp SKILL.md ~/.claude/skills/migrate-claude-env/
```

重启 Claude Code 后生效。

## 使用方式

在 Claude Code 中说：

```
帮我把 Claude Code 环境打包，我要迁移到新电脑
```

或

```
导出我的 skills 和配置给同事用
```

Claude Code 会自动加载此 skill，先报告你的环境概况，请你确认范围，再打包。

## 包含内容（按你的选择）

| 迁移项 | 说明 |
|--------|------|
| Skills | ~/.claude/skills/ 下的所有技能，数量和大小取决于实际 |
| npm 包 | 精确版本号，确保新机器安装的版本一致 |
| 配置文件 | settings.json、keybindings.json（如存在） |
| 凭证 | 不包含 credentials.json（含 API 密钥，需在新机重新登录） |

## 支持平台

根据目标机器生成对应脚本 — Windows（PowerShell）/ macOS（Bash）/ Linux（Bash）。

## 协议

MIT
