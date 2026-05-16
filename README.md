# migrate-claude-env

一键迁移 Claude Code 完整环境到新电脑。

## 有什么用

换电脑、重装系统后，不必重新安装 Claude Code、重新下载 skills、重新配置环境。这个 skill 帮你打包旧电脑上的一切，在新电脑上一键还原。

## 安装此 Skill

```bash
# 下载 SKILL.md 放到 skills 目录
mkdir -p ~/.claude/skills/migrate-claude-env
cp SKILL.md ~/.claude/skills/migrate-claude-env/
```

或者通过 gitcode/github 下载整个仓库后，将 `SKILL.md` 放入上述目录。

重启 Claude Code 后生效。

## 使用方式

在 Claude Code 中输入：

```
帮我导出 Claude Code 环境，我要迁移到新电脑
```

或

```
把我的 Claude Code 打包，同事也要用
```

Claude Code 会自动加载此 skill，引导你完成两步操作：

### 第一步：旧电脑导出
- 自动打包所有 skills
- 导出 npm 包列表
- 生成对应系统（Windows/macOS/Linux）的安装脚本

### 第二步：新电脑导入
- 复制打包文件到新电脑
- 运行安装脚本，3 分钟完成

## 包含内容

| 迁移项 | 说明 |
|--------|------|
| Skills | ~/.claude/skills/ 下所有技能文件 |
| npm 包 | Claude Code、ccsc、cc-config 等全局工具 |
| 配置文件 | settings.json、keybindings.json |
| 凭证**不包含** | credentials.json 含 API 密钥，需在新机重新登录 |

## 支持平台

- Windows（PowerShell）
- macOS / Linux（Bash）

## 协议

MIT
