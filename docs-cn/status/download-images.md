---
title: 下载镜像
seo_title: "Armbian 下载镜像：覆盖范围与异常"
description: "dl.armbian.com 上为每块板子发布的 Armbian 镜像，以及异常：过时的板子、下载源上的非标准板子、缺少镜像的受支持板子。"
---

> 译自 [docs/status/download-images.md](../../docs/status/download-images.md)｜基线 commit `b37ba3dd`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 下载镜像

我们对外发布下载的内容，取自权威数据源
[`armbian-images.json`](https://github.armbian.com/armbian-images.json)：各 channel 的镜像数量，以及值得处理的异常——最新下载落后于发布版本的板子、出现在按板子下载列表中的非标准板子、没有下载镜像的受支持板子，以及没有视频输出的板子的桌面镜像。

<!-- download-images:start -->

## 下载镜像报告

_来源：`https://github.armbian.com/armbian-images.json`——452 块板子共 2495 个镜像资产，生成于 2026-12-28 17:49 UTC。_

## 概览

| channel | 镜像数 | 板子数 | 版本 |
| --- | --- | --- | --- |
| Download（dl.armbian.com，按板子发布） | 981 | 184 | 5 个版本（…26.11.10） |
| Community nightly | 965 | 267 | 26.11.0-trunk.181 |
| CI nightly | 407 | 182 | 27.2.0-trunk.2 |
| Appliance 镜像（kali/omv/homeassistant） | 141 | 116 | 26.11.10 |
| （孤儿——无仓库） | 1 | 1 | 26.11.11 |

当前下载发布线：**26.11.10/26.11.7/26.11.3**。

## 非标准板子

_`dl.armbian.com`（主要的按板子下载源）上有镜像的 `csc`/`wip`/`tvb` 板子共 **1** 块。_

| 板子 | 支持状态 | 最新版本 | 名称 |
| --- | --- | --- | --- |
| ztl-a568 | `csc` | 26.11.3 | A568 |

## 缺少下载镜像的板子

_`dl.armbian.com` 上缺席的 `conf`（标准支持）板子共 **1** 块——只有 nightly/appliance，或者哪里都没有。_

| 板子 | 名称 | 存在于 |
| --- | --- | --- |
| bananapim1plus | Banana Pi M1+ | CI |

<!-- download-images:end -->