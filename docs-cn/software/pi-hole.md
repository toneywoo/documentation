---
title: "Pi-hole"
seo_title: "在 Armbian 上安装 Pi-hole"
description: "在 Armbian 上安装并运行 Pi-hole——带 Unbound 支持的 Pi-hole DNS 广告拦截器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/PIH001.png
category: "DNS"
comments: true
---

> 译自 [docs/software/pi-hole.md](../../docs/software/pi-hole.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Pi-hole


<!--- section image START from tools/include/images/PIH001.png --->
![Pi-hole](../../docs/images/PIH001.png){ .app-logo }
<!--- section image STOP from tools/include/images/PIH001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://docs.pi-hole.net/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8811`


<!--- header START from tools/include/markdown/PIH001-header.md --->
**Pi-hole** 是一个全网广告拦截器，充当 DNS（域名系统）黑洞（sinkhole）。它会拦截网络中所有设备到已知广告服务器、跟踪器和恶意域名的连接，无需任何浏览器扩展或客户端软件。

### Pi-hole 详解

- **基于 DNS 的过滤**
Pi-hole 拦截网络中设备发出的 DNS 查询。当请求某个域名时，Pi-hole 会将其与一组阻止列表比对。如果该域名已知会投放广告或跟踪用户活动，Pi-hole 就会阻止该请求，防止不需要的内容加载。

- **可定制的阻止列表**
你可以从各种社区维护的阻止列表中进行选择，也可以添加自己的列表。这些列表包含与广告、跟踪器、恶意软件或其他不良内容关联的域名。

- **全网防护**
一旦 Pi-hole 被配置为你网络的 DNS 服务器，所有设备——智能手机、笔记本电脑、智能电视和 IoT 设备——都会自动受到保护。单个设备上无需任何额外配置或软件。

- **内置递归 DNS（Unbound）**
为了提升隐私保护并获得完整的 DNS 解析控制，Pi-hole 安装过程中会默认安装并启用 [Unbound](#unbound)。Unbound 充当本地递归 DNS 解析器，直接从权威 DNS 服务器获取响应，而不依赖上游服务商。这能最大限度减少第三方暴露，并可能改善查询性能。

- **Web 界面**
Pi-hole 内置基于 Web 的仪表板，实时展示 DNS 活动。通过该界面，你可以轻松查看统计信息、管理阻止列表、将域名加入白名单并配置设置。

- **隐私与性能方面的好处**
通过在 DNS 层面拦截不需要的域名，Pi-hole 缩短了页面加载时间、降低了带宽用量，并通过阻止跟踪脚本和广告到达客户端设备来增强用户隐私。

- **平台兼容性**
Pi-hole 可以安装在多种平台上。它在轻量系统（如 **Armbian Minimal**）上运行良好，但也提供 Docker 容器形式，并支持在大多数基于 Linux 的环境中部署。

Pi-hole 为在整个网络中增强隐私、减少不需要的内容提供了一种有效且集中的方式。

<!--- header STOP from tools/include/markdown/PIH001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → DNS → Pi-hole** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://docs.pi-hole.net/)。

~~~ custombash title="CLI install"
armbian-config --cmd PIH001
~~~


<!--- footer START from tools/include/markdown/PIH001-footer.md --->
=== "访问 Web 界面"

    - 密码在安装时设置，可通过 `armbian-config` 调整

<!--- footer STOP from tools/include/markdown/PIH001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_pi_hole install` |
| 移除 Pi-hole | `armbian-config --api module_pi_hole remove` |
| 清除 Pi-hole（含数据文件夹） | `armbian-config --api module_pi_hole purge` |
| 修改 Pi-hole Web 管理密码 | `armbian-config --api module_pi_hole password` |
| 状态 | `armbian-config --api module_pi_hole status` |
| 帮助 | `armbian-config --api module_pi_hole help` |

---

_Armbian [Network-wide ad blockers servers](dns.md) 软件板块的一部分。_