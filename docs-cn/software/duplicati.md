---
title: "Duplicati"
seo_title: "在 Armbian 上安装 Duplicati"
description: "在 Armbian 上安装并运行 Duplicati——Duplicati 安装。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/DPL001.png
category: "Backup"
comments: true
---

> 译自 [docs/software/duplicati.md](../../docs/software/duplicati.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Duplicati


<!--- section image START from tools/include/images/DPL001.png --->
![Duplicati](../../docs/images/DPL001.png){ .app-logo }
<!--- section image STOP from tools/include/images/DPL001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://prev-docs.duplicati.com/en/latest/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8200`


<!--- header START from tools/include/markdown/DPL001-header.md --->
Duplicati 是一款多功能且安全的备份工具，适合所有人使用，包括：

- 需要简单可靠方案的备份系统新手用户。
- 希望完全掌控加密备份与存储目的地的资深用户。
- 需要跨多个平台进行自动化加密备份的系统管理员。

Duplicati 提供强大的功能，例如强 AES-256 加密、备份计划，以及灵活的存储支持（本地文件夹、NAS、Google Drive、Dropbox、S3 等云服务）。  
通过其基于 Web 的界面，用户可以轻松地在任何浏览器中配置、监控和恢复备份。

得益于 Duplicati 的精巧设计——通过标准协议工作、支持容器化部署——它能无缝融入任何环境，从个人配置到企业基础设施皆宜。

<!--- header STOP from tools/include/markdown/DPL001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Backup → Duplicati** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://prev-docs.duplicati.com/en/latest/)。

~~~ custombash title="CLI install"
armbian-config --cmd DPL001
~~~


<!--- footer START from tools/include/markdown/DPL001-footer.md --->
=== "目录"

    - 安装目录：`/armbian/duplicati`
    - 配置目录：`/armbian/duplicati/config`
    - 备份目标目录：`/armbian/duplicati/backups`

=== "查看日志"

    ```sh
    docker logs -f duplicati
    ```

<!--- footer STOP from tools/include/markdown/DPL001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_duplicati install` |
| 移除 Duplicati | `armbian-config --api module_duplicati remove` |
| 清除 Duplicati（含数据文件夹） | `armbian-config --api module_duplicati purge` |
| 状态 | `armbian-config --api module_duplicati status` |
| 帮助 | `armbian-config --api module_duplicati help` |

---

_Armbian [数据备份方案](backup.md) 软件的一部分。_