---
title: "Mariadb"
seo_title: "在 Armbian 上安装 Mariadb"
description: "在 Armbian 上安装并运行 Mariadb——Mariadb SQL 数据库服务器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/DAT001.png
category: "Database"
comments: true
---

> 译自 [docs/software/mariadb.md](../../docs/software/mariadb.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Mariadb


<!--- section image START from tools/include/images/DAT001.png --->
![Mariadb](../../docs/images/DAT001.png){ .app-logo }
<!--- section image STOP from tools/include/images/DAT001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://mariadb.org/documentation/) · :material-lan-connect:{ title="Access port" } `mariadb://<your.IP>:3307`


<!--- header START from tools/include/markdown/DAT001-header.md --->
**MariaDB** 是一款快速、开源的关系型数据库服务器，由 MySQL 的原创开发者打造。它被设计为与 MySQL 完全兼容，同时提供更好的性能、增强的安全性和更多附加功能。

MariaDB 支持多种存储引擎、高级 SQL 能力，以及单节点和集群部署。它被广泛用于 Web、云端和


<!--- header STOP from tools/include/markdown/DAT001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Database → Mariadb** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://mariadb.org/documentation/)。

~~~ custombash title="CLI install"
armbian-config --cmd DAT001
~~~


<!--- footer START from tools/include/markdown/DAT001-footer.md --->
=== "配置"

    数据库访问配置在首次安装时完成：
    - 创建 root 密码
    - 创建数据库
    - 创建普通用户
    - 为普通用户创建密码

    - 数据库主机：`<your.IP>:3307`

=== "目录"

    - 安装目录：`/armbian/mariadb`
    - 站点配置目录：`/armbian/mariadb/config`

=== "查看日志"

    ```sh
    docker logs -f mariadb
    ```

<!--- footer STOP from tools/include/markdown/DAT001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_mariadb install` |
| 移除 Mariadb | `armbian-config --api module_mariadb remove` |
| 清除 Mariadb（含数据文件夹） | `armbian-config --api module_mariadb purge` |
| 状态 | `armbian-config --api module_mariadb status` |
| 帮助 | `armbian-config --api module_mariadb help` |

---

_Armbian [SQL 数据库服务器与 Web 界面管理器](database.md) 软件的一部分。_