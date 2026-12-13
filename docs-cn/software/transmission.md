---
title: "Transmission"
seo_title: "在 Armbian 上安装 Transmission"
description: "在 Armbian 上安装并运行 Transmission——Transmission BitTorrent 客户端。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/TRA001.png
category: "Downloaders"
comments: true
---

> 译自 [docs/software/transmission.md](../../docs/software/transmission.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Transmission


<!--- section image START from tools/include/images/TRA001.png --->
![Transmission](../../docs/images/TRA001.png){ .app-logo }
<!--- section image STOP from tools/include/images/TRA001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://transmissionbt.com/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:9091`


<!--- header START from tools/include/markdown/TRA001-header.md --->
Transmission 为简单而强大的使用而设计。Transmission 拥有你对 BitTorrent 客户端所期望的功能：加密、Web 界面、节点交换、磁链、DHT、µTP、UPnP 与 NAT-PMP 端口转发、webseed 支持、监视目录、tracker 编辑、全局与单任务限速等。

<!--- header STOP from tools/include/markdown/TRA001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Downloaders → Transmission** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://transmissionbt.com/)。

~~~ custombash title="CLI install"
armbian-config --cmd TRA001
~~~


<!--- footer START from tools/include/markdown/TRA001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：admin / 在首次登录 Web 界面时生成

=== "目录"

    - 安装目录：`/armbian/transmission`
    - 站点配置目录：`/armbian/transmission/config`
    - 下载目录：`/armbian/transmission/downloads`
    - 监视目录：`/armbian/transmission/watch`

=== "查看日志"

    ```sh
    docker logs -f transmission
    ```

<!--- footer STOP from tools/include/markdown/TRA001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_transmission install` |
| 移除 Transmission | `armbian-config --api module_transmission remove` |
| 清除 Transmission（含数据文件夹） | `armbian-config --api module_transmission purge` |
| 状态 | `armbian-config --api module_transmission status` |
| 帮助 | `armbian-config --api module_transmission help` |

---

_Armbian [Download apps for movies, TV shows, music and subtitles](downloaders.md) 软件板块的一部分。_