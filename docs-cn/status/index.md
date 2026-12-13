---
title: 项目状态
seo_title: "Armbian 项目状态：板卡、下载与基础设施"
description: "Armbian 项目的实时状态：已测试板卡、Wi-Fi 性能、下载镜像、软件包仓库健康度与镜像源网络——自动再生成。"
---

> 译自 [docs/status/index.md](../../docs/status/index.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 项目状态

本部分汇集项目的**实时、自动生成**视图——我们测试的硬件状态、我们发布的镜像与软件包，以及投递它们的基础设施。与文档其余部分不同，这些页面描述*当前状态*，由定时任务刷新，而非人工撰写。

!!! info "自动生成"

    下面每一页都由权威数据源（自动化测试集群、NetBox、`armbian-images.json`、apt 索引等）再生成。数字会随时间变化；请把它们当作快照，而非承诺。

## 硬件

<div class="grid cards" markdown>

- :material-check-decagram: **[Wi-Fi 性能](wifi-performance.md)**

    来自自动化测试集群的每块板子与无线芯片实测吞吐量。

- :material-developer-board: **[已测试板卡](board-tests.md)**

    每块板子的测试结果——升级、重启、性能、DVFS 与网络——来自自动化测试集群。

- :material-database: **[数据中心板卡](boards.md)**

    测试数据中心机群——哪些板子在运行、哪些故障。

</div>

## 下载与仓库

<div class="grid cards" markdown>

- :material-server-network: **[镜像源网络](mirrors.md)**

    下载重定向器与全部活跃镜像源，以及各自提供的内容。

- :material-download: **[下载镜像](download-images.md)**

    我们为每块板子发布哪些镜像，以及异常（过时、缺失、非标准）。

- :material-package-variant: **[软件包仓库](package-repository.md)**

    `apt.armbian.com` 状态——软件包与内核版本、内核家族滞后与头文件缺口。

- :material-server: **[构建机器](build-machinery.md)**

    构建服务器——CPU 线程容量、内存、位置与 runner 数量。

</div>