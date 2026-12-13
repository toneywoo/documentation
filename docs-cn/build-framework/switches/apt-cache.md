---
seo_title: "Armbian 构建的 apt 缓存开关"
description: "用软件包缓存加速重复的 Armbian 构建：apt-cacher-ng、本地 .deb 缓存、apt 代理地址与 ORAS 客户端来源。"
---

> 译自 [docs/build-framework/switches/apt-cache.md](../../../docs/build-framework/switches/apt-cache.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# Apt

在多次构建之间缓存 Debian 与 Ubuntu 软件包，以免每次都重新下载。

#### MANAGE_ACNG

`string` · 默认：`no`

控制是否使用 `apt-cacher-ng`——它是 Debian/Ubuntu apt 仓库的缓存代理，
通过从磁盘提供已下载的软件包来加速重复构建。默认关闭。它接受单纯的
`yes`/`no`，也接受完整 URL（见下）；凡不是 `yes`、`no` 或空值的内容都
必须是有效的 `http`/`https` URL，否则构建中止。

- `yes` 在构建宿主机上设置一个自动管理的 `apt-cacher-ng` 实例。此模式
  与容器构建不兼容。
- 你也可以为自管理的 `apt-cacher-ng` 实例提供一个 URL，例如
  `"http://apt-cacher.example.com:3142"`

#### APT_PROXY_ADDR

`string` · 默认：空

外部 apt 缓存代理的地址，在 rootfs 引导与 chroot apt 操作期间经由它路由
软件包下载。**默认为空**——除非你设置它，否则不使用代理。设置之后
（且 `MANAGE_ACNG` 没有管理自己的实例时），debootstrap 与 chroot apt
操作会指向这个代理。CI runner 常导出它以复用共享的软件包缓存。受管理的
`apt-cacher-ng` 路径（`MANAGE_ACNG=yes`）在此未设置时假定标准的
`localhost:3142`。

#### APT_CACHER_NG_CACHE_DIR

`string` · 默认：`/var/cache/apt-cacher-ng`

受管理的 `apt-cacher-ng` 实例（`MANAGE_ACNG=yes`）存放其缓存软件包的文件
系统目录。默认为 `/var/cache/apt-cacher-ng`；当默认位置空间不足，或想让
缓存跨构建保存在持久存储上时，把它指向更大或更快的卷。

#### USE_LOCAL_APT_DEB_CACHE

`string` · 默认：`yes`

在 `$SRC/cache/aptcache` 下保留已下载 `.deb` 软件包的本地缓存，并跨构建
复用，使未变化的软件包不再重新抓取。默认开启，因为它能显著加速重复构建；
设 `no` 则总是下载全新软件包，代价是构建时间与带宽——构建会警告这通常
不是个好主意。

#### ORAS_REPO

`string` · 默认：`oras-project`

构建从中下载 ORAS OCI 客户端二进制的 GitHub 组织；ORAS 是用于推送和拉取
OCI 缓存构件的工具。默认为 `oras-project`，即上游 releases；覆盖它可从
fork 或镜像拉取二进制。对于没有官方上游二进制的架构（如 loong64），构建
已经会自动切换此项，所以你很少需要手动设置。