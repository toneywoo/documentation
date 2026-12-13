---
title: "PostgreSQL"
seo_title: "在 Armbian 上安装 PostgreSQL"
description: "在 Armbian 上安装并运行 PostgreSQL——PostgreSQL 安装。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/PGSQL1.png
category: "Database"
comments: true
---

> 译自 [docs/software/postgresql.md](../../docs/software/postgresql.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# PostgreSQL


<!--- section image START from tools/include/images/PGSQL1.png --->
![PostgreSQL](../../docs/images/PGSQL1.png){ .app-logo }
<!--- section image STOP from tools/include/images/PGSQL1.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://www.postgresql.org/docs/) · :material-lan-connect:{ title="Access port" } `postgresql://<your.IP>:5432`


<!--- header START from tools/include/markdown/PGSQL1-header.md --->
PostgreSQL 是一个强大、开源的对象关系数据库系统，以健壮、功能丰富和可靠著称。

它面向所有人设计，包括：

- 需要高级 SQL 支持和可扩展性的开发者。
- 需要为关键任务应用提供可靠数据存储的系统管理员。
- 寻求高性能、符合标准的关系数据库的企业。

PostgreSQL 提供强 ACID 兼容性、并发能力、丰富的数据类型、全文搜索、JSON 支持，以及通过存储过程和自定义函数实现的可扩展性。  
它在全球的金融、政府和网络规模应用中备受信赖。

得益于久经考验的架构和开源特性，PostgreSQL 能无缝融入各种规模的项目。

<!--- header STOP from tools/include/markdown/PGSQL1-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Database → PostgreSQL** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://www.postgresql.org/docs/)。

~~~ custombash title="CLI install"
armbian-config --cmd PGSQL1
~~~


<!--- footer START from tools/include/markdown/PGSQL1-footer.md --->
=== "访问数据库"

    - 默认用户：`armbian`
    - 默认密码：`armbian`
    - 默认数据库：`armbian`

=== "目录"

    - 数据目录：`/armbian/postgres/data`

=== "查看日志"

    ```sh
    docker logs -f postgres
    ```

<!--- footer STOP from tools/include/markdown/PGSQL1-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_postgres install` |
| 移除 PostgreSQL | `armbian-config --api module_postgres remove` |
| 清除 PostgreSQL（含数据文件夹） | `armbian-config --api module_postgres purge` |
| 状态 | `armbian-config --api module_postgres status` |
| 帮助 | `armbian-config --api module_postgres help` |

---

_Armbian [SQL database servers and web interface managers](database.md) 软件板块的一部分。_