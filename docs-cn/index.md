---
title: Armbian——面向 ARM 单板计算机的 Linux
description: "Armbian 是基于 Debian 与 Ubuntu 的精简 Linux，面向 ARM 与 RISC-V 单板计算机。这里有安装、配置与构建你自己镜像的文档。"
image: /images/armbian-logo.png
---

> 译自 [docs/index.md](../docs/index.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](INDEX.md)

# Armbian 系统

## 前言

欢迎使用 Armbian Linux 的官方文档。它是一个为单板计算机（*SBC*）高度优化的基础操作系统，外加一套内容广博的构建框架。


### 文档是怎么组织的？

侧边栏的目录与页面顶部的链接应该能让你轻松访问你感兴趣主题的文档。

如果你是 **Armbian 新手**，本篇_介绍_与[_入门_](getting-started/index.md)部分提供了关于这个项目你需要知道的一切：在哪里找到你板子的资源，以及让 Armbian 跑起来并配置好所需的全部教程。

接着是面向**高级用户**的[_高级配置_](user-guide/advanced-configuration.md)任务与工具。这一部分的主题覆盖很广：不使用 [`armbian-config`](config/index.md) 配置系统或网络、首次启动时自动配置你的设备，以及用 [`Armbian 构建框架`](build-framework/index.md)创建定制镜像。

如果读完了文档还是**需要帮助**，看看我们的[_故障排除_](user-guide/troubleshooting.md)建议。

<!-- TODO: Changelog, Relases, Model, FAQ appendixes -->


### 在哪里找到更多帮助？

