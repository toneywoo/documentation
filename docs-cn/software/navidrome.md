---
title: "Navidrome"
seo_title: "在 Armbian 上安装 Navidrome"
description: "在 Armbian 上安装并运行 Navidrome——兼容 Subsonic/Airsonic 的 Navidrome 音乐服务器与流媒体器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/NAV001.png
category: "Media"
comments: true
---

> 译自 [docs/software/navidrome.md](../../docs/software/navidrome.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Navidrome


<!--- section image START from tools/include/images/NAV001.png --->
![Navidrome](../../docs/images/NAV001.png){ .app-logo }
<!--- section image STOP from tools/include/images/NAV001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://github.com/pynavidrome/navidrome/wiki) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:4533`


<!--- header START from tools/include/markdown/NAV001-header.md --->
Navidrome 是一个现代、轻量、自托管的音乐服务器与流媒体器。它设计为兼容 Subsonic 和 Airsonic API，对这些系统的用户来说是可直接替换的替代品。有了 Navidrome，你可以在任何地方使用任何兼容的 Subsonic 客户端（移动端或桌面端）串流你的个人音乐收藏。它支持多用户访问、实时更新、专辑封面，并以性能和简洁为设计核心——非常适合整理和访问大型音乐库。

<!--- header STOP from tools/include/markdown/NAV001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Media → Navidrome** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://github.com/pynavidrome/navidrome/wiki)。

~~~ custombash title="CLI install"
armbian-config --cmd NAV001
~~~


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_navidrome install` |
| 移除 Navidrome | `armbian-config --api module_navidrome remove` |
| 清除 Navidrome（含数据文件夹） | `armbian-config --api module_navidrome purge` |
| 状态 | `armbian-config --api module_navidrome status` |
| 帮助 | `armbian-config --api module_navidrome help` |

---

_Armbian [Media servers, organizers and editors](media.md) 软件板块的一部分。_