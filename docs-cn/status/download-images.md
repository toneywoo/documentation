---
title: 下载镜像
seo_title: "Armbian 下载镜像：覆盖范围与异常"
description: "dl.armbian.com 上为每块板子发布的 Armbian 镜像，以及异常：过时的板子、下载源上的非标准板子、缺少镜像的受支持板子。"
---

> 译自 [docs/status/download-images.md](../../docs/status/download-images.md)｜基线 commit `f9784730`（2027-01-02 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 下载镜像

我们对外发布下载的内容，取自权威数据源
[`armbian-images.json`](https://github.armbian.com/armbian-images.json)：各 channel 的镜像数量，以及值得处理的异常——最新下载落后于发布版本的板子、出现在按板子下载列表中的非标准板子、没有下载镜像的受支持板子，以及没有视频输出的板子的桌面镜像。

<!-- download-images:start -->

## 下载镜像报告

_来源：`https://github.armbian.com/armbian-images.json`——453 块板子共 2385 个镜像资产，生成于 2026-12-31 18:50 UTC。_

## 概览

| channel | 镜像数 | 板子数 | 版本 |
| --- | --- | --- | --- |
| Community nightly | 965 | 267 | 26.11.0-trunk.181 |
| Download（dl.armbian.com，按板子发布） | 847 | 199 | 26.11.3, 26.11.11, 26.11.12 |
| CI nightly | 431 | 194 | 27.2.0-trunk.6 |
| Appliance 镜像（kali/omv/homeassistant） | 141 | 116 | 26.11.10 |
| （孤儿——无仓库） | 1 | 1 | 26.11.13 |

当前下载发布线：**26.11.12/26.11.11/26.11.3**。

## 非标准板子

_`dl.armbian.com`（主要的按板子下载源）上有镜像的 `csc`/`wip`/`tvb` 板子共 **2** 块。_

| 板子 | 支持状态 | 最新版本 | 名称 |
| --- | --- | --- | --- |
| radxa-dragonstation | `wip` | 26.11.11 | DragonStation |
| ztl-a568 | `csc` | 26.11.3 | A568 |

## 没有视频输出的板子的桌面镜像

_清单报告没有视频输出、却已有桌面变体镜像的板子共 **7** 块。_

| 板子 | 名称 | 桌面镜像（变体·分支·渠道） |
| --- | --- | --- |
| easepi-r1 | EasePi-R1 | gnome·current·community, kde-plasma·current·community |
| hinlink-h68k | H68K | gnome·current·community, kde-plasma·current·community |
| hinlink-hnas | HNAS | gnome·current·community, kde-plasma·current·community |
| nanopi-r5c | NanoPi R5C | gnome·current·community, kde-plasma·current·community |
| nanopi-r5s | NanoPi R5S | gnome·current·community, kde-plasma·current·community |
| photonicat2 | Photonicat2 | gnome·current·community, kde-plasma·current·community |
| xiaobao-nas | xiaobao-nas | xfce·current·community |

<!-- download-images:end -->