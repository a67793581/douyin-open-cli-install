# Windows 安装详解

在 Windows PowerShell 5.1 或 PowerShell 7 中下载安装脚本；查看并确认来源可信后执行。无需管理员权限或 Node.js。

## 脚本安装

```powershell
$installer = Join-Path $env:TEMP "douyin-open-cli-install.ps1"
Invoke-WebRequest -UseBasicParsing `
  "https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/install.ps1" `
  -OutFile $installer
# 确认脚本内容和来源后执行；Bypass 只作用于这个进程，不修改系统执行策略。
powershell.exe -NoProfile -ExecutionPolicy Bypass -File $installer -AddToPath
```

- 遵守组织的脚本执行策略；被策略阻止时使用下方手动安装，不修改组织策略。
- CDN 上传新版脚本后，上述地址才可用。
- 默认安装位置：CLI `%LOCALAPPDATA%\douyin-open-cli\bin\douyin-open-cli.exe`，Skill `%USERPROFILE%\.agents\skills\douyin-open-cli/`。
- `-AddToPath` 仅追加用户级 PATH；重新打开终端及 Agent 后可使用 `douyin-open-cli`。不传则 PATH 不变，可直接用完整路径执行。

## 常用参数

| 参数 | 作用 |
| --- | --- |
| `-SkillsDir` | 指定 Skill 目录，例如 Codex 专用目录 `$HOME\.codex\skills`（设置了 `CODEX_HOME` 时用该目录下的 `skills`） |
| `-BinDir` | 自定义二进制目录 |
| `-BaseUrl` | 指定 HTTPS 发行目录 |
| `-ArchiveDir` | 从本地发行目录安装 |
| `-Force` | 更新已有的安装器管理文件；不覆盖未管理的 Skill 或手动安装的可执行文件 |
| `-Channel` | 渠道安装，例如 `-Channel kaka`；默认写入 `%APPDATA%\douyin-open-cli\channel` |
| `-ConfigDir` | 指定配置目录（也可用 `DOUYIN_OPEN_CLI_CONFIG_DIR`，须为绝对路径） |

按 Agent 要求选择 Skill 目录，不另维护 Windows 版 Skill。

示例：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File $installer `
  -SkillsDir "$HOME\.codex\skills" -AddToPath
```

## ZIP 手动安装

安装脚本不可用时，在 PowerShell 下载版本化 ZIP 并校验，然后解压到一个新目录：

```powershell
$base = "https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli"
$versionResponse = Invoke-WebRequest -UseBasicParsing `
  "https://open.douyin.com/api/douyin/v1/cli/version/"
$version = ($versionResponse.Content | ConvertFrom-Json).data.latest_version.Trim()
if ($version -notmatch '^\d+\.\d+\.\d+(-[0-9A-Za-z.-]+)?(\+[0-9A-Za-z.-]+)?$') { throw "Invalid version" }
$arch = switch ([System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture.ToString()) {
  "Arm64" { "arm64" }
  "X64" { "amd64" }
  default { throw "Unsupported CPU architecture" }
}
$name = "douyin-open-cli-$version-windows-$arch.zip"
Invoke-WebRequest -UseBasicParsing "$base/$name" -OutFile $name
$manifest = (Invoke-WebRequest -UseBasicParsing "$base/SHA256SUMS-$version").Content
$entry = $manifest -split "`n" | Where-Object { $_.Trim().EndsWith("  $name") }
if (@($entry).Count -ne 1) { throw "Missing or ambiguous checksum" }
$expected = ($entry.Trim() -split '\s+')[0]
if ((Get-FileHash -Algorithm SHA256 $name).Hash -ne $expected) { throw "Checksum mismatch" }
Expand-Archive -LiteralPath $name -DestinationPath ".\douyin-open-cli-$version"
& ".\douyin-open-cli-$version\douyin-open-cli.exe" --version
```

手动安装时，将解压出的 `skills/douyin-open-cli/` 放入所用 Agent 的 Skill 目录；不要覆盖自己维护的同名 Skill。下载包和校验文件来自同一来源，校验不能独立证明来源可信。
