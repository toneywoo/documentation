---
seo_title: "Armbian 补丁与调试构建开关"
description: "Armbian 构建的开发者开关：把内核/U-Boot 补丁往返到 git、重写补丁文件、暂停以创建 ATF/crust 补丁并调试打补丁过程。"
---

> 译自 [docs/build-framework/switches/patching.md](../../../docs/build-framework/switches/patching.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 打补丁

面向开发者的开关，用于补丁往返与构建调试。大多数只在你处理框架的补丁集时
才相关——另见[用户配置](../user-configurations.md#user-provided-patches)。

#### DEBUG_PATCHING

`string` · 默认：`no`

提升 Python 打补丁工具的日志级别，让它打印它尝试的每个补丁的细节——每个
hunk 针对哪个文件，以及某个补丁应用失败的确切位置与原因。默认关闭，因为
输出嘈杂；当源码或内核升级后某个补丁应用不上、你需要看清是什么变动时再
打开。（全局的 `SHOW_DEBUG=yes` 蕴含它，所以你很少直接设置这个。）

#### PATCHES_TO_GIT

`string` · 默认：`no`

把打过补丁的内核或 U-Boot 树提交到一个工作 git 分支，把每个已应用的
`.patch` 文件变成真正的 git 提交。这是补丁往返的前半程：补丁集进入 git
后，你可以在用 `REWRITE_PATCHES` 重新生成文件之前，用常规 git 工具对提交
重排序、编辑或丢弃。你很少手动设置它——`kernel-patches-to-git` /
`uboot-patches-to-git` CLI 命令会强制开启——但它是整个往返围绕构建的开关。

#### REWRITE_PATCHES

`string` · 默认：`no`

完成 `PATCHES_TO_GIT` 开始的往返：补丁被应用并提交进 git 之后，它从那些
提交重新生成磁盘上的 `.patch` 文件，于是你在 git 里做过的任何编辑（变基到
更新的源码、修复模糊 hunk、拆分补丁）都被写回补丁集。默认关闭，因为它会
就地覆盖框架跟踪的补丁文件——只有当你打算更新它们时才启用。实际中你通过
`rewrite-kernel-patches` / `rewrite-uboot-patches` CLI 命令来使用它，它们
会替你设置。

#### REWRITE_PATCHES_NEEDING_REBASE

`string` · 默认：`no`

收窄 `REWRITE_PATCHES`，让它只重写那些已无法干净应用、不得不 rebase 的
补丁，仍然能应用的补丁原样不动。这样，当源码更新后实际只有少数补丁需要
修复时，批量重写就不会把整个补丁集重新格式化、重新打日期——并产出巨大
嘈杂的 diff。用（经 `rewrite-*-patches-needing-rebase` CLI 命令）处理常见
的维护场景：针对更新的源码刷新一组补丁。

#### CREATE_PATCHES_ATF

`string` · 默认：`no`

在 ARM Trusted Firmware（TF-A）的补丁应用完成后立刻打断其构建，让你可以
手动编辑源码树；继续时，框架对你的改动做 diff 并把它们写成一个新的 ATF
补丁。默认关闭，因为它只在固件开发期间才有意义，而且会让构建变为交互式。
通过 `atf-patch` CLI 命令触发它，而不是直接设置。注意 ATF 与 crust 仍使用
较老的 bash "userpatch" 流程，而不是上面基于 git 的往返。

#### CREATE_PATCHES_CRUST

`string` · 默认：`no`

`CREATE_PATCHES_ATF` 的 crust 对应项：它在 crust（Allwinner 电源管理协
处理器）固件构建打补丁之后暂停，让你编辑源码，恢复时把你的改动捕获为一
个新的 crust 补丁。默认关闭，理由相同——它只用于固件工作，并让构建变为
交互式。通过 `crust-patch` CLI 命令使用它。

#### FORCE_CHECK_MD5_PACKAGES

`string` · 默认：`no`

对刚构建好的 rootfs 运行 `debsums`，验证每个已安装软件包的文件仍与其
`.deb` 中记录的 md5 校验和匹配，在镜像完成前抓住损坏的下载或搞砸的安装。
该检查默认跳过，因为它给每次 rootfs 构建增加时间；即使强制开启，也只对
状态为 `supported` 的发行版运行。当你怀疑软件包损坏、或想给发布构建加一道
额外完整性检查时打开它。

#### WRITE_EXTENSIONS_METADATA

`string` · 默认：`yes`

记录构建期间每个钩子点位调用了哪些扩展，并把该元数据写出，使
`show-extensions` 等工具能准确报告运行了什么、在哪里运行。默认开启，因为
开销可忽略，且数据对调试扩展行为有用。设 `no` 可跳过——少数纯信息的辅助
命令（例如 deb 下载工具）会自动做这件事，它们运行配置机制但从不真正构建，
也用不上这些元数据。