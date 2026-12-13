---
title: "Nextcloud"
seo_title: "在 Armbian 上安装 Nextcloud"
description: "在 Armbian 上安装并运行 Nextcloud——Nextcloud 内容协作平台。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/NCT001.png
category: "Media"
comments: true
---

> 译自 [docs/software/nextcloud.md](../../docs/software/nextcloud.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Nextcloud


<!--- section image START from tools/include/images/NCT001.png --->
![Nextcloud](../../docs/images/NCT001.png){ .app-logo }
<!--- section image STOP from tools/include/images/NCT001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://nextcloud.com/support/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:1443`


<!--- header START from tools/include/markdown/NCT001-header.md --->
Nextcloud 让你随时随地访问自己的所有文件。你的照片和文档在哪里？使用 Nextcloud，你可以自选服务器——放在家里、数据中心或服务商那里。你的文件就会存放在那里。Nextcloud 运行在那台服务器上，保护你的数据，让你可以从桌面或移动设备访问。通过 Nextcloud，你还可以访问、同步和共享你在办公室那台 FTP 服务器、Dropbox 或家中 NAS 上的现有数据。

<!--- header STOP from tools/include/markdown/NCT001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Media → Nextcloud** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://nextcloud.com/support/)。

~~~ custombash title="CLI install"
armbian-config --cmd NCT001
~~~


<!--- footer START from tools/include/markdown/NCT001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：admin / 在首次登录 Web 界面时生成

=== "目录"

    - 安装目录：`/armbian/nextcloud`
    - 站点配置目录：`/armbian/nextcloud/config`
    - 数据目录：`/armbian/nextcloud/data`

=== "查看日志"

    ```sh
    docker logs -f nextcloud
    ```

<!--- footer STOP from tools/include/markdown/NCT001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_nextcloud install` |
| 移除 Nextcloud | `armbian-config --api module_nextcloud remove` |
| 清除 Nextcloud（含数据文件夹） | `armbian-config --api module_nextcloud purge` |
| 状态 | `armbian-config --api module_nextcloud status` |
| 帮助 | `armbian-config --api module_nextcloud help` |

---

_Armbian [Media servers, organizers and editors](media.md) 软件板块的一部分。_