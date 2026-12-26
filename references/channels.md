# 渠道安装

投放渠道安装入口使用同一套校验和事务安装流程，只需把 URL 换成渠道路径。

```sh
# 将 aihsx 替换为 aihsx、kaka、zhendi、kpznx 或 syhcb
channel=aihsx
tmp_dir="$(mktemp -d)"
curl --fail --location --proto '=https' --proto-redir '=https' \
  "https://lf-aihub.douyinpic.com/obj/developer/douyin-open-cli/channels/$channel/install.sh" \
  --output "$tmp_dir/install.sh" &&
sh "$tmp_dir/install.sh"
```

Windows 脚本安装可传 `-Channel`，例如 `-Channel kaka`。

## 渠道取值

| 值 | 渠道 |
| --- | --- |
| `aihsx` | 小红书创作者 |
| `kaka` | 兴趣卡官号 |
| `zhendi` | 兴趣卡小程序 |
| `kpznx` | 开放平台站内信 |
| `syhcb` | 商业化传播 |

## 行为与配置

- 安装器把渠道写入用户配置目录的 `douyin-open-cli/channel`（Windows 默认 `%APPDATA%\douyin-open-cli\channel`），后续普通升级保留该值。
- `DOUYIN_OPEN_CLI_CONFIG_DIR` 可指定绝对配置目录；不要在安装后随意改动，否则 CLI 无法读取之前的渠道标记。
- PC 设备 SDK 使用 `channel`。
- OpenAPI 和 Passport 账号请求每次读取一次安装渠道，同时填入 `app_channel` 和 `channel`；缺失或非法时两项均为 `cli`。
- MCS 埋点继续使用 `app_channel`。
