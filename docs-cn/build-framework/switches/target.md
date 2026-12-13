---
seo_title: "Armbian 构建目标开关：BOARD、BRANCH、RELEASE"
description: "选择 Armbian 构建框架要构建什么：BOARD、内核 BRANCH（vendor、legacy、current、edge）以及 Debian 或 Ubuntu 的 RELEASE。"
---

> 译自 [docs/build-framework/switches/target.md](../../../docs/build-framework/switches/target.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 目标

构建哪块板子、哪个内核分支与哪个用户空间发布版本。设置这些可跳过交互式
对话框。

#### BOARD

`string`

手动设置板子以跳过对话框提问。该值是[去掉扩展名的板卡配置文件名](https://github.com/armbian/build/tree/main/config/boards)
——例如 `BOARD=bananapim5` 加载 `config/boards/bananapim5.conf`。板卡文件
定义了些什么见[板卡配置](../board-configuration.md)。

#### BRANCH

`string`

- `vendor`
- `legacy`
- `current`（推荐）
- `edge`

手动设置内核与 U-Boot 分支以跳过对话框提问。

!!! tip "注意"
    某些分支可能并不适用于所有设备。

#### RELEASE

`string`

受支持：

- `trixie`（Debian 13）
- `noble`（Ubuntu 24.04）
- `resolute`（Ubuntu 26.04）

社区支持：

- `bookworm`（Debian 12）
- `forky`（Debian 14）
- `sid`（Debian unstable）
- `jammy`（Ubuntu 22.04）

手动设置用户空间发布版本基以跳过对话框提问。每个发布版本在
[`config/distributions/<release>/support`](https://github.com/armbian/build/tree/main/config/distributions)
中带有自己的支持状态；那里标记为 `eos` 的版本已停止服务，不在此列出。

!!! tip "注意"
    只有稳定的和/或 LTS 的上游 Debian 或 Ubuntu 发布版本才受官方支持。
    其他版本可能能用，也可能不能。

#### IMAGE_VERSION

`string` · 默认：计算出的 `REVISION`

覆盖嵌入输出中的版本字符串：镜像文件名（`<VENDOR>_<IMAGE_VERSION>_<board>_<release>_...`）
与镜像内身份信息（`/etc/issue`、`/etc/os-release`）。留空不设则使用框架
计算出的修订号；设置它可把你自己的版本方案盖到定制构建上。