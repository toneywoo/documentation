---
title: "Home Assistant"
seo_title: "在 Armbian 上安装 Home Assistant"
description: "在 Armbian 上安装并运行 Home Assistant——开源的 Home Assistant 家庭自动化。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/HAS001.png
category: "HomeAutomation"
comments: true
---

> 译自 [docs/software/home-assistant.md](../../docs/software/home-assistant.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Home Assistant


<!--- section image START from tools/include/images/HAS001.png --->
![Home Assistant](../../docs/images/HAS001.png){ .app-logo }
<!--- section image STOP from tools/include/images/HAS001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> <span style="background-color:#fff3bf; color:#7c4d00; padding:3px 6px; border-radius:4px; font-size:90%;">armhf</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://github.com/home-assistant/supervised-installer) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8123`


<!--- header START from tools/include/markdown/HAS001-header.md --->
Home Assistant 是一个开源智能家居平台，让你能够连接电视、风扇、摄像头、恒温器、灯光和传感器等智能家居设备。作为用户，你可以通过 Home Assistant 用户友好、统一的基于 Web 的界面构建复杂的自动化。

非常适合在任何 4 核、至少 512Mb 内存的单板计算机上运行。Armbian 的安装针对从 SD/eMMC 介质运行做过优化，但建议使用 SSD。

!!! danger "支持受限"

    Armbian 上的 supervised 安装方式未获得 [Home Assistant 项目](https://www.home-assistant.io/installation/alternative#install-home-assistant-supervised)的官方支持。此外，在未受官方支持的硬件上安装，也不在 Armbian 团队提供的支持范围之内。

    欢迎你在 [Home Assistant 社区](https://community.home-assistant.io/)反馈能在官方 Home Assistant 操作系统（HAOS）上复现的高层级应用问题。凡与单板计算机硬件相关的话题，你可以使用 [Armbian 社区论坛](https://forum.armbian.com)；但请注意，Armbian 团队不保证提供官方支持。

    尽管 Home Assistant 团队已[弃用 Supervised 安装方式](https://community.home-assistant.io/t/feedback-requested-deprecating-core-supervised-i386-armhf-armv7/880968/312)，只要自动化安装测试持续成功、所需的维护工作仍可控，Armbian 团队就会继续提供并维护它。

<!--- header STOP from tools/include/markdown/HAS001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Home Automation → Home Assistant** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://github.com/home-assistant/supervised-installer)。

~~~ custombash title="CLI install"
armbian-config --cmd HAS001
~~~


<!--- footer START from tools/include/markdown/HAS001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：在首次登录 Web 界面时设置

=== "目录"

    Armbian 上的 Home Assistant 以 supervised 方式运行在 Docker 容器中。这保证了与原生 HAOS 相同的功能。

    - 配置目录：`/armbian/haos`

=== "Armbian 的优势"

    |功能|HAOS|带 HA 的 Armbian|
    |:--|:--:|:--:|
    |自动化|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
    |仪表盘|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
    |集成|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
    |插件（Add-ons）|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
    |一键更新|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
    |备份|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
    |通用服务器|:x:|:white_check_mark:|
    |在冷门硬件上运行|:x:|:white_check_mark:|

<!--- footer STOP from tools/include/markdown/HAS001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_haos install` |
| 移除 Home Assistant | `armbian-config --api module_haos remove` |
| 清除 Home Assistant（含数据文件夹） | `armbian-config --api module_haos purge` |
| 状态 | `armbian-config --api module_haos status` |
| 帮助 | `armbian-config --api module_haos help` |

---

_Armbian [控制家用电器的家庭自动化](home-automation.md) 软件的一部分。_