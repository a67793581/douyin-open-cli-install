---
name: douyin-open-cli-install
description: 安装、登录和更新抖音开放平台 CLI（douyin-open-cli）。当用户要求安装/重装/升级 douyin-open-cli、配置渠道安装、扫码登录授权、排查命令找不到或升级失败，或需要使用抖音开放 CLI 但本机尚未安装时使用。支持 macOS、Linux、Windows（Intel/AMD 与 ARM64）。
---

# 抖音开放 CLI 安装与登录

`douyin-open-cli` 的安装器会同时安装配套 Skill（默认 `~/.agents/skills/douyin-open-cli/`，也可用 `--skills-dir` / `-SkillsDir` 指向所用 Agent 的 Skill 目录，例如 Claude Code 的 `~/.claude/skills`、Codex 的 `~/.codex/skills`）。安装完成后，子命令用法按需读取该配套 Skill。

## 0. 先检查是否已安装

```sh
command -v douyin-open-cli && douyin-open-cli --version
ls ~/.local/bin/douyin-open-cli   # 不在 PATH 时检查默认位置
```

已安装则直接跳到「扫码登录」或「更新」。

## 1. macOS / Linux 安装

```sh
tmp_dir="$(mktemp -d)"
curl --fail --location --proto '=https' --proto-redir '=https' \
  'https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/install.sh' \
  --output "$tmp_dir/install.sh" &&
sh "$tmp_dir/install.sh"
```

- 默认安装：CLI `~/.local/bin/douyin-open-cli`，Skill `~/.agents/skills/douyin-open-cli/`。
- 找不到命令时：`export PATH="$HOME/.local/bin:$PATH"`；需要永久生效则写入 shell 配置文件。
- 自定义目录：向安装脚本传 `--bin-dir`、`--skills-dir`。
- 渠道安装：见 `references/channels.md`。

## 2. Windows 安装

PowerShell 5.1 或 7，无需管理员权限或 Node.js。下载安装脚本、确认来源可信后执行：

```powershell
$installer = Join-Path $env:TEMP "douyin-open-cli-install.ps1"
Invoke-WebRequest -UseBasicParsing `
  "https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/install.ps1" `
  -OutFile $installer
powershell.exe -NoProfile -ExecutionPolicy Bypass -File $installer -AddToPath
```

- 默认安装：CLI `%LOCALAPPDATA%\douyin-open-cli\bin\douyin-open-cli.exe`，Skill `%USERPROFILE%\.agents\skills\douyin-open-cli/`。
- `-AddToPath` 只追加用户级 PATH，重新打开终端及 Agent 后生效；不传则 PATH 不变。
- 常用参数：`-SkillsDir`、`-BinDir`、`-BaseUrl`、`-ArchiveDir`、`-Force`、`-Channel`、`-ConfigDir`。
- 遵守组织脚本执行策略，被阻止时走手动 ZIP 安装，不修改组织策略。
- 完整参数说明与手动 ZIP 安装见 `references/windows.md`。

## 3. 扫码登录

```sh
douyin-open-cli auth login
```

用抖音扫码并确认授权；已有有效且满足当前权限要求的登录状态会直接复用。登录会申请本版本的全部默认权限。返回的 `qr_image_path` 是二维码 PNG，Agent 应直接展示给用户。

非阻塞流程（Agent 推荐）：

```sh
douyin-open-cli auth login --begin
# 展示返回的 qr_image_path，用户确认后执行：
douyin-open-cli auth login --complete
```

仍返回 `pending` 时，按 `retry_after_seconds` 等待后再次检查。

Windows：加入 PATH 后用 `douyin-open-cli auth login`；当前目录运行用 `& .\douyin-open-cli.exe auth login`。

## 4. 查看命令与写入操作

```sh
douyin-open-cli -h
douyin-open-cli video -h
douyin-open-cli video list -h
douyin-open-cli video list --count 10
```

写入操作需要用户确认并传入 `--yes`；可先用 `--dry-run` 预览。PowerShell 复杂 JSON 放进无 BOM 的 UTF-8 文件，用 `--data '@C:\path\request.json'` 传入，不要照搬 Bash 的 `\` 换行语法。

## 5. 更新

普通命令每 24 小时检测一次新版本（经 `open.douyin.com` 版本接口），发现新版后从发行 CDN 下载并校验，macOS/Linux 会同时更新二进制和 Skill 后用新版执行原命令，无需另行确认。`help`、版本查询、`self update --check` 不触发自动安装；离线不阻断使用；`DOUYIN_OPEN_CLI_NO_UPDATE_CHECK` 不再关闭检测。

```sh
douyin-open-cli --version
douyin-open-cli self update --check
douyin-open-cli self update
```

- macOS/Linux：`self update`；手动重装可向安装脚本传 `--force`。显式 `self update` 失败会返回错误。
- Windows：不支持 `self update`，重新下载 `install.ps1` 后执行 `powershell.exe -NoProfile -ExecutionPolicy Bypass -File $installer -Force -AddToPath`（自定义过目录则带相同 `-BinDir`、`-SkillsDir`）；手动 ZIP 安装用户重新下载 ZIP。
- 细节与失败行为见 `references/update.md`。
