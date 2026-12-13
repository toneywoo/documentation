---
title: "SABnzbd"
seo_title: "在 Armbian 上安装 SABnzbd"
description: "在 Armbian 上安装并运行 SABnzbd——SABnzbd 新闻组下载器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/SABN01.png
category: "Downloaders"
comments: true
---

> 译自 [docs/software/sabnzbd.md](../../docs/software/sabnzbd.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# SABnzbd


<!--- section image START from tools/include/images/SABN01.png --->
![SABnzbd](../../docs/images/SABN01.png){ .app-logo }
<!--- section image STOP from tools/include/images/SABN01.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://sabnzbd.org/wiki/faq) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8380`


<!--- header START from tools/include/markdown/SABN01-header.md --->
SABnzbd 通过尽可能自动化一切流程，让 Usenet 的使用变得尽可能简单顺畅。你只需要添加一个 .nzb 文件，剩下的交给 SABnzbd：它会自动完成下载、校验、修复、解压和归档，全程无需人工干预。

<!--- header STOP from tools/include/markdown/SABN01-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Downloaders → SABnzbd** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://sabnzbd.org/wiki/faq)。

~~~ custombash title="CLI install"
armbian-config --cmd SABN01
~~~


<!--- footer START from tools/include/markdown/SABN01-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：admin / 在首次登录 Web 界面时生成

=== "目录"

    - 安装目录：`/armbian/sabnzbd`
    - 站点配置目录：`/armbian/sabnzbd/config`
    - 下载目录：`/armbian/sabnzbd/downloads`
    - 未完成下载：`/armbian/sabnzbd/incomplete`

=== "查看日志"

    ```sh
    docker logs -f sabnzbd
    ```

<!--- footer STOP from tools/include/markdown/SABN01-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_sabnzbd install` |
| 移除 SABnzbd | `armbian-config --api module_sabnzbd remove` |
| 清除 SABnzbd（含数据文件夹） | `armbian-config --api module_sabnzbd purge` |
| 状态 | `armbian-config --api module_sabnzbd status` |
| 帮助 | `armbian-config --api module_sabnzbd help` |

---

_Armbian [Download apps for movies, TV shows, music and subtitles](downloaders.md) 软件板块的一部分。_