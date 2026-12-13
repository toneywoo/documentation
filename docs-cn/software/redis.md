---
title: "Redis"
seo_title: "在 Armbian 上安装 Redis"
description: "在 Armbian 上安装并运行 Redis——Redis 安装。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/REDIS1.png
category: "Database"
comments: true
---

> 译自 [docs/software/redis.md](../../docs/software/redis.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Redis


<!--- section image START from tools/include/images/REDIS1.png --->
![Redis](../../docs/images/REDIS1.png){ .app-logo }
<!--- section image STOP from tools/include/images/REDIS1.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://redis.io/docs/) · :material-lan-connect:{ title="Access port" } `redis://<your.IP>:6379`


<!--- header START from tools/include/markdown/REDIS1-header.md --->
Redis 是一个开源的内存数据结构存储，可用作数据库、缓存和消息代理。  
它支持多种数据结构，如字符串、哈希、列表、集合和有序集合。

**主要特性：**
- 内存存储带来极快的性能
- 持久化选项（快照和 AOF）
- Pub/Sub 消息能力
- 内置复制与高可用
- 简单的 API 与广泛的客户端支持

Redis 在各行业和平台上被广泛用于实时应用、缓存层、会话存储和轻量级队列。

<!--- header STOP from tools/include/markdown/REDIS1-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Database → Redis** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://redis.io/docs/)。

~~~ custombash title="CLI install"
armbian-config --cmd REDIS1
~~~


<!--- footer START from tools/include/markdown/REDIS1-footer.md --->
=== "目录"

    - 数据目录：`/armbian/redis/data`

=== "查看日志"

    ```sh
    docker logs -f redis
    ```

<!--- footer STOP from tools/include/markdown/REDIS1-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_redis install` |
| 移除 Redis | `armbian-config --api module_redis remove` |
| 清除 Redis（含数据文件夹） | `armbian-config --api module_redis purge` |
| 状态 | `armbian-config --api module_redis status` |
| 帮助 | `armbian-config --api module_redis help` |

---

_Armbian [SQL database servers and web interface managers](database.md) 软件板块的一部分。_