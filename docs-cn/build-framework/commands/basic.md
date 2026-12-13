---
seo_title: "Armbian 基础构建命令：build、kernel、uboot"
description: "日常的 Armbian 构建命令：用 compile.sh 构建完整镜像，或只构建内核或 U-Boot 引导器。"
---

> 译自 [docs/build-framework/commands/basic.md](../../../docs/build-framework/commands/basic.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 基础命令

用于构建完整镜像、或只构建内核或 U-Boot 引导器的日常命令。

## requirements

安装构建宿主机所需的软件包与工具。在首次原生构建前运行一次。在 Docker 中
构建（默认）时容器已自带一切，所以只有裸机/WSL2 宿主机会用到它。

用法：
```bash
./compile.sh requirements
```

## build

默认命令。为选定的板子与发布版本构建完整的操作系统镜像（或视开关只构建
所请求的构件）。当你不带命令调用 `./compile.sh`、或显式调用它时，运行的
就是这个。

用法：
```bash
./compile.sh build BOARD=uefi-x86 BRANCH=current RELEASE=trixie
```

## kernel

只构建内核与设备树（如适用），并把软件包放进 `output/debs`。

用法：
```bash
./compile.sh kernel BOARD=nanopi-r5c BRANCH=edge
```

## kernel-config

自动调用内核的 `make menuconfig`（添加或移除模块或特性）

用法：
```bash
./compile.sh kernel-config BOARD=nanopi-r5c BRANCH=edge
```

## uboot

只构建 U-Boot 引导器，并把软件包放进 `output/debs`。

用法：
```bash
./compile.sh uboot BOARD=nanopi-r5c BRANCH=edge
```

## uboot-config

调用 U-Boot 的 `make menuconfig`，让你可以交互式地更改引导器配置——
对应内核侧的 `kernel-config`。

用法：
```bash
./compile.sh uboot-config BOARD=nanopi-r5c BRANCH=edge
```