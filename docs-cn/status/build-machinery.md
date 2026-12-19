---
title: 构建机器
seo_title: "Armbian 构建机器：构建服务器集群"
description: "Armbian 的构建机器——编译 Armbian 的构建服务器：来自 NetBox 的 CPU 线程容量、内存与位置，以及每台服务器承载的 GitHub runner 进程数。"
---

> 译自 [docs/status/build-machinery.md](../../docs/status/build-machinery.md)｜基线 commit `3f185bc1`（2026-12-19 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 构建机器

编译 Armbian 的构建服务器——它们的 CPU 线程容量、内存与位置（来自 [NetBox](https://netbox.armbian.com/)），以及每台服务器承载多少个 GitHub runner 进程（来自 [GitHub 组织](https://github.com/armbian)）。

!!! note "按需开机"

    并非所有这些算力都昼夜运转。集群中相当一部分处于**待机状态，只在有构建需求时才开机**，队列清空后再关回去——以此压低闲置能耗与成本，作为更绿色构建基础设施的一部分。一台显示很少或没有在线 runner 的服务器可能只是在睡觉，而不是坏了。

<!-- build-machinery:start -->
## 构建服务器

**20** 台服务器 · **802** 线程 · **2497** GB 内存 · **356** 个 runner（**296** 在线）。

| 服务器 | 位置 | 线程 | 内存 | Runners | 状态 |
|:-------|:---------|--------:|----:|--------:|:------:|
| `insa-trixie` | Hetzner Nuremberg | 176 | 384 GB | 39 | active |
| `ampere-1` | Armbian Datacenter | 128 | 512 GB | 64 | active |
| `kspace` | Armbian Estonia | 128 | 256 GB | 32 | active |
| `stpete` | Armbian St. Petersburg | 80 | 377 GB | 40 | active |
| `github` | GitHub | 40 | 137 GB | 20 | active |
| `rack-ryzen` | Armbian Datacenter | 32 | 125 GB | 15 | active |
| `xogium` | Armbian France | 32 | 125 GB | 12 | active |
| `geekom` | Armbian Datacenter | 20 | 62 GB | 4 | active |
| `vps8000-1` | Netcup Germany | 18 | 62 GB | 16 | active |
| `vps8000-2` | Netcup Germany | 18 | 62 GB | 16 | active |
| `cats` | Auroradev Las Vegas | 16 | 32 GB | 6 | active |
| `cats-wyoming` | Auroradev Kansas City | 16 | 64 GB | 8 | active |
| `oregon-1` | University of Oregon | 16 | 32 GB | 7 | active |
| `oregon-2` | University of Oregon | 16 | 32 GB | 7 | active |
| `stmir` | Armbian St. Petersburg | 16 | 94 GB | 12 | active |
| `minisforum-big` | Imola | 12 | 62 GB | 16 | active |
| `vps3000-1` | Netcup Germany | 12 | 24 GB | 8 | active |
| `repoassembly` | Netcup Germany | 10 | 16 GB | 26 | active |
| `werner-trixie` | Hetzner Nuremberg | 8 | 31 GB | 4 | active |
| `xogium-ryzen` | Armbian France | 8 | 8 GB | 4 | active |

<!-- build-machinery:end -->