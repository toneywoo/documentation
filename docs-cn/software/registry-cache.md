---
title: "registry-cache"
seo_title: "在 Armbian 上安装 registry-cache"
description: "在 Armbian 上安装并运行 registry-cache——OCI 注册表缓存（ghcr.io 镜像源）安装。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/REG001.png
category: "Management"
comments: true
---

> 译自 [docs/software/registry-cache.md](../../docs/software/registry-cache.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# registry-cache


<!--- section image START from tools/include/images/REG001.png --->
![registry-cache](../../docs/images/REG001.png){ .app-logo }
<!--- section image STOP from tools/include/images/REG001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://distribution.github.io/distribution/recipes/mirror/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:5000`


<!--- header START from tools/include/markdown/REG001-header.md --->
**registry-cache** 是某个 OCI 注册表的只读缓存，默认为 `ghcr.io`。它把下载的内容存储在本机磁盘上。标签查询仍会访问注册表，因此缓存需要能够访问该注册表。

Armbian 把构建产物和 git 树存储在 `ghcr.io` 上。带有很多 runner 的构建宿主机对每个产物只需下载一次。

**主要特性**

- 只读缓存，单端口（`5000`）、单容器（[distribution registry](https://distribution.github.io/distribution/)）
- 缓存过期时间：7 天
- 访问范围：本宿主机及其 Docker 容器。安装时设置 `BIND_ADDRESS` 可面向局域网提供服务。

!!! warning "明文 HTTP"
    该缓存没有 TLS，也没有认证。只有当你信任该局域网时，才向它提供服务。

<!--- header STOP from tools/include/markdown/REG001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Management → registry-cache** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://distribution.github.io/distribution/recipes/mirror/)。

~~~ custombash title="CLI install"
armbian-config --cmd REG001
~~~


<!--- footer START from tools/include/markdown/REG001-footer.md --->
=== "Armbian 构建"

    ```sh
    ./compile.sh OCI_PROXY=<address>:5000 ...
    ```

=== "目录"

    - 缓存：`/armbian/registry-cache/data/`

=== "查看日志"

    ```sh
    docker logs -f registry-cache
    ```

<!--- footer STOP from tools/include/markdown/REG001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_registry_cache install` |
| 移除 OCI 注册表缓存 | `armbian-config --api module_registry_cache remove` |
| 清除 OCI 注册表缓存（含缓存文件夹） | `armbian-config --api module_registry_cache purge` |
| 状态 | `armbian-config --api module_registry_cache status` |
| 帮助 | `armbian-config --api module_registry_cache help` |

---

_Armbian [Remote File & Management tools](management.md) 软件板块的一部分。_