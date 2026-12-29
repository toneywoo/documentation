---
seo_title: "Armbian：添加新的开发板或板卡家族"
description: "如何向 Armbian 构建框架添加新的开发板或板卡家族：板卡配置字段、状态后缀、家族配置，以及一个面向 ARM SBC 的完整示例。"
---

> 译自 [docs/build-framework/adding-a-board.md](../../docs/build-framework/adding-a-board.md)｜基线 commit `b37ba3dd`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 添加新的开发板或板卡家族

Armbian 用两种配置文件来描述硬件：

- **板卡配置（board config）**——每块板子一个文件，位于 [`config/boards/`](https://github.com/armbian/build/tree/main/config/boards) 之下，命名板子并将其指向一个家族、一个 U-Boot 配置和一棵设备树；
- **板卡家族配置（board family config）**——每个 SoC 家族一个文件，位于 [`config/sources/families/`](https://github.com/armbian/build/tree/main/config/sources/families) 之下，存放该家族所有板子共用的内容（内核源码、U-Boot 分支、CPU 限制、家族调校）。

板卡配置用 `BOARDFAMILY` 选择它所属的家族，构建时在运行时把两者合并。如果你的板子属于 Armbian 已经支持的某个 SoC 家族，通常只需要一个**新的板卡配置**。真正全新的 SoC 则还需要一个**新家族**。

## 板卡配置

创建 `config/boards/<board>.<status>`。文件名去掉扩展名后，就是传给构建的 `BOARD` 标识符，例如 `config/boards/bananapim5.conf` → `./compile.sh build BOARD=bananapim5`。

### 状态后缀

扩展名记录板子的支持状态（显示在登录提示符处，并被板卡选择器使用）：

| 扩展名 | 含义 |
|---|---|
| `.conf` | 标准支持——有在职维护者发布稳定镜像 |
| `.csc` | 社区支持配置——社区作品，或无在职维护者 |
| `.tvb` | 电视盒子——社区维护，与 `.csc` 同级 |
| `.wip` | 进行中——已有维护者承诺，但镜像尚不稳定 |
| `.eos` | 停止服务——不再维护 |

没有承诺维护者的新板子通常以 `.csc` 起步（点亮调试尚未完成时用 `.wip`）。各等级的要求见[板卡支持规则](../contribute/board-support-rules.md)。

### 关键字段

一份最小板卡配置设定身份信息、家族以及启动/内核指针：

```bash
# Amlogic S905X3 quad core 2-4GB RAM SoC eMMC GBE USB3 SPI
BOARD_NAME="Banana Pi M5"          # "COMPANY PRODUCT VERSION"; used for hostname/welcome text
BOARD_VENDOR="sinovoip"
BOARDFAMILY="meson-sm1"            # the family file in config/sources/families/
BOARD_MAINTAINER="igorpecovnik"    # space-separated GitHub logins (empty for unmaintained)
INTRODUCED="2021"                  # year the board reached the market
BOOTCONFIG="bananapi-m5_defconfig" # U-Boot defconfig name (see the u-boot configs/ tree)
BOOT_FDT_FILE="amlogic/meson-sm1-bananapi-m5.dtb"  # device tree, relative to the dtb dir
KERNEL_TARGET="current,edge"       # which kernel branches to build (legacy/current/edge)
KERNEL_TEST_TARGET="current"       # subset built by CI / release automation
SERIALCON="ttyAML0"                # serial console device (optionally :baud)
```

常用的附加项包括 `DESKTOP_SUPPORT`、`BOOT_LOGO`、`MODULES_BLACKLIST`、`DEFAULT_OVERLAYS`、`OVERLAY_PREFIX`、`IMAGE_PARTITION_TABLE`、`BOOTFS_TYPE`、`CPUMIN`/`CPUMAX` 以及 `PACKAGE_LIST_BOARD`。板卡文件还可以定义**钩子函数**来执行板子特定的步骤——例如 Banana Pi M5 的配置就通过 `fetch_sources_tools__…` 和 `post_uboot_custom_postprocess__…` 钩子获取 Amlogic FIP blob，并对 U-Boot 做后处理。

!!! tip "完整字段参考"
    每个板卡选项都在[板卡配置](board-configuration.md)中有文档。如果某个字段不清楚，就在框架里 grep 它：
    ```bash
    grep -r -A5 -B5 "BOOT_FDT_FILE" lib/ config/
    ```

## 板卡家族配置

如果 SoC 家族是新的，添加 `config/sources/families/<family>.conf`（它的名字就是板卡设置为 `BOARDFAMILY` 的值）。家族配置承载其所有板子共用的内容：

- 按 `BRANCH` 区分的**内核源码与分支**——`KERNELSOURCE`、`KERNELBRANCH`、`KERNEL_MAJOR_MINOR`、`KERNELPATCHDIR`、`LINUXCONFIG`。
- **U-Boot 源码与补丁目录**——`BOOTBRANCH`、`BOOTPATCHDIR`（板子可以用 `BOOTBRANCH_BOARD` / `BOOTPATCHDIR` 覆盖）。
- **架构与平台**——`ARCH`，通常还有经由 `source "${BASH_SOURCE%/*}/include/<soc>_common.inc"` 的共享 include。
- **CPU 限制与调速器（governor）**——`CPUMIN`、`CPUMAX`、`GOVERNOR`。
- **钩子函数**——例如 `family_tweaks()`、`uboot_custom_postprocess()`、`write_uboot_platform()`。

`BOARDFAMILY` → 构建时家族的映射列在 [`config/sources/README.md`](https://github.com/armbian/build/blob/main/config/sources/README.md) 中。

## 内核与 U-Boot 补丁

板子与家族特定的补丁位于 [`patch/kernel/`](https://github.com/armbian/build/tree/main/patch/kernel) 和 [`patch/u-boot/`](https://github.com/armbian/build/tree/main/patch/u-boot) 之下，目录名由家族的 `KERNELPATCHDIR` / `BOOTPATCHDIR` 指定。内核配置片段位于 `config/kernel/linux-<family>-<branch>.config`（用 `./compile.sh rewrite-kernel-config` 重新生成）。

## 提交前先测试

对你声明的每一个内核目标都做构建与启动测试：

```bash
./compile.sh build BOARD=<board> BRANCH=current
```

把镜像写入介质，确认它能通过串口和/或网络启动到登录提示符，并检查这块板子预期支持的外设。尚未准备好发布稳定镜像的点亮工作应放在 `.wip`。

## 提交

向 [armbian/build](https://github.com/armbian/build) 开一个 pull request，带上新配置（以及任何补丁）。如果你打算维护它，把 `BOARD_MAINTAINER` 设为你的 GitHub 用户名，并选择与你的承诺相匹配的[状态后缀](#状态后缀)。[板卡支持规则](../contribute/board-support-rules.md)描述了每个等级的义务。

## 延伸阅读

真正添加了板子/家族的 pull request，是"该动哪些文件"的好模板：

- [一个全新的 SoC 家族——Nexell S5P6818（NanoPC-T3+、NanoPi M3、NanoPi Fire3）](https://github.com/armbian/build/pull/10674)：一个近期的端到端示例——三份板卡配置、一个新的家族定义、启动环境与启动脚本、一份内核配置、u-boot 支持，以及完整的主线点亮补丁系列。
- [https://github.com/armbian/build/pull/3176/files](https://github.com/armbian/build/pull/3176/files)
- [https://github.com/armbian/build/pull/3138/files](https://github.com/armbian/build/pull/3138/files)
- [https://github.com/armbian/build/pull/7902/files](https://github.com/armbian/build/pull/7902/files)
- [https://github.com/armbian/build/pull/8208/files](https://github.com/armbian/build/pull/8208/files)