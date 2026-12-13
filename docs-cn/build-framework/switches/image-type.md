---
seo_title: "Armbian 镜像类型开关：minimal 与 desktop"
description: "选择 Armbian 镜像类型：BUILD_MINIMAL 得到纯 CLI 镜像，或 BUILD_DESKTOP 配合 DESKTOP_ENVIRONMENT 与 DESKTOP_TIER 得到桌面构建。"
---

> 译自 [docs/build-framework/switches/image-type.md](../../../docs/build-framework/switches/image-type.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 镜像

Armbian 构建三种镜像变体，用下面两个开关选择：**minimal** 纯 CLI 镜像、
**standard** CLI/服务器镜像（两个开关都不设时的默认），以及**桌面**镜像。
桌面构建还要再选安装哪个环境、随附多少应用。

#### BUILD_MINIMAL

`string`

- `yes`：构建只含必备软件包的裸命令行镜像
- `no`（默认）

产出尽可能小的镜像——没有桌面，也没有标准 CLI 镜像附带的那些额外服务器
工具——因此启动快，给你的工作负载留最多空间。适合无头设备与单应用部署，
你在其上只安装恰好所需的东西。**与 `BUILD_DESKTOP=yes` 不兼容**；两个
开关都留 `no` 时改为构建标准 CLI/服务器镜像。

#### BUILD_DESKTOP

`string`

- `yes`：构建图形桌面镜像
- `no`（默认）

在基础系统之上添加完整的图形桌面。设置之后，用
[`DESKTOP_ENVIRONMENT`](#desktop_environment) 选择桌面，用
[`DESKTOP_TIER`](#desktop_tier) 决定它捆绑多少软件；交互模式下构建会对
两者都提问。与 `BUILD_MINIMAL=yes` 互斥。

#### DESKTOP_ENVIRONMENT

`string`

`BUILD_DESKTOP=yes` 时安装哪个桌面环境——例如 `xfce`、`gnome`、
`kde-plasma`、`mate` 或 `cinnamon`。在命令行上设置它会跳过交互式提问。
可用环境的列表由 [armbian-config](../../config/desktops.md) 按发布版本
定义，所以并非每个桌面都会在每种板子与发布版本的组合上提供。

#### DESKTOP_TIER

`string`

- `minimal`：桌面环境本身，几乎没有额外应用
- `mid`：桌面加一套常见的日常应用——浏览器、文件管理器、媒体与工具
  （交互式默认）
- `full`：桌面加完整的捆绑应用集合，包括较重的办公与生产力应用

控制随桌面预装多少软件，让你用镜像大小换取开箱即用的便利。

#### TUNING_PROFILE

`string` · 默认：桌面镜像为 `desktop`，其余为 `sbc`

- `sbc`：SD 卡或 eMMC 启动。最小化写入以延长闪存寿命。
- `balanced`：发行版默认值
- `desktop`：交互式使用。保持 UI 响应流畅。
- `builder`：SSD/NVMe 上的编译或 CI 宿主机
- `nas`：带大块流式写入的文件服务器
- `none`：不应用任何调校配置

镜像在首次启动时应用的 [armbian-config 调校配置](../../config/storage.md#tuning-profile)。
该配置设定 swappiness、dirty 限制、回写间隔、ext4 commit 间隔以及 CPU
能源偏好。之后可用 `armbian-config` 更改。