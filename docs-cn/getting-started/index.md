---
title: 入门指南
seo_title: "Armbian 入门：烧写、启动与更新"
description: "在单板计算机上运行 Armbian 的分步指南：选择镜像、写入介质、首次启动与登录，然后安装到内置存储并保持更新。"
---

> 译自 [docs/getting-started/index.md](../../docs/getting-started/index.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Armbian 入门指南

开始之前，请确认你已有：

- 符合板子厂商要求的合适电源（适配器） <!-- TODO: link to power issues -->
- 一张可靠的 SD 卡——至少 Class 10、A1 等级或更好（[如何挑选](sd-cards.md)）

你还需要一台已有操作系统的机器和一个 SD 卡写入工具。我们推荐使用 **[Armbian Imager](https://imager.armbian.com/)**——Armbian 官方烧写工具。

![Armbian Imager 工作流程](../../docs/images/armbian-imager-ani.gif)

Armbian Imager 是一款**轻量级原生烧写工具**，既支持**先选择并下载 Armbian 镜像再烧写**，也支持**烧写已下载的镜像**。

!!! warning

    大多数启动与稳定性问题出在 **SD 卡**或**电源（适配器）**上，而不是板子——超过 95% 的情况如此。请使用一张优质、可靠、高速的卡，并在依赖它之前先验证。要买什么样的卡（A1/A2 详解）、哪些品牌合格、如何避开假货、如何用 F3 或 H2testw 检测卡，见[**选择 SD 卡**](sd-cards.md)。


!!! tip "新手用户"

    有些用户可能觉得跟着视频教程走更容易。

    <iframe width="607" height="342" src="https://www.youtube.com/embed/hFrdyLc4g50" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

    不过有一点要提醒：这个视频是几年前制作的。你可能会发现视频与当前站点有差异。所以拿不准时，看视频的同时也对照阅读下面的章节。


## 步骤

本指南分为若干阶段。可以按顺序逐步进行，也可以直接跳到你需要的那一步。

1. **[选择 Armbian 镜像](choosing-an-image.md)**——Debian 还是 Ubuntu、minimal、server 还是 desktop，以及选哪个内核分支。
2. **[把镜像写入介质](writing-the-image.md)**——用 Armbian Imager 写入 SD 卡，或直接写入 eMMC、UFS 或 SPI。
3. **[首次启动与登录](first-boot-and-login.md)**——上电、设置 root 密码、创建你的用户、接入网络。
4. **[登录后的第一步](first-steps.md)**——用 `armbian-config` 完成基础配置，再挑选预配置的软件。
5. **[安装到内置存储](install-to-internal-storage.md)**——`armbian-install` 把系统从 SD 卡搬走。
6. **[让 Armbian 保持最新](updating.md)**——`armbian-upgrade` 更新系统，`armbian-install` 更新引导加载器。
7. **[出了问题怎么办](troubleshooting.md)**——某一步失败时，以及如何报告真正的 bug。

从**[选择 Armbian 镜像](choosing-an-image.md)**开始。

还没有板子？你可以先在 [QEMU 里试用镜像](../../build-framework/testing-with-qemu.md)，确认能启动再烧写任何东西。