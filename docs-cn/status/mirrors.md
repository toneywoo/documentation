---
title: 镜像源
seo_title: "Armbian 镜像源：镜像源网络与重定向器"
description: "Armbian 镜像源网络：重定向器将每次下载路由到最快、最近的镜像源。查看全部活跃镜像源及系统工作原理。"
---

> 译自 [docs/status/mirrors.md](../../docs/status/mirrors.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 镜像源

[Armbian 镜像源系统](https://github.com/armbian/armbian-router)高效分发文件，按地理邻近度与服务器健康状况把每位用户路由到最佳可用服务器。
从下表挑一个就近的镜像源，或继续读下去了解系统如何工作。想托管镜像源？见[**运行镜像源**](../../contribute/run-a-mirror/index.md)。

<!-- mirrors:start -->
## 当前镜像源

| 站点 | 旗帜 | 软件包 | 镜像 | 存档 | Rsync |
|:-----|------|:--------:|:------:|:-------:|:-----:|
| [Atomo Networks](https://armbian.atomonetworks.com) | [![Italy](https://flagsapi.com/IT/shiny/32.png)](https://www.openstreetmap.org/search?lat=38.157745&lon=13.195175) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| [Auroradev Chicago](https://armbian.chi.auroradev.org) | [![United States](https://flagsapi.com/US/shiny/32.png)](https://www.openstreetmap.org/search?lat=41.881832&lon=-87.623177) | :white_check_mark: | :white_check_mark: |  |  |
| [Auroradev Las Vegas](https://armbian.lv.auroradev.org) | [![United States](https://flagsapi.com/US/shiny/32.png)](https://www.openstreetmap.org/search?lat=36.18811&lon=-115.176468) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| [Nardol](https://armbian.nardol.ovh) | [![France](https://flagsapi.com/FR/shiny/32.png)](https://www.openstreetmap.org/search?lat=48.8582&lon=2.3387) | :white_check_mark: | :white_check_mark: |  |  |
| [neetle.net](https://armbian.neetle.net) | [![Slovakia](https://flagsapi.com/SK/shiny/32.png)](https://www.openstreetmap.org/search?lat=47.7636&lon=18.1226) | :white_check_mark: | :white_check_mark: | :white_check_mark: |  |
| [Systemonachip](https://armbian.systemonachip.net) | [![Austria](https://flagsapi.com/AT/shiny/32.png)](https://www.openstreetmap.org/search?lat=48.3003&lon=16.3441) | :white_check_mark: | :white_check_mark: | :white_check_mark: |  |
| [SBC mirror Australia](https://au.sbcmirror.org) | [![Australia](https://flagsapi.com/AU/shiny/32.png)](https://www.openstreetmap.org/search?lat=-33.8715&lon=151.2006) | :white_check_mark: | :white_check_mark: |  |  |
| [Distrohub](https://distrohub.kyiv.ua) | [![Ukraine](https://flagsapi.com/UA/shiny/32.png)](https://www.openstreetmap.org/search?lat=50.458&lon=30.5303) | :white_check_mark: | :white_check_mark: |  | :white_check_mark: |
| [SBC mirror Spain](https://es.sbcmirror.org) | [![Spain](https://flagsapi.com/ES/shiny/32.png)](https://www.openstreetmap.org/search?lat=40.4163&lon=-3.6934) | :white_check_mark: | :white_check_mark: | :white_check_mark: |  |
| [Hetzner Nuremberg](https://fi.mirror.armbian.de) | [![Germany](https://flagsapi.com/DE/shiny/32.png)](https://www.openstreetmap.org/search?lat=51.2993&lon=9.491) | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| [Imola](https://imola.armbian.com) | [![Slovenia](https://flagsapi.com/SI/shiny/32.png)](https://www.openstreetmap.org/search?lat=46.081638&lon=14.526054) | :white_check_mark: | :white_check_mark: |  |  |
| [Armbian Estonia](https://k-space.ee.armbian.com) | [![Estonia](https://flagsapi.com/EE/shiny/32.png)](https://www.openstreetmap.org/search?lat=59.397987&lon=24.661898) | :white_check_mark: | :white_check_mark: | :white_check_mark: |  |
| [Albony](https://mirror.albony.in) | ![Cloudflare anycast](https://flagcdn.com/32x24/un.png) | :white_check_mark: |  |  |  |
| [OSS Planet Finland](https://mirror.eu.ossplanet.net) | [![Taiwan](https://flagsapi.com/TW/shiny/32.png)](https://www.openstreetmap.org/search?lat=60.1699&lon=24.9384) | :white_check_mark: |  |  |  |
| [Hostiko](https://mirror.hostiko.network) | [![Ukraine](https://flagsapi.com/UA/shiny/32.png)](https://www.openstreetmap.org/search?lat=50.4547&lon=30.5238) | :white_check_mark: | :white_check_mark: |  |  |
| [OSS Planet Taipei](https://mirror.ossplanet.net) | [![Taiwan](https://flagsapi.com/TW/shiny/32.png)](https://www.openstreetmap.org/search?lat=24.0&lon=121.0) | :white_check_mark: |  |  |  |
| [SJTU](https://mirror.sjtu.edu.cn) | [![China](https://flagsapi.com/CN/shiny/32.png)](https://www.openstreetmap.org/search?lat=34.7732&lon=113.722) | :white_check_mark: |  |  |  |
| [Digital Streaming Co.](https://mirror.twds.com.tw) | [![Taiwan](https://flagsapi.com/TW/shiny/32.png)](https://www.openstreetmap.org/search?lat=25.0382&lon=121.5636) | :white_check_mark: | :white_check_mark: |  |  |
| [VineHost.NET](https://mirror.vinehost.net/armbian) | [![United Kingdom](https://flagsapi.com/GB/shiny/32.png)](https://www.openstreetmap.org/search?lat=54.1448&lon=-0.1555) | :white_check_mark: | :white_check_mark: |  |  |
| [wt0816k](https://mirror.wt0816k.com) | [![Japan](https://flagsapi.com/JP/shiny/32.png)](https://www.openstreetmap.org/search?lat=43.2203&lon=142.8635) | :white_check_mark: |  |  |  |
| [Yandex](https://mirror.yandex.ru/mirrors/armbian) | [![Russia](https://flagsapi.com/RU/shiny/32.png)](https://www.openstreetmap.org/search?lat=55.7483&lon=37.6171) |  | :white_check_mark: | :white_check_mark: |  |
| [Alibaba Mirrors](https://mirrors.aliyun.com) | [![China](https://flagsapi.com/CN/shiny/32.png)](https://www.openstreetmap.org/search?lat=34.7732&lon=113.722) | :white_check_mark: | :white_check_mark: |  |  |
| [BFSU](https://mirrors.bfsu.edu.cn) | [![China](https://flagsapi.com/CN/shiny/32.png)](https://www.openstreetmap.org/search?lat=39.911&lon=116.395) | :white_check_mark: | :white_check_mark: |  |  |
| [c0urier.net](https://mirrors.c0urier.net) | [![Denmark](https://flagsapi.com/DK/shiny/32.png)](https://www.openstreetmap.org/search?lat=56.0656&lon=12.2851) | :white_check_mark: | :white_check_mark: | :white_check_mark: |  |
| [CSTCloud](https://mirrors.cstcloud.cn) | [![China](https://flagsapi.com/CN/shiny/32.png)](https://www.openstreetmap.org/search?lat=39.9075&lon=116.3971) | :white_check_mark: | :white_check_mark: |  |  |
| [dotsrc.org](https://mirrors.dotsrc.org) | [![Denmark](https://flagsapi.com/DK/shiny/32.png)](https://www.openstreetmap.org/search?lat=55.6802&lon=12.5892) | :white_check_mark: | :white_check_mark: |  |  |
| [Lahansons](https://mirrors.lahansons.com) | [![United States](https://flagsapi.com/US/shiny/32.png)](https://www.openstreetmap.org/search?lat=37.7757&lon=-122.3952) | :white_check_mark: | :white_check_mark: |  |  |
| [Nanjing University](https://mirrors.nju.edu.cn) | [![China](https://flagsapi.com/CN/shiny/32.png)](https://www.openstreetmap.org/search?lat=34.7732&lon=113.722) | :white_check_mark: | :white_check_mark: |  |  |
| [Qilu University of Technology](https://mirrors.qlu.edu.cn) | [![China](https://flagsapi.com/CN/shiny/32.png)](https://www.openstreetmap.org/search?lat=39.9075&lon=116.3971) | :white_check_mark: |  |  |  |
| [Shandong University](https://mirrors.sdu.edu.cn) | [![China](https://flagsapi.com/CN/shiny/32.png)](https://www.openstreetmap.org/search?lat=32.0617&lon=118.778) | :white_check_mark: |  |  |  |
| [Shanghai Tech University](https://mirrors.shanghaitech.edu.cn) | [![China](https://flagsapi.com/CN/shiny/32.png)](https://www.openstreetmap.org/search?lat=34.7732&lon=113.722) | :white_check_mark: | :white_check_mark: |  |  |
| [SUSTech](https://mirrors.sustech.edu.cn) | [![China](https://flagsapi.com/CN/shiny/32.png)](https://www.openstreetmap.org/search?lat=22.2767&lon=113.5788) | :white_check_mark: |  |  |  |
| [Tsinghua University](https://mirrors.tuna.tsinghua.edu.cn) | [![China](https://flagsapi.com/CN/shiny/32.png)](https://www.openstreetmap.org/search?lat=34.7732&lon=113.722) | :white_check_mark: | :white_check_mark: |  |  |
| [USTC](https://mirrors.ustc.edu.cn) | [![China](https://flagsapi.com/CN/shiny/32.png)](https://www.openstreetmap.org/search?lat=34.7732&lon=113.722) | :white_check_mark: | :white_check_mark: |  |  |
| [Zhejiang University](https://mirrors.zju.edu.cn) | [![China](https://flagsapi.com/CN/shiny/32.png)](https://www.openstreetmap.org/search?lat=39.9075&lon=116.3971) | :white_check_mark: |  |  |  |
| [Netcup Germany](https://netcup-01.armbian.com) | [![Germany](https://flagsapi.com/DE/shiny/32.png)](https://www.openstreetmap.org/search?lat=49.4478&lon=11.0683) | :white_check_mark: | :white_check_mark: |  |  |
| [Netcup Germany](https://netcup-02.armbian.com) | [![Germany](https://flagsapi.com/DE/shiny/32.png)](https://www.openstreetmap.org/search?lat=49.4478&lon=11.0683) | :white_check_mark: |  |  |  |
| [Netcup Germany](https://netcup-03.armbian.com) | [![Germany](https://flagsapi.com/DE/shiny/32.png)](https://www.openstreetmap.org/search?lat=49.4478&lon=11.0683) | :white_check_mark: | :white_check_mark: |  |  |
| [SBC mirror Poland](https://pl.sbcmirror.org) | [![Poland](https://flagsapi.com/PL/shiny/32.png)](https://www.openstreetmap.org/search?lat=52.2297&lon=21.0122) | :white_check_mark: | :white_check_mark: |  |  |
| [SBC mirror Sweden](https://se.sbcmirror.org) | [![Sweden](https://flagsapi.com/SE/shiny/32.png)](https://www.openstreetmap.org/search?lat=59.3293&lon=18.0686) | :white_check_mark: | :white_check_mark: |  |  |
| [SBC mirror Singapore](https://sg.sbcmirror.org) | [![Singapore](https://flagsapi.com/SG/shiny/32.png)](https://www.openstreetmap.org/search?lat=1.3673&lon=103.8014) | :white_check_mark: | :white_check_mark: |  |  |
| [Armbian St. Petersburg](https://stpete-mirror.armbian.com) | [![Russia](https://flagsapi.com/RU/shiny/32.png)](https://www.openstreetmap.org/search?lat=59.9417&lon=30.3096) | :white_check_mark: | :white_check_mark: | :white_check_mark: |  |
| [Armbian France](https://xogium.performanceservers.nl) | [![France](https://flagsapi.com/FR/shiny/32.png)](https://www.openstreetmap.org/search?lat=48.5144&lon=-2.768) | :white_check_mark: | :white_check_mark: | :white_check_mark: |  |
<!-- mirrors:end -->

## 工作原理

![Armbian 镜像源系统](../../docs/images/armbian-mirror-system.png)

1. **请求**——用户从诸如 `https://dl.armbian.com` 的标准 URL 发起下载（镜像、软件包等）。
2. **路由**——重定向器根据用户位置、各镜像源的状态与负载、以及是否有所需文件，挑选最佳镜像源。
3. **重定向**——用户被直接送到选定的镜像源。
4. **下载**——文件由该镜像源直接提供，下载保持快速，核心基础设施的负载也得以减轻。

其结果是跨多台服务器的**负载均衡**、来自就近镜像源的**更快下载**，以及**冗余**——若某个镜像源不可用，重定向器会自动绕开它。

## 托管镜像源

想帮忙承担 Armbian 的下载流量？见[**运行镜像源**](../../contribute/run-a-mirror/index.md)，了解要求、`rsync` 同步命令以及如何注册你的服务器。
