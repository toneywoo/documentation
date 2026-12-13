---
seo_title: "Armbian 高级构建命令"
description: "Armbian 高级构建命令：创建与重写内核、U-Boot、ATF 与 crust 补丁，校验设备树，构建 rootfs，刷写镜像，以及检查板子与扩展钩子。"
---

> 译自 [docs/build-framework/commands/advanced.md](../../../docs/build-framework/commands/advanced.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 高级命令

构建容器管理、内核与引导器开发、板子点亮，以及发布与检查工具。

## docker

在 Armbian 的构建容器内运行一次普通构建——与默认的 `./compile.sh` 自我
重启相同，只是显式调用。在其后传递常规的构建开关。

用法：
```bash
./compile.sh docker BOARD=rockpi-4a BRANCH=current RELEASE=trixie
```

## docker-shell

把你带进 Armbian 构建容器内的交互式 shell——适合编辑源码、检查构建错误，
或手动运行单个构建步骤。

用法：
```bash
./compile.sh docker-shell BOARD=rockpi-4a BRANCH=edge RELEASE=trixie
```

## docker-purge

移除构建容器连同其命名卷与缓存的构建镜像，收回这部分磁盘空间。

用法：
```bash
./compile.sh docker-purge
```

## flash

把已构建好的镜像写入块设备（SD 卡、USB、eMMC）。指明目标设备；除非你也
指明了一个镜像，否则使用 `output/images` 中最新的镜像。

用法：
```bash
./compile.sh flash CARD_DEVICE=/dev/sdX
```

`CARD_DEVICE` 是必填的 &mdash; 运行 `lsblk` 查找设备名。

!!! danger "先检查设备名"

    `CARD_DEVICE` 上的一切都会被覆盖。指错磁盘会把它毁掉。

传递 `BOARD`、`RELEASE` 或 `BRANCH` 来收窄所选的镜像，或用 `IMAGE` 直接
指定一个文件。

写入后会把镜像回读，并对照其校验和进行验证。设置 `SKIP_VERIFY=yes` 可
跳过这一步。

## rootfs

只为选定的发布版本与架构构建根文件系统构件（压缩的用户空间缓存），
不组装完整镜像。

用法：
```bash
./compile.sh rootfs BOARD=uefi-x86 BRANCH=current RELEASE=trixie
```

## rewrite-kernel-config

自动校验内核配置变更与依赖链。在手动编辑了给定家族与分支的配置之后，
需要用它来确保配置变更能在我们的 CI 中持续生效。

用法：
```bash
./compile.sh rewrite-kernel-config BOARD=xxxxx BRANCH=current
```

## dts-check

校验 dts 文件，整体改善板子与补丁开发。

此选项针对所选板子校验 dts/dtb 文件是否符合设备树绑定（bindings），
并把校验日志输出给用户。可在添加新板子、开发或改进 dts 文件时使用。

用法：
```bash
./compile.sh dts-check BOARD=nanopi-r5c BRANCH=edge 
```

## inventory-boards

输出一份每板一行、以逗号分隔的板卡清单 CSV。

把 `TARGETS_FILE` 设为不存在的东西，于是使用 `targets-default.yaml`
（这样每个人的清单都相同，userpatched 板子除外）

用法：
```bash
./compile.sh inventory-boards
```
输出 output/info/boards-inventory.csv

## kernel-dtb

只构建 DTB，并输出完整的预处理 dts 源码

把所讨论板子的预处理 DTS 源码输出到 `output/`
还把同样的预处理 DTS 源码经 `dtc` 以输入与输出 DTS 格式跑一遍，
用于"规范化"比较

用法：
```bash
./compile.sh kernel-dtb BOARD=xxxxx BRANCH=edge
```

## kernel-patch

为内核创建补丁文件。它会暂停，让你编辑内核源码，然后从你的改动生成
补丁——`uboot-patch` 的内核对应命令（关于工作流以及补丁写到哪里的说明
见其下方条目）。

用法：
```bash
./compile.sh kernel-patch BOARD=nanopi-r5c BRANCH=edge
```

## uboot-patch

为 u-boot 创建补丁文件。

输出的补丁文件写到
**output/patch/u-boot-${LINUXFAMILY}-${[BRANCH](../switches/target.md#branch)}.patch**。
要在后续构建中使用它们，必须把它们拷贝到 patch/u-boot 目录中相应的
目录里。
见：[用户提供的补丁](../user-configurations.md#user-provided-patches)

工作树与索引中任何未提交的改动都会被提交，
以建立干净的工作树。
运行 `uboot-patch` 时最好没有未提交的改动。

如果上述输出路径上已存在补丁文件，
可以在继续工作前应用它。

当出现提示 `Press <ENTER\> after you are done editing in ${pwd}` 时，
在另一个窗口中导航到指定目录，
并进行所需的改动。
改动完成之后，
回到运行 `uboot-patch` 命令的窗口
并按 `<ENTER>`。 

随后会呈现一个补丁，用于重建引入到 u-boot 树的改动，
并出现提示 "Are you happy with this patch?"。
你可以回答
`yes` 原样接受该补丁并生成输出补丁文件，
`stop` 中止命令且不生成输出补丁文件，
或回答其他任何内容以回到循环、继续改动。

与其在运行 `uboot-patch` 的同时创建它们，
新的设备树文件应在 `patch/u-boot` 下相关的 `dt` 目录中创建，
新的 _defconfig 文件应在 `patch/u-boot` 下相关的 `configs` 目录中创建。
虽然在运行 `uboot-patch` 期间创建的话，`uboot-patch` 命令会把这些新文件
加入补丁，但这不是添加这些文件的首选方式。

## atf-patch

为 ARM Trusted Firmware（TF-A）创建补丁文件，使用与 `uboot-patch` 相同的
交互式"编辑后生成"工作流。

用法：
```bash
./compile.sh atf-patch BOARD=nanopi-r5c BRANCH=edge
```

## crust-patch

为 crust 管理处理器固件（带 AR100 协处理器的 Allwinner 板子）创建补丁
文件，使用与 `uboot-patch` 相同的交互式工作流。

用法：
```bash
./compile.sh crust-patch BOARD=orangepizero BRANCH=edge
```

## rewrite-uboot-patches

准备 git、把补丁应用到 git，再从 git 把它们重写回来
与内核相同，它对没有 mbox 的补丁做 git 考古等工作。

注意：应设置 MAINTAINER 与 MAINTAINEREMAIL。

- 也添加了 uboot-patches-to-git 别名，但我猜 rewrite 更有用。
- 为 kernel 与 uboot 重构了一个公共配置函数。

用法：
```bash
./compile.sh rewrite-uboot-patches BOARD=xxxx BRANCH=edge 
```

## rewrite-kernel-patches

准备 git、把补丁应用到 git，再从 git 把它们重写回来
与内核相同，它对没有 mbox 的补丁做 git 考古等工作。

用法：
```bash
./compile.sh rewrite-kernel-patches BOARD=xxxx BRANCH=edge 
```

## targets

生成 output/info/git_sources.json 文件，包含 URL、分支与提交哈希的组合。

为所有设备生成该文件的最简单方式是运行 `./compile.sh targets`。然后，
在发布时，我们会把 output/info/git_sources.json 文件拷贝到
config/sources/git_sources.json。文件拷贝之后，其中的哈希信息将用于为
以分支（而非标签或提交）指定的 git 仓库抓取资源。

用法：
```bash
./compile.sh targets
```

## show-extensions

列出构建源码中存在的[扩展钩子点位](../extensions/hooks.md)，可选地附上
它们的行内文档。

该列表通过静态扫描 `lib/`、`extensions/` 与 `config/` 中的
`call_extension_method` 调用点产生，因此它总是描述检出的树——包括
userpatches 添加的钩子——而无需运行构建。

不需要板卡配置，该命令不会重启进入 Docker，也不会安装宿主机依赖。

用法：

```bash
./compile.sh show-extensions
```

每行输出一个钩子名，按字母排序。

```bash
./compile.sh show-extensions SHOW_EXTENSIONS=docs
```

输出一个 Markdown 文档，包含每个钩子的文档；[扩展钩子](../extensions/hooks.md)
就是由它生成的。