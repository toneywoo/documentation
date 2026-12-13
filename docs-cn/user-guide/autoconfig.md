---
seo_title: "Armbian 首次启动配置：预设密码、IP 与 Wi-Fi"
description: "在单板计算机上自动化 Armbian 首次启动：通过 .not_logged_in_yet 文件或远程配置预设 root 密码、IP 地址与 Wi-Fi。"
---

> 译自 [docs/user-guide/autoconfig.md](../../docs/user-guide/autoconfig.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 自动首次启动配置

## 从本地配置读取预设

可以在首次启动时自动配置你的设备。比如这些设置：root 密码、IP 地址、连接无线网络。

把镜像烧写到启动介质后，挂载它并向 `/root/.not_logged_in_yet` 添加一个包含你配置的文件

???+ tip
    如果更倾向这样，也可以在烧写之前挂载镜像并编辑它。

## 加载远程配置

也可以像上面那样从远程服务器加载这个配置文件，不过你**只应**包含这样一条指令：

```bash title="/root/.not_logged_in_yet"
PRESET_CONFIGURATION="http://path/to/config/file"
```

## 配置指令

- 此文件中的指令用 `key="value"` 格式指定。  
- 预设在首次启动时由控制台上的 root 自动登录应用，因此无头模式的板子无需任何人登录即可自我配置。  
- 一旦文件设置了 `PRESET_ROOT_PASSWORD` 或 `PRESET_USER_NAME`，首次登录就会**无人值守**运行：某个问题对应的指令未设置时，取默认值而不是等待回答（见下表）。只有账户细节本身（用户名、密码、真实姓名）缺失时仍会询问，所以完全无人值守的设置至少要指定 `PRESET_ROOT_PASSWORD`、`PRESET_USER_NAME`、`PRESET_USER_PASSWORD` 和 `PRESET_DEFAULT_REALNAME`。  
- 这两者都没设置时，首次登录是交互式的：把某条指令留空或注释掉，就会被问到它。  
- [Armbian Imager](https://github.com/armbian/imager) 会根据其首次启动设置替你写好这个文件。  

!!! caution
    不会对这个网络配置做任何校验，错误的设置会导致网络损坏。  
    Armbian 支持 [netplan.io](https://netplan.io)，这是首选的配置方法。  
    各种示例配置见 [netplan 指南](https://netplan.readthedocs.io/en/stable/examples/)。  
    Netplan 配置存放在 `/etc/netplan/`。  

| 配置指令 | `[default]` \| `option` | 说明： |
| :---------------------- | :-------------- | :----------- |
| `PRESET_CONFIGURATION` |  `http://path/to/config/file` |  见[加载远程配置](#加载远程配置) |
| `PRESET_NET_CHANGE_DEFAULTS` | `[0]` \| `1` | 更改默认网络设置<br>未设置时，**不会应用任何网络更改** |
| `PRESET_NET_ETHERNET_ENABLED` | `0` \| `1` | 启用以太网，启用了 WiFi 时忽略 |
| `PRESET_NET_WIFI_ENABLED` | `0` \| `1` | 启用 WiFi，**优先于以太网** |
| `PRESET_NET_WIFI_SSID` | `MySSID` | WiFi SSID |
| `PRESET_NET_WIFI_KEY` | `MyWPA-PSK` | WiFi 预共享密钥（密码），**以明文存储** |
| `PRESET_NET_WIFI_COUNTRYCODE` | `CC` | 国家代码，WiFi **必需**<br>例如 `GB`、`US`、`DE`；见 [Wikipedia/ISO_3166](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) |
| `PRESET_CONNECT_WIRELESS` | `Y` \| `n` | 回答“Connect via wireless?”，首次登录发现没有网络连接且板子有 WiFi 适配器时会问。`n` 表示跳过；无人值守运行默认 `n` |
| `PRESET_NET_USE_STATIC` | `[0]` \| `1` | 使用提供的静态 IP，默认是 DHCP<br>适用于 **`PRESET_NET_WIFI_ENABLED=1` 时的 WiFi**（以太网则保持 DHCP），否则适用于以太网。只能设一个静态地址；不能两边同时设<br>**任何**值留空都会导致配置损坏 |
| `PRESET_NET_STATIC_IP` | `xxx.xxx.xxx.xxx` | 静态 IPv4 地址，点分十进制表示法<br>必须是网关子网中的主机地址，不能是网络地址或广播地址（例如 `/24` 中不能是 `.0` 或 `.255`） |
| `PRESET_NET_STATIC_MASK` | `xxx.xxx.xxx.xxx` | 子网掩码，通常是 `255.255.255.0` |
| `PRESET_NET_STATIC_GATEWAY` | `xxx.xxx.xxx.xxx` | 默认网关地址 |
| `PRESET_NET_STATIC_DNS` | `x.x.x.x x.x.x.x` | 要使用的 DNS 服务器，用空格或逗号分隔。不确定时：<br>CloudFlare 是 `1.1.1.1 1.0.0.1`<br>Google 是 `8.8.8.8 8.8.4.4` |
| `SET_LANG_BASED_ON_LOCATION` | `Y` \| `n` | “Set user language based on your location?”；无人值守运行默认 `Y` |
| `PRESET_LOCALE` | `locale` | 区域设置，例如 `en_GB.UTF-8`、`de_DE.UTF-8`、`zh_TW.UTF-8`<br>无人值守运行未提供时，取检测到位置对应的第一个区域设置 |
| `PRESET_TIMEZONE` | `timezone` | 时区，例如 `Etc/UTC`<br>无人值守运行未提供时，使用检测到的时区；检测不到则保留镜像的时区 |
| `PRESET_KEYBOARD_LAYOUT` | `layout` | 键盘布局，xkb 名称，例如 `us`、`de`、`gb`。写入 `/etc/default/keyboard`，供控制台与 X11 使用<br>未提供时，首次登录只在本地控制台上询问。无人值守运行保留镜像的布局 |
| `PRESET_KEYBOARD_VARIANT` | `variant` | 键盘变体，xkb 名称，例如 `nodeadkeys`。仅与 `PRESET_KEYBOARD_LAYOUT` 一起使用 |
| `PRESET_ROOT_PASSWORD` | `[1234]` \| `password` | 预设 `root` 密码<br>**以明文存储**，*SSH 密钥更安全！* |
| `PRESET_ROOT_KEY` | `https://path/to/key.file` | 从该 URL 获取公钥，用于 `root` 用户<br>响应中必须包含密钥。下载错误会打印警告。首次登录继续 |
| `PRESET_DISABLE_ROOT_SSH_PASSWORD` | `yes` \| `[no]` | `yes`：`root` 只能通过密钥经 SSH 登录，除非某个 `sshd_config` `Match` 块为该客户端允许 root 密码登录。它需要 `root` 有密钥（`PRESET_ROOT_KEY`、`PRESET_USER_KEY` 或更早的密钥）：没有密钥时，`root` 保留密码登录并显示警告。只有不带选项（`from=`、`command=`）的有效密钥才算数<br>未提供时一切不变：`root` 保留经 SSH 的密码登录<br>图形与文本首次运行设置默认会设置它 |
| `PRESET_USER_NAME` | `username` | 要创建的用户名 |
| `PRESET_USER_PASSWORD` | `password` | 预设所创建用户的密码<br>**以明文存储**，*SSH 密钥更安全！* |
| `PRESET_USER_KEY` | `https://path/to/key.file` | 从该 URL 获取公钥，用于所创建的用户。它们也能打开 `root`<br>`file://` URL 也可用：首次运行设置就是这样传递查找到账户的密钥的<br>响应中必须包含密钥。下载错误会打印警告。用户会在没有密钥的情况下被创建 |
| `PRESET_DOTFILES_URL` | `https://host/user/armbian-dotfiles.git` | 带 dotfiles 的公开 git 仓库。`armbian-dotfiles init` 会克隆到 `~/.armbian-dotfiles` 并把其中的文件复制到所创建用户的家目录。需要 `git` |
| `PRESET_GIT_ACCOUNT` | `host/user` | 首次运行设置使用的 Git 账户。仅供参考 |
| `PRESET_GIT_EMAIL` | `email` | 没有 GitHub 登录时：所创建用户的 `git` `user.email`，`user.name` 取自全名。来自 dotfiles 的设置保持不变<br>首次运行设置为查找到账户时设置它：其公开邮箱，或 GitHub noreply 地址 |
| `PRESET_GIT_HOME` | | 由首次运行设置在 GitHub 登录后设置：设备的 SSH 密钥用于签名提交。选了“Push from this device”还用于推送，以及 GitHub CLI 登录。不要手动设置 |
| `PRESET_DEFAULT_REALNAME` | `Real Name` | 用于所创建用户的真实姓名 |
| `PRESET_USER_SHELL` | `shell` | 目前仅支持 `bash`（默认）或 `zsh`（`armbian-zsh`）；无人值守运行默认 `bash` |

## 配置文件示例

下面是一个示例配置，可用作模板  

```bash title="/root/.not_logged_in_yet"
#/root/.not_logged_in_yet
# Network Settings
PRESET_NET_CHANGE_DEFAULTS="1"
## Ethernet
PRESET_NET_ETHERNET_ENABLED="1"     #   Ignored due to WiFi
## WiFi
PRESET_NET_WIFI_ENABLED="1"
PRESET_NET_WIFI_SSID="MySSID"
PRESET_NET_WIFI_KEY="MyWiFiKEY"
PRESET_NET_WIFI_COUNTRYCODE="GB"
PRESET_CONNECT_WIRELESS="n"
## Static IP
PRESET_NET_USE_STATIC="1"
PRESET_NET_STATIC_IP="192.168.0.100"
PRESET_NET_STATIC_MASK="255.255.255.0"
PRESET_NET_STATIC_GATEWAY="192.168.0.1"
PRESET_NET_STATIC_DNS="8.8.8.8 8.8.4.4"

# System
SET_LANG_BASED_ON_LOCATION="y"
PRESET_LOCALE="en_US.UTF-8"
PRESET_TIMEZONE="Etc/UTC"

# Root
PRESET_ROOT_PASSWORD="RootPassword"
PRESET_ROOT_KEY=""
# "yes" needs a key in PRESET_ROOT_KEY or PRESET_USER_KEY: else root keeps password login
PRESET_DISABLE_ROOT_SSH_PASSWORD="no"

# User
PRESET_USER_NAME="armbian"
PRESET_USER_PASSWORD="UserPassword"
PRESET_USER_KEY=""
PRESET_DOTFILES_URL=""
PRESET_DEFAULT_REALNAME="Armbian user"
PRESET_USER_SHELL="bash"
```

???+ tip

    如果你想在构建时使用首次运行自动配置，[看这个 GitHub pull request](https://github.com/armbian/build/pull/6194)。

    简而言之：

    1. 用 `cp extensions/preset-firstrun.sh userpatches/extensions/` 复制模板
    2. 按你的情况编辑模板 `userpatches/extensions/preset-firstrun.sh`
    3. 构建 Armbian 镜像时使用附加参数 `ENABLE_EXTENSIONS=preset-firstrun`

## 置备脚本

`/root/provisioning.sh` 在首次成功登录后以 root 执行一次，无论手动还是自动。它用于执行最终的系统设置任务，比如安装软件包、配置系统或启用服务。

示例脚本更新软件包列表、安装 htop、设置自定义主机名。


```bash title="/root/provisioning.sh"
#!/bin/bash
set -e
echo "Provisioning started"
apt update && apt install -y htop
hostnamectl set-hostname my-device
echo "Provisioning complete"
```