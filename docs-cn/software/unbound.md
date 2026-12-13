---
title: "Unbound"
seo_title: "在 Armbian 上安装 Unbound"
description: "在 Armbian 上安装并运行 Unbound——Unbound 缓存 DNS 解析器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/UNB001.png
category: "DNS"
comments: true
---

> 译自 [docs/software/unbound.md](../../docs/software/unbound.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Unbound


<!--- section image START from tools/include/images/UNB001.png --->
![Unbound](../../docs/images/UNB001.png){ .app-logo }
<!--- section image STOP from tools/include/images/UNB001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://unbound.docs.nlnetlabs.nl/en/latest/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:5335`


<!--- header START from tools/include/markdown/UNB001-header.md --->
Unbound 是一个高性能的开源 DNS 解析器。它主要为网络中的设备把域名解析为 IP 地址。与普通 DNS 服务器不同，Unbound 直接且安全地执行 DNS 查询，提供 DNSSEC 验证（确保数据完整性）和隐私保护等特性。它常被用于通过在本地解析查询、而非依赖外部 DNS 服务，来提升速度、安全性和隐私。
<!--- header STOP from tools/include/markdown/UNB001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → DNS → Unbound** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://unbound.docs.nlnetlabs.nl/en/latest/)。

~~~ custombash title="CLI install"
armbian-config --cmd UNB001
~~~


<!--- footer START from tools/include/markdown/UNB001-footer.md --->
=== "默认 DNS 端口"

    - 默认 DNS 端口：8053

=== "目录"

    - 安装目录：`/armbian/unbound/`
    - 配置目录：`/armbian/unbound/`

=== "查看日志"

    ```sh
    docker logs -f unbound
    ```

<!--- footer STOP from tools/include/markdown/UNB001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_unbound install` |
| 移除 Unbound | `armbian-config --api module_unbound remove` |
| 清除 Unbound（含数据文件夹） | `armbian-config --api module_unbound purge` |
| 状态 | `armbian-config --api module_unbound status` |
| 帮助 | `armbian-config --api module_unbound help` |

---

_Armbian [Network-wide ad blockers servers](dns.md) 软件板块的一部分。_