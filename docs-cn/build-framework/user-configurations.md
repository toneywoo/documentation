---
seo_title: "Armbian userpatches：自定义补丁与配置文件"
description: "用 userpatches 定制 Armbian 构建：添加内核、U-Boot 与 ATF 补丁、配置文件、自定义内核配置、扩展、首次启动预设与镜像脚本，无需修改核心。"
---

> 译自 [docs/build-framework/user-configurations.md](../../docs/build-framework/user-configurations.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 用户配置

所有定制构建的东西都住在 `userpatches/` 目录里，所以你永远不必编辑构建
框架本身，你的改动也能在 `git pull` 之后存活。该目录在首次运行时创建；
它的位置可以用 [`USERPATCHES_PATH`](switches/host-docker.md#userpatches_path)
开关移动。

## 配置文件

名为 `userpatches/config-<name>.conf` 的配置文件（`.conf.sh` 也可以）是一个
bash 脚本，当你运行 `./compile.sh <name>` 时在构建过程中被 source。它是
长命令线的整洁替代：每行放一个 `PARAM=value`——任何[构建开关](switches/index.md)
都行——然后用一条短命令复用它。

```bash
# userpatches/config-myboard.conf
BOARD="bananapim5"
BRANCH="current"
RELEASE="trixie"
BUILD_MINIMAL="no"
BUILD_DESKTOP="no"
```

```bash
./compile.sh myboard        # sources userpatches/config-myboard.conf
```

命令行参数仍然覆盖配置设置的内容。更高级的文件可以使用条件判断、定义
[钩子函数](extensions/hooks.md)，以及 source 其他配置文件。

## 补丁

构建先应用框架 `patch/` 树中的补丁，在其上再应用匹配的 `userpatches/`
目录中的补丁——所以你可以添加、覆盖或禁用补丁，而不用碰框架自带的那些：

| 组件 | 框架 | 你的补丁 |
|---|---|---|
| 内核 | `patch/kernel/<KERNELPATCHDIR>/` | `userpatches/kernel/<KERNELPATCHDIR>/` |
| U-Boot | `patch/u-boot/<BOOTPATCHDIR>/` | `userpatches/u-boot/<BOOTPATCHDIR>/` |
| ATF（TF-A） | `patch/atf/<ATFPATCHDIR>/` | `userpatches/atf/<ATFPATCHDIR>/` |

构建会打印它正在读取的确切目录，所以你总是知道一个补丁该放哪里：

```text
[🌱] Started patching process for [ kernel rockchip64 current ]
[🌱] Looking for user patches in [ userpatches/kernel/archive/rockchip64-6.12 ]
```

所有补丁文件必须以 `.patch` 结尾。`userpatches/` 中**同名**的文件会覆盖
框架的副本——要*替换*一个 Armbian 补丁，就把它拷贝到匹配的 `userpatches/`
目录并编辑；要*禁用*一个，就在那里创建一个同名空文件。

!!! tip "创建与刷新补丁"
    与其手工编辑 `.patch` 文件，不如使用交互式的[补丁命令](commands/advanced.md)
    —— `kernel-patch`、`uboot-patch`、`atf-patch`、`crust-patch`——它们会暂停
    构建，让你编辑源码，然后替你写出 diff；以及 `rewrite-kernel-patches` /
    `rewrite-uboot-patches`，用于针对更新的源码刷新一组现有补丁。

## 自定义内核配置

要使用你自己的内核 `.config` 构建，把它放进 `userpatches/`（或
`userpatches/config/kernel/`），并按板子所用配置的名称命名——构建会报告
它期望的名称：

```text
[🌱] Using kernel config provided by user [ userpatches/linux-rockchip64-current.config ]
```

所以对于上面的例子，你要提供 `userpatches/linux-rockchip64-current.config`。
也可以改用 [`kernel-config`](commands/basic.md) 命令交互式地编辑它。

## 家族（源码）覆盖

如果 `userpatches/config/sources/families/<LINUXFAMILY>.conf` 存在，它会
在框架家族文件之外**额外**被 source，让你能为整个 SoC 家族覆盖
内核/U-Boot 源码、分支和家族调校。构建会确认它捡到的文件：

```text
[🌱] Sourcing family configuration userpatches/config/sources/families/sunxi64.conf
```

## 扩展

自定义[构建扩展](extensions/index.md)放在 `userpatches/extensions/`；
框架在搜索它自己的 `extensions/` 目录之前先搜索那里，所以同名的用户扩展
优先。用 [`ENABLE_EXTENSIONS`](switches/image-contents.md#enable_extensions)
开关按构建启用它们。

## 首次启动预设

每个全新镜像都自带一个 `/root/.not_logged_in_yet` 标记，触发交互式首次
运行设置（root 密码、用户账户、区域设置、网络）。提供
`userpatches/firstboot.conf` 可以为无人值守的首次启动预先填好这些答案
——可用的键见[首次启动配置](../user-guide/autoconfig.md)。

## 镜像定制脚本

`userpatches/customize-image.sh`（首次运行时从模板创建）在镜像收尾前的
最后一刻、**在目标 rootfs 内的 chroot 中**运行——这是安装额外软件包、
放入文件或调校配置的场合。要添加文件，把它们放在 `userpatches/overlay/`
下；从脚本里它们以 `/tmp/overlay` 的形式可达。

即使构建宿主机是别的架构，chroot 也会执行目标架构的代码（通过
`qemu-user-static`，宿主机匹配时则原生执行——见
[`PREFER_NATIVE_ARMHF`](switches/performance.md#prefer_native_armhf)），
所以你安装的软件包和运行的命令作用于 SBC 的架构，而不是宿主机的架构。

## 分区与 rootfs 扩容

默认情况下，rootfs 分区在构建时被缩小到最小，并在首次启动时扩展以占满
整个介质（对 4 GB 及以下的卡留出约 5% 不分区，以帮助闪存控制器做磨损
均衡）。想强制指定大小，设置 [`FIXED_IMAGE_SIZE`](switches/filesystem.md#fixed_image_size)
（单位 MiB）。

首次启动的扩容由两个标记控制，你可以在 `customize-image.sh` 中创建它们：

- `touch /root/.no_rootfs_resize`——完全跳过自动扩容。
- 向 `/root/.rootfs_resize` 写入一个值——`50%` 只使用介质的一半（除非
  镜像本身已超过该值），或者像 `3887103s` 这样的绝对扇区数来设定分区
  结尾。不带 `%` 或 `s` 的值会被忽略。