# 更新与自升级

## 自动检测与升级

- 普通命令每 24 小时通过 `open.douyin.com` 的版本接口检测一次最新版本；发现新版后再从发行 CDN 下载并校验版本化压缩包。
- macOS/Linux：更新二进制和 Skill 后用新版执行原命令，无需另行确认。可修复的失败会刷新版本信息、重新下载并重试一次；仍失败则提示原因及手动升级方式，并由旧版继续执行原命令，不阻断使用。升级提示在 stderr，stdout 仍为业务结果。新版已开始执行后，不因业务报错回退重跑。
- Windows：暂不支持自升级，提示使用 PowerShell 安装方式更新，同时继续执行旧版命令。
- 不触发自动安装的命令：`help`、版本查询、`self update --check`；开发构建不参与检测。
- 离线不阻止业务使用；已经发现的新版本会保留供后续升级尝试。
- `DOUYIN_OPEN_CLI_NO_UPDATE_CHECK` 不再关闭检测。

## 显式更新

```sh
douyin-open-cli --version
douyin-open-cli self update --check
douyin-open-cli self update
```

显式执行 `self update` 时，升级失败仍会返回错误。

## 手动重装

- macOS/Linux：重新执行安装脚本可传 `--force`。
- Windows：重新下载最新 `install.ps1` 后执行（二进制和 Skill 一起更新）：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File $installer -Force -AddToPath
```

首次使用自定义目录时，更新也传入相同的 `-BinDir`、`-SkillsDir`。手动 ZIP 安装的用户重新下载 ZIP。