如果在这里还是找不到你需要的东西，去[_Armbian 论坛_](https://forum.armbian.com/)看看吧——你的发言也能帮助我们改进这份文档。


### 怎么报告这份文档里的问题？

如果你在这些页面里碰到错误，你可以[在这里报告](https://github.com/armbian/documentation/issues)，或者按照[这些说明](https://github.com/armbian/documentation/blob/main/README.md)自己提出修正。


## Armbian 是什么？

> **Armbian 把嵌入式硬件的世界带进 Debian 与 Ubuntu** &mdash; 它们不随货给出的板子、内核、引导器与调校，叠加在你已经熟悉的用户空间之上。对比见 [Armbian 对比 Debian 与 Ubuntu](getting-started/armbian-vs-debian-and-ubuntu.md)。

Armbian 的目标是提供一个**为单板计算机高度优化的基础操作系统**。它以极其**轻量**的方式承载硬件功能，配上**耳熟能详**且有人支持的基于 Debian 的用户空间体验、一套**内容广博的构建框架**，适合**工业或家庭用途**。

Armbian 本身**不是**一个 Linux 发行版。相反，我们用 Debian GNU/Linux 与 Ubuntu Linux 作为镜像的基底，供用户下载与部署。我们为每块板子构建自己的一套优化内核，然后提供一个内容广博、可定制的框架来构建、调整与配置这些镜像。这个框架就是项目的心脏。

![Armbian 是什么](../docs/images/whatisarmbian.png)

### 主要特性

作为用户，你只需下载我们的一个镜像，部署到你的 SBC 上运行。作为高级用户、制造商或服务提供方，你可以为你的板子或产品创建配置齐全的定制镜像。

无论如何，你都会得到这些关键优势：

- 你得到一个精简而标准的、基于 **Debian** 或 **Ubuntu** 的用户空间，带着大家熟悉的 APT 包管理器
- 我们提供独立的内核开发与维护，带**长期支持**
- 我们提供一个内容广博的[构建框架](https://github.com/armbian/build)，以快速的**混合装配**组装整个操作系统，能力**近乎没有边界**
- 我们用内置的 [armbian-config](config/index.md) 工具提供高级的**硬件与操作系统配置**以及**软件安装**
- 我们独家支持别人都不支持的**冷门硬件**
- 我们以**稳定的点版本**与**滚动**方式分发升级与操作系统镜像
- 我们提供全球下载基础设施，**覆盖完善，中国大陆亦然**
- 我们提供**广博的构建基础设施**来支撑 CI 自动化
- 我们在关键硬件目标上每天做**自动化压力与升级测试**
- 我们与嵌入式 Linux 有着紧密的联系

???+ "其他值得一提的特性与性能调校"

    - 镜像高度压缩，首次启动时自动扩展、占满整个启动介质
    - 预装标准系统工具，如 BASH 或 ZSH shell
    - 可以通过串口、HDMI/VGA 或 SSH 登录
    - 定制的登录 MOTD，展示一组重要信息
    - `/var/log` 挂载为压缩设备（zram、lzo），log2ram 服务每天与关机时把日志存到磁盘
    - 一半的内存被分配/扩展为压缩的 zswap
    - `/tmp` 挂载为 `tmpfs`（可以选择性压缩）
    - 桌面镜像启用了浏览器配置文件的内存缓存
    - 优化过的 IO 调度器（查看 `/etc/init.d/armhwinfo`）
    - 启用了 journal 数据回写（`/etc/fstab`）
    - 以太网中断使用一个专用核心


### 对比

<!-- TODO: where to??? -->

与 Armbian 一起对比的有两类：

- **下游（Downstream）** &mdash; 板子或 SoC 厂商为自己的硬件发布的自家操作系统。
- **上游（Upstream）** &mdash; 主线 Linux 与 U-Boot 树，以及只发布主线版本的发行版。

Armbian 的每一条主张都链接到它的证据。另外两列说的是这两类在构造上是什么样子，凡是没有一般性结论可查的地方就写*因厂商而异*。它们不是对任何特定厂商或发行版的结论。

| | Armbian | 下游 | 上游 |
| -------- | -------- | -------- | -------- |
| 硬件维护者 | [按板子指名](https://armbian.com/authors) | 厂商，为自己的硬件 | [按子系统](https://github.com/torvalds/linux/blob/master/MAINTAINERS)，不按板子 |
| 构建框架 | [从源码构建整个操作系统](https://github.com/armbian/build) | 厂商自己的，为自己的硬件 | 内核与引导器，不是操作系统镜像 |
| 维护 | 模块化并经过评审；`armbian-config` [每天跑单元测试](https://github.com/armbian/configng/actions/workflows/maintenance-unit-tests.yml) | 因厂商而异 | 公开的邮件列表评审 |
| 用户空间 | 基于 Debian 或 Ubuntu，带 Armbian 的软件包与配置 | 厂商自己的镜像 | 原生发行版用户空间 |
| 声明支持 | 标准支持要求有指名的维护者；社区维护声明为不受积极看管 &mdash; 见[板卡支持规则](contribute/board-support-rules.md) | 因厂商而异 | 按 [`MAINTAINERS`](https://github.com/torvalds/linux/blob/master/MAINTAINERS) 条目，不按板子 |


## 支持哪些硬件？

Armbian 为许多不同的单板计算机（SBC）分发稳定镜像。但并非每个型号得到的支持与维护都一样多——可能是因为人手不足、制造商不支持等等。所以我们有一套显示每块板子支持状态的体系：

[白金支持](https://armbian.com/boards?support=platinum){ .md-button .md-button--primary }

至少有一个人在提供持续维护与支持。

[标准支持](https://armbian.com/boards?support=standard){ .md-button }

支持没有锁定，但总体仍然不错。

[社区维护](https://armbian.com/boards?support=community){ .md-button }

这一类板子的大多数镜像也能用，但 Armbian 不监控它们的状态，无法给出任何保证。

不过，*受支持/维护中*并不是一种保证。它只意味着某款 SBC 处于**很高的软件成熟度**并且有指名的维护者。由于生态系统的复杂性与配合度的缺乏，所有专门功能（比如 3D、VE、I²C……）都始终可用的可能性不大。

更多信息见[板卡支持指南](contribute/board-support-rules.md)


## 在哪里找到镜像与源码？

我们的主网站是 <https://www.armbian.com/>。它是用户的默认站点，包含带所有镜像的下载部分、每块板子支持状态的信息，以及指向我们的论坛和这份文档的链接。

项目源码托管在 [GitHub](https://github.com/armbian) 上，按各自的 Git 仓库组织。这些是开发者与参与者的资源，例如帮忙测试的用户。


## 你能怎么贡献？

如果你想为我们的项目做贡献，请阅读[协作说明](contribute/index.md)。