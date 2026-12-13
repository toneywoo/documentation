---
title: "Owncloud"
seo_title: "在 Armbian 上安装 Owncloud"
description: "在 Armbian 上安装并运行 Owncloud——Owncloud 共享文件和文件夹，简单又安全。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/OWC001.png
category: "Media"
comments: true
---

> 译自 [docs/software/owncloud.md](../../docs/software/owncloud.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Owncloud


<!--- section image START from tools/include/images/OWC001.png --->
![Owncloud](../../docs/images/OWC001.png){ .app-logo }
<!--- section image STOP from tools/include/images/OWC001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://doc.owncloud.com/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:7787`


<!--- header START from tools/include/markdown/OWC001-header.md --->
ownCloud 是一个自由开源的软件项目，用于在分布式和联合的企业场景中协作处理内容，以及共享和同步文件。

<!--- header STOP from tools/include/markdown/OWC001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Media → Owncloud** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://doc.owncloud.com/)。

~~~ custombash title="CLI install"
armbian-config --cmd OWC001
~~~


<!--- footer START from tools/include/markdown/OWC001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：admin / admin

=== "目录"

    - 安装目录：`/armbian/owncloud`
    - 站点配置目录：`/armbian/owncloud/config`
    - 数据目录：`/armbian/owncloud/data`

=== "查看日志"

    ```sh
    docker logs -f owncloud
    ```

<!--- footer STOP from tools/include/markdown/OWC001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_owncloud install` |
| 移除 Owncloud | `armbian-config --api module_owncloud remove` |
| 清除 Owncloud（含数据文件夹） | `armbian-config --api module_owncloud purge` |
| 状态 | `armbian-config --api module_owncloud status` |
| 帮助 | `armbian-config --api module_owncloud help` |

---

_Armbian [Media servers, organizers and editors](media.md) 软件板块的一部分。_