---
title: "MySQL"
seo_title: "在 Armbian 上安装 MySQL"
description: "在 Armbian 上安装并运行 MySQL——MySQL SQL 数据库服务器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/MYSQL1.png
category: "Database"
comments: true
---

> 译自 [docs/software/mysql.md](../../docs/software/mysql.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# MySQL


<!--- section image START from tools/include/images/MYSQL1.png --->
![MySQL](../../docs/images/MYSQL1.png){ .app-logo }
<!--- section image STOP from tools/include/images/MYSQL1.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://hub.docker.com/_/mysql) · :material-lan-connect:{ title="Access port" } `mysql://<your.IP>:3306`


<!--- header START from tools/include/markdown/MYSQL1-header.md --->
MySQL 是世界上最广泛使用的开源数据库服务器之一。数十年来在 Web、云和企业应用中备受信赖。

<!--- header STOP from tools/include/markdown/MYSQL1-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Database → MySQL** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://hub.docker.com/_/mysql)。

~~~ custombash title="CLI install"
armbian-config --cmd MYSQL1
~~~


<!--- footer START from tools/include/markdown/MYSQL1-footer.md --->
=== "配置"

    数据库访问配置在首次安装时完成：

    - 创建 root 密码
    - 创建数据库
    - 创建普通用户
    - 为普通用户创建密码

    - 数据库主机：`<your.IP>`

=== "目录"

    - 安装目录：`/armbian/mysql`
    - 数据卷挂载到：`/armbian/mysql/data`

=== "查看日志"

    ```sh
    docker logs -f mysql
    ```

<!--- footer STOP from tools/include/markdown/MYSQL1-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_mysql install` |
| 移除 MySQL | `armbian-config --api module_mysql remove` |
| 清除 MySQL（含数据文件夹） | `armbian-config --api module_mysql purge` |
| 状态 | `armbian-config --api module_mysql status` |
| 帮助 | `armbian-config --api module_mysql help` |

---

_Armbian [SQL database servers and web interface managers](database.md) 软件板块的一部分。_