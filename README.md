# douyin-open-cli-install

抖音开放 CLI（`douyin-open-cli`）的安装、登录与更新技能，可复制到任意支持 Agent Skills 的工具中使用。

## 目录结构

```
douyin-open-cli-install/
├── SKILL.md                  # 入口：检查 → 安装 → 登录 → 使用 → 更新
├── references/
│   ├── windows.md            # Windows 脚本安装参数与 ZIP 手动安装
│   ├── channels.md           # 渠道安装与渠道行为
│   └── update.md             # 自动升级与手动更新
└── README.md
```

## 安装这个 Skill

```sh
# Claude Code
cp -r douyin-open-cli-install ~/.claude/skills/
# Codex 或其他读取 ~/.agents/skills 的 Agent
cp -r douyin-open-cli-install ~/.agents/skills/
# 项目级（仅当前仓库生效）
cp -r douyin-open-cli-install <repo>/.claude/skills/
```

安装后开新会话即可按 `description` 自动触发，或直接说「用 douyin-open-cli-install 安装抖音开放 CLI」。

## 说明

- 本 Skill 只负责引导安装、登录和更新；安装完成后，安装器会同时装上官方配套 Skill `douyin-open-cli`（子命令参考）。
- 所有安装命令、路径与默认值来自官方安装指南；未在本 Skill 中写死版本号，均通过官方接口与 CDN 获取最新版。
