---
title: "OBS Studio"
seo_title: "在 Armbian 上安装 OBS Studio"
description: "在 Armbian 上安装并运行 OBS Studio——带硬件加速的 OBS Studio。可在 ARM64 与 x86 单板计算机上运行。"
category: "Media"
comments: true
---

> 译自 [docs/software/obs-studio.md](../../docs/software/obs-studio.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# OBS Studio


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://obsproject.com/)


<!--- header START from tools/include/markdown/OBS001-header.md --->
OBS Studio 提供适合各块开发板的构建版本，做法与 Jellyfin 模块相同。在开发板具备相应硬件的地方可使用硬件编码器。

- **arm64 Rockchip RK3588**（厂商内核，Debian Trixie 或 Ubuntu Resolute）：安装 `obs-studio-rockchip`，由 [obs-jfmpp](https://github.com/HeyMeco/obs-jfmpp) 基于 jellyfin-ffmpeg 构建，带 Rockchip MPP 与 RGA——*Rockchip MPP H.264/HEVC* 硬件编码器、用于 RK3588 HDMI-in 的 Rockchip HDMI Input 源、用于 MIPI CSI 传感器的 Rockchip 摄像头源，以及浏览器源。硬件编码与 HDMI 输入需要厂商内核（`/dev/mpp_service`、`/dev/rga`）；该包提供并替代发行版的 `obs-studio`，并为 MPP、RGA 和 DMA heap 设备安装一条 udev 规则。当仓库中没有 `obs-studio-rockchip` 时，改为安装发行版的 `obs-studio`，但不带这些编码器与源。
- **带 NVIDIA GPU 的 x86**：发行版的 `obs-studio`，运行时使用 *NVENC*（需要专有 NVIDIA 驱动）。
- **x86 Intel/AMD**：发行版的 `obs-studio`，通过 `/dev/dri` 使用 *VAAPI*。
- **amd64/arm64 上的其他一切情况**：发行版的 `obs-studio`，使用 *x264* 软件编码。

菜单项出现在 amd64 与 arm64 上。安装过程会先刷新软件包列表，然后报告所装的软件包与可用的加速方式。在 OBS Settings → Output 中选择硬件编码器；已有的配置文件会保留其编码器。

<!--- header STOP from tools/include/markdown/OBS001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Media → OBS Studio** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://obsproject.com/)。

~~~ custombash title="CLI install"
armbian-config --cmd OBS001
~~~


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_obs install` |
| 移除 OBS Studio | `armbian-config --api module_obs remove` |
| 状态 | `armbian-config --api module_obs status` |
| 支持情况 | `armbian-config --api module_obs supported` |
| 帮助 | `armbian-config --api module_obs help` |

---

_Armbian [Media servers, organizers and editors](media.md) 软件板块的一部分。_