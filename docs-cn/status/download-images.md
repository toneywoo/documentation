---
title: 下载镜像
seo_title: "Armbian 下载镜像：覆盖范围与异常"
description: "dl.armbian.com 上为每块板子发布的 Armbian 镜像，以及异常：过时的板子、下载源上的非标准板子、缺少镜像的受支持板子。"
---

> 译自 [docs/status/download-images.md](../../docs/status/download-images.md)｜基线 commit `ea700ac`（2026-12-15 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 下载镜像

我们对外发布下载的内容，取自权威数据源
[`armbian-images.json`](https://github.armbian.com/armbian-images.json)：各 channel 的镜像数量，以及值得处理的异常——最新下载落后于发布版本的板子、出现在按板子下载列表中的非标准板子、没有下载镜像的受支持板子，以及没有视频输出的板子的桌面镜像。

<!-- download-images:start -->

## 下载镜像报告

_来源：`https://github.armbian.com/armbian-images.json`——437 块板子共 2248 个镜像资产，生成于 2026-12-15 03:37 UTC。_

## 概览

| channel | 镜像数 | 板子数 | 版本 |
| --- | --- | --- | --- |
| Download（dl.armbian.com，按板子发布） | 969 | 184 | 4 个版本（…26.11.7） |
| Community nightly | 952 | 254 | 26.11.0-trunk.137, 26.11.0-trunk.138 |
| Appliance 镜像（kali/omv/homeassistant） | 319 | 120 | 26.11.2 |
| （孤儿——无仓库） | 8 | 2 | 26.8.14 |

当前下载发布线：**26.11.7/26.11.3**。

## 非标准板子

_`dl.armbian.com`（主要的按板子下载源）上有镜像的 `csc`/`wip`/`tvb` 板子共 **1** 块。_

| 板子 | 支持状态 | 最新版本 | 名称 |
| --- | --- | --- | --- |
| ztl-a568 | `wip` | 26.11.3 | A568 |

## 无视频输出的板子却有桌面镜像

_清单报告尚无视频输出的板子中，有 **1** 块已有桌面变体镜像。_

| 板子 | 名称 | 桌面镜像（变体·分支·渠道） |
| --- | --- | --- |
| radxa-e20c | E20C | gnome·vendor·community, kde-plasma·vendor·community |

<!-- download-images:end -->