---
seo_title: "Armbian 构建缓存与性能开关"
description: "加速 Armbian 构建：ccache、tmpfs 工作目录、并行补丁重写、CPU 线程数，以及 arm64 宿主机上的 native-armhf 执行。"
---

> 译自 [docs/build-framework/switches/performance.md](../../../docs/build-framework/switches/performance.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 性能

用磁盘、内存或缓存换更快构建的开关。

#### CPUTHREADS

`integer`

设置每个编译阶段（内核、U-Boot、ATF、crust 等）使用的 `make -j` 并行度。
未定义时框架自动选检测到的 CPU 数的 150%（`nproc + nproc/2`），这样即使
某些作业卡在 I/O 上，核心也保持忙碌。设为有效的正整数可覆盖，例如限制
共享构建服务器的负载，或避免超额订阅的链接阶段的内存峰值。该值也会被
转发进构建容器，因此同样适用于 Docker 构建。

#### ccache

`extension` · 在命令行用 `ENABLE_EXTENSIONS=ccache` 启用，或在 userpatches
配置文件（例如 `userpatches/config-my.conf`）中用 `enable_extension "ccache"`

用 `ccache` 包装编译器，使未变化的编译单元从缓存提供而不必重编，并把
`/usr/lib/ccache` 放在 `PATH` 最前。默认关闭，因为框架已通过 git-worktree
缓存整个内核与 U-Boot 构件，通常比对象级缓存省得更多；冷缓存时额外的记账
实际上可能让全新构建更慢。只有当你反复用小的本地改动重编同一源码树、并
希望 ccache 短路未变化的文件时，才打开它。

ccache 是编译缓存后端之一，一次只能启用一个后端。
[`ccache-remote`](../extensions/ccache-remote.md) 扩展会自动启用它。
`SHOW_CCACHE=yes` 会在每次编译前后打印 ccache 配置、统计与缓存大小变化。

#### USE_CCACHE

`string` · 已弃用

不再有任何作用。改为启用 [`ccache`](#ccache) 扩展：把 userpatches 配置
文件中的 `USE_CCACHE=yes` 换成 `enable_extension "ccache"`，命令行上换成
`ENABLE_EXTENSIONS=ccache`。设置了 `USE_CCACHE=yes` 但没有该扩展的构建会
打印警告，并在没有 ccache 的情况下编译。

#### PRIVATE_CCACHE

`string`

- `yes`
- `no`（默认）

仅在启用了 [`ccache`](#ccache) 扩展时才生效；单独设置时构建忽略它并打印
警告。它改变两件事：

- **缓存目录。** 为 `yes` 时，缓存住在构建树的 `$SRC/cache/ccache`，除非
  设置了 `CCACHE_DIR`。为 `no` 时，原生构建使用 ccache 自己的默认值，即
  构建运行用户的 `~/.cache/ccache`。
- **权限。** 为 `no` 时，扩展设置 `CCACHE_UMASK=000`，缓存文件被创建为
  所有人可写；通过公共 `CCACHE_DIR` 共享一个缓存的用户必须互相信任。为
  `yes` 时，umask 留给 ccache。

Docker 构建总是把缓存放在 `$SRC/cache/ccache`，所以那里的开关只改变权限。
当构建通过 `sudo` 以 root 运行时用 `yes`：缓存于是留在构建树里，而不是
主目录。`ccache-remote` 扩展把它设为 `yes`，使原生与 Docker 构建使用同一
缓存目录。

#### CCACHE_DIR

`string` · 默认：Docker 与 `PRIVATE_CCACHE=yes` 构建时为 `$SRC/cache/ccache`

持久 ccache 存储的位置，ccache 生效时由内核与 U-Boot 编译步骤遵循。它与
`CCACHE_TEMPDIR` 不同，后者只保存临时文件、住在工作目录下（通常在 tmpfs
上）。把它指向稳定、宽敞的路径——构建树之外的位置，或 CI 中的共享卷——
让缓存跨构建、跨 worktree 重置存活，而不是被扔掉。框架只为 Docker 构建与
`PRIVATE_CCACHE=yes` 设置此路径；没有 `PRIVATE_CCACHE` 的原生 ccache 构建
使用 ccache 自己的默认值（`~/.cache/ccache`），除非你自己设置 `CCACHE_DIR`。

#### USE_TMPFS

`string`

- `yes`
- `no`（默认）

在构建工作目录上挂载 RAM 支撑的 tmpfs，使解包、打补丁与编译的折腾完全不
碰物理磁盘。这可显著加速 I/O 密集阶段，但挂载大小最高为 RAM 的 99%，所以
宿主机需要有足够的空闲内存容纳整个工作集，否则构建会空间耗尽。仅当构建
以 root 在 Linux 上运行、且不在 Dockerfile 构建内时才被遵循；在这些不受
支持的语境中该设置被静默跳过。默认关闭；在配置充裕、工作目录是瓶颈的
宿主机上启用它。

#### PREFER_NATIVE_ARMHF

`string`

- `yes`（默认）
- `no`

在内核支持 `CONFIG_COMPAT` 的 arm64 构建宿主机上，让 armhf 二进制
（rootfs/chroot、软件包安装后脚本）以原生方式全速运行，而不是经由
`qemu-user-static`。原生执行比 qemu 模拟快约 10 倍。在没有 32 位 ARM
用户空间支持的宿主机上（尤其是 Apple Silicon），框架透明地回退到 qemu。
设 `no` 可在原生 COMPAT 可用时也强制 qemu。

要构建为运行它的宿主机暴露此能力的 arm64 Armbian 内核，通过
`ENABLE_EXTENSIONS` 启用 [arm64-compat-vdso 扩展](../extensions/list.md#arm64-compat-vdso)。
相关的内核选项在 [arm64 Kconfig](https://elixir.bootlin.com/linux/latest/source/arch/arm64/Kconfig)
中有文档：

- `CONFIG_COMPAT=y`——必需；启用 32 位 EL0 支持，没有它 armhf 二进制根本
  无法运行。
- `CONFIG_COMPAT_VDSO=y`——可选但推荐；经 vDSO 为 32 位进程提供快速的
  `gettimeofday`/`clock_gettime`。

要检查给定宿主机内核自带什么：

```bash
zcat /proc/config.gz | grep -E '^CONFIG_(COMPAT|COMPAT_VDSO)='
```

原生支持 armhf 的宿主机至少会打印 `CONFIG_COMPAT=y`。如果命令什么都不
打印，或 `CONFIG_COMPAT` 未设置，宿主机内核就无法原生运行 armhf 用户空间，
构建框架无论此开关如何都会使用 qemu 模拟。

#### PARALLEL_PATCHES

`string`

- `yes`
- `no`（默认）

通过启动基于 overlayfs 的 worktree 并行处理补丁，把
`rewrite-kernel-patches` 与 `rewrite-uboot-patches` 加速到 `nproc` 级别。
跨补丁依赖（例如一个文件被两个或多个补丁触碰）会被预先检测并分组顺序
处理，以保留上下文。

#### PARALLEL_WORKERS

`integer`

- 正整数：在 `PARALLEL_PATCHES=yes` 时手动设置工作进程数。默认为自动
  计算（对 I/O 密集的 git 操作自上限 32）；手动值按给定使用，不设上限。

限制并行补丁重写器同时运行的 overlayfs worktree 数量，且仅在
`PARALLEL_PATCHES=yes` 时生效。留空不设，让框架按可用核心自动定池大小，
这在大多数机器上是正确选择。设置明确的计数以收敛并行度——例如降低 overlay
挂载带来的内存或磁盘峰值压力；负数或其他无效值会被忽略，改用自动计算。

#### ARTIFACT_IGNORE_CACHE

`string`

- `yes`
- `no`（默认）

强制构件（内核、U-Boot、rootfs 等）从源码重建，绕过本地缓存与远程 OCI
仓库——框架本可以从那里拉取现成构件。默认关闭，因为复用缓存构件正是日常
构建保持快速的原因。当你怀疑某缓存构件过期或损坏，或你更改了缓存键未捕获
的某些东西、需要确定输出是全新编译的时候，设 `yes`。