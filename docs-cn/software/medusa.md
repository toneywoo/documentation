---
title: "Medusa"
seo_title: "在 Armbian 上安装 Medusa"
description: "在 Armbian 上安装并运行 Medusa——Medusa 电视剧自动下载器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/MDS001.png
category: "Downloaders"
comments: true
---

> 译自 [docs/software/medusa.md](../../docs/software/medusa.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Medusa


<!--- section image START from tools/include/images/MDS001.png --->
![Medusa](../../docs/images/MDS001.png){ .app-logo }
<!--- section image STOP from tools/include/images/MDS001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://github.com/pymedusa/Medusa/wiki) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8081`


<!--- header START from tools/include/markdown/MDS001-header.md --->
Medusa 是一款电视剧自动媒体库管理工具。它会监视你喜爱的剧集的新集数，一旦发布就会自动完成处理。

<!--- header STOP from tools/include/markdown/MDS001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Downloaders → Medusa** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://github.com/pymedusa/Medusa/wiki)。

~~~ custombash title="CLI install"
armbian-config --cmd MDS001
~~~


<!--- footer START from tools/include/markdown/MDS001-footer.md --->
=== "目录"

    - 安装目录：`/armbian/medusa`
    - 站点配置目录：`/armbian/medusa/config`
    - 下载目录：`/armbian/medusa/downloads`
    - 电视剧下载目录：`/armbian/medusa/downloads/tv`

=== "查看日志"

    ```sh
    docker logs -f medusa
    ```

<!--- footer STOP from tools/include/markdown/MDS001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_medusa install` |
| 移除 Medusa 电视剧下载器 | `armbian-config --api module_medusa remove` |
| 清除 Medusa 电视剧下载器 | `armbian-config --api module_medusa purge` |
| 状态 | `armbian-config --api module_medusa status` |
| 帮助 | `armbian-config --api module_medusa help` |

---

_Armbian [Download apps for movies, TV shows, music and subtitles](downloaders.md) 软件板块的一部分。_