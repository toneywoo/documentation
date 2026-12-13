---
seo_title: "Armbian 构建框架概览"
description: "Armbian 构建框架概览：为低资源 ARM 单板计算机构建自定义内核、引导器以及 Debian 或 Ubuntu 镜像。"
---

> 译自 [docs/build-framework/index.md](../../docs/build-framework/index.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 构建框架概览

## 它是做什么的？

- 构建自定义**内核**、**镜像**，或基于 Debian 的、为低资源硬件优化的
  Linux**发行版**，
- 包含文件系统生成、底层控制软件、内核镜像与**引导器**编译，
- 通过在不同平台间保持一致的系统标准，提供**一致的用户体验**。

![Armbian 构建框架](../../docs/images/armbianbuildframework.png)

想逐步了解一次构建中发生的一切——配置、构件缓存、rootfs 与镜像组装——
见[**构建是怎么运行的**](how-a-build-runs.md)。

## 主要优势

- 简洁，带交互式图形界面。
- 生成广为人知且维护良好的用户空间
- 复杂操作的学习曲线平缓

查看与业界领先的标准构建软件的其他相似点、优点与缺点对比。

功能 | Armbian | Yocto | Buildroot
|:--|:--|:--|:--|
| 目标 | 通用 | 嵌入式 | 嵌入式 / IOT |
| U-Boot 与内核 | 从源码编译 | 从源码编译 | 从源码编译 |
| 板级支持维护 &nbsp; | 完整 | 外部 | 外部 |
| 根文件系统 | 基于 Debian 或 Ubuntu | 自定义 | 自定义 |
| 包管理器 | APT | 任意 | 无 |
| 可配置性 | 有限 | 大 | 大 |
| Initramfs 支持 | 是 | 是 | 是 |
| 上手 | 快 | 很慢 | 慢 |
| 交叉编译 | 是 | 是 | 是 |

## 框架结构

```text
├── cache                                Work / cache directory
│   ├── aptcache                         Packages
│   ├── ccache                           C/C++ compiler
│   ├── docker                           Docker last pull
│   ├── git-bare                         Minimal Git
│   ├── git-bundles                      Full Git
│   ├── initrd                           Ram disk
│   ├── memoize                          Git status
│   ├── patch                            Kernel drivers patch
│   ├── pip                              Python
│   ├── rootfs                           Compressed userspaces
│   ├── sources                          Kernel, u-boot and other sources
│   ├── tools                            Additional tools like ORAS
│   └── utility
├── config                               Packages repository configurations
│   ├── targets.conf                     Board build target configuration
│   ├── boards                           Board configurations
│   ├── bootenv                          Initial boot loaders environments per family
│   ├── bootscripts                      Initial Boot loaders scripts per family
│   ├── cli                              CLI packages configurations per distribution
│   ├── desktop                          Desktop packages configurations per distribution
│   ├── distributions                    Distributions settings
│   ├── kernel                           Kernel build configurations per family
│   ├── sources                          Kernel and u-boot sources locations and scripts
│   ├── templates                        User configuration templates which populate userpatches
│   └── torrents                         External compiler and rootfs cache torrents
├── extensions                           Extend build system with specific functionality
├── lib                                  Main build framework libraries
│   ├── functions
│   │   ├── artifacts
│   │   ├── bsp
│   │   ├── cli
│   │   ├── compilation
│   │   ├── configuration
│   │   ├── general
│   │   ├── host
│   │   ├── image
│   │   ├── logging
│   │   ├── main
│   │   └── rootfs
│   └── tools
├── output                               Build artifact
│   └── debs                             Deb packages
│   └── images                           Bootable images - RAW or compressed
│   └── logs                             Build logs
│   └── config                           Kernel configuration export location
│   └── patch                            Created patches location
├── packages                             Support scripts, binary blobs, packages
│   ├── blobs                            Wallpapers, various configs, closed source bootloaders
│   ├── bsp-cli                          Automatically added to armbian-bsp-cli package
│   ├── bsp-desktop                      Automatically added to armbian-bsp-desktopo package
│   ├── bsp                              Scripts and configs overlay for rootfs
│   └── extras-buildpkgs                 Optional compilation and packaging engine
├── patch                                Collection of patches
│   ├── atf                              ARM trusted firmware
│   ├── kernel                           Linux kernel patches
|   |   └── family-branch                Per kernel family and branch
│   ├── misc                             Linux kernel packaging patches
│   └── u-boot                           Universal boot loader patches
|       ├── u-boot-board                 For specific board
|       └── u-boot-family                For entire kernel family
├── tools                                Tools for dealing with kernel patches and configs
└── userpatches                          User: configuration patching area
    ├── config-example.conf              User: example user config file
    ├── customize-image.sh               User: script will execute just before closing the image
    ├── atf                              User: ARM trusted firmware
    ├── extensions                       User: Extend build system with specific functionality
    ├── kernel                           User: Linux kernel per kernel family
    ├── misc                             User: various
    └── u-boot                           User: universal boot loader patches
```

---

**下一篇：**[入门](getting-started.md)

参考：[构建命令](commands/index.md)、[构建开关](switches/index.md)、[用户配置](user-configurations.md)、[扩展](extensions/index.md)。