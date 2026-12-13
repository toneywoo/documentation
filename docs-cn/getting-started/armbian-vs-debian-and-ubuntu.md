---
title: Armbian 对比 Debian 与 Ubuntu
description: "单板计算机上的 Armbian、Debian 与 Ubuntu 对比：保留你熟悉的 Debian/Ubuntu 用户空间，同时获得按家族优化的内核、开箱即烧的镜像、armbian-config，以及每天在真实板子上做的硬件测试。"
---

> 译自 [docs/getting-started/armbian-vs-debian-and-ubuntu.md](../../docs/getting-started/armbian-vs-debian-and-ubuntu.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Armbian 对比 Debian 与 Ubuntu

> **Armbian 把嵌入式硬件的世界带进 Debian 与 Ubuntu** &mdash; 它们不随货给出的板子、内核、引导器与调校，叠加在你已经熟悉的用户空间之上。

**简版结论：** Armbian 不是 Debian 或 Ubuntu 的竞争者 &mdash; 它是*构建在两者之上*的，其工作是把嵌入式硬件的世界带给它们。在笔记本、服务器或云虚拟机上，你直接用 Debian 或 Ubuntu 就好。而在 **ARM 或 RISC-V 单板计算机（SBC）**上，Armbian 给你同样熟悉的 Debian 或 Ubuntu 用户空间，**外加**通用发行版为大多数板子提供的板级工程 &mdash; 优化内核、引导器、设备树、开箱即烧的镜像与调校 &mdash; 它是一个**以内核为先的发行版**：板子的内核是项目的心脏，在真实硬件上持续验证。

!!! tip "两者的长处兼得"
    可以把 Armbian 理解为**由内核空间工程师维护的 Debian 与 Ubuntu**。你保留 Debian 或 Ubuntu 和 `apt`；同时获得一流的硬件支持、开箱即用的优化，以及为 SBC 打造的工具。**你甚至可以选**每个镜像是基于 Debian 还是 Ubuntu。

## 一览

| | **Debian** | **Ubuntu** | **Armbian** |
| --- | --- | --- | --- |
| 用户空间与包管理器 | Debian、`apt` | Ubuntu、`apt` | **Debian *或* Ubuntu，`apt`** &mdash; 你来选 |
| 主要目标 | 服务器、桌面、x86 与官方 ARM 移植 | 云、桌面、x86 与认证 ARM | **SBC 优先** &mdash; [约 400 种 ARM/RISC-V 板子](https://www.armbian.com/download/)，服务器与桌面 &mdash; 另有云 UEFI [x86-64](https://www.armbian.com/uefi-x86/)/[arm64](https://www.armbian.com/uefi-arm64/) |
| 你的板子的内核 | 通用的；在 SBC 上往往没有或未经加速 | 通用的；官方镜像仅限少数板子 | **[按板子家族优化的内核](../status/package-repository.md#kernel-families)**，基于主线（`current` 跟随 Linux LTS），另有 `vendor`、`legacy` 与 `edge` 可选 |
| 无线（Wi-Fi/蓝牙）驱动 | 仅主线内核自带的 | 主线内核，外加少量 | **大量额外 out-of-tree 驱动内置于内核** &mdash; [开箱即用](../status/wifi-performance.md)，无需 DKMS |
| 引导器、设备树、板子点亮 | 自己来 | 自己来 | 为受支持板子**提供并维护**（按[支持等级](../../contribute/board-support-rules.md)） |
| 适配你这块 SBC 的镜像 | 很少现成 | 仅限部分板子 | **开箱即烧**、经压缩、[首次启动自动扩展](../index.md#主要特性) |
| 开箱即用的 SBC 调校 | 无 | 无 | **[zram 压缩日志、调校过的 I/O 调度器、DVFS、swap 调校、近乎只读的 root](../index.md#主要特性)** |
| 引导式硬件与软件配置 | 标准工具 | 标准工具 | **[armbian-config](../config/index.md)** 菜单驱动工具 |
| 持续硬件验证 | 无按板子的硬件测试 | 无按板子的硬件测试 | **[每晚自动化的机群](../status/board-tests.md)** &mdash; 在真实板子上做升级、重启、性能、DVFS 与网络测试 |
| 构建自己的定制镜像 | `debootstrap` / 自己动手 | 自己动手 | **[完整构建框架](https://github.com/armbian/build)**，混合装配，可在 Docker 下运行 |
| 冷门/被操作系统忽视的硬件 | 不支持 | 不支持 | **在没人支持的地方支持** |
| 下载分发 | 社区镜像源 | 社区镜像源 | **[全球镜像源网络](../status/mirrors.md)**，覆盖中国大陆，另有多镜像种子 |
| 费用 | 免费 | 免费（有商业版 Ubuntu Pro） | **免费** &mdash; 永远免费，人人免费 |

## 为什么在 SBC 上用 Armbian

### 保留你已经熟悉的发行版

Armbian 镜像是**精简、标准的 Debian 或 Ubuntu 用户空间**，带着大家熟悉的 `apt` 包管理器 &mdash; 没有私有基底、没有厂商锁定、不用重学。你的脚本、软件包与使用习惯原样沿用。见[主要特性](../index.md#主要特性)。

### 设计上以内核为先

Armbian 是一个**以内核为先的发行版**。通用发行版把内核当作一个可替换的软件包，只发布一个通用构建；Armbian 则把**板子的内核放在项目的中心**：大多数 SBC 没有现成的主线镜像，而存在通用内核的地方，加速单元、网络、视频或外设往往处于未启用状态。Armbian 在[许多内核家族](../status/package-repository.md#kernel-families)上**独立开发和维护内核并提供长期支持**，负责引导器、设备树与板子补丁，并让你按板子在 **vendor、current、edge 与 legacy** 分支之间切换 &mdash; 见[选择镜像](choosing-an-image.md#vendorcurrentedge-还是-legacy)。用户空间刻意保持为**原生的 Debian 或 Ubuntu**，让随硬件变化的部分 &mdash; 内核 &mdash; 恰好是 Armbian 工程师负责的部分。

### 拿来即用的无线与网络

许多 SBC 和 USB **Wi-Fi 与蓝牙**芯片不被原生 Debian 或 Ubuntu 内核支持 &mdash; 在别处你得找一个 out-of-tree 驱动，并在每次内核更新时重新编译成 DKMS 模块。Armbian **把这大批无线驱动直接构建进内核**，让它们**随每个新内核版本移植并保持对齐**，并**在真实硬件上测试**（[Wi-Fi 性能](../status/wifi-performance.md)） &mdash; 于是在别处需要手动编译驱动的适配器在这里直接可用。Armbian 还确保其内核携带**桌面级发行版的完整网络功能集** &mdash; netfilter/NAT、网桥、VLAN、IP 隧道与策略路由 &mdash; 这些常被板子厂商或精简 SBC 内核砍掉，因此 SBC 可以开箱即用地充当路由器、网关或 VPN 端点。

### 还没登录就已优化

Armbian 分发的操作系统**为 SBC 与闪存介质调校过**：镜像压缩到真实数据大小并**在首次启动时扩展占满启动介质**，`/var/log` 跑在压缩的 zram 上并定期回写，一半内存可作为压缩的 zswap，I/O 调度器与 journal 经过调校，系统几乎以只读方式运行 &mdash; **是很多板子上最快的 Linux 选择之一**。完整列表见[主要特性](../index.md#主要特性)。

### 为嵌入式打造的配置，尽在一个工具

[`armbian-config`](../config/index.md) 是一个菜单驱动工具，覆盖 SBC 用户实际会做的任务 &mdash; 内核、存储、网络、访问、本地化与一键[软件安装](../software/index.md) &mdash; 而且**每天跑单元测试**（[CI](https://github.com/armbian/configng/actions/workflows/maintenance-unit-tests.yml)）。

### 在真实硬件上持续验证

这正是 SBC 通常被落下的一环，也是 Armbian 最大的差异化之一：主流发行版对数量庞大的单板计算机长尾**不做按板子的硬件验证**。Armbian 运行一个**专用自动化测试机群**，每块板子都要过一遍**每晚流水线** &mdash; 发行版**升级**、**重启**、硬件**性能**与 **DVFS** 检查、**网络**吞吐量测试 &mdash; 并且**当前通过/失败结果实时公布**，另有真实硬件的 **[Wi-Fi 性能](../status/wifi-performance.md)** 测量。这不是 wiki 里的承诺，而是每天在真实板子上测出来的。

### 有人和规则做后盾

每个官方稳定构建都**经过充分测试**，由指名的**[按板子维护者](https://www.armbian.com/authors)**维护，遵循明确的[板卡支持规则](../../contribute/board-support-rules.md)，区分标准支持与社区维护。Armbian 镜像也是**许多第三方构建者的直接基底**。

### 从用户成长为构建者

产出官方镜像的同一套[构建框架](https://github.com/armbian/build)也供你使用：为你的板子或产品组装**配置齐全的定制镜像**，可并行、可在 Docker 下运行 &mdash; 非常适合制造商、集成商与 CI 自动化。

### 处处可下载

[全球镜像源网络](../status/mirrors.md)提供**覆盖完善，中国大陆亦然**，无论你的机群跑在哪里，镜像与更新都能送达。每个镜像还提供**同时从所有镜像源拉取的种子** &mdash; 于是下载不再受限于单台服务器的限速，而是**吃满你自己的带宽**，按你的线路允许的速度尽快完成。

### 不只是 SBC：云优化的 UEFI 镜像

Armbian 也为 **x86-64 与 arm64 构建通用 UEFI 镜像** &mdash; 同一套 Debian 或 Ubuntu 用户空间的精简、云就绪构建。我们**在自己的云上运行它们** &mdash; 包括项目在 **[netcup](https://www.netcup.de/)** 上的 x86-64 与 arm64 云服务器 &mdash; 而且它们和板子一样经过[同一套每晚硬件测试机群](../status/board-tests.md)，所以你要部署的镜像，正是项目自己依赖的镜像。

## 各自适合什么时候

- **使用 Armbian**：当你想在熟悉的 Debian 或 Ubuntu 用户空间之上，获得它的优化内核、调校、[`armbian-config`](../config/index.md) 与每日测试时：
    - **ARM 或 RISC-V 单板计算机** &mdash; 尤其是除最常见几块板子之外的任何板子。
    - **x86-64 与 arm64 机器** &mdash; 笔记本、台式机、服务器与云虚拟机，通过 Armbian 的 UEFI 镜像。同样的优化内核与调校待遇，因此在全同样的硬件上，全新安装往往**比原生 Debian 或 Ubuntu 更精简、更快** &mdash; 你的下一台笔记本也不例外。
- **直接使用 Debian 或 Ubuntu**：仅当你明确想要不带 Armbian 层的原味发行版，或需要 Armbian 没有承载的某项发行版特性时。

初次接触？接着看[入门指南](index.md)与[选择镜像](choosing-an-image.md)，或者直接去[下载页](https://www.armbian.com/download/)。